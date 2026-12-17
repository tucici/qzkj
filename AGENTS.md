# AGENTS.md

纯文档仓库：秦智科技各产品的蓝牙/UART 协议规范。无代码、无构建/测试/lint 命令，改动即编辑 Markdown。文档全部为中文，新增内容保持中文。

## 两代协议体系，规则不可混用

**新标准（V1.0 草案，活跃维护，公共规则以基准为唯一来源）：**
- `秦职科技无线传输通用基准协议.md` — 基准规范：帧头 `0xAA`，多字节整数一律小端，CRC-16/MODBUS（覆盖 ROUTE 到 DATA，不含帧头和 CHECKSUM）；含 ACK/Response 规则、大数据传输（文件完整性用 CRC32）。
- `DSP系列产品标准协议文档.md` — 基准协议在 DSP 产品上的专用化：2.1 字段定义保留本地，2.2 与第 3~9 章直接引用基准对应章节（改公共规则只需改基准）；第 3 章下另有控制命令（TYPE=0x03）集合表，已规范化为单字节 CMD（0xB0~0xBD、0xFF），每节含字段规则+两行字段表+实算 CRC 的示例帧；有通道的指令 DATA 按"输入/输出通道(1字节)→命令参数→通道CH(末尾)"排列；新合并指令的编码（0xB3 高低通选择、0xB6 混音类型、0xBC 等）标 ❗待与固件确认。

**老产品协议（各自独立成帧，勿套用新标准的帧头/字节序/校验规则）：**
- `DSP系列产品蓝牙协议文档(旧).md`：`AA55` 帧头，固定 14 字节不足补 0，**无校验**；部分固件版本不带帧头。BLE 服务 FAA0 / 特征 FAA1。
- `Lighting_Driver.md`：请求帧头 `FA`、应答 `FB`、帧尾 `DD`，校验 = 指令^长度^数据 取低 8 位。
- `KODIA_DSP颜色呼吸灯部分蓝牙协议.md`：帧头 `FE`，校验 = 指令^数据（不含长度）。
- `DS_18_LED_BT蓝牙协议文档.md`：无校验；写 FFD5/FFD9，读（Notify）FFD0/FFD4；Triones(CC2540) 型指令头是 `CC` 而非 `DD`。
- `BT+MP3.md`：走 UART（115200）而非 BLE，起始符 `CC20`，无校验。

## 编辑约定

- `.md` 是唯一可编辑源。同名的 `.html/.pdf/.png/.jpeg`（DSP系列）及 `.docx/.xls` 是导出件或客户原件，只作参考：不要编辑二进制文件，也不要假设它们与 md 内容同步。
- 协议示例写在 ```javascript 代码块里，但内容是 `+` 连接的十六进制字节（如 `AA55+AB+C1+...`），不是真实 JS，保持此风格。
- 文中 🔥/❗️ 标记的是固件版本差异等易错点，编辑时保留。
- GitHub 渲染会过滤 HTML：`style` 属性、`<small>`、`<font>`、`<colgroup>` 全被剥掉；`align="center"`、`cellpadding`、`width="100%"`、`<sub>` 能存活。居中用 align 属性；表格字体缩小只能靠 `<sub>` 包单元格内容（已用 GitHub Markdown API 实测）。
- 一行内成对的 `~` 会被 GFM 渲染成删除线，取值范围的波浪号必须写 `\~`（代码块/反引号内不受影响）。
- 标题锚点由标题文字自动生成：转小写、去标点（中文保留、空格变 `-`），如 `#### 通道重置均衡(RESE)` → `#通道重置均衡rese`；手写 href 必须按此规则，标题改名后要同步改链接。
- 不要重命名现有文件：`index.html` 及外部链接按文件名指向 GitHub（tucici/qzkj master）。注意文件名"秦职科技"与文内标题"秦智科技"拼写不一致是历史现状，勿顺手改名。
- ASCII 短链跳转页：`Base_Protocol/`、`DSP_Protocol/`、`DSP_Old/`、`DS18_LED/`、`KODIA_Breath/`、`BT_MP3/`、`EZ_IC_LED/`、`EZ_Batter/` 各含一个 index.html（meta-refresh+JS 跳转，仅几行代码，不存文档内容），指向对应中文原名文件（href 用 `../`+汉字明文文件名，浏览器请求时自动转码；Google 预览链接除外，其查询参数仍需编码）。线上短链形如 `tucici.github.io/qzkj/DSP_Protocol`（无后缀，Pages 自动 301 到目录）。`index.html` 导航已改用这些短链（Lighting_Driver.md 为 ASCII 直链）；原文件不改名；新增跳转页沿用此模板。注意：Pages 对 .md 返回纯文本，短链跳转后看到的是未渲染源码。
- 新增文档后在 `index.html` 导航列表补链接；链接指向 GitHub，需 push 后才生效。
