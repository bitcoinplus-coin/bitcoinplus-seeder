![Bitcoin Plus DNS seeder for the XBC network](assets/bitcoin-plus-desktop-wallet-staking-xbc-app-banner.png)

# Bitcoin Plus DNS Seeder

This repository holds the DNS seeder crawler for the Bitcoin Plus network. The downloads below are the companion Bitcoin Plus desktop app.

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


> A DNS seeder answers the first question a wallet asks: which XBC nodes are online right now?

## What this repository does

The DNS seeder crawler for Bitcoin Plus keeps a live list of reachable XBC nodes and serves it to wallets that ask for peers. A new desktop wallet starts without any peer addresses, so it asks a seed hostname for a few nodes. That hostname is backed by this crawler. The program revisits the known nodes on a schedule, opens a short protocol conversation with each one, tests whether it answers and records the result.

Nodes that pass the check stay in the answer list. Nodes that fail are removed from the answers and marked as failing, so wallets do not waste time on them. The crawler keeps statistics for every node over four windows: 2 hours, 8 hours, 1 day and 1 week. Those windows show the difference between a node that was reachable a moment ago and a node that has answered for a whole week, and the seeder can prefer the steady ones.

The crawler is written in C++ with memory use and speed in mind. It runs many crawlers in parallel, 24 threads by default, so one full pass over the node list finishes in a short time even when the list is large. The node database and the statistics survive between runs, which lets each new pass build on what the previous pass learned.

## Who uses it

Node operators run this crawler when they want to offer a seed hostname to the network or check which XBC nodes are reachable from their own location. Wallet users benefit from it indirectly: a healthy seeder means a fresh install finds peers soon after it starts, and a syncing wallet keeps a steady supply of nodes to try.

Developers use the statistics to study the network: how many nodes stay online for days, how quickly new nodes appear and how availability changes around releases. Anyone who wants to understand how a proof-of-stake coin finds its peers can read the source files in this repository; the accompanying <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md">node and DNS seeder guide</a> explains the same process from the wallet side.

## Setup

The crawler builds from the source files in this repository as a command-line program. You need a C++ compiler and a build environment that can compile the sources, a machine that stays online if you plan to answer DNS queries, and a hostname to point at it.

1. Get the source code from the default branch of this repository.
2. Read main.cpp for the startup sequence and the thread count, and dns.c for the DNS side of the crawler.
3. Build the program from the C++ sources and the C header files with your system compiler.
4. Run the program on a host with a stable network connection and let the first crawl finish.
5. If you run a public seeder, point a DNS hostname at the host and hand that hostname to wallets as a seed.
6. Read the node counts and the statistics windows to confirm that the crawl is healthy.

The daemon, the command-line client and the desktop wallet that use this network come from the companion <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet">Bitcoin Plus desktop wallet repository</a>, and the install section above covers that app.

## Contents

| Path | Purpose |
| --- | --- |
| `dns.c` | DNS handling for the crawler and the answers it serves |
| `dns.h` | Header for the DNS handling |
| `db.cpp` | Node database that stores known nodes and their statistics |
| `main.cpp` | Startup, the crawler loop and the thread pool (24 threads by default) |
| `protocol.cpp` | Network protocol conversation used to test each node |
| `bitcoin.cpp` | Bitcoin-family network parameters used by the crawler |
| `combine.pl` | Perl helper for combining crawler data files |

The statistics cover the 2 hour, 8 hour, 1 day and 1 week windows described above. Nodes that fail the availability check are banned from future answers, and the crawler keeps memory use low by storing only the fields it needs for each node.

## Documentation and license

The seeder is the peer discovery tool of the same account that publishes the Bitcoin Plus desktop wallet. For the wallet side of peer discovery, read the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-node-seeder.md">node and DNS seeder guide</a>; for wallet sync problems, read the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-sync.md">wallet sync troubleshooting guide</a>. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md">project status guide</a> covers the active release cycle and the rest of the source code.

The source is open under the MIT license, the same license as the Bitcoin Plus desktop wallet. The download table at the top of this page installs the companion desktop app; the seeder source stays in this repository.
