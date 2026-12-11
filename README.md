<div align="center">

# 🔌 lsudp

### *"From the minds of IBM Bob & Daneyand..."*

**List every open UDP port on your machine — clean, fast, and pipe-friendly.**

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20BSD-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)
![POSIX](https://img.shields.io/badge/shell-POSIX%20sh-orange)

</div>

---

## ✨ What is lsudp?

`lsudp` is a tiny, fast, zero-dependency POSIX shell utility that answers the question:

> **"What UDP ports are open on this machine right now, and what process owns each one?"**

It lists every open UDP socket in a clean columnar table — sorted by port number, highlighted in yellow when connected to a terminal, and pipe-friendly when not. Filter by a specific port number to zero in on any service.

Note: UDP sockets do not have a LISTEN/ESTABLISHED state like TCP — all UDP entries show `-` in the STATE column. The `-l` flag is therefore not available for `lsudp`.

---

## ⚡ Quick Install

Copy `lsudp` to anywhere on your `$PATH`:

```sh
cp lsudp /usr/local/bin/lsudp
chmod +x /usr/local/bin/lsudp
```

Or grab it directly:

```sh
curl -fsSL https://raw.githubusercontent.com/007Style/lsudp/master/lsudp \
  -o /usr/local/bin/lsudp && chmod +x /usr/local/bin/lsudp
```

---

## 🛠️ Usage

```
lsudp [-h] [-p PORT] [-r]
```

| Flag | Description |
|---|---|
| `-h` | Show help and exit |
| `-p PORT` | Filter to a specific port number |
| `-r` | Resolve hostnames (default: numeric only) |

> **Why no `-l` flag?** UDP is connectionless — sockets don't have LISTEN or ESTABLISHED states. Every UDP socket is simply "open". The `-l` filter is not applicable.

---

## 📋 Examples

**List all open UDP ports:**
```sh
lsudp
```
```
PROTO  PORT   STATE  PID    PROCESS
udp    5353   -      789    mDNSResponder
udp    51820  -      1011   wireguard
udp    68     -      512    bootpd
```

**Check what is using mDNS (port 5353):**
```sh
lsudp -p 5353
```

**Count how many UDP ports are open:**
```sh
lsudp | tail -n +2 | wc -l
```

**Find DNS or mDNS activity:**
```sh
lsudp | grep -i dns
lsudp -p 53
lsudp -p 5353
```

**Pipe into other tools:**
```sh
lsudp | awk 'NR>1 {print $5}' | sort -u   # unique process names
lsudp | awk 'NR>1 {print $2}' | sort -n   # sorted port numbers
```

---

## 🔍 How It Works

```
lsudp
    │
    ├─ detect backend
    │   ├─ lsof   (macOS + most Linux)   ← preferred
    │   ├─ ss     (Linux iproute2)        ← fallback
    │   └─ netstat (universal fallback)   ← last resort
    │
    ├─ parse → proto | port | state | pid | process
    │
    ├─ filter to UDP only (STATE always "-")
    │
    ├─ apply filter (-p) if specified
    │
    ├─ sort by port number (ascending)
    │
    └─ render columnar table
           🟡 yellow = UDP
```

---

## 📦 Requirements

| Tool | Purpose | Available on |
|---|---|---|
| `sh` | POSIX shell | macOS, Linux, BSD, everywhere |
| `awk` | Parsing and filtering | POSIX standard |
| `sort` | Port-number ordering | POSIX standard |
| `lsof` | Socket enumeration (preferred) | macOS built-in; most Linux distros |
| `ss` | Socket enumeration (Linux fallback) | Linux iproute2 package |
| `netstat` | Socket enumeration (last resort) | macOS, Linux, BSD |

No package manager. No runtime. No compilation. Just copy and run.

---

## 🖥️ Platform Notes

| Platform | Backend used |
|---|---|
| macOS | `lsof` (always available) |
| Ubuntu / Debian / Fedora | `lsof` if installed, else `ss` |
| Alpine / minimal Linux | `ss` (iproute2) or `netstat` (net-tools) |
| BSD | `lsof` or `netstat` |

On Linux, process names require running as root (or with appropriate capabilities) when using `ss` or `netstat`. `lsof` can show processes owned by the current user without elevated privileges.

---

## 🧪 Testing

```sh
lsudp -h
lsudp
lsudp -p 5353
lsudp -p 53
lsudp -z 2>&1; echo "exit: $?"   # unknown flag → exit 1
lsudp | wc -l                     # count UDP ports
lsudp | awk 'NR>1 {print $5}' | sort -u   # unique UDP processes
```

---

## 📁 Project Structure

```
lsudp/
├── lsudp         ← the executable (single file, POSIX sh)
├── LICENSE       ← MIT
└── README.md     ← you are here
```

---

## 🔗 See Also

| Tool | What it does |
|---|---|
| [`lsports`](https://github.com/007Style/lsports) | List **all** open ports (TCP + UDP combined) |
| [`lstcp`](https://github.com/007Style/lstcp) | List open **TCP** ports only |
| [`lsme`](https://github.com/007Style/lsme) | List files owned by the current user |
| [`lsnotme`](https://github.com/007Style/lsnotme) | List files not owned by the current user |
| [`lsnew`](https://github.com/007Style/lsnew) | List files new or modified since last run |
| [`lsdup`](https://github.com/007Style/lsdup) | Find duplicate files and reclaim disk space |

---

## 📄 License

MIT © 2025 Daneyand. See [LICENSE](LICENSE).

---

<div align="center">

*From the minds of IBM Bob & Daneyand...*

</div>
