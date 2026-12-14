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

直接引用基准协议：[3. 字段规则](https://github.com/tucici/qzkj/blob/master/秦职科技无线传输通用基准协议.md#3-字段规则)。

- **控制命令:** `TYPE`=`0x03`
  所有具体业务的指令，都归属该类型的命令下。CMD 集合自[《DSP系列产品蓝牙协议》](https://github.com/tucici/qzkj/blob/master/DSP系列产品蓝牙协议文档%28旧%29.md)的全部业务指令（多字节指令暂按老协议原样收录）：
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
      <td rowspan="26">0x03</td>
      <td>0xAA</td>
      <td>CMD_EQ_SINGLE</td>
      <td>单通道EQ：通道(0xC1~0xC8)+频点下标(0x00~0x0E)+频率(2字节,0x0014~0x4E20)+Q值(2字节,Q×100取整)+增益(2字节,加最大负增益偏移为正后×10取整)</td>
      <td><code>AA 01 03 01 AA [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置单通道频率/Q值/增益</td>
    </tr>
    <tr>
      <td>0xAB</td>
      <td>CMD_EQ_LINK</td>
      <td>联调EQ：多通道联调（如C1、C2），参数格式同0xAA</td>
      <td><code>AA 01 03 01 AB [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端联调多通道EQ</td>
    </tr>
    <tr>
      <td>0xBB</td>
      <td>CMD_CHANNEL_PHASE</td>
      <td>通道正反相：通道(0xC1~0xC8)+正反相(0x00=正,0x01=反)<br>❗有的版本正反相放在0xDB指令后，具体看板子程序版本</td>
      <td><code>AA 01 03 01 BB [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置通道正反相</td>
    </tr>
    <tr>
      <td>0xCC</td>
      <td>CMD_CHANNEL_DELAY</td>
      <td>通道延时：通道(0xC1~0xC8)+延时(2字节,0x0000~0x03E8,延时×100)</td>
      <td><code>AA 01 03 01 CC [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置通道延时</td>
    </tr>
    <tr>
      <td>0xDB</td>
      <td>CMD_CHANNEL_VOLUME</td>
      <td>通道静音/db音量：通道(0xC1~0xC8,有的版本0xC0=全局)+是否静音(0x00=否,0x01=是)+db音量(2字节,绝对值×10)<br>❗有的版本正反相接在后面；有的版本总音量也用本指令(0xC0)</td>
      <td><code>AA 01 03 01 DB [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置通道静音与音量</td>
    </tr>
    <tr>
      <td>0xDD</td>
      <td>CMD_HIGHPASS</td>
      <td>通道分频器(高通)：通道(0xC1~0xC8)+滤波类型(0x00=bessel,0x01=btr-w,0x02=link-r)+slope斜率(0x00=6,0x01=12,0x02=24,0x03=48)+频率(2字节)</td>
      <td><code>AA 01 03 01 DD [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置通道高通分频</td>
    </tr>
    <tr>
      <td>0xDE</td>
      <td>CMD_LOWPASS</td>
      <td>通道分频器(低通)：参数格式同0xDD</td>
      <td><code>AA 01 03 01 DE [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置通道低通分频</td>
    </tr>
    <tr>
      <td>0xEE</td>
      <td>CMD_MASTER_VOLUME</td>
      <td>总音量：是否静音(0x00=否,0x01=是)+db音量(2字节,绝对值×10)<br>❗有的版本总音量与单通道音量相同，用0xDB+0xC0</td>
      <td><code>AA 01 03 01 EE [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置总音量/静音</td>
    </tr>
    <tr>
      <td>0xFA</td>
      <td>CMD_LIMITER</td>
      <td>限幅器：通道(0xC1~0xC8)+电平(0x00~0x30)+响应速度(0x05~0x17)+释放时间(2/4/6/8/16/32)</td>
      <td><code>AA 01 03 01 FA [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置通道限幅器</td>
    </tr>
    <tr>
      <td>0xFF</td>
      <td>CMD_EQ_BYPASS</td>
      <td>EQ直通/恢复/重置：单通道=通道(0xC1~0xC8)+0x00直通/0x01恢复；全通道=0x00/0x01+0x00；重置=0x02+通道(0xC0=全部)<br>❗直通/恢复仅作用于当前选中通道，重置0xC0为全部通道</td>
      <td><code>AA 01 03 01 FF [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端直通/恢复/重置EQ</td>
    </tr>
    <tr>
      <td>52 45 4D 53 45 54</td>
      <td>CMD_REM_OUT_DELAY</td>
      <td>REM输出延时：时间(2字节)+状态(1字节)；指令为ASCII"REMSET"，末字节随REM数量累加(0x55/0x56…)；有的产品有，有的没有</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置REM输出延时</td>
    </tr>
    <tr>
      <td>AA FF FF</td>
      <td>CMD_DSP_RESET</td>
      <td>重置DSP</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端重置DSP</td>
    </tr>
    <tr>
      <td>AA 83 F2</td>
      <td>CMD_MIX_2CH</td>
      <td>合频2CH：通道固定0x00+所有输入通道(8字节，多于8个输入通道需与硬件讨论字节数)+尾(4字节,可不要,如FF 0D 7C 55)</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置2通道合频模式</td>
    </tr>
    <tr>
      <td>AA 83 F4</td>
      <td>CMD_MIX_4CH</td>
      <td>合频4CH：参数格式同2CH(尾如FF 0B 7C 55)</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置4通道合频模式</td>
    </tr>
    <tr>
      <td>AA 83 F6</td>
      <td>CMD_MIX_6CH</td>
      <td>合频6CH：参数格式同2CH</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置6通道合频模式</td>
    </tr>
    <tr>
      <td>AA 83 FA</td>
      <td>CMD_MIX_SUM</td>
      <td>合频SUM：参数格式同2CH(尾如FF 09 7C 55)</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置SUM合频模式</td>
    </tr>
    <tr>
      <td>AA 83 F0</td>
      <td>CMD_MIX_COMSUMER</td>
      <td>合频COMSUMER(自定义输入选择)：通道(0xC1~0xC8)+输入选择(8字节,0x01有输入/0x00无；12进12出超14字节时改用bit形式2字节,高8位ch8~ch1/低8位ch16~ch9)+尾(4字节,可不要)</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端自定义输出通道的输入选择</td>
    </tr>
    <tr>
      <td>CC CC</td>
      <td>CMD_NOISE_GATE</td>
      <td>噪门控制：噪门等级(0x00=关闭,0x01=1级,0x08=8级)；APP UI无此选项可以不加</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置噪门等级</td>
    </tr>
    <tr>
      <td>FF CC</td>
      <td>CMD_SAVE_TO_DEVICE</td>
      <td>保存到设备：保存档位(0xD0=即时保存,0xD1~0xD5=保存到指定MCU,共6档)；APP发指令时加AA55</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端把调好的参数保存到设备</td>
    </tr>
    <tr>
      <td>46 13</td>
      <td>CMD_GET_MCU_POSITION</td>
      <td>获取当前设备数据位置：指令后接位置(0=即时保存,1~5=MCU1~MCU5)</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端查询设备当前使用哪个MCU的数据</td>
    </tr>
    <tr>
      <td>AA 82</td>
      <td>CMD_INPUT_SELECT</td>
      <td>选择输入源：0xC1=RCA(analog),0xC2=Toslink,0xC3=DB(digital bluetooth)；固定长度版本后面补0</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端切换RCA/Toslink/蓝牙输入</td>
    </tr>
    <tr>
      <td>AA 83 FB</td>
      <td>CMD_MIX_DB</td>
      <td>修改DB模式下的合频：通道(0xC1~0xC8)+L选中(0x00/0x01)+R选中(0x00/0x01)+选中个数(0x00/0x01/0x02)+L显示位置(0x01/0x02)+R显示位置(0x01/0x02)</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置蓝牙输入模式的L/R合频</td>
    </tr>
    <tr>
      <td>AA 83 FC</td>
      <td>CMD_MIX_TOSLINK</td>
      <td>修改Toslink模式下的合频：参数格式同AA 83 FB</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端设置Toslink输入模式的L/R合频</td>
    </tr>
    <tr>
      <td>47 45 54 44 53 50 54 59 50 45</td>
      <td>CMD_GET_DSP_TYPE</td>
      <td>连接验证：ASCII"GETDSPTYPE"；APP先不加</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>连接验证（获取DSP类型）</td>
    </tr>
    <tr>
      <td>47 45 54 44 53 50 54 59 55 55</td>
      <td>CMD_GET_DSP_DATA</td>
      <td>获取设备数据：ASCII"GETDSPUU"</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端获取设备数据</td>
    </tr>
    <tr>
      <td>47 45 54 44 53 50 54 59 55 55</td>
      <td>CMD_GET_DSP_DATA_ACK</td>
      <td>获取设备数据包的确认指令："GETDSPUU"后接分段(0x00~0x01)+次数(0x01~0xFF)</td>
      <td><code>AA 01 03 01 [CMD] [DATA_LENGTH] [DATA] xx xx</code></td>
      <td>应用端确认已收到的设备数据包</td>
    </tr>
  </tbody>
  </table>

  ❗备注：本表已集合老协议全部业务功能；多字节指令的 CMD 列为老协议原始指令字节（含 ASCII 指令），其如何映射到标准帧的 1 字节 CMD、DATA 字段布局与字节序（基准统一小端）均待后期规范化；老协议原始帧示例见[《DSP系列产品蓝牙协议》](https://github.com/tucici/qzkj/blob/master/DSP系列产品蓝牙协议文档%28旧%29.md)。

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
