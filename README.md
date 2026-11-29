# 🦊 FoxLink

**可配置的 TCP / TLS 命令行文本客户端** —— 像聊天一样调试裸连接。

> Swift as the Snow Fox, Pure as the Frost.

`nc` 能连但不会对话，`telnet` 会对话但看不清字节。FoxLink 把两件事合成一个单文件：连上去，逐行收发，随时切到十六进制看清每一个字节。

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
| 依赖 | — | 无（纯 Python 标准库） |

## 快速开始

```bash
# 连上就聊
python FoxLink.py 47.105.95.172:6000

# 连上就发，发完继续挂着
python FoxLink.py example.com:6000 --send "HELLO" --send "WORLD"

# TLS + 十六进制排障 + 报文留档
python FoxLink.py https://api.example.com --hex --log-file recv.log

# 管道一键巡检
echo "PING" | python FoxLink.py 127.0.0.1:6000 --no-timestamp
```

只依赖 Python 3.6+，无需 `pip install`。完整参数、交互命令与排障手册见 [FoxLink 使用说明](FoxLink%20使用说明.md)。
