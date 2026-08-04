<div align="center">

<img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=22&duration=3200&pause=900&color=00ADD8&center=true&vCenter=true&width=560&lines=spec+first%2C+code+second;technology+exists+for+all;following+the+tethics+code+of+conduct;hehe" alt="typing" />

</div>

---

### <img src="https://api.iconify.design/lucide/terminal.svg?color=%2300ADD8&width=21" width="21" alt="" /> whoami

```go
type Dev struct {
	Name  string
	Based string
	Now   string
	Loves []string
}

var me = Dev{
	Name:  "Shreyash Neeraj",
	Based: "Bhopal, India",
	Now:   "teaching one QUIC connection to carry six things at once",
	Loves: []string{
		"wire formats + protocol design",
		"QUIC · TCP · NAT traversal",
		"kernel I/O (pwrite, writev)",
		"distributed systems",
	},
}
```

---

### <img src="https://api.iconify.design/lucide/hammer.svg?color=%2300ADD8&width=21" width="21" alt="" /> OpenAir

**[OpenAir](https://github.com/shreyashsri79/OpenAir)** is a device continuity platform in Go. Files, clipboard, notifications, remote filesystem, screen mirror and remote input, all riding **one QUIC connection per peer**. Linux, Windows, macOS, Android.

No cloud in the data path. No CA. Ed25519 device keys pinning TLS 1.3 directly, pairing confirmed by six digits both humans compare, and no skip-verification flag anywhere in the protocol. A machine in the middle can relay the exchange; it cannot make both screens agree.

Trust has two levels and they are not the same thing. **Trusted** moves files. **Owned** reads your filesystem, drives your keyboard and watches your screen, so it needs a second keypair sealed under a passphrase, unsealed into `mlock`ed pages for a six hour window, scoped to exactly one device, zeroed when the session ends.

Sessions open on a self hosted relay in about 1 RTT while a LAN dial and a STUN hole punch race in the background. The custom `net.PacketConn` keys peers by DeviceID instead of `ip:port`, so winning that race is one map write. QUIC upstairs never notices, resets no streams, restarts no transfer.

Runs on a vendored `quic-go` fork carrying **BBRv1** and a Windows USO send path, because the upstream defaults were not going to do it.

I wrote a **1,255 line normative wire spec**, a threat model, and a decision log that is append only and numbered to D-86, before writing the implementation. Superseded entries stay in the file. Yes, really.

---

### <img src="https://api.iconify.design/lucide/binary.svg?color=%2300ADD8&width=21" width="21" alt="" /> the frame that does all the work

```
 chunk frame, 12 bytes, then payload
 ┌───────────────────────────┬─────────────┐
 │        offset u64         │  size u32   │
 └───────────────────────────┴─────────────┘
   ↳ receiver WriteAt()s straight to disk
   ↳ chunks may land in ANY order, that's the point
   ↳ per-chunk SHA-256, resume from verified set
```

---

### <img src="https://api.iconify.design/lucide/receipt-text.svg?color=%2300ADD8&width=21" width="21" alt="" /> OABLT, and the 10x

**[OABLT](https://github.com/shreyashsri79/oablt)** came first: bulk local transfer over parallel TCP, Android to laptop, no router in the middle if you don't want one. It worked, and it ran at a deeply embarrassing 15 Mb/s.

I found six structural bugs by reading the byte path end to end. No profiler, none needed, all six are visible in the source:

```
receiver (Go)                     sender (Android)
 1  mutex around every WriteAt     4  one FileChannel shared by all workers
 2  4 KB bufio read buffer         5  header + payload as two write() calls
 3  two binary.Read per header     6  fresh allocation every chunk
```

Killing the mutex mattered most. `pwrite(2)` is already POSIX safe for concurrent positional writes, so that lock had been quietly serialising every parallel worker for the entire transfer. Second was the buffer: 4 KB to 8 MB, a 2000x bump that ended a syscall storm on every 12 byte header read.

| build | link | throughput | vs baseline |
| :-- | :-- | --: | --: |
| original | 5 GHz WiFi | 15 Mb/s | baseline |
| all six fixes | 5 GHz WiFi | **148 Mb/s** | 10x |
| all six fixes | direct hotspot | **477 Mb/s** | 31x |

Same hardware, same file. The hotspot row is the fixed build on a link with no router in the path, so treat 31x as what the ceiling looks like once the software stops being the bottleneck, not as a third fix.

Then I got curious about how far parallelism actually goes, and ran it under `tc netem` at 180 ms ± 60 ms delay with 8% loss:

```
 workers                                     Mb/s
   1  ██████████████                          85
   2  ████████████████████                   122
   3  ████████████████████████               146
   4  ██████████████████████████             158
   6  █████████████████████████████          174
  10  ████████████████████████████████       192   ← peak, 211 best run
  16  █████████████████████████              151
  20  ████████████████████████               148
  34  ██████████████████████                 130
  50  ████████████████                        98
```

More connections help because CUBIC backs off per connection, so one loss no longer stalls everything. Then it stops helping: past 10, coroutine churn, page cache pressure from concurrent `WriteAt`, and SYN handshakes on a 180 ms RTT eat the gain. Optimal worker count tracks RTT and loss, not your core count. The hardcoded default of 4 is fine on a clean LAN and leaves ~35 Mb/s on the table anywhere worse.

Full writeup: **[PERFORMANCE.md](https://github.com/shreyashsri79/oablt/blob/main/PERFORMANCE.md)**

---

### <img src="https://api.iconify.design/lucide/flask-conical.svg?color=%2300ADD8&width=21" width="21" alt="" /> elsewhere

**FOSSEE, IIT Bombay** (Summer Fellowship 2026): dragged eSim on Cloud's schematic editor off the unmaintained mxGraph engine onto a custom React + SVG canvas, without breaking the legacy XML save format or the API contracts of 25 downstream modules. Also swapped its netlist generation for a coordinate keyed DSU connectivity compiler, shipped a Verilog/SystemVerilog/VHDL simulation service on Django + Celery, and led a production PostgreSQL 13 to 18 upgrade that would have quietly eaten the data if nobody had read the release notes about `PGDATA` relocation.

**ShopCardd** (SDE intern, 2025): Node.js microservices with hand rolled Postgres and Redis pooling, holding 2,000+ req/s at peak.

---

### <img src="https://api.iconify.design/lucide/layers.svg?color=%2300ADD8&width=21" width="21" alt="" /> stack

```
Go · Kotlin · TypeScript · Python · Java · SQL
quic-go · TCP/UDP sockets · mDNS · STUN · pwrite · writev · goroutines
Gin · Django · Celery · Express · Next.js · Jetpack Compose · React Native
PostgreSQL · Redis · MongoDB · MySQL · Docker
```

---

### <img src="https://api.iconify.design/lucide/mail.svg?color=%2300ADD8&width=21" width="21" alt="" /> find me

<a href="mailto:shreyashn.dev@gmail.com"><img src="https://img.shields.io/static/v1?message=Gmail&logo=gmail&label=&color=D14836&logoColor=white&style=for-the-badge" height="32" alt="gmail" /></a>
<a href="https://portfolio-tech-nu.vercel.app/"><img src="https://img.shields.io/static/v1?message=Portfolio&logo=linktree&label=&color=39E09B&logoColor=white&style=for-the-badge" height="32" alt="portfolio" /></a>
<a href="https://linkedin.com/in/shreyashneeraj"><img src="https://img.shields.io/static/v1?message=LinkedIn&logo=linkedin&label=&color=0A66C2&logoColor=white&style=for-the-badge" height="32" alt="linkedin" /></a>

---

<div align="center">

**because technology should not just exist for those who could afford it**

</div>

---

<img src = "https://i.pinimg.com/originals/d2/6c/c7/d26cc781b9f4a5a1b1a66bfe71fd4cd0.gif">


<br clear="both">
