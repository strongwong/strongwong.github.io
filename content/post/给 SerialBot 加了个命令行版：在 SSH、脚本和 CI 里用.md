---
title: 给 SerialBot 加了个命令行版：在 SSH、脚本和 CI 里用
date: 2026-11-25T13:55:00+08:00
lastmod: 2026-12-01
draft: false
slug: serialbot-cli-terminal-and-ci
description: SerialBot 命令行版的使用记录：通过 SSH 看串口和波形，复用测试脚本，用同一份协议描述解析数据、按字段值组帧，再接入 MCP 和 CI。按 v0.3.0-beta.9 更新，也聊聊少读重复日志和反复检查设备时需要处理的事情。
tags:
  - 嵌入式
  - 串口
  - 命令行
  - Rust
  - AI
  - Agent
  - CI
categories:
  - 嵌入式
  - 折腾
---

## 0x00 前言

上一篇写 SerialBot，主要介绍了桌面版。人和 Agent 可以看同一个串口会话，发命令、读回复，不用一直在聊天窗口和串口工具之间复制日志。

不过板子不一定插在自己的电脑上。比如接在实验室的树莓派上，平时只通过 SSH 操作；或者接在测试机上，想每次固件更新后自动检查几项功能。这些地方再开桌面程序就不太方便了。

所以我又给它加了一个命令行版，叫 `serialbot-cli`，单独下载，不需要先装桌面 App。先用终端把设备连上，命令调通之后存成脚本，再放到测试机上重复跑。需要 Agent 参与时，就在同一个终端里打开 MCP 服务，也能看到它正在操作什么。

![serialbot-cli 的 TUI 演示：左侧是会话列表，中间显示日志和温湿度曲线，右侧显示另一个端口的 GPS NMEA 数据](/images/serialbot-cli/cli-tui.png)

*文中的界面截图来自项目新版 README 的演示环境，不是本文新做的真机测试记录。截图里的 `/tmp/ttyESP`、`/tmp/ttyGPS` 是演示端口，使用时要换成自己的设备。*

这篇按 2026 年 12 月 1 日的 README、官网和最新发布版 `v0.3.0-beta.9` 整理。这次又补上了按字段值组帧：同一份协议描述，接收时用来拆数据，发送时也能用来拼数据、算校验，不用再手动改一长串 HEX。

这些功能不接 AI 也能用。接上 Agent 之后，设备该执行哪些步骤、什么结果才算通过，仍然由项目自己定义。

## 0x01 安装，先把串口打开

CLI 和桌面版分别打包，App 安装包里不含 CLI。到 [Releases 页面](https://github.com/jerry-token/serialbot/releases/tag/v0.3.0-beta.9) 找文件名带 `serialbot-cli` 的包：

| 系统 | 文件 |
|---|---|
| Windows x64 | `serialbot-cli-0.3.0-beta.9-windows-x64.zip` |
| macOS Intel / Apple Silicon | `serialbot-cli-0.3.0-beta.9-macos-universal.tar.gz` |
| Debian / Ubuntu x64、arm64 | `serialbot-cli-0.3.0-beta.9-linux-amd64.deb` / `serialbot-cli-0.3.0-beta.9-linux-arm64.deb` |
| 其他 Linux x64、arm64 | `serialbot-cli-0.3.0-beta.9-linux-x64.tar.gz` / `serialbot-cli-0.3.0-beta.9-linux-arm64.tar.gz` |

Windows 解压后把程序放进 PATH；Debian / Ubuntu 可以用 `sudo apt install ./serialbot-cli-0.3.0-beta.9-linux-amd64.deb` 安装，包里也带命令补全。macOS 还没做公证，确认是从官方 Release 下载后，按发布说明处理隔离提示。

也可以从源码安装。不过下面这条命令跟随仓库当前代码，不固定在 beta.9；要复现同一套测试环境，还是先记好实际使用的版本：

```sh
cargo install --git https://github.com/jerry-token/serialbot serialbot-cli
```

装好后先列出端口，再打开：

```sh
serialbot-cli ports
serialbot-cli open /dev/ttyUSB0 -b 115200 --time
```

默认波特率是 115200，上面也显式写了出来，换板子时按实际配置改。Linux 遇到权限问题，Debian / Ubuntu 常见的处理是把用户加入 `dialout` 组，再重新登录，其他发行版按本机设备权限处理。

端口列表给程序读，可以用 `serialbot-cli ports --json`。命令补全用 `serialbot-cli completions bash` 生成，另外支持 zsh、fish、PowerShell 和 elvish。

![open 交互终端演示：带时间戳的启动日志和命令回复，底部显示输入框、端口参数及收发计数](/images/serialbot-cli/cli-open.png)

`open` 适合临时发几条命令、看设备回复。它有输入框、历史和 `Ctrl+R` 搜索，`/` 开头的是本地命令，Tab 可以补全。设备提供交互式 shell 时，切到 `/raw`，按键就直接交给设备，可以用 `vi`、`top`，不用每个按键都经过输入框。

快捷键沿用了 minicom 的习惯：`Ctrl+A Z` 看帮助，`Ctrl+A X` 退出，`Ctrl+A L` 保存日志，`Ctrl+A S` 发文件，`Ctrl+A 1` / `2` 切 DTR/RTS。要发送 `Ctrl+A` 本身就按两次，也可以用 `--escape` 换前缀。原来习惯 `-D <device>` 的写法也能用。设备拔插后默认会尝试重连，不想重连时加 `--no-reconnect`。

有个结尾符的区别要注意：`open` 和 `tui` 按 Enter 默认发 CR，`send` 和脚本的文本发送默认加 CRLF。设备只认其中一种时，要按它的要求设置，别把多出来的一次换行当成设备回复异常。

## 0x02 多个串口一起看

一个串口用 `open` 就够了，同时连着几块板子，或者还要看传感器、GPS 的输出时，可以开全屏的 `tui`：

```sh
serialbot-cli tui /dev/ttyUSB0 /dev/ttyUSB1
```

前言那张图就是两个端口并排显示：一个输出温湿度，下面画曲线，另一个显示 NMEA 数据。最多同时显示四个会话，`Ctrl+A |`、`Ctrl+A -` 切换左右或上下布局，前缀加方向键切焦点，边框也能用鼠标拖动。App 导出的命令分组可以通过 `--groups` 或交互命令 `/groups <文件>` 加载。

`Ctrl+A V` 可以切换波形显示。从 `name=value`、`name: value`、纯数字行里就能取数，也可以自己给正则，只画关心的那一项：

```sh
serialbot-cli tui /dev/ttyUSB0 --plot 'temp=([0-9.]+)'
```

VOFA+ 的 FireWater 文本也能识别，例如 `sensor:1.0,2.0,3.0`。如果发的是 JustFloat 二进制帧，要显式选择：

```sh
serialbot-cli tui /dev/ttyUSB0 --plot justfloat
```

JustFloat 按小端 `f32` 数值和 `00 00 80 7F` 帧尾解析。最多画六条曲线，用颜色和点形区分，黑白终端也能按图例辨认。这里画的是串口收到的数值；要量引脚电平、时序和毛刺，还是得接示波器或逻辑分析仪。

`tui` 需要交互终端，不能把 stdin 或 stdout 重定向。`open` 没有终端时会变成管道：按行发送 stdin，接收数据原样写到 stdout，stdin 结束后再等 500ms 收尾。需要等设备明确回复时，用后面的 `send --expect` 或脚本更合适。

## 0x03 发一条命令，等到这次的回复

手动看终端时，回包慢一点可以继续等；交给脚本之后，就得写清楚等什么、最多等多久。比如设备支持 `AT`，会单独回复一行 `OK`：

```sh
serialbot-cli send /dev/ttyUSB0 AT --expect '(?m)^OK\r?$' --timeout 2s --print
```

`send --expect` 会在同一次打开里发送并等待。不要先单独运行 `send`，退出后再开 `monitor` 等回复，设备可能早就回完了。反过来，不加 `--expect` 时，命令发送成功也不能说明板子执行成功。

只看启动日志，可以用：

```sh
serialbot-cli monitor /dev/ttyUSB0 --until 'boot ok' --duration 10s --log boot.log
```

匹配到 `boot ok` 就结束，10 秒内没有匹配到则返回退出码 1。只写 `--until` 不写 `--duration` 没有等待时限，CI 里尤其要注意。`--log` 保存带时间戳的日志，`--hex` 切到十六进制输出，`--json` 则逐行输出 JSON，方便外面的程序接着处理。

波特率默认是 115200，用 `-b` 改；普通发送等待默认超时是 5 秒，文本结尾符用 `--ending none|cr|lf|crlf` 选择。上面的端口、命令和正则都要按设备修改，`OK` 也不是所有协议都适用的成功条件。

二进制发送可以顺便追加校验，比如一个 Modbus RTU 请求：

```sh
serialbot-cli send /dev/ttyUSB0 --hex '01 03 00 00 00 01' --checksum crc16-modbus
```

这里只演示组帧和发送，还没有检查从站回复。校验也支持 CRC-8、CRC-16 CCITT、CRC-32、XOR、SUM8、LRC。

DTR/RTS 时序则单独用 `signal`：

```sh
serialbot-cli signal /dev/ttyUSB0 dtr=0 100ms dtr=1
```

信号线接到哪里、什么电平会触发复位，要先看自己的硬件。关闭串口时，操作系统或驱动还可能改变 DTR 电平，不能只看命令里最后写的是多少。端口参数也能接受 TCP、UDP 地址，不过网络端点没有这些物理信号线。

## 0x04 把重复检查写成脚本

每次更新固件都要敲的那几条命令，可以写进项目仓库。下面只是一个示例：假设测试固件支持 `ping` 和 `version`，分别回复 `PONG` 和 `FW_VERSION=0.3.0`，就把检查存成 `tests/board-check.txt`：

```text
timeout 3s
ending crlf
mark board-check
send ping
expect (?m)^PONG\r?$
send version
expect (?m)^FW_VERSION=0\.3\.0\r?$
wait 200ms
```

先跑一轮确认规则，再连续跑一百轮：

```sh
serialbot-cli run /dev/ttyUSB0 tests/board-check.txt --print
serialbot-cli run /dev/ttyUSB0 tests/board-check.txt \
  --runs 100 --gap 200ms --keep-going --print
```

脚本解析时会先检查格式，错误带行号。`timeout` 控制后面的 `expect`，不设时默认 5 秒；`ending` 控制后面的文本结尾符。除了示例里的步骤，还支持 `hex`、`dtr`、`rts`、`break`。`expect` 查的是从上一次发送起收到的数据，所以回复来得快，也不用等执行到 `expect` 那一行才开始算。

![run 演示：另一份检查脚本执行五轮，逐步显示耗时，最后统计完成、通过、失败轮数以及通过轮次的耗时](/images/serialbot-cli/cli-run.png)

图里是另一份演示脚本跑五轮的结果，能看到每一步的耗时和最后的统计。前面命令的 `--runs 100` 则表示计划跑一百轮，默认某轮失败就停。

加了 `--keep-going`，某轮等待超时后会记下失败，从脚本第一步开始下一轮，不会跳过失败步骤继续这一轮。它也不会忽略断连或其他执行错误，遇到这些情况序列仍会结束。

`--gap 200ms` 是轮间间隔；`--runs 0` 表示不限制轮数，直到停止，但不加 `--keep-going` 仍会在失败时停下。整个序列期间串口保持打开，不是每轮重新开一次。

结束后会统计完成、通过和失败的轮数，最短、平均、最长耗时只算通过的轮次。有一轮超时，后面再通过也不会抹掉前面的失败，最后仍返回非零退出码。

如果某一步做不了，错误原因也要分清。例如没有控制线的端口不支持 `dtr`，不等于设备断开；这个误报在 beta.7 已修复。不过这两种情况在 `run` 中都可能返回 4，排查时还要看 stderr 的具体原因。

桌面版和 CLI 的脚本共用 `serialbot-jobs`。在 App 测试序列面板里调好的文本脚本，可以直接交给 CLI；反过来，终端里维护的脚本也能放回面板运行。

![桌面版测试序列演示：右侧编辑脚本并设置重复轮数，左侧保留每轮收发记录，下方显示完成轮数、失败数与耗时](/images/serialbot-cli/sequence-dark.png)

面板里能查看失败步骤、复制报告，也能把命令分组转成脚本。上图的两百轮配置用的是项目演示脚本，不是本文那份 `ping` 检查。已有的命令分组 JSON 则可以这样执行，组名匹配不区分大小写：

```sh
serialbot-cli run /dev/ttyUSB0 commands.json --group Board --runs 100
```

CLI 把步骤和统计写到 stderr，`--print` 把接收到的设备数据写到 stdout，后面接 CI 时可以分别保存。

## 0x05 收到数据后，按协议拆开

数据如果是二进制帧，光看一屏 HEX，就得一直对照文档找功能码、寄存器和校验位。CLI 可以在接收时指定协议：

```sh
serialbot-cli monitor /dev/ttyUSB0 --decode modbus-rtu --time
serialbot-cli monitor /dev/ttyUSB0 --decode slcan --json
```

![Modbus RTU 解析演示：请求和应答逐条显示从站、功能码、寄存器及原始字节，CRC 错误的帧也保留并标出](/images/serialbot-cli/cli-monitor-decode.png)

Modbus RTU 会拆出从站、功能码、寄存器等内容并检查 CRC。SLCAN 对应 CAN 适配器输出的 ASCII 协议，可以看到 CAN ID、DLC 和数据，不是接上一根串口线就能读原生 CAN 总线。

校验错、不完整、认不出来的数据也会显示出来。查通信问题时，这些记录不能只因为解析失败就丢掉。

收发帧按时间戳排列。一条坏 CRC 应答即使因为等后续字节而延迟解析，也不会被排到更晚的请求后面，让人误以为回包对应错了。这个问题在 beta.7 修复，桌面版、CLI 和 MCP 用的是同一份解析实现。

另外，`--decode` 只解释收到的数据，不会自动轮询 Modbus 设备；`--until` 匹配的仍然是原始接收字节，不是解析字段的判断表达式。

自己的协议可以用 TOML 描述。例如固定 6 字节：`AA 55` 帧头、一个命令字节、两个字节的小端有符号温度值，最后一个字节是 SUM8。`temperature.toml` 可以写成：

```toml
name = "温度帧"
endian = "le"

[frame]
header = "AA 55"
size = 6
checksum = { kind = "sum8" }

[[field]]
name = "cmd"
type = "u8"

[[field]]
name = "temp"
type = "i16"
scale = 0.1
unit = "°C"
summary = true
```

再交给 CLI：

```sh
serialbot-cli monitor /dev/ttyUSB0 --decode ./temperature.toml --json
```

按这个示例，`AA 55 81 E7 00 67` 里的温度原始值是 231，乘上 `0.1` 显示为 23.1 °C，SUM8 是 `67`。长度可变、条件字段、枚举、位域、数组等写法，见[自定义协议说明](https://github.com/jerry-token/serialbot/blob/ea0468a7e6616b127a7e28d815abe4278fb12d88/docs/protocols.zh-CN.md)。

![桌面版协议编辑器演示：左侧编辑 TOML，右侧粘贴字节查看解析预览，其中一帧通过校验，另一帧校验失败](/images/serialbot-cli/protocol-editor-dark.png)

上图是桌面版协议编辑器的解析预览，用的是另一份协议示例，不是前面那个六字节 SUM8 协议。可以在左边改描述、右边粘贴字节，看字段和校验是否符合预期，再把调好的文件放到测试机上。

帧解析窗口打开当前查看的会话，也可以回看已经收到的数据，把数值字段画成曲线；早期选错会话的问题已在 beta.7 修复。CLI 和 Agent 按同一份文件读，不用另抄字段偏移和换算公式。

beta.9 又把这份描述反过来用在了发送上。比如上面的 `temperature.toml`，按字段填写命令和温度值就能组帧：

```sh
serialbot-cli send /dev/ttyUSB0 --frame ./temperature.toml \
  --field cmd=0x81 --field temp=23.1
```

按前面的约定，这组值对应 `AA 55 81 E7 00 67`。`temp=23.1` 填的是缩放后的温度值，编码时按 `scale = 0.1` 换回整数 231，再按小端写入。要直接填写原始值，可以用 `temp=0xE7`。最后的 SUM8 由程序算，不用自己再追加。

Modbus 请求也有现成模板，例如从地址 0 读两个保持寄存器：

```sh
serialbot-cli send /dev/ttyUSB0 --frame template:modbus-requests \
  --field slave=1 --field 'function=Read holding registers' \
  --field register=0 --field 'count or value=2'
```

它对应 `01 03 00 00 00 02 C4 0B`。字段名称里有空格的，要像上面一样加引号。这里的 `template:modbus-requests` 是用来组帧的协议描述，和接收时选择的 `--decode modbus-rtu` 不是一个名字，不能直接互换。

桌面版在帧解析窗口点「组帧…」，同样可以选协议、填字段、看生成的 HEX 和解析预览，再发送或复制十六进制。协议编辑器也能「从模板开始」：除了 Modbus 请求，还有 STX/ETX 加 BCC、定长加累加和、长度加 CRC-CCITT，以及示例协议，共五个模板，可以按自己的格式改。选模板会替换当前描述，已有修改要先保存。

描述里可推导的长度和个数字段留空时会自动计算，位域也能写回对应字节。字段有枚举名称时，可以填名称或数字；字节字段填 HEX，文本和数组的写法见协议文档。注意没填的普通数值默认是 0，字节、文本默认空，不会因为少填一个业务字段就都报错，发送前仍要核对。

`--frame` 不能和普通文本、`--hex`、`--file`、`--checksum` 混用。字段不存在、数值放不下等问题会在打开串口前报错，退出码为 2。组好并发出这一帧，也不等于设备执行成功，回复还得另外检查；需要在同一次打开里等回复，可以配合 `--expect`，匹配的仍然是接收字节。

至于温度是否合理、收到的数据是不是来自刚烧进去的固件，还得有实际参照和项目自己的检查条件。协议一致，只是其中一项检查。

## 0x06 给 bootloader 传文件

如果 bootloader 支持 XMODEM、YMODEM，可以直接传文件。比如板子已经进入 YMODEM 接收状态：

```sh
serialbot-cli send /dev/ttyUSB0 --file firmware.bin --protocol ymodem
```

还可以选 `xmodem`、`xmodem-1k`、`ymodem-128`。XMODEM 的 128 字节模式按接收端请求使用 CRC 或 checksum，XMODEM-1K 用 1024 字节 CRC 块；YMODEM 带文件名和大小，支持 1K 或 128 字节块。默认等接收端开始的时间是 60 秒，用 `--timeout` 改。

单独用 `--file`，发的还是文件原始字节；加上 `--protocol` 才会处理握手和块确认，这时候不能再叠加普通发送的 `--expect`、`--checksum`、`--print`。在 `open` 或 `tui` 里也能用 `/send-file --ymodem firmware.bin`，不用先退出。

在 `open`、`tui` 中，小文件发完却没显示“已发送”、XMODEM/YMODEM 任务刚启动时漏掉快速应答，这两个问题已经在 beta.7 修复。当前版本使用修正后的完成状态和起始接收游标。

发布说明记录了与 lrzsz 的互通测试，具体 MCU 的 bootloader 仍要实际验证。板子怎么进入下载模式、文件是否写入 flash、复位后从哪里启动，都由项目流程决定。传输完成之后，还得查版本、跑功能检查。

## 0x07 不开桌面，也能给 Agent 用

前面的操作都不需要 AI。想让 Agent 接着操作正在看的设备，可以在 TUI 启动时加上 `--mcp`：

```sh
serialbot-cli tui /dev/ttyUSB0 --mcp
```

![TUI 的 MCP 演示：已允许的命令在日志中带 AI 标记，右侧正等待确认 reboot 写入，底部显示允许一次、允许本会话或拒绝的按键](/images/serialbot-cli/cli-tui-ai.png)

*图中的演示令牌已遮去。*

右边会多一个 AI 面板，列出 Agent 已经做过的操作和正在请求的改动。默认询问模式下，发送数据、修改会话之前，按 `y` 允许一次，`s` 允许该会话后续操作，`n` 拒绝。命令在日志里带 AI 标记，回复也能直接看到。

不需要全屏界面，就单独运行服务：

```sh
serialbot-cli mcp serve
```

默认只监听 `127.0.0.1`，需要 token，首次生成后保存在 SerialBot 设置目录的 `cli.json`，与桌面版的 `mcp.json` 分开。启动时会打印地址、token 和 Claude Code 的连接命令，按输出配置即可，不要把真实 token 贴到公开截图或 Issue。

`mcp serve` 默认的 `--approve ask` 需要交互终端，输入 `y` / `s` / `n` 后回车，120 秒没回答会拒绝。没有终端时要明确选择 `--approve all` 或 `--approve deny`；前者放行需要确认的操作，后者拒绝这些操作，不是拒绝所有只读查询。无人值守前要先定好允许范围。

其他客户端可以生成配置片段：

```sh
serialbot-cli mcp config cursor
serialbot-cli mcp config codex
serialbot-cli mcp config gemini
```

还支持 `claude-desktop`、`vscode`、`opencode`。片段输出到 stdout，默认文件位置和合并提示输出到 stderr。已有配置时，只合入 `serialbot` 那一项，不要覆盖整个文件。

从 beta.6 开始，早期的 `mcp install` 改成了 `mcp config`，当前 beta.9 仍是这个用法。它不会改写其他程序的配置文件，自己的设置和 token 仍会保存。`mcp stdio` 只负责桥接已经运行的服务，优先找 CLI，不可达时再找启用了 MCP 的桌面版，不会替你启动后台服务。

桌面版和 CLI 共用 Rust 代码：`serialbot-core` 管会话和日志，`serialbot-jobs` 管脚本和传输，`serialbot-decode` 做解析，`serialbot-mcp` 提供工具。所以命令分组、文本脚本和协议描述可以复用。

不过共用代码不等于共用正在打开的串口。App 和独立启动的 CLI 各自管理会话，MCP 客户端连接哪个服务，就访问那个服务的会话。App 打开的端口，不会自动出现在另一个 CLI 进程里。

![桌面版和 CLI 各自管理会话，MCP 客户端连接哪个服务，就访问那个服务所在进程的会话；共用代码不等于跨进程共享串口](/images/serialbot-cli/frontends.png)

需要共享会话，就连接打开它的那个服务，比如 `tui --mcp` 提供的服务。别让 App 占着端口，又开一个 CLI 去抢。

Agent 也能读取解析结果。已有一个名为 `board` 的会话时，调用 `io.read` 可以传：

```json
{
  "session": "board",
  "cursor": 0,
  "decode": "modbus-rtu"
}
```

这里 `cursor: 0` 从仍然保留的最早日志开始，不代表这轮测试刚收到的数据。返回的 `frames` 有原始字节、方向、字段和校验状态；自定义协议可以写 `decode: "user:temperature"`，文件要放在服务所在机器的协议目录。

后续要接着使用返回的游标，并检查 `missed`、`more`：缓冲有上限，读不到的历史数据不会凭空回来。读取预算 `max_bytes` 如果切开一帧，也可能得到不完整状态，需要从更早游标重读或加大预算，不能直接拿半帧判断设备错误。

发送时，Agent 也能使用同一套组帧规则。比如调用 `io.write`，给已经打开的 `board` 会话发送前面那个 Modbus 请求：

```json
{
  "session": "board",
  "frame": {
    "protocol": "template:modbus-requests",
    "values": {
      "slave": "1",
      "function": "Read holding registers",
      "register": "0",
      "count or value": "2"
    }
  }
}
```

`values` 里的值按字符串填写；用自己的协议则把 `protocol` 换成 `user:temperature` 等名称，文件仍要放在服务所在机器上。`frame` 和 `text`、`hex` 三选一，生成的字节照常经过 MCP 的操作确认流程，默认询问模式下不会绕过确认直接发送。

这个例子只调用了 `io.write`，没有等待应答。可以接着用它返回的 `cursor` 等回复或读取解析结果；不能把发送成功当成设备已经执行成功。这样从读到写都按协议描述处理，Agent 不用自己对着 HEX 数字节、算长度和 CRC，具体填哪些字段还是要按设备协议来。

这套确认只约束通过 SerialBot MCP 发出的操作，管不到 Agent 从另一个 shell 执行的命令。远程服务仍是明文 HTTP，没有 LAN 访问需求就保持仅本机监听。

## 0x08 少读日志，能省多少 token

README 和官网里还补了一组关于 token 的数据。这部分和 CLI 提供的 MCP 服务也有关系：等一句 `boot ok`，可以让工具在本地等；要找已知错误，就在日志里按条件查。模型不必一遍遍读日志，问现在有没有结果。

这组测试用的是模拟开发板，启动日志共 401 行、约 27 KB。记录的是各工具返回 JSON 的大小：

| 要做的事 | 读日志再判断 | 使用对应工具 |
|---|---|---|
| 等到 `boot ok` | `io.read` 共返回 28,143 字节，3 次调用 | `io.wait_for` 返回 52 字节，1 次调用 |
| 找出这段日志的 3 行错误 | 返回完整日志，28,143 字节 | `log.query` 加匹配条件，返回 787 字节 |
| 发 `version` 并拿到版本 | 先 `io.write`，再反复读回复 | `io.send_and_expect` 返回 53 字节，1 次调用 |

在这个例子里，只等一句启动消息，就不需要把前面的启动信息全部读回来。继续读取时接着用上次的游标，也能避免重复输入旧日志。固定检查跑一百遍，则可以交给 `run`，不必每轮都让 Agent 重新安排收发。

不过字节数不能直接当成实际 token 数。README 用“约 4 字节对应 1 个 token”粗估，具体还要看模型和文本内容。这张表没有统计工具定义、模型回复、后续对话和缓存等开销，也不是一次完整任务的账单对比，不能据此说费用就能少掉同样的比例。

协议解析还有相反的例子：同一份说明里，20 次 Modbus 轮询用 HEX 表示约 4 KB，解析后约 23 KB。字段名、状态和原始字节都放进 JSON，自然可能比 HEX 长。它省的是模型自己数字节、换算和算 CRC 的工作，不保证输入更短。

实际用时可以按问题读数据：条件明确的，交给本地等待、查询或脚本；出了异常，再展开对应的日志和字段。`run` 目前仍会输出每一步，不会自动压成一份简短摘要，需要时可以用外围脚本整理统计。详细日志保存在本地，既不用全部塞给模型，也别为了少几个 token 就把排查需要的记录丢掉。

## 0x09 放进 CI，还得看实际跑完了什么

前面的脚本可以放到能实际访问开发板的 runner 上运行。比如先用项目原来的工具烧录，再执行检查：

```sh
#!/usr/bin/env bash
set -euo pipefail

./flash.sh /dev/ttyUSB0 build/firmware.bin
serialbot-cli run /dev/ttyUSB0 tests/board-check.txt \
  --runs 100 --gap 200ms --print >device.log 2>check.log
```

`flash.sh` 是项目自己提供的脚本。`run` 没有 `--log` 参数，这里用重定向分别保存设备数据和步骤统计；CI 里还要配置成检查失败也上传这些文件。普通云端 runner 不会自动访问实验室里的 USB 设备，需要自己的测试机或其他实际连接方式。

重复脚本也不等于重复上电。想测冷启动、复位、掉电恢复，要另外安排信号线或电源控制。需要看本轮启动日志时，要先让接收就绪再触发启动，烧录结束才开串口，最早几行可能已经过去了。

`run` 目前不能在脚本中间让出串口、调用外部烧录器、再取回。可以把烧录放在前后；需要中途交接时，用 MCP 的 `session.release` / `session.reopen` 配合外部工具编排。让出期间不会采集数据，取回也补不回错过的字节。

| 退出码 | 含义 |
|---|---|
| 0 | 按当前命令的规则结束，不一定表示设备功能通过 |
| 1 | 等待回复超时；XMODEM/YMODEM 模式下也可能是接收方取消或传输协议失败 |
| 2 | 参数、脚本、数据或协议描述等有误 |
| 3 | 端口打不开，例如不存在、被占用或没有权限；`signal` 请求了端口不支持的控制操作时也可能返回 3 |
| 4 | 使用时设备断开，或步骤执行失败 |

beta.7 也把 `signal` 在设备拔出后的退出码修正为 4，不再把断连和端口拒绝控制请求混在一起。写分支判断时，要把退出码和错误信息一起看。

还有两个容易误判的地方：`monitor` 只设时长、不设匹配条件，到时间就正常结束；`run` 被 Ctrl+C 提前停止，如果此前没有失败，也可能返回 0。CI 除了看退出码，还得核对实际完成了几轮、检查条件有没有覆盖目标行为，不能看到一个零就当成一百轮都通过了。

![CI 检查流程示意：项目工具烧录后运行测试脚本，超时按配置停止或进入下一轮，断连结束，最后核对实际完成轮数并保存设备数据与统计](/images/serialbot-cli/ci-flow.png)

## 0x0A 简单总结

现在有了 AI，写一个能收发串口数据的 MCP，确实比以前容易多了。临时发几条命令、看一下回复，一个 Python 脚本可能就够用，也不一定需要装 SerialBot。

但准备放进日常开发里反复用，就还要处理后面的事情。得分清这次命令的回复和上一轮留下的日志，给等待设好条件和超时；烧录工具要占串口时，要能交出去、再接回来；检查失败之后，还要找到对应步骤和附近的记录。这些事情分开写都不算复杂，接在一起以后，还得能反复跑、出问题时查得清楚。

我做 SerialBot，也是想把这些通用部分整理到一起。桌面上调好的脚本和协议文件，可以接着放到测试机上用；临时看问题用 SSH，需要重复检查就跑脚本。Agent 连接对应的 MCP 服务时，人也能看到它发了什么、设备回了什么。换一个项目，主要维护自己的设备知识和检查条件，不用从头接一遍串口、等待和日志。

这几版也在补一些容易影响判断的小问题。回包顺序显示错了，看起来就像设备答非所问；端口不支持 DTR，却报成设备断开，排查方向也会跟着跑偏。beta.7 主要修的就是这些时序和反馈问题。检查失败时，得能知道停在哪一步，再决定接下来查设备、协议，还是工具本身。

AI 让写代码容易了很多，这也是我能继续把这些功能补起来的原因。不过命令能发出去之后，还要写清楚该检查什么、怎样判断通过、失败时留下哪些记录。把几条手动操作变成下次固件更新时还能照着跑的检查，是我想继续做下去的部分。

能在本地等待和计算的，先交给程序做，不必把每轮相同的收发都塞进上下文；遇到异常，再让模型带着相关记录分析。README 里的模拟数据能说明这类用法为什么会少读日志，具体能省多少 token，还要看自己的任务。

工具也只能检查项目写出来的条件。回了 `OK` 不代表整个功能都正常，解析出一个温度也不代表测温准确。该对照实测值、接 J-Link、看内核 trace、量波形的时候，还是照常去查。

目前仍是 Beta，不同 USB 串口芯片、系统和 bootloader 的兼容性还要继续验证。内置助手小波、JS 脚本、BLE 仍在路线图里，暂时没有实现。有类似需求，可以从几条自己反复敲的命令开始试。遇到问题，带上系统、串口芯片型号、版本、命令和复现步骤提 [Issue](https://github.com/jerry-token/serialbot/issues)，会更方便定位。

先边用边改，继续折腾。

Have fun~

---

## 参考资料

1. [中文 README：CLI 用法、演示截图及模拟设备返回数据量对比](https://github.com/jerry-token/serialbot/blob/ea0468a7e6616b127a7e28d815abe4278fb12d88/README.zh-CN.md)。
2. [v0.3.0-beta.9 发布说明与下载](https://github.com/jerry-token/serialbot/releases/tag/v0.3.0-beta.9)。
3. [serialbot-cli 源码](https://github.com/jerry-token/serialbot/tree/ea0468a7e6616b127a7e28d815abe4278fb12d88/crates/serialbot-cli)、[共用测试序列实现](https://github.com/jerry-token/serialbot/blob/ea0468a7e6616b127a7e28d815abe4278fb12d88/crates/serialbot-jobs/src/sequence.rs)。
4. [自定义协议说明](https://github.com/jerry-token/serialbot/blob/ea0468a7e6616b127a7e28d815abe4278fb12d88/docs/protocols.zh-CN.md)、[协议编解码实现](https://github.com/jerry-token/serialbot/tree/ea0468a7e6616b127a7e28d815abe4278fb12d88/crates/serialbot-decode)。
5. [SerialBot 官网](https://serialbot.aiany.cc/zh/)。
6. 上一篇：[做了一个 SerialBot，面向 AI 时代的嵌入式开发串口助手](/post/serialbot-agent-embedded-verification/)。

*本文按仓库提交 `ea0468a7e6616b127a7e28d815abe4278fb12d88`、v0.3.0-beta.9 发布说明及官网核对。截图来自项目演示环境，另外两张图为会话关系和 CI 流程示意；示例协议、设备命令和脚本需要按实际项目修改。返回数据量引用 README 的模拟设备记录，不是本文重新测得的模型 token 或费用。*
