# 秦智科技DSP功放专用标准协议规范

- **文档版本：** V1.0（草案）
- **适用范围：** 公司内部所有DSP功放产品，不同无线传输方式的专用标准协议
- **基准协议：** [《秦职科技无线传输通用基准协议》](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md)，本文档是其在 DSP 功放产品上的专用化；帧格式、字段规则、ACK/Response 与大数据传输均遵从基准协议
- **承载方式：** `经典蓝牙`、`低功耗蓝牙（BLE）`、`HID` 等
- **字节序：** 所有多字节整数统一采用小端序`（Little-endian）`
- **校验算法：** `CRC-16/MODBUS`计算，小端顺序
- **CRC 覆盖范围：** 从 `ROUTE` 字段第一个字节开始，一直到 `DATA` 最后一个字节（即不包含帧头 `0xAA` 与 `CHECKSUM` 字段本身）

---

## 1. 目的与范围

- 本协议是基准协议在 DSP 功放产品上的专用化，定义 DSP 功放产品的应用层帧格式，用于承载命令、响应、数据、确认及控制消息。
- 本协议不替代经典蓝牙、BLE GATT 或 HID 的底层规范。
- 每种承载方式仍须定义自身的帧边界、最大长度、分段和可靠性规则。
- 本协议支持`单命令帧`与`多命令复合帧`：
  - `CMD_COUNT = 1`：本帧只包含一个 CMD，与单命令帧兼容；
  - `CMD_COUNT > 1`：本帧为复合帧，`CMD_COUNT` 之后连续排列多个 `(CMD + DATA_LENGTH + DATA)` 三元组，所有 CMD 共用同一 `TYPE` 与 `ROUTE`，整体由一个 `CHECKSUM` 保护。

---

## 2. 帧格式

### 2.1 字段定义

| 字段        |   长度 | 说明                                                         |
| ----------- | -----: | ------------------------------------------------------------ |
| HEADER      | 1 字节 | 固定 `0xAA`                                                  |
| ROUTE       | 1 字节 | `DSP`,`MCU`,`BT`,`HID host`,`应用程序`，具体视不同产品线而定 |
| TYPE        | 1 字节 | `系统命令`,`控制命令`，`大数据命令`                          |
| CMD_COUNT   | 1 字节 | 命令帧数量                                                   |
| CMD         | 1 字节 | 命令                                                         |
| DATA_LENGTH | 2 字节 | DATA 字段长度，不含 CRC，`小端序（Little-endian）`           |
| DATA        | N 字节 | 负载数据                                                     |
| CHECKSUM    | 2 字节 | CRC16 校验值 `小端序（Little-endian）`                       |

<table width="100%" border="1" cellspacing="0" cellpadding="8">
  <tr>
     <td rowspan="3">HEADER</td>
     <td rowspan="3">ROUTE</td>
     <td rowspan="3">TYPE</td>
     <td rowspan="3">CMD_COUNT</td>
     <td>CMD</td>
     <td>DATA_LENGTH</td>
     <td>DATA</td>
     <td rowspan="3">CHECKSUM</td>
  </tr>
  <tr>
     <td>CMD</td>
     <td>DATA_LENGTH</td>
     <td>DATA</td>
  </tr>
  <tr>
     <td>CMD</td>
     <td>DATA_LENGTH</td>
     <td>DATA</td>
  </tr>
</table>

### 2.2 大数据包帧格式

- ❗备注：大数据传输中，仅 `TRANSFER_DATA`、`TRANSFER_ACK` 两种帧格式与[(2.1 字段定义)](#21-字段定义)不同；其余大数据控制指令（START/FINISH/CANCEL/STATUS）及其应答均仍遵从 2.1 标准帧格式。

**TRANSFER_DATA（循环发包，详细规则[见 5.5](#55-transfer_data-数据格式循环发包)）：**

| 字段        |   长度 | 说明                                                        |
| ----------- | -----: | ----------------------------------------------------------- |
| HEADER      | 1 字节 | 固定 `0xAA`                                                 |
| block_index | 2 字节 | 块序号（从 0 开始），`小端序（Little-endian）`              |
| block_data  | N 字节 | 数据内容，长度由 TRANSFER_START 声明的 `block_size` 决定    |
| block_crc16 | 2 字节 | 本块数据 CRC-16/MODBUS，仅覆盖 block_data，`小端序（Little-endian）` |

固定格式：`AA + block_index + block_data + block_crc16`，不带 TYPE/ROUTE/CMD_COUNT/DATA_LENGTH/CHECKSUM 字段。

**TRANSFER_ACK（块确认，详细规则[见 5.6](#56-transfer_ack-数据格式data-字段)）：**

| 字段            |   长度 | 说明                                             |
| --------------- | -----: | ------------------------------------------------ |
| HEADER          | 1 字节 | 固定 `0xAA`                                      |
| ACK命令标记     | 1 字节 | 固定 `0xFF`（ROUTE=0xFF 预留给本帧）             |
| ack_block_index | 2 字节 | 已累积确认的最新块序号，`小端序（Little-endian）` |
| block_status    | 1 字节 | 0x00=正常，0x01=请求重传，0x02=缓冲区满          |

固定 5 字节：`AA + FF + ack_block_index + block_status`，无 CHECKSUM。

---

## 3. 字段规则

### 3.1 HEADER

固定为 `0xAA`，用于定位候选帧起点。接收端仍须检查长度和 CRC。若承载方式提供消息边界，也不得因此跳过协议帧的完整性检查。

---

### 3.2 ROUTE

用于区分消息来源，`示例，非必需，不同的产品可以自定义`。

此字段取值范围`0x00`~`0xFF`（`0xFF` 已预留，见下表），给后面不同设备端预留了位置，可根据不同产品线细分。

| 值     | 名称       | 说明           | 示例              | 场景                                |
| ------ | ---------- | -------------- | ----------------- | ----------------------------------- |
| 0x00   | UNKNOWN    | 未指定         | AA 00 xx xx xx... | 未知设备发送了一条数据给接收端      |
| 0x01   | APP        | 手机或桌面应用 | AA 01 xx xx xx... | 应用端发送了一条数据给接收端        |
| 0x02   | MCU        | 主控 MCU       | AA 02 xx xx xx... | 蓝牙透传了某个MCU的一条数据给应用端 |
| 0x03   | DSP        | DSP 处理器     | AA 03 xx xx xx... | 蓝牙透传了某个DSP的一条数据给应用端 |
| 0x04   | BLE_MODULE | BLE 模块       | AA 04 xx xx xx... | BLE发送了一条数据给应用端           |
| 0x05   | BT_MODULE  | 经典蓝牙模块   | AA 05 xx xx xx... | 经典蓝牙发送了一条数据给应用端      |
| 0x06   | HID_HOST   | HID 主机       | AA 06 xx xx xx... | HID 主机发送了一条数据给应用端      |
| 0x07   | HID_DEVICE | HID 设备       | AA 07 xx xx xx... | HID 设备发送了一条数据给应用端      |
| 0xFF   | RESERVED   | 预留给大数据 TRANSFER_ACK（AA FF 开头，[见 5.6](#56-transfer_ack-数据格式data-字段)），不得分配给设备来源 | AA FF xx xx xx... | 大数据传输的块确认                  |
| 0x0... | 预留位置   | 协议维护使用   | AA xx xx xx xx... | 来自预留位置的一条数据              |

---

### 3.3 TYPE

区分命令的类型，与`CMD`配合，预留业务上的冗余空间。

此字段取值范围`0x01`~`0xFF`，给后面类型预留了位置，可根据不同产品线细分:

🔥🔥🔥 建议遵守`0x01`=`大数据命令`，`0x02`=`系统命令`

| TYPE   | 类型       | 说明                                                                  |
| ------ | ---------- | --------------------------------------------------------------------- |
| 0x01   | 大数据命令 | 大数据传输                                                            |
| 0x02   | 系统命令   | 心跳,ping,协议版本查询                                                |
| 0x03   | 控制命令   | 预留给具体业务的指令                                                  |
| 0xFE   | 透传命令   | 测试阶段使用，设备收到该类型的命令，原数据返回，相当于带详细数据的ACK |
| 0xFF   | ACK        | 数据帧确认ACK                                                         |
| 0x0... | 预留类型   | 预留类型                                                              |

- **大数据命令:** `TYPE`=`0x01`
  发送大数据，详细逻辑见[(5. 大数据传输协议)](#5-大数据传输协议)

- **系统命令:** `TYPE`=`0x02`
   <table style="border-collapse: collapse; width: 100%;" border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th align="center" style="text-align:center">TYPE</th>
      <th align="center" style="text-align:center">CMD</th>
      <th align="center" style="text-align:center">名称</th>
      <th align="center" style="text-align:center">说明</th>
      <th align="center" style="text-align:center">示例</th>
      <th align="center" style="text-align:center">场景</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="9">0x02</td>
      <td>0x00</td>
      <td>CMD_HEARTBEAT</td>
      <td>心跳包</td>
      <td><code>AA 04 02 01 00 00 00 xx xx</code></td>
      <td>BT 向应用端发送心跳包</td>
    </tr>
    <tr>
      <td>0x01</td>
      <td>CMD_PING</td>
      <td>Ping 测试</td>
      <td><code>AA 01 02 01 01 00 00 xx xx</code></td>
      <td>应用端向 BT 发送 Ping</td>
    </tr>
    <tr>
      <td rowspan="2">0x02</td>
      <td rowspan="2">CMD_FIRMWARE_INFO</td>
      <td rowspan="2">固件信息查询</td>
      <td><code>AA 01 02 01 02 00 00 xx xx</code></td>
      <td>应用端向 BT 查询固件信息</td>
    </tr>
    <tr>
      <td><code>AA 04 02 01 02 [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>BT 向应用端返回固件信息</td>
    </tr>
    <tr>
      <td rowspan="2">0x03</td>
      <td rowspan="2">CMD_PRODUCT_INFO</td>
      <td rowspan="2">产品信息查询</td>
      <td><code>AA 01 02 01 03 00 00 xx xx</code></td>
      <td>应用端向 BT 查询产品信息</td>
    </tr>
    <tr>
      <td><code>AA 04 02 01 03 [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>BT 向应用端返回产品信息</td>
    </tr>
    <tr>
      <td rowspan="2">0x04</td>
      <td rowspan="2">CMD_RESET</td>
      <td rowspan="2">系统复位</td>
      <td><code>AA 01 02 01 04 00 00 xx xx</code></td>
      <td>应用端向 BT 发送复位指令</td>
    </tr>
    <tr>
      <td><code>AA 04 02 01 04 [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>BT 向应用端回复复位状态</td>
    </tr>
    <tr>
      <td>0x0...</td>
      <td>预留位置</td>
      <td>预留功能</td>
      <td><code>xx xx xx xx xx xx</code></td>
      <td>预留功能</td>
    </tr>
  </tbody>
  </table>
- **控制命令:** `TYPE`=`0x03`
  所有具体业务的指令，都归属该类型的命令下。
- **透传命令:** `TYPE`=`0xFE`
  | HEADER | ROUTE | 0xFE | CMD_COUNT | CMD | DATA_LENGTH | DATA | CHECKSUM |
  | ------ | ----- | ---- | --------- | --- | ----------- | ---- | -------- |
- **ACK命令:** `TYPE`=`0xFF`
  | HEADER | ROUTE | 0xFF | CMD_1 | CMD_2 | CMD_3 | CMD_n |
  | ------ | ----- | ---- | ----- | ----- | ----- | ----- |
- **其他预留命令:** `TYPE`=`0x0..`

---

### 3.4 CMD_COUNT

元组的个数，即`CMD`+`DATA_LENGTH`+`DATA`的个数

---

### 3.5 CMD

业务命令

---

### 3.6 DATA_LENGTH

`DATA`有多少个字节

---

### 3.7 CHECKSUM

采用`CRC-16/MODBUS`计算校验码
| 算法名称             | CRC-16/MODBUS                 |
| -------------------- | ----------------------------- |
| Width                | 16 bit                        |
| Polynomial（多项式） | 0x8005（反射实现使用 0xA001） |
| Initial Value        | 0xFFFF                        |
| RefIn                | true                          |
| RefOut               | true                          |
| XorOut               | 0x0000                        |
| CRC 结果长度         | 2 字节                        |
| CRC 传输顺序         | 小端，低字节在前              |

- 校验范围
  ```
  CHECKSUM = CRC16(ROUTE ~ DATA 按帧内顺序拼接的字节序列)
  覆盖：ROUTE、TYPE、CMD_COUNT、CMD、DATA_LENGTH、DATA，不含帧头与 CHECKSUM 本身
  ```
- 示例: 完整的产品信息查询指令`AA 01 02 01 03 00 00 CRC_LOW CRC_HIGH`

  ```text
    AA     01      02        01           03           00 00       CRC_LOW   CRC_HIGH
    │      │       │         │             │             │            │         │
   帧头  ROUTE  系统命令  CMD_COUNT  CMD_PRODUCT_INFO  DATA_LENGTH     │         │
           │                                             │           │         │
           └─────────────────────────────────────────────┘           └─────────┘
                                │                                         │
                            进行CRC16                                      │
                                │                                         │
                                └─────────────────────────────────────────┘
  ```

- 实现方法:

  ```c
   #include <stdint.h>
   #include <stddef.h>

   void crc16_modbus(const uint8_t *data, uint16_t len, uint8_t crc_bytes[2])
  {
      uint16_t crc = 0xFFFF;

      for (uint16_t i = 0; i < len; i++)
      {
          crc ^= data[i];

          for (uint8_t j = 0; j < 8; j++)
          {
              if (crc & 0x0001)
              {
                  crc = (crc >> 1) ^ 0xA001;
              }
              else
              {
                  crc >>= 1;
              }
          }
      }

      // 直接按照小端顺序输出
      crc_bytes[0] = (uint8_t)(crc & 0xFF);        // CRC低字节
      crc_bytes[1] = (uint8_t)((crc >> 8) & 0xFF); // CRC高字节
  }
  ```

- 调用方式:

  ```c
     // 帧头 ~ DATA_LENGTH 共 7 字节，预留 2 字节 CHECKSUM，数组共 9 字节
     uint8_t data[9] = {0xAA, 0x01, 0x02, 0x01, 0x03, 0x00, 0x00};

     uint8_t check_sum[2];

     // 校验范围不含帧头：从 ROUTE 开始，共 6 字节
     crc16_modbus(data + 1, 6, check_sum);

     // 直接追加到通信帧末尾（小端）
     data[7] = check_sum[0];
     data[8] = check_sum[1];
  ```

---

## 4. 设备返回规则

无线通信协议中，ACK、设备应答（Response）和主动上传（Event/Report）是三种不同的通信行为

<table style="width: 100%; border-collapse: collapse; text-align: center;" border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th align="center" style="text-align:center">类型</th>
      <th align="center" style="text-align:center">触发方式</th>
      <th align="center" style="text-align:center">是否对应请求</th>
      <th align="center" style="text-align:center">是否表示处理完成</th>
      <th align="center" style="text-align:center">是否需要携带 CMD</th>
      <th align="center" style="text-align:center">主要用途</th>
      <th align="center" style="text-align:center">是否主动发起</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ACK</td>
      <td>收到数据后立即触发</td>
      <td>是</td>
      <td>不表示</td>
      <td>需要</td>
      <td>数据帧接收确认</td>
      <td>否，响应接收行为</td>
    </tr>
    <tr>
      <td>Response（设备应答）</td>
      <td>收到数据处理后触发</td>
      <td>是</td>
      <td>表示</td>
      <td>需要</td>
      <td>返回执行结果</td>
      <td>否，响应命令</td>
    </tr>
    <tr>
      <td>Event（主动上传）</td>
      <td>设备自身事件触发</td>
      <td>不一定</td>
      <td>不适用</td>
      <td>需要</td>
      <td>上报状态或事件</td>
      <td>是</td>
    </tr>
  </tbody>
</table>

### 4.1 ACK规则

- 只表示已经收到数据帧。
- 不代表数据帧校验成功。
- 不代表命令执行成功。
- 第`3`字节`TYPE`=`0xFF`，则固定代表ACK消息
- 固定帧格式(不遵从[(2. 帧格式)](#2-帧格式))
  <table style="width: 100%; border-collapse: collapse; text-align: center;" border="1" cellpadding="8" cellspacing="0">
  <thead>
  <tr>
    <th align="center" style="text-align:center">HEADER</th>
    <th align="center" style="text-align:center">ROUTE</th>
    <th align="center" style="text-align:center">0xFF</th>
    <th align="center" style="text-align:center">CMD_1</th>
    <th align="center" style="text-align:center">CMD_2</th>
    <th align="center" style="text-align:center">CMD_3</th>
    <th align="center" style="text-align:center">CMD_n</th>
  </tr>
  </thead>
  <tbody>
  <tr>
    <td>帧头</td>
    <td>消息来源</td>
    <td>ACK 固定标识</td>
    <td>收到的数据帧里面的第 1 个 CMD</td>
    <td>收到的数据帧里面的第 2 个 CMD</td>
    <td>收到的数据帧里面的第 3 个 CMD</td>
    <td>收到的数据帧里面的第 n 个 CMD</td>
  </tr>
  </tbody>
  </table>

---

### 4.2 Response规则

- 已收到数据。
- 已校验成功。
- 已处理完毕。
  | STATUS_CODE | NAME              | 说明              |
  | ----------- | ----------------- | ----------------- |
  | `0x00`      | SUCCESS           | 成功              |
  | `0x01`      | INVALID_VERSION   | 不支持的协议版本  |
  | `0x02`      | INVALID_PRODUCT   | 产品类型不匹配    |
  | `0x03`      | INVALID_TYPE      | 不支持的消息类型  |
  | `0x04`      | INVALID_ROUTE     | 路由无效          |
  | `0x05`      | INVALID_CMD       | 不支持的命令      |
  | `0x06`      | INVALID_LENGTH    | 数据长度非法      |
  | `0x07`      | INVALID_PARAMETER | 参数无效          |
  | `0x08`      | CRC_ERROR         | CRC 校验失败      |
  | `0x09`      | BUSY              | 设备忙            |
  | `0x0A`      | TIMEOUT           | 操作超时          |
  | `0x0B`      | NOT_SUPPORTED     | 功能不支持        |
  | `0x0C`      | INTERNAL_ERROR    | 内部错误          |
  | `0x..`      | INTERNAL_OTHER    | 预留的STATUS_CODE |

- `Response`格式:
  | HEADER | ROUTE | TYPE | CMD_COUNT | CMD | DATA_LENGTH | STATUS_CODE | CHECKSUM(可带可不带) |
  | ------ | ----- | ---- | --------- | --- | ----------- | ----------- | -------------------- |

---

### 4.3 Event规则

- 上报状态或事件，常见场景:
- 蓝牙连接状态变化
- 设备开机或关机
- 音量被物理旋钮改变
- 过温、过流等异常
- 血氧心跳监测变化
- `Event`格式:
  | HEADER | ROUTE | TYPE | CMD_COUNT | CMD | DATA_LENGTH | DATA | CHECKSUM |
  | ------ | ----- | ---- | --------- | --- | ----------- | ---- | -------- |

---

## 5. 大数据传输协议

本章与[基准协议第 5 章](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#5-大数据传输协议)一致，如有出入以基准协议为准。

### 5.1 双通道机制

本协议建议采用**控制通道**与**数据通道**分离的双通道架构，确保大数据传输期间不影响正常控制指令的收发。

| 通道类型 | TYPE 值    | 用途               | 数据特征                             |
| -------- | ---------- | ------------------ | ------------------------------------ |
| 控制通道 | 0x02、0x03 | 系统命令、控制命令 | 小数据包（< 200 字节），实时性要求高 |
| 数据通道 | 0x01       | 大数据传输         | 大数据包（几百 KB 级别），吞吐量优先 |

**双通道工作规则：**

- **独立运行**：控制通道和数据通道使用不同的 TYPE 标识，接收端根据 TYPE 字段分流处理
- **数据包识别**：TRANSFER_DATA 循环发包不带 TYPE/ROUTE 等字段，接收端按传输状态（TRANSFER_START 之后）识别，按固定格式解析（[见 5.5](#55-transfer_data-数据格式循环发包)）
- **并发传输**：大数据传输期间，控制指令仍可正常发送和接收，互不阻塞
- **优先级**：控制通道优先级高于数据通道；当接收端缓冲区紧张时，可暂缓数据通道响应
- **典型场景**：
  - 固件升级时，仍可发送音量调节、EQ 设置等控制指令
  - 设备上传录音数据时，仍可接收心跳包和状态查询
- **滑动窗口流控**：可以自由商议，每发送指定数量的分包为一个ACK窗口，比如发送4个`TRANSFER_DATA`，回一个`TRANSFER_ACK`，发送端等待`TRANSFER_ACK`后，再进行下一个窗口的传输。

### 5.2 注意事项

- `TRANSFER_START`、`TRANSFER_FINISH`、`TRANSFER_CANCEL`、`TRANSFER_STATUS` 等大数据控制指令遵从[(2. 基本数据帧格式)](#2-帧格式)
- `TRANSFER_DATA`不遵从[(2. 基本数据帧格式)](#2-帧格式),固定格式:
  ```text
  AA+block_index+block_data+block_crc16
  ```
- `TRANSFER_ACK`既不遵从[(2. 基本数据帧格式)](#2-帧格式)，也不遵从[(4.1. 基本ACK帧格式)](#41-ack规则),固定格式：
  ```text
  AA+FF+ack_block_index+block_status
  ```
  ❗❗❗`TRANSFER_ACK`仅表示块 CRC16 校验通过并已接收至缓冲区，不代表已写入存储；"已写入存储/传输完成"由`TRANSFER_FINISH_RESPONSE`表示（[见 5.7](#57-transfer_finish-数据格式data-字段)）。
- `TRANSFER_START`、`TRANSFER_FINISH`、`TRANSFER_CANCEL`、`TRANSFER_STATUS` 的应答（`TRANSFER_XXX_RESPONSE`）由接收方返回，遵从[(2. 基本数据帧格式)](#2-帧格式)，CMD 与请求一致，DATA 携带 result（STATUS 应答除外，[见 5.9](#59-transfer_status-数据格式data-字段)）。
- 重复数据块应具备幂等处理规则。
- 固件升级应验证签名或采用等效可信机制；CRC32 不能代替数字签名。
- 数据块大小建议设为 `MTU - 3`（ATT 头开销），BLE 4.2+ 建议 240 字节。
- 传输过程中任意一方均可发送 `TRANSFER_CANCEL` 终止传输。



### 5.3 传输子命令定义
| CMD    | 名称            | 说明                                                                                             |
| ------ | --------------- | ------------------------------------------------------------------------------------------------ |
| 0x00   | TRANSFER_START  | 数据元信息、数据类型、文件总大小、分块大小、总块数、文件整体 CRC32                               |
| 0x01   | TRANSFER_DATA   | 携带块序号、数据和块校验；循环发包不遵从标准帧格式[(见 5.5)](#55-transfer_data-数据格式循环发包) |
| 0x02   | TRANSFER_ACK    | 累积确认已接收的最新块序号，并携带块状态（正常/请求重传/缓冲区满）[(见 5.6)](#56-transfer_ack-数据格式data-字段) |
| 0x03   | TRANSFER_FINISH | 声明传输结束，并携带完整数据 CRC32 完整性校验                                                    |
| 0x04   | TRANSFER_CANCEL | 取消传输                                                                                         |
| 0x05   | TRANSFER_STATUS | 查询传输状态（可选实现，不需要断点续传的产品可不实现）[(见 5.9)](#59-transfer_status-数据格式data-字段)                                                                                     |
| 0x0... | 预留            | 预留子命令                                                                                       |

控制指令（START/FINISH/CANCEL/STATUS）的应答 `TRANSFER_XXX_RESPONSE` 由接收方返回，复用相同 CMD，格式见各小节。

### 5.4 TRANSFER_START 数据格式（DATA 字段）
<table class="protocol-table" style="width: 100%; border-collapse: collapse; text-align: center;" border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th align="center" style="text-align:center">data_type</th>
      <th align="center" style="text-align:center">total_size</th>
      <th align="center" style="text-align:center">block_size</th>
      <th align="center" style="text-align:center">total_blocks(可选)</th>
      <th align="center" style="text-align:center">name_len(可选)</th>
      <th align="center" style="text-align:center">file_name(可选)</th>
      <th align="center" style="text-align:center">预留字段...</th>
      <th align="center" style="text-align:center">file_crc32</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1 字节</td>
      <td>4 字节</td>
      <td>2 字节</td>
      <td>2 字节</td>
      <td>1 字节</td>
      <td>x 字节</td>
      <td>0~32 字节</td>
      <td>4 字节</td>
    </tr>
    <tr>
      <td>数据类型（0x00=固件，0x01=配置，0x02=日志…）</td>
      <td>文件总大小（字节），小端序</td>
      <td>每块大小（建议 240），小端序</td>
      <td>总块数，小端序</td>
      <td>文件名长度（0~32）</td>
      <td>文件名（UTF-8）</td>
      <td>预留字段含义</td>
      <td>文件整体 CRC32，小端序</td>
    </tr>
    <tr>
      <td>帧示例</td>
      <td colspan="7" align="center">AA + ROUTE + 01 + 01 + 00 + DATA_LENGTH + data_type + total_size + block_size + total_blocks + name_len + file_name + file_crc32 + CHECKSUM</td>
    </tr>
  </tbody>
</table>

- 可选字段（total_blocks / name_len / file_name / 预留字段）由发送端与接收端自由商议：传输前双方约定携带哪些可选项，接收端按商议结果解析。

**TRANSFER_START_RESPONSE（由接收方返回）：**

- 遵从[第 2 章](#2-帧格式)标准帧格式，TYPE=0x01，CMD=0x00（与请求一致），DATA=result（1 字节）。
- result：0x00=同意接收，0x01=拒绝接收（存储空间不足、数据类型不支持、设备忙等）。
- 备注：result 是否与[4.2 Response规则](#42-response规则)的 STATUS_CODE 共用值范围，由双方自由商议。
- 发送方收到 result=0x00 后，才开始循环发送 TRANSFER_DATA。
- 帧示例：`AA + ROUTE + 01 + 01 + 00 + 01 00 + result + CHECKSUM`

### 5.5 TRANSFER_DATA 数据格式（循环发包）

❗❗❗大数据循环发包不遵从普通控制指令的数据帧格式（[(2. 帧格式)](#2-帧格式)），采用固定格式：**帧头 + block_index + block_data + block_crc16**。

<table class="protocol-table" width="100%" border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th align="center" style="text-align:center">HEADER</th>
      <th align="center" style="text-align:center">block_index</th>
      <th align="center" style="text-align:center">block_data</th>
      <th align="center" style="text-align:center">block_crc16</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1 字节</td>
      <td>2 字节</td>
      <td>N 字节</td>
      <td>2 字节</td>
    </tr>
    <tr>
      <td>帧头，固定 0xAA</td>
      <td>块序号（从 0 开始），小端序</td>
      <td>数据内容，长度由 block_size 决定</td>
      <td>本块数据 CRC16 校验（仅覆盖 block_data），小端序</td>
    </tr>
    <tr>
      <td>帧示例（以块 0 为例）</td>
      <td colspan="3" align="center">AA + 00 00 + block_data + block_crc16</td>
    </tr>
  </tbody>
</table>

- 块长度由 TRANSFER_START 声明的 `block_size` 决定，最后一块 = `total_size % block_size`（若为 0 则等于 block_size）。
- block_crc16 计算：`block_crc16 = CRC-16/MODBUS(block_data)`，仅覆盖 block_data，不含帧头与 block_index；算法参数与[3.7 CHECKSUM](#37-checksum)一致，结果小端序。


### 5.6 TRANSFER_ACK 数据格式（DATA 字段）

❗❗❗`TRANSFER_ACK`不遵从[(2. 帧格式)](#2-帧格式)，也不遵从[(4.1 ACK规则)](#41-ack规则)，为固定 5 字节特殊帧（无 CHECKSUM），采用固定格式：**帧头 + 0xFF + ack_block_index + block_status**。

<table class="protocol-table" style="width: 100%; border-collapse: collapse; text-align: center;" border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th align="center" style="text-align:center">HEADER</th>
      <th align="center" style="text-align:center">ACK命令标记</th>
      <th align="center" style="text-align:center">ack_block_index</th>
      <th align="center" style="text-align:center">block_status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1 字节</td>
      <td>1 字节</td>
      <td>2 字节</td>
      <td>1 字节</td>
    </tr>
    <tr>
      <td>帧头，固定 0xAA</td>
      <td>0xFF</td>
      <td>已确认的最新块序号（累积确认），小端序</td>
      <td>0x00=正常，0x01=请求重传，0x02=缓冲区满</td>
    </tr>
    <tr>
      <td>帧示例</td>
      <td colspan="3" align="center">AA + FF + ack_block_index + block_status</td>
    </tr>
  </tbody>
</table>


### 5.7 TRANSFER_FINISH 数据格式（DATA 字段）

发送方在全部数据块发送完毕后发出，DATA 仅携带 file_crc32；校验结果由接收方返回的 TRANSFER_FINISH_RESPONSE 携带。

<table class="protocol-table" style="width: 100%; border-collapse: collapse; text-align: center;" border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th align="center" style="text-align:center">file_crc32</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>4 字节</td>
    </tr>
    <tr>
      <td>文件整体 CRC32，用于最终完整性校验</td>
    </tr>
    <tr>
      <td align="center">帧示例：AA + ROUTE + 01 + 01 + 03 + 04 00 + file_crc32 + CHECKSUM</td>
    </tr>
  </tbody>
</table>

**TRANSFER_FINISH_RESPONSE（由接收方返回）：**

- 遵从[第 2 章](#2-帧格式)标准帧格式，TYPE=0x01，CMD=0x03（与请求一致），DATA=result（1 字节）。
- result：0x00=成功（整体 CRC32 校验通过，数据已完整保存），0x01=CRC 不匹配，0x02=不完整。
- 帧示例：`AA + ROUTE + 01 + 01 + 03 + 01 00 + result + CHECKSUM`

### 5.8 TRANSFER_CANCEL 数据格式（DATA 字段）

<table class="protocol-table" style="width: 100%; border-collapse: collapse; text-align: center;" border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th align="center" style="text-align:center">file_crc32</th>
      <th align="center" style="text-align:center">reason</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>4 字节</td>
      <td>1 字节</td>
    </tr>
    <tr>
      <td>文件整体 CRC32，用于最终完整性校验</td>
      <td>取消原因（0x00=用户取消，0x01=错误，0x02=超时）</td>
    </tr>
    <tr>
      <td>帧示例</td>
      <td colspan="1" align="center">AA + ROUTE + 01 + 01 + 04 + 05 00 + file_crc32 + reason + CHECKSUM</td>
    </tr>
  </tbody>
</table>

**TRANSFER_CANCEL_RESPONSE（由接收方返回）：**

- 遵从[第 2 章](#2-帧格式)标准帧格式，TYPE=0x01，CMD=0x04（与请求一致），DATA=result（1 字节）。
- result：0x00=已取消传输（双方释放本次传输的缓冲区与状态）。
- 帧示例：`AA + ROUTE + 01 + 01 + 04 + 01 00 + result + CHECKSUM`

### 5.9 TRANSFER_STATUS 数据格式（DATA 字段）

- **可选实现**：不需要断点续传/异常恢复的产品可不实现本命令；CMD=0x05 保留，不得挪作他用。
- 正常传输中无需查询：进度由 TRANSFER_ACK 累积确认提供；本命令用于断连重连、超时恢复等异常场景的状态查询与断点续传决策。
- 查询当前传输状态，遵从[第 2 章](#2-帧格式)标准帧格式（TYPE=0x01，CMD=0x05）。
- 查询帧 DATA 为空（DATA_LENGTH=0）。
- 查询帧示例：`AA + ROUTE + 01 + 01 + 05 + 00 00 + CHECKSUM`

**TRANSFER_STATUS_RESPONSE（由接收方返回）：**

- 遵从[第 2 章](#2-帧格式)标准帧格式，TYPE=0x01，CMD=0x05（与请求一致），DATA=transfer_state（1 字节）+ ack_block_index（2 字节），格式如下：

<table class="protocol-table" width="100%" border="1" cellpadding="8" cellspacing="0">
<thead>
  <tr>
    <th align="center" style="text-align:center">transfer_state</th>
    <th align="center" style="text-align:center">ack_block_index</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>1 字节</td>
    <td>2 字节</td>
  </tr>
  <tr>
    <td>传输状态（0x00=空闲，0x01=传输中，0x02=暂停：缓冲区满或等待重传）</td>
    <td>已累积确认的最新块序号，小端序（空闲时为 0）</td>
  </tr>
  <tr>
    <td>帧示例</td>
    <td colspan="1" align="center">AA + ROUTE + 01 + 01 + 05 + 03 00 + transfer_state + ack_block_index + CHECKSUM</td>
  </tr>
</tbody>
</table>



### 5.10 分包策略

<table class="protocol-table" width="100%" border="1" cellpadding="8" cellspacing="0">
  <thead>
    <tr>
      <th align="center" style="text-align:center">步骤</th>
      <th align="center" style="text-align:center">内容</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>计算分包参数<br>- total_blocks = ceil(total_size / block_size)<br>- 最后一块大小 = total_size % block_size（若为 0 则等于 block_size）</td>
    </tr>
    <tr>
      <td>2</td>
      <td>TRANSFER_START 声明分包参数<br>- 携带 block_size、total_blocks、file_crc32<br>- 接收方返回 TRANSFER_START_RESPONSE（result=0x00）后开始传输</td>
    </tr>
    <tr>
      <td>3</td>
      <td>循环发送 TRANSFER_DATA<br>- 每块独立编号（block_index 从 0 开始）<br>- 每块独立 CRC16 校验<br>- 滑动窗口流控（窗口默认 4 包，可协商）</td>
    </tr>
    <tr>
      <td>4</td>
      <td>TRANSFER_FINISH 整体验证<br>- 携带整体 CRC32，接收端校验完整性并返回 TRANSFER_FINISH_RESPONSE</td>
    </tr>
  </tbody>
</table>

### 5.11 分包示例
示例：手机给设备升级固件，固件文件大小100KB，固件名称叫`firmware.bin`
- TRANSFER_START（CMD=0x00）
  - 参数值：
    - data_type：0x00（固件）
    - total_size：102400 字节（小端：00 90 01 00）
    - block_size：240 字节（小端：F0 00）
    - total_blocks`(可选)`：427 块 = ceil(102400 / 240)（小端：AB 01）
    - name_len`(可选)`：12（0x0C）
    - file_name`(可选)`："firmware.bin"（UTF-8，12 字节）
    - file_crc32：文件整体 CRC32（示例以 XX XX XX XX 占位）
  - 指令格式：`AA + ROUTE + 01 + 01 + 00 + DATA_LENGTH + data_type + total_size + block_size + total_blocks + name_len + file_name + file_crc32 + CHECKSUM`
  - 指令值：`AA 01 01 01 00 1A 00 00 00 90 01 00 F0 00 AB 01 0C "firmware.bin" XX XX XX XX YY YY`
- TRANSFER_START_RESPONSE（由接收方返回，是否同意接收）
  - 参数值：
    - result：0x00（同意接收；0x01=拒绝接收）
  - 指令格式：`AA + ROUTE + 01 + 01 + 00 + DATA_LENGTH + result + CHECKSUM`
  - 指令值：`AA 01 01 01 00 01 00 00 YY YY`
- TRANSFER_DATA（以块 0 为例，循环发送 427 块）
  - 参数值：
    - block_index：0（小端：00 00；块序号 0~426）
    - block_data：文件第 0~239 字节（共 240 字节；最后一块 426 为 160 字节，块长度由 block_size 决定）
    - block_crc16：本块数据 CRC16（仅覆盖 block_data，示例以 XX XX 占位）
  - 指令格式：`AA + block_index + block_data + block_crc16`
  - 指令值：`AA 00 00 [240字节文件数据] XX XX`
- TRANSFER_ACK（接收方回复，可以自由商议每收到指定块数确认一次，比如：手机和设备商议每 4 块确认一次，那么第一次就是收到第0~3块时确认）
  - 参数值：
    - ack_block_index：3（小端：03 00；累积确认已收到的最新块序号）
    - block_status：0x00（正常；0x01=请求重传，0x02=缓冲区满）
  - 指令格式：`AA + FF + ack_block_index + block_status`
  - 指令值：`AA FF 03 00 00`
- TRANSFER_FINISH（CMD=0x03，发送方发出，DATA 仅携带 file_crc32）
  - 参数值：
    - file_crc32：文件整体 CRC32（与 TRANSFER_START 声明一致）
  - 指令格式：`AA + ROUTE + 01 + 01 + 03 + DATA_LENGTH + file_crc32 + CHECKSUM`
  - 指令值：`AA 01 01 01 03 04 00 XX XX XX XX YY YY`
- TRANSFER_FINISH_RESPONSE（由接收方返回，整体 CRC32 校验结果）
  - 参数值：
    - result：0x00（成功；0x01=CRC 不匹配，0x02=不完整）
  - 指令格式：`AA + ROUTE + 01 + 01 + 03 + DATA_LENGTH + result + CHECKSUM`
  - 指令值：`AA 01 01 01 03 01 00 00 YY YY`
- TRANSFER_CANCEL（CMD=0x04，异常：任意一方可随时取消传输）
  - 参数值：
    - file_crc32：文件整体 CRC32
    - reason：0x00（用户取消；0x01=错误，0x02=超时）
  - 指令格式：`AA + ROUTE + 01 + 01 + 04 + DATA_LENGTH + file_crc32 + reason + CHECKSUM`
  - 指令值：`AA 01 01 01 04 05 00 XX XX XX XX 00 YY YY`
- TRANSFER_CANCEL_RESPONSE（由接收方返回，确认已取消）
  - 参数值：
    - result：0x00（已取消传输）
  - 指令格式：`AA + ROUTE + 01 + 01 + 04 + DATA_LENGTH + result + CHECKSUM`
  - 指令值：`AA 01 01 01 04 01 00 00 YY YY`

说明：

- START / FINISH / CANCEL 完整指令按[第 2 章](#2-帧格式)帧格式拼接：`AA`(帧头) + `01`(ROUTE=APP) + `01`(TYPE=大数据命令) + `01`(CMD_COUNT) + CMD + DATA_LENGTH(2 字节小端) + DATA + CHECKSUM(2 字节小端)。
- ❗TRANSFER_DATA 循环发包不遵从上述格式，固定为：`AA`(帧头) + block_index(2 字节小端) + block_data + block_crc16(2 字节小端)。
- `"firmware.bin"` 代表 12 字节 UTF-8 文件名；`[240字节文件数据]` 代表实际文件内容。
- `XX…` 为 file_crc32 / block_crc16，`YY YY` 为帧 CRC-16/MODBUS 校验，均需按实际数据计算。
- `TRANSFER_XXX_RESPONSE` 均由接收方返回，遵从[第 2 章](#2-帧格式)标准帧格式，CMD 与请求一致，DATA 携带 result（1 字节）；STATUS 的应答格式[见 5.9](#59-transfer_status-数据格式data-字段)。
- 分包明细：块 0~425 每块 240 字节，块 426 为 160 字节（块长度由 block_size 与 total_size 决定，无需携带 data_len）；每发送指定块数等待一次 TRANSFER_ACK（累积确认），窗口大小可自由商议（默认 4 块，[见 5.12](#512-流控机制)）。






### 5.12 流控机制

采用滑动窗口协议：

```
发送窗口大小：默认 4 个包（可协商）
接收窗口大小：默认 4 个包（可协商）

发送方：
  - 连续发送最多 4 个 TRANSFER_DATA 包
  - 收到 TRANSFER_ACK 后窗口向前滑动
  - 超时未收到 ACK，重传未确认的包

接收方：
  - 按序接收数据块
  - 发送累积 ACK（确认到某个块序号）
  - 乱序块缓存，等待缺失的块
```

### 5.13 重传策略

```
超时时间：500ms
最大重传次数：3 次
重传间隔：指数退避（500ms → 1000ms → 2000ms）

如果 3 次重传都失败：
  - 发送 TRANSFER_CANCEL（reason=0x02）
  - 终止传输
  - 通知上层应用
```

### 5.14 CRC32 校验算法（用于文件完整性）

| 算法名称             | CRC-32                                |
| -------------------- | ------------------------------------- |
| Width                | 32 bit                                |
| Polynomial（多项式） | 0x04C11DB7（反射实现使用 0xEDB88320） |
| Initial Value        | 0xFFFFFFFF                            |
| RefIn                | true                                  |
| RefOut               | true                                  |
| XorOut               | 0xFFFFFFFF                            |
| CRC 结果长度         | 4 字节                                |
| CRC 传输顺序         | 小端，低字节在前                      |

- 实现方法:

  ```c
  #include <stdint.h>
  #include <stddef.h>

  uint32_t crc32_calculate(const uint8_t *data, uint32_t length)
  {
      uint32_t crc = 0xFFFFFFFF;
      uint32_t poly = 0xEDB88320;

      for (uint32_t i = 0; i < length; i++)
      {
          crc ^= data[i];
          for (uint8_t j = 0; j < 8; j++)
          {
              if (crc & 0x00000001)
              {
                  crc = (crc >> 1) ^ poly;
              }
              else
              {
                  crc >>= 1;
              }
          }
      }

      return ~crc;
  }
  ```

### 5.15 典型应用场景

**场景一：上传固件（主机 → 设备）**

```
1. 主机发送 TRANSFER_START
   DATA: [data_type=0x00, total_size=102400,
          block_size=240, total_blocks=427, name_len=12,
          file_name="firmware.bin", file_crc32=0xXXXXXXXX]

2. 设备回复 TRANSFER_START_RESPONSE（由接收方返回，result=0x00 同意接收）

3. 主机循环发送 TRANSFER_DATA（427 次）
   块0: AA + block_index=0 + block_data(240字节) + block_crc16
   块1: AA + block_index=1 + block_data(240字节) + block_crc16
   ...
   块426: AA + block_index=426 + block_data(160字节) + block_crc16

   每发送 4 个块（默认窗口，可协商），等待 TRANSFER_ACK

4. 主机发送 TRANSFER_FINISH
   DATA: [file_crc32=0xXXXXXXXX]

5. 设备校验整体 CRC32 后回复 TRANSFER_FINISH_RESPONSE（由接收方返回，result=0x00）
```

**场景二：设备上传数据（设备 → 主机）**

```
1. 设备发送 TRANSFER_START 请求上传
2. 主机回复 TRANSFER_START_RESPONSE 同意接收（由接收方返回）
3. 设备循环发送 TRANSFER_DATA
4. 主机每收到 4 个块（默认窗口，可协商）回复一次 TRANSFER_ACK
5. 设备发送 TRANSFER_FINISH
6. 主机校验 CRC32 后回复 TRANSFER_FINISH_RESPONSE（由接收方返回，result=0x00）
```


---

## 6. 接收端解析流程

1. 按对应传输绑定接收数据。
2. 定位帧头 `0xAA`。
3. 读取固定头部并解析 DATA_LENGTH。
4. 检查 DATA_LENGTH 是否在实现允许范围内。
5. 收集完整 DATA 和 2 字节 CRC16。
6. 按规定算法计算 CRC16 并比较。
7. CRC 正确后，检查协议版本、产品类型、TYPE、ROUTE 和 CMD。
8. 按消息类型及命令定义解析 DATA。
9. 对不支持的版本、类型、路由或命令按统一错误规则处理。
10. 对连续字节流，应定义 CRC 错误或长度非法时的重同步策略，避免解析器永久失步。

> ❗大数据传输期间，TRANSFER_DATA 循环发包不走上述标准帧解析流程：定位帧头 `0xAA` 后，读取 block_index（2 字节小端），按 TRANSFER_START 声明的 block_size 收集 block_data（最后一块 = total_size % block_size，若为 0 则等于 block_size），再读取 block_crc16 并校验本块 CRC16（[见 5.5](#55-transfer_data-数据格式循环发包)）。

---

## 7. 安全要求

- CRC16 只用于检测意外传输错误，不可用于验证发送方身份。
- 涉及设备控制、敏感数据或固件升级的命令，应按风险要求使用配对、加密、身份认证和授权。
- 固件升级必须进行签名验证或采用等效可信完整性机制。
- 接收端必须校验 DATA_LENGTH、偏移量、总长度、命令参数和数据块边界。
- CRC 正确不代表消息来自可信设备。

---

## 8. 兼容性与扩展

- 已发布字段的含义不得在同一协议版本中重新解释。
- 新增 TYPE、ROUTE、CMD 或错误码应由协议维护者统一分配。
- 未知保留值应安全处理，不得导致设备崩溃。
- 修改固定帧结构、字段长度或已有字段语义时，应提升协议版本并定义兼容策略。
- 兼容性扩展优先放入 DATA，并通过能力协商确认支持情况。

---

## 9. 发布前必须确定的事项

1. CRC16 的具体算法参数、计算范围和字节序；
2. ProtocolVersion 的编码规则和兼容策略；
3. ProductTYPE、ProductSerial、TYPE、ROUTE、CMD 的编号注册规则；
4. DATA_LENGTH 的产品级最大值；
5. ROUTE 数据来源的注册规则；
6. COMMAND 与 RESPONSE 的关联机制（当前帧头没有独立 Sequence 字段）；
7. ACK 的确认对象和确认语义；
8. 经典蓝牙、BLE GATT、HID 的承载与分段规则；
9. 超时、重试、重复帧、断连和恢复策略；
10. 安全认证、授权和固件升级安全要求。

---

## 附录 A

- [ ] [秦职科技无线传输通用基准协议](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md)

---

## 附录 B：实现检查清单

- [ ] 多字节整数采用统一字节序
- [ ] CRC16 算法参数、覆盖范围和字节序已统一
- [ ] 接收端限制最大 DATA_LENGTH 并防止缓冲区溢出
- [ ] 请求与响应的关联机制已定义
- [ ] ACK 语义、超时和重试规则已定义
- [ ] BLE、经典蓝牙、HID 均有对应传输绑定规则
- [ ] 大数据传输支持分块、偏移、校验和取消
- [ ] 未知版本、TYPE、ROUTE 和 CMD 能安全处理
- [ ] 固件升级具备签名验证或等效安全机制

---
