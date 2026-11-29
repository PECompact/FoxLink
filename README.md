# 🦊 FoxLink

<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-README-1f6feb?style=for-the-badge"></a>
  <a href="README.zh-CN.md"><img alt="简体中文" src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-README-d73a49?style=for-the-badge"></a>
</p>


**A configurable TCP / TLS text client for Windows x64** — debug raw connections like a chat.

`nc` connects but won't talk. `telnet` talks but hides the bytes. FoxLink does both in one executable: connect, send line by line, and switch to hex view at any moment to see every byte on the wire.

> Swift as the Snow Fox, Pure as the Frost.

## Download & Run

Grab `FoxLink-windows-x64.exe` from [Releases](../../releases). No Python, no dependencies, single file.

```powershell
.\FoxLink.exe 47.105.95.172:6000
```

Start it with no arguments (double-click) and you get the banner, then a prompt for the target address.

### Two notices on first run

1. **SmartScreen** — the binary is not code-signed, so Windows may show "Windows protected your PC". Click *More info* → *Run anyway*.
2. **Antivirus false positives** — single-file builds embed a Python runtime and are often flagged by heuristics. Verify the checksum before trusting it.

```powershell
Get-FileHash .\FoxLink.exe -Algorithm SHA256
```

Every release page lists the SHA-256 for that build.

## Why FoxLink

|                             | `telnet` / `nc`          | FoxLink                                        |
| --------------------------- | ------------------------ | ---------------------------------------------- |
| Interactive dialog          | telnet yes, nc no        | ✅ line-by-line send, live echo                 |
| Hex view                    | needs a separate sniffer | ✅ toggle with a single `/hex`                  |
| Line-ending control         | ❌                        | ✅ `lf` / `crlf` / `cr` / `none`                |
| TLS + self-signed certs     | tedious flags            | ✅ auto-detected from URL, `--no-verify` bypass |
| Proxy                       | ❌                        | ✅ `socks5://` / `http://`                      |
| Keep-alive after disconnect | ❌                        | ✅ heartbeat + exponential-backoff reconnect    |
| Raw capture                 | shell redirection hacks  | ✅ `--log-file` writes raw bytes                |

## Quick start

```powershell
# Connect and talk
.\FoxLink.exe 47.105.95.172:6000

# Send on connect, then stay attached
.\FoxLink.exe example.com:6000 --send "HELLO" --send "WORLD"

# TLS + hex debugging + raw capture
.\FoxLink.exe https://api.example.com --hex --log-file recv.log

# One-shot pipeline probe, exits when the peer closes
"PING" | .\FoxLink.exe 127.0.0.1:6000 --no-timestamp
```

## Target syntax

| Form                      | Result                      |
| ------------------------- | --------------------------- |
| `example.com`             | port falls back to **6000** |
| `example.com:8080`        | explicit port               |
| `47.105.95.172:6000`      | IPv4 + port                 |
| `[::1]:6000`              | IPv6 must be bracketed      |
| `https://api.example.com` | port 443, TLS enabled       |
| `tls://host:9443`         | explicit port + TLS         |
| `wss://host`              | port 443, treated as TLS    |

Port precedence: `-p` flag > port in the address > protocol default (443 for TLS, 80 for plain) > built-in **6000**.

> ⚠️ **A bare hostname connects to port 6000, not 80 or 443.** Specify the port or use a URL when targeting web services.
>
> `wss://` only enables TLS — no WebSocket handshake is sent. Use a dedicated WS client for real WebSocket servers.

## CLI reference

### Connection

| Flag             | Default | Description                                       |
| ---------------- | ------- | ------------------------------------------------- |
| `target`         | —       | Target address; omitted means prompt at runtime   |
| `-p`, `--port`   | —       | Port, overrides the one in the address            |
| `--timeout`      | `8.0`   | Connect timeout in seconds                        |
| `--bufsize`      | `4096`  | Bytes per `recv`; raise to 65536 for large frames |
| `--idle-timeout` | `0`     | Disconnect after N seconds of silence; 0 disables |
| `--encoding`     | `utf-8` | Text encoding, e.g. `gbk`                         |

### Encryption & proxy

| Flag          | Description                                                  |
| ------------- | ------------------------------------------------------------ |
| `-t`, `--tls` | Force TLS (not needed when the URL already implies it)       |
| `--no-verify` | Skip certificate checks; for self-signed intranet hosts only |
| `--proxy URL` | `socks5://127.0.0.1:1080` or `http://127.0.0.1:8080`         |

### Sending

| Flag               | Default | Description                                           |
| ------------------ | ------- | ----------------------------------------------------- |
| `--send TEXT`      | —       | Send immediately on connect; repeatable; EOL appended |
| `--send-file PATH` | —       | Send the whole file verbatim, no EOL appended         |
| `--eol`            | `lf`    | Line ending: `lf` / `crlf` / `cr` / `none`            |
| `--no-eol`         | off     | Append nothing                                        |
| `--line-delay`     | `0`     | Seconds to pause after each interactive line          |

`--send` accepts escapes: `\n` `\r` `\t` `\0` `\\` `\xNN`. Example: `--send "\x01\x03\x00\x00"`.

### Display & output

| Flag              | Description                              |
| ----------------- | ---------------------------------------- |
| `--hex`           | Hex view (toggle in-session with `/hex`) |
| `--no-highlight`  | Disable JSON pretty-print and coloring   |
| `--no-timestamp`  | Drop the time prefix, print raw          |
| `--log-file PATH` | Append received raw bytes to a file      |

### Resilience

| Flag                    | Default | Description                               |
| ----------------------- | ------- | ----------------------------------------- |
| `--reconnect`           | off     | Reconnect automatically after disconnects |
| `--reconnect-delay`     | `1.0`   | First retry delay in seconds              |
| `--reconnect-delay-max` | `30.0`  | Backoff ceiling                           |
| `--max-retries`         | `0`     | Total attempts; 0 means unlimited         |
| `--heartbeat`           | `0`     | Heartbeat interval in seconds; 0 disables |
| `--heartbeat-payload`   | `ping`  | Heartbeat payload, sent without EOL       |

Backoff sequence: 1, 2, 4, 8, 16, 30, 30… seconds. `--max-retries 3` means three attempts total (initial + two retries).

### Misc

| Flag           | Description                                                |
| -------------- | ---------------------------------------------------------- |
| `--prompt`     | Custom prompt, e.g. `--prompt ">> "`                       |
| `--no-exit`    | Reserved; not effective in this version (use `/send exit`) |
| `-h`, `--help` | Show all flags                                             |

## Interactive commands

Lines starting with `/` are handled locally and never sent to the peer.

| Command          | Effect                                   |
| ---------------- | ---------------------------------------- |
| `/help`          | Print the built-in help                  |
| `/status`        | Show address, state, TLS, heartbeat      |
| `/hex [on\|off]` | Toggle hex view; no argument flips it    |
| `/delay <ms>`    | Set the per-line send delay              |
| `/send <text>`   | Send verbatim, no EOL, escapes supported |
| `/reconnect`     | Drop and reconnect immediately           |
| `/quit`          | Exit (also `exit`, `quit`, `Ctrl+C`)     |

Press `ESC` while connecting or waiting to retry, to cancel the attempt.

## Recipes

**Debug a line-oriented service**

```powershell
.\FoxLink.exe 127.0.0.1:6000
.\FoxLink.exe 127.0.0.1:6000 --eol crlf    # if the server expects CRLF
```

**Send a JSON request** — use a file and skip the quoting nightmare

```powershell
.\FoxLink.exe 127.0.0.1:9000 --send-file req.json --eol none
```

**Self-signed intranet endpoint**

```powershell
.\FoxLink.exe 10.0.0.8:8443 --tls --no-verify
```

**Long-lived session**

```powershell
.\FoxLink.exe 47.105.95.172:6000 --heartbeat 30 --reconnect
```

**Hex-level protocol triage**

```powershell
.\FoxLink.exe 10.1.1.9:6000 --hex --send "\x01\x03\x00\x00\x00\x02"
```

**Slow devices / rate-limited sends**

```powershell
.\FoxLink.exe 10.1.1.9:6000 --line-delay 0.05
```

## FAQ

| Symptom                                           | Cause and fix                                                |
| ------------------------------------------------- | ------------------------------------------------------------ |
| `Connection failed: [WinError 10061]`             | Port closed or service down; check with `Test-NetConnection host -Port 6000` |
| `Connection failed: timed out`                    | Host unreachable or packets dropped; raise `--timeout`       |
| `TLS handshake failed: CERTIFICATE_VERIFY_FAILED` | Self-signed or hostname mismatch; add `--no-verify` for intranet use |
| Garbled CJK text                                  | Encoding mismatch; try `--encoding gbk`                      |
| Replies appear half a second late                 | Payload has no newline; output is line-buffered and flushed on receive timeout. Expected behavior |
| JSON is not pretty-printed                        | Frame arrived fragmented or incomplete; only whole payloads are formatted |
| Typing `exit` quits instead of sending            | Use `/send exit`                                             |
| Blocked by Defender                               | Unsigned single-file binary; verify SHA-256, then allowlist  |

## Privacy

This program collects no telemetry and sends nothing back. It opens exactly one connection, to the address you specify. `--log-file` writes to a path you choose, and stays local.

The source is not published, for commercial reasons. Every behavior is documented here in plain text, and the network traffic is straightforward to verify with any packet capture tool.

## License

The binary is free to use, for personal and commercial purposes. Reverse engineering, decompilation, unauthorized redistribution and resale are prohibited. See [LICENSE](LICENSE) for the full terms.

---

**Version** v4.2 · Built with Python 3.13 / Nuitka / Windows x64 · **Author** Wulv
