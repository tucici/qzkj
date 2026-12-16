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
      <td><a href="#通道频率q值增益">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB1</td>
      <td>通道音量,禁音，正反向</td>
      <td><a href="#cmd_eq_link0xab">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB2</td>
      <td>通道延时</td>
      <td><a href="#cmd_channel_phase0xbb">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB3</td>
      <td>通道分频器,高低通滤波器</td>
      <td><a href="#cmd_channel_delay0xcc">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB4</td>
      <td>通道直通/恢复均衡(BYPASS,RESTORE)</td>
      <td><a href="#cmd_master_volume0xee">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB5</td>
      <td>通道重置均衡(RESE)</td>
      <td><a href="#cmd_master_volume0xee">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB6</td>
      <td>通道混音合频</td>
      <td><a href="#cmd_channel_volume0xdb">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB7</td>
      <td>切换输入音源</td>
      <td><a href="#cmd_highpass0xdd">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB8</td>
      <td>总音量</td>
      <td><a href="#cmd_lowpass0xde">详见示例</a></td>
    </tr>
    <tr>
      <td>0xB9</td>
      <td>噪门控制</td>
      <td><a href="#cmd_limiter0xfa">详见示例</a></td>
    </tr>
    <tr>
      <td>0xBA</td>
      <td>REM OUT DELAY</td>
      <td><a href="#cmd_eq_bypass0xff">详见示例</a></td>
    </tr>
    <tr>
      <td>0xBB</td>
      <td>保存当前的设置到MCU</td>
      <td><a href="#cmd_rem_out_delay52-45-4d-53-45-54">详见示例</a></td>
    </tr>
    <tr>
      <td>0xBC</td>
      <td>使用MCU上保存的设置</td>
      <td><a href="#cmd_dsp_resetaa-ff-ff">详见示例</a></td>
    </tr>
    <tr>
      <td>0xBD</td>
      <td>读取设备数据</td>
      <td><a href="#cmd_mix_2chaa-83-f2">详见示例</a></td>
    </tr>
      <td>0xFF</td>
      <td>恢复出厂设置</td>
      <td><a href="#cmd_mix_toslinkaa-83-fc">详见示例</a></td>
    </tr> 
  </tbody>
  </table>

  #### 选中的通道CH字段规则
  - 通道: 小端数据，允许多字节，从高8位到低8位,从右到左，依次每bit上是1就代表选中了该通道
  - 根据不同产品的通道数，这里可以提前商议，决定用几个字节，通道数越多，用字节扩容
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
  #### 输入/输出通道字段规则
  - 输入/输出通道：0x00 = 输出通道,0x01 = 输入通道,0x02 = 输入通道+输出通道

  #### 通道频率,Q值,增益
  - 指令：0xB0
  - 输入/输出通道: <a href="#输入输出通道字段规则">见输入/输出通道字段规则</a>
  - 频点下标：0x00\~0x1E = 第0\~30点
  - 频率：0x0014\~0x4E20 = 20\~20000
  - Q值：0x0005\~0x07D0 = 0.05\~20（无负数，Q×100，取整）
  - 增益：0x0000\~0x0190 = -20\~20（有负数，(max_gain + gain)*10，取整）
  - 通道：<a href="#选中的通道ch字段规则">见选中的通道CH字段规则</a>
  - 例子：`（16个输出通道，手机发送给设备，CH1,3,5通道，第3个频点，频率设100，Q值设0.5，增益设0）`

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

  #### CMD_EQ_LINK（0xAB）
  - 指令：0xAB
  - 说明：联调EQ，多通道联调，参数格式同0xAA
  - 通道：0xC1~0xC8
  - 频点下标：0x00~0x0E
  - 频率：0x0014~0x4E20
  - Q值：0x0005~0x07D0（无负数，Q值×100，取整）
  - 增益：0x0000~0x0190（有负数，增益+最大负增益，使之变成正数后，乘10，取整）
  - 例子：`（C1,C2联调，第1个频点，频率设100，Q值设0.5，增益设0）`
    ```javascript
    AA + 01 + 03 + 01 + AB + DATA_LENGTH + C1 + 01 + 0064 + 0032 + 0000 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_CHANNEL_PHASE（0xBB）
  - 指令：0xBB
  - 通道：0xC1~0xC8
  - 正反相：0x00=正，0x01=反
  - ❗❗❗`有的版本正反相放在0xDB指令后，具体看板子程序版本`
  - 例子：`（C1，反相）`
    ```javascript
    AA + 01 + 03 + 01 + BB + DATA_LENGTH + C1 + 01 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_CHANNEL_DELAY（0xCC）
  - 指令：0xCC
  - 通道：0xC1~0xC8
  - 延时：0x0000~0x03E8（无负数，延时×100）
  - 例子：`（C1，延迟8ms）`
    ```javascript
    AA + 01 + 03 + 01 + CC + DATA_LENGTH + C1 + 0320 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_CHANNEL_VOLUME（0xDB）
  - 指令：0xDB
  - 通道：0xC1~0xC8（有的版本0xC0=全局）
  - 是否静音：0x00=否，0x01=是
  - db音量：0x0000~0x03B6（无正数，音量绝对值×10）
  - ❗❗❗`有的版本正反相接在后面`
  - ❗❗❗`有的版本总音量也用本指令(0xC0)`
  - 例子：`（C1，没有静音，db=-50）`
    ```javascript
    AA+01+03+01+DB+DATA_LENGTH+C1+00+01F4+CRC_LOW+CRC_HIGH
    ```
  - 例子：`（C1，没有静音，db=-50，反相）`
    ```javascript
    AA+01+03+01+DB+DATA_LENGTH+C1+00+01F4+01+CRC_LOW+CRC_HIGH
    ```
  - 例子：`（全局静音，db=-50）`
    ```javascript
    AA+01+03+01+DB+DATA_LENGTH+C0+01+01F4+CRC_LOW+CRC_HIGH
    ```

  #### CMD_HIGHPASS（0xDD）
  - 指令：0xDD
  - 通道：0xC1~0xC8
  - 滤波类型：0x00=bessel，0x01=btr-w，0x02=link-r
  - slope斜率：0x00=6，0x01=12，0x02=24，0x03=48
  - 频率：0x0014~0x4E20
  - 例子：`（C1，高通，滤波类型：bessel，slope斜率：6，频率：20）`
    ```javascript
    AA + 01 + 03 + 01 + DD + DATA_LENGTH + C1 + 00 + 00 + 0014 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_LOWPASS（0xDE）
  - 指令：0xDE
  - 参数格式同0xDD
  - 例子：`（C1，低通，滤波类型：btr-w，slope斜率：12，频率：20000）`
    ```javascript
    AA + 01 + 03 + 01 + DE + DATA_LENGTH + C1 + 01 + 01 + 4e20 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_MASTER_VOLUME（0xEE）
  - 指令：0xEE
  - 是否静音：0x00=否，0x01=是
  - db音量：0x0000~0x03B6（无正数，音量绝对值×10）
  - ❗❗❗`有的版本总音量与单通道音量相同，用0xDB+0xC0`
  - 例子：`（总音量，静音，音量：-50）`
    ```javascript
    AA+01+03+01+EE+DATA_LENGTH+01+01F4+CRC_LOW+CRC_HIGH
    ```

  #### CMD_LIMITER（0xFA）
  - 指令：0xFA
  - 通道：0xC1~0xC8
  - 电平：0x00~0x30
  - 响应速度：0x05~0x17
  - 释放时间：2/4/6/8/16/32
  - 例子：`（C1，电平=0x10，响应速度=0x0A，释放时间=8）`
    ```javascript
    AA+01+03+01+FA+DATA_LENGTH+C1+10+0A+08+CRC_LOW+CRC_HIGH
    ```

  #### CMD_EQ_BYPASS（0xFF）
  - 指令：0xFF
  - 说明：EQ直通/恢复/重置
  - 单通道直通/恢复：通道(0xC1~0xC8)+0x00直通/0x01恢复
  - 全通道直通/恢复：0x00直通/0x01恢复
  - 重置：0x02+通道(0xC0=全部，0xC1~0xC8=单通道)
  - ❗❗❗`直通/恢复仅作用于当前选中通道，重置0xC0为全部通道`
  - 例子：`（C1，直通均衡）`
    ```javascript
    AA + 01 + 03 + 01 + FF + DATA_LENGTH + C1 + 00 + CRC_LOW + CRC_HIGH;
    ```
  - 例子：`（C1，恢复均衡）`
    ```javascript
    AA + 01 + 03 + 01 + FF + DATA_LENGTH + C1 + 01 + CRC_LOW + CRC_HIGH;
    ```
  - 例子：`（直通全部均衡）`
    ```javascript
    AA + 01 + 03 + 01 + FF + DATA_LENGTH + 00 + 00 + CRC_LOW + CRC_HIGH;
    ```
  - 例子：`（全部通道，重置均衡）`
    ```javascript
    AA + 01 + 03 + 01 + FF + DATA_LENGTH + 02 + C0 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_REM_OUT_DELAY（52 45 4D 53 45 54）
  - 指令：0x52,0x45,0x4D,0x53,0x45,0x54（ASCII "REMSET"）
  - 说明：末字节随REM数量累加(0x55/0x56…)；有的产品有，有的没有
  - 时间：2字节
  - 状态：1字节
  - 例子：`（REM延迟100ms，打开）`
    ```javascript
    AA+01+03+01+52454D534554+DATA_LENGTH+0064+01+CRC_LOW+CRC_HIGH
    ```

  #### CMD_DSP_RESET（AA FF FF）
  - 指令：0xAA,0xFF,0xFF
  - 说明：重置DSP
  - 例子：`（重置DSP）`
    ```javascript
    AA + 01 + 03 + 01 + AAFFFF + DATA_LENGTH + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_MIX_2CH（AA 83 F2）
  - 指令：0xAA,0x83,0xF2
  - 通道：固定0x00
  - 输入通道：8字节（多于8个输入通道需与硬件讨论字节数）
  - 尾：4字节（可不要，如FF 0D 7C 55）
  - 例子：`（2通道合频）`
    ```javascript
    (AA + 01 + 03 + 01 + AA83F2 + DATA_LENGTH + 00 + 00, 00, 00, 00, 00, 00, 00, 00 + CRC_LOW + CRC_HIGH);
    ```

  #### CMD_MIX_4CH（AA 83 F4）
  - 指令：0xAA,0x83,0xF4
  - 参数格式同2CH
  - 例子：`（4通道合频）`
    ```javascript
    (AA + 01 + 03 + 01 + AA83F4 + DATA_LENGTH + 00 + 00, 00, 00, 00, 00, 00, 00, 00 + CRC_LOW + CRC_HIGH);
    ```

  #### CMD_MIX_6CH（AA 83 F6）
  - 指令：0xAA,0x83,0xF6
  - 参数格式同2CH
  - 例子：`（6通道合频）`
    ```javascript
    (AA + 01 + 03 + 01 + AA83F6 + DATA_LENGTH + 00 + 00, 00, 00, 00, 00, 00, 00, 00 + CRC_LOW + CRC_HIGH);
    ```

  #### CMD_MIX_SUM（AA 83 FA）
  - 指令：0xAA,0x83,0xFA
  - 参数格式同2CH
  - 例子：`（SUM合频）`
    ```javascript
    (AA + 01 + 03 + 01 + AA83FA + DATA_LENGTH + 00 + 00, 00, 00, 00, 00, 00, 00, 00 + CRC_LOW + CRC_HIGH);
    ```

  #### CMD_MIX_COMSUMER（AA 83 F0）
  - 指令：0xAA,0x83,0xF0
  - 通道：0xC1~0xC8
  - 输入选择：8字节（0x01有输入/0x00无）
  - ❗❗❗`12进12出超14字节时改用bit形式：高8位ch8~ch1，低8位ch16~ch9`
  - 尾：4字节（可不要）
  - 例子：`（C1，8个输入通道全有）`
    ```javascript
    (AA + 01 + 03 + 01 + AA83F0 + DATA_LENGTH + C1 + 01, 01, 01, 01, 01, 01, 01, 01 + CRC_LOW + CRC_HIGH);
    ```
  - 例子：`（输出ch1上，选择ch3,ch11,ch12，bit形式）`
    ```javascript
    AA+01+03+01+AA83F0+DATA_LENGTH+C1+04,0C,00,00,00,00,00,00+CRC_LOW+CRC_HIGH
    ```

  #### CMD_NOISE_GATE（CC CC）
  - 指令：0xCC,0xCC
  - 噪门等级：0x00=关闭，0x01=1级，0x08=8级
  - ❗❗❗`APP UI无此选项可以不加`
  - 例子：`（level 8噪门控制）`
    ```javascript
    AA + 01 + 03 + 01 + CCCC + DATA_LENGTH + 08 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_SAVE_TO_DEVICE（FF CC）
  - 指令：0xFF,0xCC
  - 保存档位：0xD0=即时保存，0xD1~0xD5=保存到指定MCU（共6档）
  - ❗❗❗`APP发指令时加AA55`
  - 例子：`（保存当前数据到第1个MCU）`
    ```javascript
    AA + 01 + 03 + 01 + FFCC + DATA_LENGTH + D1 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_GET_MCU_POSITION（46 13）
  - 指令：0x46,0x13
  - 说明：获取当前设备数据位置
  - 位置：0=即时保存，1\~5=MCU1\~MCU5
  - 例子：`（查询设备当前使用哪个MCU的数据）`
    ```javascript
    AA + 01 + 03 + 01 + 4613 + DATA_LENGTH + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_INPUT_SELECT（AA 82）
  - 指令：0xAA,0x82
  - 选择RCA(analog)：0xC1
  - 选择Toslink：0xC2
  - 选择DB(digital bluetooth)：0xC3
  - 例子：`（切换到蓝牙模式）`
    ```javascript
    AA + 01 + 03 + 01 + AA82 + DATA_LENGTH + C3 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_MIX_DB（AA 83 FB）
  - 指令：0xAA,0x83,0xFB
  - 通道：0xC1~0xC8
  - L选中：0x00/0x01
  - R选中：0x00/0x01
  - 选中个数：0x00/0x01/0x02
  - L显示位置：0x01/0x02
  - R显示位置：0x01/0x02
  - 例子：`（C1，L选中，R未选中，L显示位置1）`
    ```javascript
    AA + 01 + 03 + 01 + AA83FB + DATA_LENGTH + C1 + 01 + 00 + 01 + 01 + 00 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_MIX_TOSLINK（AA 83 FC）
  - 指令：0xAA,0x83,0xFC
  - 参数格式同AA 83 FB
  - 例子：`（C1，L选中，R选中，L显示位置1，R显示位置2）`
    ```javascript
    AA + 01 + 03 + 01 + AA83FC + DATA_LENGTH + C1 + 01 + 01 + 02 + 01 + 02 + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_GET_DSP_TYPE（47 45 54 44 53 50 54 59 50 45）
  - 指令：ASCII "GETDSPTYPE"
  - ❗❗❗`APP先不加`
  - 例子：`（连接验证）`
    ```javascript
    AA + 01 + 03 + 01 + 47455444535054595045 + DATA_LENGTH + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_GET_DSP_DATA（47 45 54 44 53 50 54 59 55 55）
  - 指令：ASCII "GETDSPUU"
  - 说明：获取设备数据
  - 例子：`（获取设备数据）`
    ```javascript
    AA + 01 + 03 + 01 + 47455444535054595555 + DATA_LENGTH + CRC_LOW + CRC_HIGH;
    ```

  #### CMD_GET_DSP_DATA_ACK（47 45 54 44 53 50 54 59 55 55 + 分段 + 次数）
  - 指令：ASCII "GETDSPUU" + 分段(0x00\~0x01) + 次数(0x01\~0xFF)
  - 说明：获取设备数据包的确认指令
  - 例子：`（确认已收到的设备数据包，分段=0，次数=1）`
    ```javascript
    AA + 01 + 03 + 01 + 47455444535054595555 + DATA_LENGTH + 00 + 01 + CRC_LOW + CRC_HIGH;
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
