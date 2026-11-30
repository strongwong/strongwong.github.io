---
title: 给 SerialBot 加了个命令行版：在 SSH、脚本和 CI 里用
date: 2026-11-25T13:55:00+08:00
lastmod: 2026-11-30
draft: false
slug: serialbot-cli-terminal-and-ci
description: SerialBot 新增命令行版，支持 SSH 交互终端、多串口 TUI、脚本多轮测试、XMODEM/YMODEM 文件传输，以及 Modbus RTU、SLCAN 和自定义协议解析，也能单独提供 MCP 服务。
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

上一篇介绍 SerialBot 的时候，主要说的是桌面版：人和 Agent 用同一个串口会话，能发命令，也能直接看板子上的回复，不用一直在中间复制日志。

不过设备不总是插在自己的电脑上。比如板子接在实验室的树莓派上，平时只有 SSH；或者接在测试主机上，想每次固件更新后自动跑几条命令。这些地方再开个桌面程序就不太方便了。

所以这次我又给 SerialBot 加了一个命令行版，叫 `serialbot-cli`。它单独下载，不用先装桌面 App。

这几版还陆续补了些功能。脚本现在能连续跑多轮，统计通过和失败；文件可以用 XMODEM、YMODEM 发给 bootloader；收到的数据也能按 Modbus RTU、SLCAN 或自己的协议拆成字段。终端里看波形、让 Agent 读解析结果，也都接上了。

这篇按截至 2026 年 11 月 30 日的最新发布版 **v0.3.0-beta.6** 来写。下面的设备命令和协议都是示例，要按自己的板子调整，不是真机测试记录。

## 0x01 和桌面版是什么关系

CLI 和桌面版共用几块 Rust 代码：`serialbot-core` 管会话和日志，`serialbot-jobs` 管脚本、测试序列和文件传输，`serialbot-decode` 负责协议解析，`serialbot-mcp` 把操作提供给 Agent。

脚本现在放在共用的 `serialbot-jobs` 里。桌面版测试序列里跑的文本脚本，也可以交给 CLI 执行，不用再重写一份。App 导出的命令分组 JSON 也能直接跑。

不过，App 和单独启动的 CLI 是两个进程，各管各的会话和日志。桌面版已经打开的串口，不会自动出现在另一个 CLI 进程里。需要人和 Agent 一起看同一组会话，可以用桌面版的 MCP，或者 `tui --mcp`。不要一边让 App 占着端口，一边又开一个 CLI 进程去抢。

![MCP 客户端连接桌面版或 CLI 提供的服务，访问对应进程的会话；两种程序共用底层代码，但不自动共享运行中的会话](/images/serialbot-cli/frontends.png)

## 0x02 先从发命令、看日志开始

先列一下端口：

```sh
serialbot-cli ports
serialbot-cli ports --json
```

知道设备路径之后，可以发一条命令等回复，也可以只收日志：

```sh
serialbot-cli send /dev/ttyUSB0 AT --expect '(?m)^OK\r?$' --timeout 2s --print
serialbot-cli monitor /dev/ttyUSB0 --until 'boot ok' --duration 10s --log boot.log
```

这里假设设备支持 `AT`，并会单独回一行 `OK`。实际使用时，端口、波特率和匹配规则都要按自己的设备改，波特率通过 `-b` 指定。

`send --expect` 会打开串口、发送命令，再在同一个会话里等回复。如果先单独 `send`，结束后再开一次 `monitor`，回复可能早就过去了。没有写 `--expect` 的 `send`，返回成功只说明完成了发送，不能当作设备验证通过。

上面的 `monitor` 最多等 10 秒。匹配到 `boot ok` 就结束；时间到了还没匹配到，返回退出码 1。只写 `--until` 不写 `--duration` 时没有等待时限，放进 CI 前别忘了加上。`--log` 同时保存一份带时间戳的日志，`--hex` 和 `--json` 则用来换输出格式。

文本发送默认加 CRLF，`--ending none|cr|lf|crlf` 可以改。`open`、`tui` 的 Enter 默认只发 CR，以免某些 shell 把 CR、LF 当成两次回车。beta.2 修了这一点，也处理了退格键发 `^H` 时的删字问题。

二进制发送可以用 `--hex`，也可以加校验，比如：

```sh
serialbot-cli send /dev/ttyUSB0 --hex '01 03 00 00 00 01' --checksum crc16-modbus
```

这里只演示组帧和发送，没检查回复。校验还支持 CRC-8、CRC-16 CCITT、CRC-32、XOR、SUM8、LRC。DTR/RTS 时序则单独用 `signal`：

```sh
serialbot-cli signal /dev/ttyUSB0 dtr=0 100ms dtr=1
```

信号线连在哪里、什么电平会让板子复位，要先看自己的硬件。很多系统在关闭串口时还会改变 DTR 电平，所以一段时序尽量在同一次打开里做完。端口参数也接受 TCP、UDP 地址，不过网络端点没有串口的这些物理信号线。

## 0x03 同一套脚本，跑一次还是跑一百次

每次烧录完都要做的检查，可以先写进文本文件。举个例子，假设测试固件支持 `ping` 和 `version`，分别回复 `PONG` 和 `FW_VERSION=0.3.0`，那么 `tests/board-check.txt` 可以这样写：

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

然后执行：

```sh
serialbot-cli run /dev/ttyUSB0 tests/board-check.txt --print
```

脚本里的 `timeout` 作用于后面的 `expect`，默认是 5 秒；`ending` 决定后面文本发送的结尾。还有 `hex`、`dtr`、`rts`、`break` 等步骤可用。解析脚本时会先检查格式，报错带行号，不会打开串口执行到一半才发现某个步骤根本不认识。

`expect` 会查从上一次发送起收到的数据，不只看执行到 `expect` 这一行之后的输出。不过它匹配的还是收到的字节，超时和正则要自己定，不能只写一个过于宽泛的 `OK` 就算完成验收。

这次多了 `--runs`，不用在 shell 外面再套循环了：

```sh
serialbot-cli run /dev/ttyUSB0 tests/board-check.txt \
  --runs 100 --gap 200ms --keep-going --print
```

这里几个参数的用法是：

- `--runs 100`：计划执行 100 轮，默认遇到失败就停。
- `--keep-going`：某一轮等待超时后，记下失败，从脚本第一步开始下一轮；不是跳过失败步骤，继续执行这一轮。
- `--gap 200ms`：两轮之间间隔 200ms。
- `--runs 0`：不限制轮数，直到停止；不加 `--keep-going` 时仍会在失败时停下。

设备断开或出现执行错误时，序列仍会结束，`--keep-going` 不会强行往下跑。

结束后会统计完成、通过、失败的轮数。只要有通过的轮次，就会给出这些轮次的最短、平均、最长耗时。某轮超时了，后面都通过也不会把前面的失败抹掉，进程仍会返回非零退出码。

桌面版也加了测试序列面板，可以看每轮耗时、失败步骤并复制报告。命令分组还能转成脚本。CLI 则把步骤和统计写到 stderr，加 `--print` 时把设备接收数据放到 stdout，方便分别存下来。

原来在 App 里维护的分组也能这样执行，多个组时要指定名字，匹配不区分大小写：

```sh
serialbot-cli run /dev/ttyUSB0 commands.json --group Board --runs 100
```

## 0x04 给 bootloader 传文件

原来的文件发送，是把文件内容按原始字节发出去。现在补了 XMODEM（128 字节块）、XMODEM-1K，以及 YMODEM 的 1K 和 128 字节块模式。

比如板子的 bootloader 已经进入 YMODEM 接收状态，就可以这样传：

```sh
serialbot-cli send /dev/ttyUSB0 --file firmware.bin --protocol ymodem
```

`--protocol` 还可以选 `xmodem`、`xmodem-1k`、`ymodem-128`。XMODEM 的 128 字节模式会按接收端请求使用 CRC 或 checksum；YMODEM 还会发送文件名和大小。进入协议传输后，默认等接收端开始的时间是 60 秒，可以用 `--timeout` 改。

和直接 `--file` 发原始字节不同，指定协议后，握手和块确认由传输协议处理，不能再叠加普通发送的 `--expect`、`--checksum`、`--print`。在 `open` 或 `tui` 里不用退出，也能执行 `/send-file --ymodem firmware.bin`。

发布说明里记录了与 lrzsz 的互通测试，具体的 MCU bootloader 是否兼容，还得实际试。板子怎么进入下载模式、收到文件后是否写入 flash、从哪里启动，都由 bootloader 和项目流程决定。传输成功之后，还要复位、查版本或跑功能检查，不能只看文件已经发完。

## 0x05 收到 HEX 之后，直接按协议拆开

只看 HEX 的时候，得对照协议找功能码、寄存器地址和校验位，让 AI 来看也得做同样的事。现在加了 `serialbot-decode`，桌面版、CLI 和 MCP 都能用它解析。

自带的两种协议可以这样选：

```sh
serialbot-cli monitor /dev/ttyUSB0 --decode modbus-rtu --time
serialbot-cli monitor /dev/ttyUSB0 --decode slcan --json
```

Modbus RTU 会解析从站、功能码、寄存器等内容，并检查 CRC；SLCAN 对应的是 CAN 适配器输出的 ASCII 协议，可以看到 CAN ID、DLC、数据。这不等于接上串口就能读原生 CAN 总线，适配器还得提供对应的 SLCAN 数据。

`monitor --decode` 每条消息输出一行，加 `--json` 时包含字段和解析状态。校验错、不完整、认不出来的数据也会显示出来，不会只留下“看起来正确”的帧。它只解析收到的数据，不会因为选了 Modbus 就主动去轮询设备。

另外，`--until` 仍然匹配收到的原始字节，不是解析后的字段条件。

自己板子的协议可以用 TOML 描述。比如约定一帧固定 6 字节：`AA 55` 帧头、一个命令字节、两个字节的小端有符号温度值，最后一个字节是 SUM8。文件 `temperature.toml` 可以写成：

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

再让 CLI 按这个文件解析：

```sh
serialbot-cli monitor /dev/ttyUSB0 --decode ./temperature.toml --json
```

按这份示例约定，`AA 55 81 E7 00 67` 里的温度值是 231，乘上 `0.1` 显示为 23.1 °C，SUM8 校验字节为 `67`。真实协议如果长度可变、有条件字段、枚举或位域，文件里也能描述，具体格式见[自定义协议说明](https://github.com/jerry-token/serialbot/blob/cc8df395b23bde0ffbaf2d054430dd4d604ca6ab/docs/protocols.zh-CN.md)。

桌面版的帧解析窗口可以编辑这些描述，粘贴字节看实时预览，再保存到协议文件夹；数值字段也能画曲线。把调好的文件放到测试机上，CLI 和 Agent 就能按同一份规则读，不用每次重新解释第几个字节是什么。

不过拆出字段、校验正确，只说明符合这份协议描述。比如温度值是不是合理、这轮数据是不是来自目标固件，仍然要另外检查。

## 0x06 SSH 里交互操作，也能多串口看波形

临时登录开发板，可以直接开 `open`：

```sh
serialbot-cli open /dev/ttyUSB0 -b 921600
```

它有输入框、历史和 `Ctrl+R` 搜索，`/` 开头是本地命令，Tab 可以补全。`/raw` 切到按键直通模式后，可以操作设备上的 shell、`vi`、`top`。`open` 也接受 minicom 风格的 `-D <device>` 参数。

常用按键沿用 minicom 的习惯：`Ctrl+A Z` 看帮助，`Ctrl+A X` 退出，`Ctrl+A L` 保存日志，`Ctrl+A S` 发文件，`Ctrl+A 1` / `2` 切换 DTR/RTS。要给设备发 `Ctrl+A` 本身，就按两次；前缀也能用 `--escape` 改。设备拔插后默认会尝试重连，需要断开就退出时可以加 `--no-reconnect`。

多个端口一起看，用全屏的 `tui`：

```sh
serialbot-cli tui /dev/ttyUSB0 /dev/ttyUSB1 \
  --plot 'temp=([0-9.]+)' --mcp
```

最多同时显示四个会话，可以左右或上下分屏，`Ctrl+A |`、`Ctrl+A -` 切布局，方向键配合前缀切焦点，边框也能拖动。还可以用 `--groups` 加载 App 导出的命令分组。

波形默认能从 `name=value`、`name: value` 和纯数字行里取数。现在也支持 VOFA+ 的 FireWater 文本，例如 `sensor:1.0,2.0,3.0`；JustFloat 二进制帧则要显式选择：

```sh
serialbot-cli tui /dev/ttyUSB0 --plot justfloat
```

JustFloat 按小端 `f32` 数值和 `00 00 80 7F` 帧尾解析。最多画 6 条曲线，用颜色和点形区分，黑白终端也能看图例辨认。这个波形显示的是端口收到的数据，不能替代示波器去量实际引脚上的波形。

`--mcp` 启用后，TUI 里还会有 AI 面板，确认 Agent 的操作。注意 `tui` 需要交互终端；stdin 或 stdout 被重定向会报错。`open` 没有终端时则变成管道，按行发送 stdin，接收数据原样写到 stdout，stdin 结束后再等 500ms 收尾。要在 CI 里等一个有明确超时的结果，还是用 `send --expect` 或 `run`。

## 0x07 不开桌面，也能给 Agent 用

只想在远程测试机上提供串口工具，可以启动：

```sh
serialbot-cli mcp serve
```

它在当前进程里管理会话，不需要先打开 App。默认监听本机 `127.0.0.1`，token 首次生成后保存在 SerialBot 设置目录里的 `cli.json`，和桌面版的 `mcp.json` 分开。服务启动时会打印实际地址、token 和 Claude Code 的连接命令，按输出配置就行。

默认的 `--approve ask` 会在开关会话、发数据等操作前询问，`y` 允许一次、`s` 允许该会话后续操作、`n` 拒绝；在 `mcp serve` 里输入后要回车，120 秒不回答会拒绝。`tui --mcp` 则在面板里按键确认。没有交互终端时，默认询问模式不能启动；另外提供 `--approve all` 和 `--approve deny`，无人值守时要先想清楚允许哪些操作，别为了启动服务就直接全放开。

连接不同客户端时，可以直接生成对应的配置片段：

```sh
serialbot-cli mcp config cursor
serialbot-cli mcp config codex
serialbot-cli mcp config gemini
```

还支持 `claude-desktop`、`vscode`、`opencode`。命令把配置片段打印到 stdout，默认文件位置和合并提示写到 stderr。把片段合入客户端配置，再重启客户端即可。片段里可能含 token，不要原样贴到公开 Issue。文件里已有服务器列表时，只合入 `serialbot` 那一项，别把整个文件覆盖掉。

这里用的是 beta.6 的 `mcp config`，较早版本的 `mcp install` 已经换掉了。SerialBot 不再改写其他程序的配置文件，自己的 `cli.json` 仍会保存 token 等信息。`mcp stdio` 用来桥接已有服务，先找 CLI 的服务，不可达时再找启用了 MCP 的桌面版。它不会自动启动后台服务。

Agent 现在也能读解析结果。例如已经有一个叫 `board` 的会话，调用 `io.read` 时可以传：

```json
{
  "session": "board",
  "cursor": 0,
  "decode": "modbus-rtu"
}
```

示例里的 `cursor: 0` 从仍然保留的最早日志开始读，不代表本轮刚收到的数据。检查本轮结果时，要用本轮起点的游标。

返回里的 `frames` 带原始字节、字段、方向和校验状态。自定义协议可以用 `decode: "user:temperature"`，文件要放在服务所在机器的协议目录。

后续读取还要用到 `cursor`、`missed`、`more`，也得检查有没有丢日志。如果读取预算刚好切开一帧，会得到不完整状态，需要从更早的游标重读或加大 `max_bytes`，不能把半帧当完整回复。

这样 Agent 能直接拿到字段，不用先对照 HEX 逐个数。但哪个字段该等于多少、数据新不新、算不算通过，还是由项目的检查规则决定。MCP 的确认也只管通过这套工具发出的操作，管不到 Agent 从别的 shell 直接执行烧录、擦除或串口命令。开放 LAN 时用的还是明文 HTTP，没有远程访问需求，就保持默认的仅本机监听。

## 0x08 放进 CI，还得把条件补齐

比如在能实际访问开发板的 runner 上，先用项目原来的工具烧录，再跑检查：

```sh
#!/usr/bin/env bash
set -euo pipefail

./flash.sh /dev/ttyUSB0 build/firmware.bin
serialbot-cli run /dev/ttyUSB0 tests/board-check.txt \
  --runs 100 --gap 200ms --print >device.log 2>check.log
```

这里的 `flash.sh` 是项目自己提供的脚本。CLI 的 `run` 没有 `--log`，所以上面用 shell 重定向分别保存设备数据和步骤统计。CI 里还要配置好，即使检查失败也上传这些文件。`monitor --log` 是另一条命令，别把参数混用了。

多轮测试期间，串口一直开着，重复跑脚本不等于重复给板子上电。想测冷启动、复位、掉电恢复，要另外安排信号线或电源控制。需要启动日志时，要先让接收就绪，再触发这轮启动；烧录完才开串口，可能已经错过了最早几行。

`run` 脚本目前没有在中途让出串口、调用外部烧录器、再取回的步骤。可以把烧录放在前后；确实要中途交接，就改用 MCP 的 `session.release` / `session.reopen` 配合外部工具编排。让出期间不会采集数据，取回也不能补回已经错过的字节。

常用退出码如下：

| 退出码 | 含义 |
|---|---|
| 0 | 按当前命令的规则结束；不一定表示设备功能通过 |
| 1 | 等待回复超时；XMODEM/YMODEM 模式下也可能是接收方取消或传输协议失败 |
| 2 | 参数、脚本、数据或协议描述等有误 |
| 3 | 端口打不开，例如不存在、被占用或没有权限 |
| 4 | 使用时设备断开，或步骤执行失败 |

有两个容易误判的地方：`monitor` 只设时长、没设匹配条件，到时间就正常返回；`run` 被 Ctrl+C 提前停止，如果之前没有失败，也可能返回 0。CI 不能只盯着一个零，还要确认计划的轮数跑完了、脚本确实检查了要验收的行为。

![设备检查先由项目工具烧录，再由 CLI 重复脚本；超时后默认停止，可选择记录失败并进入下一轮，断连或执行错误仍会结束；设备数据与统计分别保存](/images/serialbot-cli/ci-flow.png)

## 0x09 安装和试用

CLI 和桌面版分别打包，当前版本是 [v0.3.0-beta.6](https://github.com/jerry-token/serialbot/releases/tag/v0.3.0-beta.6)。下载时找文件名里的 `serialbot-cli`：

| 系统 | 文件 |
|---|---|
| Windows x64 | `serialbot-cli-0.3.0-beta.6-windows-x64.zip` |
| macOS Intel / Apple Silicon | `serialbot-cli-0.3.0-beta.6-macos-universal.tar.gz` |
| Debian / Ubuntu x64、arm64 | `serialbot-cli-0.3.0-beta.6-linux-amd64.deb` / `serialbot-cli-0.3.0-beta.6-linux-arm64.deb` |
| 其他 Linux x64、arm64 | `serialbot-cli-0.3.0-beta.6-linux-x64.tar.gz` / `serialbot-cli-0.3.0-beta.6-linux-arm64.tar.gz` |

Windows 解压后把程序放进 PATH；Linux 的 `.deb` 可以用 `sudo apt install ./serialbot-cli-0.3.0-beta.6-linux-amd64.deb` 安装，含 shell 补全。macOS 仍有隔离和未公证的提示，确认下载来自官方 Release 后，按发布说明处理。

也可以从源码安装，注意这条命令拿的是仓库当前代码，不是固定的 beta.6：

```sh
cargo install --git https://github.com/jerry-token/serialbot serialbot-cli
```

装完先跑 `serialbot-cli --help`、`serialbot-cli ports`，再找一条自己设备确定支持的命令试。Linux 串口没权限时，Debian / Ubuntu 常见的做法是把用户加入 `dialout` 组，重新登录；其他发行版按本机的设备权限处理。

命令补全可以用 `serialbot-cli completions bash` 生成，另外还有 zsh、fish、PowerShell、elvish。

## 0x0A 简单总结

这次加 CLI，主要是让设备不在手边的时候也能接着做检查。先在桌面上把命令、协议文件和脚本调好，再把同一份文件放到测试机上。人通过 SSH 操作，或者让 Agent 调用，都不用再从头写一套串口收发。

临时查个寄存器、发几条命令，一个 Python 脚本可能就够了。但准备反复用，就还要处理回复超时、新旧日志、串口交接这些事情。SerialBot 把这些通用部分做在一起，项目里主要维护自己的协议和检查步骤，省得每换个项目都重新接一遍。

规则定好以后，也没必要让模型每一步都参与。等启动消息可以在本地等到匹配或超时再返回，一套检查跑一百遍可以交给脚本执行，协议拆包和校验直接用代码算。再配合游标只读新增日志，有机会减少模型往返和重复输入，省下一部分 token。

不过，当前脚本仍会输出每一步的记录，解析后的 JSON 也带着原始字节和字段，不一定比 HEX 短，全塞给模型还是会占很多上下文。可以配合外围脚本整理汇总，详细日志保存在本地，发现失败再读对应步骤附近的记录，需要时继续展开。具体能省多少，要在相同检查条件下对比，不能因为少看了关键记录，就把它算成节省。

先把几条反复手动敲的检查写下来，下次固件更新时原样再跑一遍，比每次凭印象挑几行日志要踏实。不过解析出一个温度值，不代表测温功能就正常了，测试条件和实际参照还得项目自己提供。日志解释不了的问题，该接调试器、看内核 trace 或量波形，还是照常去查。

现在仍是 Beta，USB 串口芯片、不同 bootloader 和 macOS 上的真机验证还在继续。内置 AI 助手小波、JS 脚本、BLE 还在路线图里，暂时没有实现。有兴趣可以试试；遇到问题，带上系统、芯片型号、版本、命令和复现步骤来提 [Issue](https://github.com/jerry-token/serialbot/issues)，会更方便定位。

先边用边改，继续折腾。

Have fun~

---

## 参考资料

1. [当前版本中文 README](https://github.com/jerry-token/serialbot/blob/cc8df395b23bde0ffbaf2d054430dd4d604ca6ab/README.zh-CN.md)，包括 CLI、测试序列、协议解析和客户端配置说明。
2. [v0.3.0-beta.6 发布说明与下载](https://github.com/jerry-token/serialbot/releases/tag/v0.3.0-beta.6)。
3. [serialbot-cli 源码](https://github.com/jerry-token/serialbot/tree/cc8df395b23bde0ffbaf2d054430dd4d604ca6ab/crates/serialbot-cli)、[共用测试序列实现](https://github.com/jerry-token/serialbot/blob/cc8df395b23bde0ffbaf2d054430dd4d604ca6ab/crates/serialbot-jobs/src/sequence.rs)。
4. [自定义协议说明](https://github.com/jerry-token/serialbot/blob/cc8df395b23bde0ffbaf2d054430dd4d604ca6ab/docs/protocols.zh-CN.md)、[协议解析实现](https://github.com/jerry-token/serialbot/tree/cc8df395b23bde0ffbaf2d054430dd4d604ca6ab/crates/serialbot-decode)。
5. [SerialBot 官网](https://serialbot.aiany.cc/zh/)。
6. 上一篇：[做了一个 SerialBot，面向 AI 时代的嵌入式开发串口助手](/post/serialbot-agent-embedded-verification/)。

*本文按仓库提交 `cc8df395b23bde0ffbaf2d054430dd4d604ca6ab` 和 v0.3.0-beta.6 核对。配图是使用关系和测试流程示意，不是真机测试记录；示例命令、协议和脚本需要按实际项目修改。*
