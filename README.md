# vps benchmark: Real Test Data from DediRock, Starting Under $9/Year

So you've got a shiny new VPS — or you're thinking about grabbing one — and the first thing you want to know is: *does it actually perform the way the spec sheet says it does?*

That's exactly what a VPS benchmark is for. And honestly, it's one of those things that sounds more intimidating than it really is. You paste one line into your terminal, wait about 20 minutes, and out comes a beautiful wall of numbers that tells you whether your host is the real deal or just selling you a fairy tale.

This piece is going to walk you through what VPS benchmarks actually measure, how to run them yourself, and — the fun part — real benchmark data from **DediRock**, a budget VPS host that's been turning heads in the LowEnd community with some genuinely absurd price-to-performance deals.

---

**What Does a VPS Benchmark Actually Test?**

When people talk about a VPS benchmark in the Linux world, they usually mean running a script like **YABS** (Yet Another Bench Script) or **nench**. These scripts automate three main tests:

- **CPU performance** — Geekbench 6 single-core and multi-core scores. Single-core score matters most for web apps, control panels, and anything that runs mostly sequentially. Multi-core score is what you want for compiling code or running parallel workloads.
- **Disk I/O** — Uses `fio` to test read/write speeds at different block sizes (4K, 64K, 512K, 1M). The 4K random read/write numbers matter most for databases and busy web servers; the large-block numbers are what you'd care about for media streaming or backups.
- **Network throughput** — Uses `iperf3` to test upload and download speeds to servers in multiple global locations. This tells you if you're actually getting that "1 Gbps port" or if it's just a marketing number.

The one-liner to run YABS is:

bash
curl -sL yabs.sh | bash


That's it. No root required. No packages to install. Just paste and wait.

---

**Why Run a VPS Benchmark Before Committing?**

Here's the thing: two VPS plans can look identical on paper — same vCPU count, same RAM, same SSD size — and perform completely differently in practice. Benchmarks expose:

- **CPU steal** (when your "dedicated" vCore is actually being shared with 40 other tenants)
- **Slow disk backends** (SATA-backed "SSD" that performs like it's running on a potato)
- **Throttled network ports** (that "1 Gbps" connection that maxes out at 100 Mbits/sec)

Running a benchmark right after provisioning is basically your due diligence. It takes 20 minutes and can save you months of frustration.

---

**DediRock VPS: Real Benchmark Data**

DediRock has been making noise on forums like LowEndBox and LowEndTalk for offering budget KVM VPS plans in Los Angeles and New York (Buffalo) at prices that frankly seem like a typo. Annual plans under $9? Yes, real.

But does the performance hold up? Let's look at actual YABS results from both locations.

**Los Angeles Node (Storage Promo — 1 vCore, 1.5 GB RAM, KVM)**

This YABS was run in December 2025 on a DediRock LA node (via ColoCrossing/RackNerd infrastructure) running Debian 13:


Basic System Information:
Processor  : QEMU Virtual CPU version 2.5+ @ 2793.378 MHz
CPU cores  : 1
RAM        : 1.4 GiB
Disk       : 24.5 GiB
VM Type    : KVM

fio Disk Speed Tests (Mixed R/W 50/50):
Block Size | 4k            | 64k
Read       | 22.87 MB/s    | 321.10 MB/s
Write      | 22.88 MB/s    | 322.79 MB/s
Total      | 45.75 MB/s    | 643.89 MB/s

Block Size | 512k          | 1m
Read       | 2.18 GB/s     | 3.32 GB/s
Write      | 2.29 GB/s     | 3.54 GB/s
Total      | 4.47 GB/s     | 6.87 GB/s

iperf3 Network Speed Tests:
Los Angeles, CA (Clouvider 10G) | Send: 899 Mbits/sec | Recv: 920 Mbits/sec | Ping: 0.544 ms
NYC, NY (Leaseweb 10G)         | Send: 477 Mbits/sec | Recv: 336 Mbits/sec | Ping: 69.3 ms
London, UK (Clouvider 10G)     | Send: 779 Mbits/sec | Recv: 419 Mbits/sec | Ping: 136 ms

Geekbench 6:
Single Core: 710
Multi Core:  786


The big-block disk numbers are genuinely impressive for this price tier — 6.87 GB/s on 1M sequential is something you'd expect from a more expensive tier. The local LA network performance (920 Mbits/sec receive) is basically hitting the port limit. The Geekbench 6 single-core score of 710 is solid — enough for a personal site, a VPN, or a small bot.

The 4K random IOPS (about 5.7K read/write) are more modest — fine for simple workloads, not what you'd pick for a high-traffic database.

---

**New York (Buffalo) Node (2 vCores, 3 GB RAM, KVM)**

This YABS ran on a Rocky Linux 9 node in Buffalo, NY, powered by an Intel Xeon E5-2697 v2:


CPU Model  : Intel Xeon E5-2697 v2 @ 2.70GHz
CPU cores  : 2
AES-NI     : Enabled
VM-x       : Enabled

fio Disk Speed Tests (Mixed R/W 50/50):
Block Size | 4k              | 64k
Read       | 65.7 MB/s       | 257.2 MB/s
Write      | 65.8 MB/s       | 258.5 MB/s

Block Size | 512k            | 1m
Read       | 398.1 MB/s      | 424.2 MB/s
Write      | 419.3 MB/s      | 452.5 MB/s

iperf3 Network Speed Tests:
NYC, NY (Leaseweb 10G)         | Send: 836 Mbits/sec | Recv: 843 Mbits/sec | Ping: 9.97 ms
Los Angeles, CA (Clouvider 10G)| Send: 795 Mbits/sec | Recv: 281 Mbits/sec | Ping: 64.7 ms
Amsterdam, NL (Eranium 100G)   | Send: 791 Mbits/sec | Recv: 707 Mbits/sec | Ping: 103 ms

Geekbench 6:
Single Core: 547
Multi Core:  989


The NY node shows a higher multi-core score (989) which makes sense with 2 cores in play — useful if you're running something that can scale across threads. The 4K disk IOPS here (16K+) are significantly better than the LA promo node, which is the node architecture difference showing up. Network to NYC is sub-10ms — genuinely fast for East Coast workloads.

---

**DediRock Plans & Pricing Breakdown**

Here's a real comparison of DediRock's current lineup, covering both standard monthly plans and their promo annual deals:

| Plan | RAM | vCPUs | Storage | Bandwidth | Price | Order |
| --- | --- | --- | --- | --- | --- | --- |
| **LA KVM Starter** | 1 GB | 1 vCore | 20 GB SSD | 750 GB | ~$7.99/mo | [ Order Now](https://bit.ly/DediRock) |
| **LA KVM Essentials** | 2 GB | 2 vCores | 40 GB SSD | 1 TB | ~$9.99/mo | [ Order Now](https://bit.ly/DediRock) |
| **LA KVM Plus** | 4 GB | 4 vCores | 100 GB SSD | 2 TB | ~$17.99/mo | [ Order Now](https://bit.ly/DediRock) |
| **NY KVM Starter** | 1 GB | 1 vCore | 20 GB SSD | 750 GB | ~$7.99/mo | [ Order Now](https://bit.ly/DediRock) |
| **NY KVM Essentials** | 2 GB | 2 vCores | 40 GB SSD | 1 TB | ~$9.99/mo | [ Order Now](https://bit.ly/DediRock) |
| **NY KVM Plus** | 4 GB | 4 vCores | 100 GB SSD | 2 TB | ~$17.99/mo | [ Order Now](https://bit.ly/DediRock) |
| **Promo VPS NY** | 1 GB | 1 vCore | — | — | **from $8.88/yr** | [ Grab Annual Deal](https://bit.ly/DediRock) |
| **Promo Performance NY** | — | — | — | — | **from $24.88/yr** | [ Grab Annual Deal](https://bit.ly/DediRock) |
| **Promo Storage NY** | — | — | HDD | — | **from $12.88/yr** | [ Grab Annual Deal](https://bit.ly/DediRock) |
| **Storage Starter** | 512 MB | 1 vCore | 256 GB | 1 TB | ~$3.99/mo | [ Order Now](https://bit.ly/DediRock) |
| **Storage Essentials** | 1 GB | 1 vCore | 1 TB | 2 TB | ~$5.99/mo | [ Order Now](https://bit.ly/DediRock) |
| **Storage Plus** | 2 GB | 1 vCore | 2 TB | 4 TB | ~$12.99/mo | [ Order Now](https://bit.ly/DediRock) |

> **Active promo code**: Use **`15OFFDEDI`** for **15% off for life** on all dedicated server plans.

The annual promo plans are the real headline here. Getting a functional KVM VPS with IPv4 for under $9 a year works out to less than a cup of coffee a month. The benchmark data above confirms it's not just smoke and mirrors — you're getting actual, measurable compute.

👉 [See All Current DediRock Deals](https://bit.ly/DediRock)

---

**What Are People Actually Using These For?**

Based on real user threads on LowEndTalk and LowEndBox, DediRock's budget tier shows up most often for:

- **IRC bouncers and small bots** — the 1 vCore / 1–2 GB RAM tier is more than enough
- **Personal VPNs** (WireGuard or OpenVPN on a $7/year box is a no-brainer)
- **Offsite backup targets** — especially the Storage VPS lineup, which maxes out at 2 TB for under $13/month
- **Development and testing sandboxes** — spin up, break things, rebuild, no guilt
- **Self-hosted Nextcloud** — the Storage Plus plan was specifically mentioned as a good Nextcloud starting point

One user on LowEndTalk summed it up well: *"$7 a year for 1vCPU/2GB RAM/30GB SSD/2TB Bandwidth. That's 58 cents a month for a server that actually works."*

---

**The Honest Take on DediRock's Performance**

The VPS benchmark numbers tell you what the hardware can do. But they don't tell you about the operator. So here's the balanced view.

**What works well:**
- The LA benchmark shows genuinely fast large-block disk I/O (6.87 GB/s sequential) and near-line-rate local network throughput (~920 Mbits/sec)
- The NY node has solid 4K IOPS (16K+) and excellent NYC network latency (under 10ms to NYC peers)
- Geekbench 6 single-core scores of 547–710 are reasonable for the Intel Xeon generation being offered
- Support (via Danny, the CEO) responds directly and personally on Trustpilot — rare for a budget host

**What to watch for:**
- There was a RAID card failure in early 2026 on a storage node that caused data loss — DediRock migrated affected users, but it's a reminder: **always keep your own backups, especially on budget storage VPS**
- Some users reported dashboard/panel quirks during high-signup periods (Black Friday surge)
- Currently only two US locations: Los Angeles and Buffalo/New York

The Trustpilot ratings lean positive, with multiple users specifically calling out value and responsive support. The negative reviews cluster around the Black Friday 2025 surge period, where growing pains were evident — and the CEO directly acknowledged and addressed them.

---

**How to Run Your Own VPS Benchmark on DediRock**

Once you've provisioned your DediRock VPS, SSH in and run:

bash
curl -sL yabs.sh | bash


If you want to skip the Geekbench download (useful if you're on a very slow connection or tiny disk):

bash
curl -sL yabs.sh | bash -s -- -g


The full test takes roughly 20 minutes. When it's done, you'll have your own disk, network, and CPU numbers to compare against the data shown above. You can also submit your results to [vpsbenchmarks.com](https://www.vpsbenchmarks.com) to see how your node stacks up against others in the same provider fleet — which is a great way to spot if you landed on a good node or a busy one.

---

**Who Should Pick Up a DediRock Plan?**

DediRock makes the most sense if:

- You want a real KVM VPS with IPv4 for under $10/year and don't need SLA-grade guarantees
- You're a developer who wants a cheap sandbox that can handle light web traffic
- You need an affordable storage box for Nextcloud, Plex metadata, or offsite backups
- You're in the US East or West Coast and want low-latency routing to major US endpoints

It's probably not the right call if you're running production e-commerce, need guaranteed uptime SLAs, or require global multi-region deployment. For that, you'd step up to managed cloud tiers.

But for the "58 cents a month" crowd? The benchmark data says yes.

👉 [Check DediRock's Latest Deals & Promo Plans](https://bit.ly/DediRock)
