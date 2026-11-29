# 🦊 FoxLink

<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-README-1f6feb?style=for-the-badge"></a>
  <a href="README.zh-CN.md"><img alt="简体中文" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-README-d73a49?style=for-the-badge"></a>
</p>

**可配置的 TCP / TLS 命令行文本客户端** · Windows x64

`nc` 能连但不会对话，`telnet` 会对话但看不清字节。FoxLink 把两件事合成一个程序：连上去，逐行收发，随时切到十六进制看清每一个字节。

> Swift as the Snow Fox, Pure as the Frost.

## 下载与运行

从 [Releases](../../releases) 下载 `FoxLink-windows-x64.exe`。不需要 Python，不需要任何依赖，单文件直接运行。

```powershell
.\FoxLink.exe 47.105.95.172:6000
```

不带参数双击运行，会先显示启动画面，再提示输入目标地址。

### 首次运行的两个提示

1. **SmartScreen 拦截** —— 本程序未做代码签名，Windows 会弹出「Windows 已保护你的电脑」。点「更多信息」→「仍要运行」。
2. **杀毒软件误报** —— 单文件打包的程序内含 Python 运行时，容易被启发式引擎误判。若被拦截，请先核对校验值再决定是否信任。

```powershell
Get-FileHash .\FoxLink.exe -Algorithm SHA256
```

每个版本的 SHA-256 都写在对应的 Release 页面。

## 为什么用它

| | `telnet` / `nc` | FoxLink |
| --- | --- | --- |
| 交互对话 | telnet 可以，nc 不行 | ✅ 逐行发送，实时回显 |
| 十六进制视图 | 需另开抓包 | ✅ 一条 `/hex` 随时切换 |
| 行结束符控制 | ❌ | ✅ `lf` / `crlf` / `cr` / `none` |
| TLS + 自签证书 | 参数繁琐 | ✅ URL 自动识别，`--no-verify` 一行绕过 |
| 代理 | ❌ | ✅ `socks5://` / `http://` |
| 断线保活 | ❌ | ✅ 心跳 + 指数退避重连 |
| 报文留档 | 靠重定向 | ✅ `--log-file` 记录原始字节 |

## 快速开始

```powershell
# 连上就聊
.\FoxLink.exe 47.105.95.172:6000

# 连上就发，发完继续挂着
.\FoxLink.exe example.com:6000 --send "HELLO" --send "WORLD"

# TLS + 十六进制排障 + 报文留档
.\FoxLink.exe https://api.example.com --hex --log-file recv.log

# 管道一键巡检，收完回包自动退出
"PING" | .\FoxLink.exe 127.0.0.1:6000 --no-timestamp
```

## 目标地址怎么写

| 写法 | 解析结果 |
| --- | --- |
| `example.com` | 端口回落到 **6000** |
| `example.com:8080` | 指定端口 |
| `47.105.95.172:6000` | IPv4 + 端口 |
| `[::1]:6000` | IPv6 必须加方括号 |
| `https://api.example.com` | 端口 443，自动启用 TLS |
| `tls://host:9443` | 指定端口 + TLS |
| `wss://host` | 端口 443，按 TLS 处理 |

端口优先级：`-p` 参数 > 地址中的端口 > 协议默认（TLS 443 / 明文 80）> 内置 **6000**。

> ⚠️ **只写主机名时默认端口是 6000，不是 80 也不是 443。** 连 Web 服务请写明端口或直接用 URL。
>
> `wss://` 只做 TLS 加密，不会发送 WebSocket 握手头。要测真正的 WebSocket 服务请用专门客户端。

## 命令行参数

### 连接

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `target` | — | 目标地址，省略则运行时提示输入 |
| `-p`, `--port` | — | 端口，覆盖地址中的端口 |
| `--timeout` | `8.0` | 连接超时秒数 |
| `--bufsize` | `4096` | 单次接收字节数，大报文可调至 65536 |
| `--idle-timeout` | `0` | 连续多少秒无数据则断开，0 为禁用 |
| `--encoding` | `utf-8` | 文本编码，可设 `gbk` 等 |

### 加密与代理

| 参数 | 说明 |
| --- | --- |
| `-t`, `--tls` | 强制启用 TLS（URL 已能自动识别时不必再加） |
| `--no-verify` | 跳过证书校验，仅用于自签证书的内网调试 |
| `--proxy URL` | `socks5://127.0.0.1:1080` 或 `http://127.0.0.1:8080` |

### 发送

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--send TEXT` | — | 连上立即发送，可重复多次；末尾自动补行结束符 |
| `--send-file PATH` | — | 连上后原样发送整个文件（不补结束符） |
| `--eol` | `lf` | 行结束符：`lf` / `crlf` / `cr` / `none` |
| `--no-eol` | 关 | 不追加任何行结束符 |
| `--line-delay` | `0` | 交互模式每行发送后的间隔秒数 |

`--send` 支持转义：`\n` `\r` `\t` `\0` `\\` `\xNN`。例如 `--send "\x01\x03\x00\x00"`。

### 显示与输出

| 参数 | 说明 |
| --- | --- |
| `--hex` | 十六进制视图（会话中可用 `/hex` 切换） |
| `--no-highlight` | 关闭 JSON 自动格式化与着色 |
| `--no-timestamp` | 关闭时间戳前缀，输出原文 |
| `--log-file PATH` | 把收到的原始字节追加写入文件 |

### 容错与保活

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `--reconnect` | 关 | 断线自动重连 |
| `--reconnect-delay` | `1.0` | 首次重试等待秒数 |
| `--reconnect-delay-max` | `30.0` | 退避等待上限 |
| `--max-retries` | `0` | 总尝试次数上限，0 为无限 |
| `--heartbeat` | `0` | 心跳间隔秒数，0 为关闭 |
| `--heartbeat-payload` | `ping` | 心跳内容，发送时不带行结束符 |

退避序列为 1、2、4、8、16、30、30… 秒。`--max-retries 3` 表示总共尝试 3 次（首连 1 次 + 重试 2 次）。

### 其他

| 参数 | 说明 |
| --- | --- |
| `--prompt` | 自定义提示符，如 `--prompt ">> "` |
| `--no-exit` | 保留参数，当前版本不生效（用 `/send exit` 发送该词） |
| `-h`, `--help` | 查看全部参数 |

## 交互命令

提示符下以 `/` 开头的行不会发往服务器。

| 命令 | 作用 |
| --- | --- |
| `/help` | 打印内置帮助 |
| `/status` | 查看连接地址、在线状态、TLS、心跳 |
| `/hex [on\|off]` | 切换十六进制视图，不带参数则取反 |
| `/delay <毫秒>` | 设置每行发送间隔 |
| `/send <文本>` | 原样发送，不追加行结束符，支持转义 |
| `/reconnect` | 断开并立即重连 |
| `/quit` | 退出（也可用 `exit`、`quit`、`Ctrl+C`） |

连接中或等待重连时按 `ESC` 可取消。

## 典型场景

**调试自建行文本服务**

```powershell
.\FoxLink.exe 127.0.0.1:6000
.\FoxLink.exe 127.0.0.1:6000 --eol crlf    # 服务端要求 CRLF 时
```

**发送 JSON 请求** —— 报文复杂时用文件，避免命令行转义

```powershell
.\FoxLink.exe 127.0.0.1:9000 --send-file req.json --eol none
```

**自签证书内网服务**

```powershell
.\FoxLink.exe 10.0.0.8:8443 --tls --no-verify
```

**长连保活**

```powershell
.\FoxLink.exe 47.105.95.172:6000 --heartbeat 30 --reconnect
```

**十六进制排障**

```powershell
.\FoxLink.exe 10.1.1.9:6000 --hex --send "\x01\x03\x00\x00\x00\x02"
```

**慢速设备 / 限速发送**

```powershell
.\FoxLink.exe 10.1.1.9:6000 --line-delay 0.05
```

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| `连接失败: [WinError 10061]` | 端口未开放或服务未启动，先用 `Test-NetConnection host -Port 6000` 确认 |
| `连接失败: timed out` | 地址不可达或被防火墙丢包，加大 `--timeout` |
| `TLS 握手失败: CERTIFICATE_VERIFY_FAILED` | 自签证书或域名不匹配，内网可临时加 `--no-verify` |
| 中文乱码 | 编码不匹配，试 `--encoding gbk` |
| 回包延迟半秒才出现 | 报文无换行，等超时缓冲刷新，属正常行为 |
| JSON 没有被格式化 | 分片到达或内容不完整，只对整包格式化 |
| 输入 `exit` 想当报文发却退出了 | 改用 `/send exit` |
| 程序被 Defender 拦截 | 未签名二进制常见误报，核对 SHA-256 后加入信任 |

## 隐私说明

本程序不采集任何使用数据，不回传任何信息，只在用户指定的地址上建立一条连接。`--log-file` 的写入路径由用户指定，数据仅保存在本地。

出于商业考虑，本程序不公开源代码，仅提供编译产物。所有功能行为均通过本 README 明文说明，可自行通过抓包方式验证其网络行为。

## 许可

二进制可免费用于个人与商业场景。禁止逆向工程、反编译、未授权再分发及二次销售。完整条款见 [LICENSE](LICENSE)。

---

**版本** v4.2 · **构建** Python 3.13 / Nuitka / Windows x64 · **作者** Wulv
