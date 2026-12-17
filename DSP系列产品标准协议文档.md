# 秦智科技DSP系列产品标准协议规范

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

直接引用基准协议：[2.2 大数据包帧格式](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#22-大数据包帧格式)。

---

## 3. 字段规则

#### 3.1 直接引用基准协议：[3. 字段规则](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#3-字段规则)。
- **以下各指令通用约定：** 
  - 有通道的指令，DATA 按 `输入/输出通道(1字节) → 命令参数 → 通道CH(字节数按产品通道数)` 排列；
  - 多字节整数一律小端；
  - 示例均以16通道、ROUTE=0x01（APP发出）为例；CHECKSUM = CRC-16/MODBUS(ROUTE\~DATA)，小端传输。
 
#### 3.2 控制命令: `TYPE`=`0x03`
所有具体业务的指令，都归属该类型的命令下。

  <table style="border-collapse: collapse; width: 100%; table-layout: fixed;" border="1" cellpadding="6" cellspacing="0">
  <colgroup>
    <col style="width: 100px; text-align: center;">
    <col style="width: 130px; text-align: center;">
    <col>
    <col style="width: 130px; text-align: center;">
  </colgroup>
  <thead>
    <tr>
      <th style="text-align: center;">TYPE</th>
      <th style="text-align: center;">CMD</th>
      <th style="text-align: center;">说明</th>
      <th style="text-align: center;">示例</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="26" style="text-align: center;">0x03</td>
      <td>0xB0</td>
      <td>通道频率,Q值,增益</td>
      <td><a href="#37-通道频率q值增益">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB1</td>
      <td>通道音量,禁音,正反向</td>
      <td><a href="#38-通道音量禁音正反向">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB2</td>
      <td>通道延时</td>
      <td><a href="#39-通道延时">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB3</td>
      <td>通道分频器,高低通滤波器</td>
      <td><a href="#310-通道分频器高低通滤波器">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB4</td>
      <td>通道直通/恢复均衡(BYPASS,RESTORE)</td>
      <td><a href="#311-通道直通恢复均衡bypassrestore">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB5</td>
      <td>通道重置均衡(RESET)</td>
      <td><a href="#312-通道重置均衡reset">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB6</td>
      <td>通道混音合频</td>
      <td><a href="#313-通道混音合频">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB7</td>
      <td>切换输入音源</td>
      <td><a href="#314-切换输入音源">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB8</td>
      <td>总音量</td>
      <td><a href="#315-总音量">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB9</td>
      <td>噪门控制</td>
      <td><a href="#316-噪门控制">详见示例</a></td>
    </tr>
    <tr>
      <td>0xBA</td>
      <td>REM OUT DELAY</td>
      <td><a href="#317-rem-out-delay">详见示例</a></td>
    </tr>
    <tr>
      <td>0xBB</td>
      <td>保存当前的设置到MCU</td>
      <td><a href="#318-保存当前的设置到mcu">详见示例</a></td>
    </tr>
    <tr>
      <td>0xBC</td>
      <td>使用MCU上保存的设置</td>
      <td><a href="#319-使用mcu上保存的设置">详见示例</a></td>
    </tr>
    <tr>
      <td>0xBD</td>
      <td>读取设备数据</td>
      <td><a href="#320-读取设备数据">详见示例</a></td>
    </tr>
    <tr>
      <td>0xFF</td>
      <td>恢复出厂设置</td>
      <td><a href="#321-恢复出厂设置">详见示例</a></td>
    </tr>
  </tbody>
  </table>


#### 3.3 ❗❗❗选中的通道CH字段规则
  - 通道: 小端数据，允许多字节，从低位到高位，依次每bit上是1就代表选中了该通道
  - 根据产品的通道数，决定用几个字节，通道数越多，用字节扩容
  - 例子1：`输入/输出最多8个通道，用一个8bit，也就是1个字节就可以表示完全`
    - `CH3` = `0000 0100` = `0x04`，小端数据 = `0x04`
    - `CH1,CH2,CH5` = `0001 0011` = `0x13`, 小端数据 = `0x13`
  - 例子2：`输入/输出最多16个通道，用两个8bit，也就是2个字节就可以表示完全`
    - `CH7`: = `0000 0000, 0100 0000` = `0x0040`, 小端数据 = `0x4000`
    - `CH1,CH3,CH7,CH15` = `0100 0000, 0100 0101` = `0x4045`，小端数据 = `0x4540`
  - 例子3：`输入/输出最多24个通道，用三个8bit，也就是3个字节就可以表示完全`
    - `CH7`: = `0000 0000, 0000 0000, 0100 0000` = `0x000040`, 小端数据 = `0x400000`
    - `CH1,CH3,CH7,CH15,CH22` = `0100 0000, 0100 0000, 0100 0101` = `0x204045`，小端数据 = `0x454020`
    -


#### 3.4 ❗❗❗输入/输出通道字段规则
  <table style="width:100%" cellpadding="2" cellspacing="0">
      <tr>
        <td align="center"><sub>输出通道</sub></td><td align="center"><sub>输入通道</sub></td><td align="center"><sub>输入+输出通道</sub></td></td>
      </tr>
      <tr>
        <td align="center"><sub>0x00</sub></td><td align="center"><sub>0x01</sub></td><td align="center"><sub>0x02</sub></td>      </tr>
  </table>

#### 3.5 ❗❗❗音源类型
  <table style="width:100%" cellpadding="2" cellspacing="0">
      <tr>
        <td align="center"><sub>hi_level</sub></td><td align="center"><sub>rca</sub></td><td align="center"><sub>aux</sub></td><td align="center"><sub>usb</sub></td><td align="center"><sub>bt</sub></td><td align="center"><sub>otg</sub></td><td align="center"><sub>optical</sub></td><td align="center"><sub>coaxial</sub></td>
      </tr>
      <tr>
      <td align="center"><sub>0x01</sub></td><td align="center"><sub>0x02</sub></td><td align="center"><sub>0x03</sub></td><td align="center"><sub>0x04</sub></td><td align="center"><sub>0x05</sub></td><td align="center"><sub>0x06</sub></td><td align="center"><sub>0x07</sub></td><td align="center"><sub>0x08</sub></td>
      </tr>
    </table>

#### 3.6 ❗❗❗DSP功能模块
   <table width="100%" cellpadding="2" cellspacing="0">
    <tr>
      <td align="center"><sub>功能模块</sub></td><td align="center"><sub>EQ</sub></td><td align="center"><sub>FILTER</sub></td><td align="center"><sub>VOLUME</sub></td><td align="center"><sub>DELAY</sub></td><td align="center"><sub>REMOUT</sub></td><td align="center"><sub>NOISE</sub></td><td align="center"><sub>COMPRESS</sub></td><td align="center"><sub>ALL</sub></td>
    </tr>
    <tr>
      <td align="center"><sub>位表示</sub></td><td align="center"><sub>1&lt;&lt;0</sub></td><td align="center"><sub>1&lt;&lt;1</sub></td><td align="center"><sub>1&lt;&lt;2</sub></td><td align="center"><sub>1&lt;&lt;3</sub></td><td align="center"><sub>1&lt;&lt;4</sub></td><td align="center"><sub>1&lt;&lt;5</sub></td><td align="center"><sub>1&lt;&lt;6</sub></td><td align="center"><sub>—</sub></td>
    </tr>
    <tr>
      <td align="center"><sub>值</sub></td><td align="center"><sub>0x01</sub></td><td align="center"><sub>0x02</sub></td><td align="center"><sub>0x04</sub></td><td align="center"><sub>0x08</sub></td><td align="center"><sub>0x10</sub></td><td align="center"><sub>0x20</sub></td><td align="center"><sub>0x40</sub></td><td align="center"><sub>0x7F</sub></td>
    </tr>
  </table>


   ```javascript
    多模块(ALL) = EQ | FILTER | VOLUME | DELAY | REMOUT | NOISE | COMPRESS
   ```
 

  #### 3.7 通道频率,Q值,增益
  - 指令：0xB0
  - 输入/输出通道: <a href="#34-输入输出通道字段规则">见输入/输出通道字段规则</a>
  - 频点下标：0x00\~0x1E = 第0\~30点
  - 频率：0x0014\~0x4E20 = 20\~20000
  - Q值：0x0005\~0x07D0 = 0.05\~20（无负数，Q×100，取整）
  - 增益：0x0000\~0x0190 = -20\~20（有负数，(max_gain + gain)\*10，取整）
  - 通道：<a href="#33-选中的通道ch字段规则">见选中的通道CH字段规则</a>
  - 例子：`（16个输出通道，手机发送给设备，CH1,3,5通道，第3个频点，频率设100，Q值设0.5，增益设0）`

  - 掩码： `CH1,CH3,CH5` = `0000 0000, 0001 0101` = `0x0015`，小端数据 = `0x1500`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>频点下标</sub></th><th align="center"><sub>频率</sub></th><th align="center"><sub>Q值</sub></th><th align="center"><sub>增益</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B0</sub></td><td align="center"><sub>0A00</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>02</sub></td><td align="center"><sub>6400</sub></td><td align="center"><sub>3200</sub></td><td align="center"><sub>C800</sub></td><td align="center"><sub>1500</sub></td><td align="center"><sub>B0D0</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B0 + 0A00 + 00 + 02 + 6400 + 3200 + C800 + 1500 + B0 + D0;
    ```

  #### 3.8 通道音量,禁音,正反向
  - 指令：0xB1
  - 输入/输出通道: <a href="#34-输入输出通道字段规则">见输入/输出通道字段规则</a>
  - 是否静音：0x00=否，0x01=是
  - db音量：0x0000\~0x03B6（无正数，abs(db)×10，取整）
  - 正反相：0°\~180° = 0x00\~0xB4, 0x00=正，0xB4=反
  - 通道：<a href="#33-选中的通道ch字段规则">见选中的通道CH字段规则</a>
  - 例子：`（16个输出通道，手机发送给设备，CH2,5,9通道，没有静音，db=-50，正相）`
  - 掩码： `CH2,CH5,CH9` = `0000 0001, 0001 0010` = `0x0112`，小端数据 = `0x1201`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>是否静音</sub></th><th align="center"><sub>db音量</sub></th><th align="center"><sub>正反相</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B1</sub></td><td align="center"><sub>0700</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>F401</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>1201</sub></td><td align="center"><sub>0C39</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B1 + 0700 + 00 + 00 + F401 + 00 + 1201 + 0C + 39;
    ```

  #### 3.9 通道延时
  - 指令：0xB2
  - 输入/输出通道: <a href="#34-输入输出通道字段规则">见输入/输出通道字段规则</a>
  - 延时：0x0000\~0x03E8 = 0\~10ms（无负数，延时ms×100，取整）
  - 通道：<a href="#33-选中的通道ch字段规则">见选中的通道CH字段规则</a>
  - 例子：`（16个输出通道，手机发送给设备，CH3,8通道，延迟8ms）`
  - 掩码： `CH3,CH8` = `0000 0000, 1000 0100` = `0x0084`，小端数据 = `0x8400`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>延时</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B2</sub></td><td align="center"><sub>0500</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>2003</sub></td><td align="center"><sub>8400</sub></td><td align="center"><sub>B8EA</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B2 + 0500 + 00 + 2003 + 8400 + B8 + EA;
    ```

  #### 3.10 通道分频器,高低通滤波器
  - 指令：0xB3
  - 输入/输出通道: <a href="#34-输入输出通道字段规则">见输入/输出通道字段规则</a>
  - 高低通选择：0x00=高通，0x01=低通
  - 滤波类型：0x00=bessel，0x01=btr-w，0x02=link-r
  - slope斜率：0x00=6，0x01=12，0x02=24，0x03=48，(有几个斜率，传的值按下标往后依次类推)
  - 频率：0x0014\~0x4E20 = 20\~20000
  - 通道：<a href="#33-选中的通道ch字段规则">见选中的通道CH字段规则</a>
  - 例子：`（16个输出通道，手机发送给设备，CH1,4,12通道，高通，滤波类型bessel，slope斜率6，频率20）`
  - 掩码： `CH1,CH4,CH12` = `0000 1000, 0000 1001` = `0x0809`，小端数据 = `0x0908`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>高低通选择</sub></th><th align="center"><sub>滤波类型</sub></th><th align="center"><sub>slope斜率</sub></th><th align="center"><sub>频率</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B3</sub></td><td align="center"><sub>0800</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>1400</sub></td><td align="center"><sub>0908</sub></td><td align="center"><sub>89CA</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B3 + 0800 + 00 + 00 + 00 + 00 + 1400 + 0908 + 89 + CA;
    ```

  #### 3.11 通道直通/恢复均衡(BYPASS,RESTORE)
  - 指令：0xB4
  - 输入/输出通道: <a href="#34-输入输出通道字段规则">见输入/输出通道字段规则</a>
  - 直通/恢复：0x00=直通，0x01=恢复
  - 通道：<a href="#33-选中的通道ch字段规则">见选中的通道CH字段规则</a>（全部通道=所有bit置1，如16通道=0xFFFF）
  - 例子：`（16个输出通道，手机发送给设备，CH2,6通道，直通均衡）`

  - 掩码： `CH2,CH6` = `0000 0000, 0010 0010` = `0x0022`，小端数据 = `0x2200`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>直通/恢复</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B4</sub></td><td align="center"><sub>0400</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>2200</sub></td><td align="center"><sub>19D1</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B4 + 0400 + 00 + 00 + 2200 + 19 + D1;
    ```

  #### 3.12 通道重置均衡(RESET)
  - 指令：0xB5
  - 输入/输出通道: <a href="#34-输入输出通道字段规则">见输入/输出通道字段规则</a>
  - 重置功能模块：<a href="#36-dsp功能模块">见DSP功能模块</a>，多模块按位或组合（如 EQ+FILTER = 0x03），0x7F=全部模块
  - 通道：<a href="#33-选中的通道ch字段规则">见选中的通道CH字段规则</a>
  - ❗❗❗`重置会清除参数，与直通(0xB4)不同`
  - 例子：`（16个输出通道，手机发送给设备，CH2,6,10,16通道，重置EQ+FILTER模块）`
  - 掩码： `CH2,CH6,CH10,CH16` = `1000 0010, 0010 0010` = `0x8222`，小端数据 = `0x2282`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>重置功能模块</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B5</sub></td><td align="center"><sub>0400</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>2282</sub></td><td align="center"><sub>7970</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B5 + 0400 + 00 + 03 + 2282 + 79 + 70;
    ```

  #### 3.13 通道混音合频
  - 指令：0xB6
  - 输入/输出通道: <a href="#34-输入输出通道字段规则">见输入/输出通道字段规则</a>
  - 混音的音源：<a href="#35-音源类型">见音源类型</a>
  - 混音的类型：`(后面四种是固定和合频模式，第一个是自定义模式)`
    <table style="width:100%" cellpadding="2" cellspacing="0">
      <tr>
        <td align="center"><sub>名称</sub></td><td align="center"><sub>CUSTOM</sub></td><td align="center"><sub>SUM</sub></td><td align="center"><sub>2CH</sub></td><td align="center"><sub>4CH</sub></td><td align="center"><sub>6CH</sub></td>
      </tr>
      <tr>
        <td align="center"><sub>值</sub></td><td align="center"><sub>0x00</sub></td><td align="center"><sub>0x01</sub></td><td align="center"><sub>0x02</sub></td><td align="center"><sub>0x03</sub></td><td align="center"><sub>0x04</sub></td>
      </tr>
    </table>

  - 被合进去的通道：<a href="#33-选中的通道ch字段规则">与选中的通道CH字段规则同理</a>
  - 通道：<a href="#33-选中的通道ch字段规则">见选中的通道CH字段规则</a>
  - 例子1：`（12进12出产品，手机发送给设备，音源bt，输出CH1,5,11，选择输入ch3,ch11,ch12，CUSTOM混音，输入选择用2字节bit形式）`
  - 被合进去输入通道掩码： `ch3,ch11,ch12` = `0000 1100, 0000 0100` = `0x0C04`，小端数据 = `0x040C`
  - 输出通道掩码： `CH1,CH5,CH11` = `0000 0100, 0001 0001` = `0x0411`，小端数据 = `0x1104`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>混音音源</sub></th><th align="center"><sub>混音类型</sub></th><th align="center"><sub>输入选择</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B6</sub></td><td align="center"><sub>0500</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>05</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>04,0C</sub></td><td align="center"><sub>11,04</sub></td><td align="center"><sub>153F</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B6 + 0500 + 00 + 05 + 00 + 04,0C + 11,04 + 15 + 3F;
    ```

  - 例子2：`（16个输出通道，手机发送给设备，音源rca，CH2,7,15通道，SUM合频）`
  - 被合进去输入通道掩码： SUM合频是固定模式，可以传`0x0000`占位，也可以传该模式下真实被合进去的通道，小端数据
  - 输出通道掩码： `CH2,CH7,CH15` = `0100 0000, 0100 0010` = `0x4042`，小端数据 = `0x4240`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>混音音源</sub></th><th align="center"><sub>混音类型</sub></th><th align="center"><sub>被合进去的通道</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B6</sub></td><td align="center"><sub>0500</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>02</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>00,00</sub></td><td align="center"><sub>42,40</sub></td><td align="center"><sub>D4B8</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B6 + 0500 + 00 + 02 + 01 + 00,00 + 42,40 + D4 + B8;
    ```

  #### 3.14 切换输入音源
  - 指令：0xB7
  - 音源选择：<a href="#35-音源类型">见音源类型</a>
  - 例子：`（手机发送给设备，切换到蓝牙模式）`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>音源选择</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B7</sub></td><td align="center"><sub>0100</sub></td><td align="center"><sub>05</sub></td><td align="center"><sub>0016</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B7 + 0100 + 05 + 00 + 16;
    ```

  #### 3.15 总音量
  - 指令：0xB8
  - 是否静音：0x00=否，0x01=是
  - db音量：0x0000\~0x03B6（无正数，音量绝对值×10，取整）
  - 例子：`（手机发送给设备，总音量，静音，音量-50）`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>是否静音</sub></th><th align="center"><sub>db音量</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B8</sub></td><td align="center"><sub>0300</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>F401</sub></td><td align="center"><sub>DE0D</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B8 + 0300 + 01 + F401 + DE + 0D;
    ```

  #### 3.16 噪门控制
  - 指令：0xB9
  - 噪门等级：0x00=关闭，0x01\~0x08=1\~8级
  - 例子：`（手机发送给设备，噪门等级8）`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>噪门等级</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>B9</sub></td><td align="center"><sub>0100</sub></td><td align="center"><sub>08</sub></td><td align="center"><sub>4369</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + B9 + 0100 + 08 + 43 + 69;
    ```

  #### 3.17 REM OUT DELAY
  - 指令：0xBA
  - 时间：2字节，单位ms，小端
  - 状态：0x00=关闭，0x01=打开
  - 例子：`（手机发送给设备，REM延迟100ms，打开）`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>时间</sub></th><th align="center"><sub>状态</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>BA</sub></td><td align="center"><sub>0300</sub></td><td align="center"><sub>6400</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>8930</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + BA + 0300 + 6400 + 01 + 89 + 30;
    ```

  #### 3.18 保存当前的设置到MCU
  - 指令：0xBB
  - 保存档位：0xD0=即时保存，0xD1\~0xD5=保存到MCU1\~MCU5（共6档）
  - 例子：`（手机发送给设备，保存当前数据到第1个MCU）`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>保存档位</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>BB</sub></td><td align="center"><sub>0100</sub></td><td align="center"><sub>D1</sub></td><td align="center"><sub>834B</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + BB + 0100 + D1 + 83 + 4B;
    ```

  #### 3.19 使用MCU上保存的设置
  - 指令：0xBC
  - 位置：0x00=即时保存，0x01\~0x05=MCU1\~MCU5
  - 例子：`（手机发送给设备，切换到MCU1保存的数据）`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>位置</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>BC</sub></td><td align="center"><sub>0100</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>83A3</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + BC + 0100 + 01 + 83 + A3;
    ```

  #### 3.20 读取设备数据
  - 指令：0xBD
  - 读取功能模块的数据：<a href="#36-dsp功能模块">见DSP功能模块</a>
  - 例子1：`（手机发送给设备，读取设备的全部功能数据）`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>读取功能模块</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>BD</sub></td><td align="center"><sub>0100</sub></td><td align="center"><sub>7F</sub></td><td align="center"><sub>027F</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + BD + 0100 + 7F + 02 + 7F;
    ```

  - 数据返回：
    - 普通控制通道Response应答，单帧返回：[Response规则](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#42-response规则) & [复合帧](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#34-cmd_count)。
      - 例子：`设备返回给手机，EQ模块的1条数据: STATUS_CODE=0x00(成功); EQ模块(0x01)：输出通道CH1,3,5，第3个频点（下标2），频率100Hz，Q值0.5，增益0dB`
      - 掩码： `CH1,CH3,CH5` = `0000 0000, 0001 0101` = `0x0015`，小端数据 = `0x1500`

        <table cellpadding="2" cellspacing="0">
        <tr>
          <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>STATUS_CODE</sub></th><th align="center"><sub>读取功能模块</sub></th><th align="center"><sub>输入/输出通道</sub></th><th align="center"><sub>频点下标</sub></th><th align="center"><sub>频率</sub></th><th align="center"><sub>Q值</sub></th><th align="center"><sub>增益</sub></th><th align="center"><sub>通道CH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
        </tr>
        <tr>
          <td align="center"><sub>AA</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>BD</sub></td><td align="center"><sub>0C00</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>02</sub></td><td align="center"><sub>6400</sub></td><td align="center"><sub>3200</sub></td><td align="center"><sub>C800</sub></td><td align="center"><sub>1500</sub></td><td align="center"><sub>EF18</sub></td>
        </tr>
      </table>

       ```javascript
      AA + 03 + 03 + 01 + BD + 0C00 + 00 + 01 + 00 + 02 + 6400 + 3200 + C800 + 1500 + EF + 18;
       ```

   - 普通控制通道Response应答，复合帧返回：[Response规则](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#42-response规则) & [复合帧](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#34-cmd_count)。
       - 例子：`设备返回给手机，DELAY、NOISE模块各1条数据: STATUS_CODE=0x00; ①DELAY模块(0x08)：输出通道CH3,8，延时8ms；②NOISE模块(0x20)：噪门等级8`
       - 掩码： `CH3,CH8` = `0000 0000, 1000 0100` = `0x0084`，小端数据 = `0x8400`（三元组①DELAY的通道；②NOISE为全局模块，无通道字段）

         <table cellpadding="2" cellspacing="0">
         <tr>
           <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD①</sub></th><th align="center"><sub>DATA<br>LENGTH①</sub></th><th align="center"><sub>STATUS<br>CODE①</sub></th><th align="center"><sub>读取功能<br>模块①</sub></th><th align="center"><sub>输入/输出<br>通道①</sub></th><th align="center"><sub>延时①</sub></th><th align="center"><sub>通道CH①</sub></th><th align="center"><sub>CMD②</sub></th><th align="center"><sub>DATA<br>LENGTH②</sub></th><th align="center"><sub>STATUS<br>CODE②</sub></th><th align="center"><sub>读取功能<br>模块②</sub></th><th align="center"><sub>噪门等级②</sub></th><th align="center"><sub>CHECKSUM</sub></th>
         </tr>
         <tr>
           <td align="center"><sub>AA</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>02</sub></td><td align="center"><sub>BD</sub></td><td align="center"><sub>0700</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>08</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>2003</sub></td><td align="center"><sub>8400</sub></td><td align="center"><sub>BD</sub></td><td align="center"><sub>0300</sub></td><td align="center"><sub>00</sub></td><td align="center"><sub>20</sub></td><td align="center"><sub>08</sub></td><td align="center"><sub>7D9A</sub></td>
         </tr>
         </table>

         ```javascript
         AA + 03 + 03 + 02 + BD + 0700 + 00 + 08 + 00 + 2003 + 8400 + BD + 0300 + 00 + 20 + 08 + 7D + 9A;
         ```

   - 大数据通道返回（数据量大时，设备作发送端）：[5.大数据传输协议](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#5-大数据传输协议)。
 

  #### 3.21 恢复出厂设置
  - 指令：0xFF
  - 例子：`（手机发送给设备，恢复出厂设置）`

    <table cellpadding="2" cellspacing="0">
      <tr>
        <th align="center"><sub>帧头</sub></th><th align="center"><sub>ROUTE</sub></th><th align="center"><sub>TYPE</sub></th><th align="center"><sub>CMD_COUNT</sub></th><th align="center"><sub>CMD</sub></th><th align="center"><sub>DATA_LENGTH</sub></th><th align="center"><sub>CHECKSUM</sub></th>
      </tr>
      <tr>
        <td align="center"><sub>AA</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>03</sub></td><td align="center"><sub>01</sub></td><td align="center"><sub>FF</sub></td><td align="center"><sub>0000</sub></td><td align="center"><sub>7406</sub></td>
      </tr>
    </table>

    ```javascript
    AA + 01 + 03 + 01 + FF + 0000 + 74 + 06;
    ```

---

## 4. 设备返回规则

直接引用基准协议：[4. 设备返回规则](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#4-设备返回规则)。

---

## 5. 大数据传输协议

直接引用基准协议：[5. 大数据传输协议](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#5-大数据传输协议)。

---

## 6. 接收端解析流程

直接引用基准协议：[6. 接收端解析流程](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#6-接收端解析流程)。

---

## 7. 安全要求

直接引用基准协议：[7. 安全要求](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#7-安全要求)。

---

## 8. 兼容性与扩展

直接引用基准协议：[8. 兼容性与扩展](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#8-兼容性与扩展)。

---

## 9. 发布前必须确定的事项

直接引用基准协议：[9. 发布前必须确定的事项](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#9-发布前必须确定的事项)。

---

## 附录 A

- [ ] [秦职科技无线传输通用基准协议](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md)

---
