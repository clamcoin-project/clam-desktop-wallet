![Clam Coin Wallet download guide](assets/clam-coin-wallet-download-app-banner.png)

# Clam Coin Wallet: Desktop Wallet for the CLAM Network

Hold, stake and claim CLAM with keys that stay on your computer.

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) | `4acaafae24f9490b501520422654b6e42acef343416e2f4d6ebf5912ab0674bf` |
| [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) | `c49b90f8ee70c4cb60fdb4bb78451dd8ef9d13ec16b79042c32626ac16bacc9b` |
| [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) | `a8ece8fba87df128f37b4bc8078588ecfcff84de5338d06826838318f547497a` |
<!-- SHA256-END -->


> The wallet is the file on your disk: wallet.dat in the data directory holds every key and every imported address.

## What Clam Coin Wallet does?

Clam Coin Wallet is a desktop program for the CLAM proof-of-stake network on Windows, macOS and Linux. It stores your keys in wallet.dat inside its data directory, builds and signs transactions on your computer and shows the balance that the chain on your disk supports. There is no account to create and no web wallet to open, and no page here asks for a sign-in, a private key or a seed phrase.

The client also takes part in staking. Roughly once a minute the network selects one running, unlocked client to confirm the pending transactions, and that client receives 1 CLAM. A wallet that is locked, closed or offline is never selected, so staking starts with a synced chain and an unlocked wallet.

A fresh install replays every block since 2014, which is why the first sync takes days rather than minutes. A file named bootstrap.dat in the data directory loads most of the history from disk, and peer lines in clam.conf close the remaining gap. The console exposes the commands this wallet family uses, including importprivkey for a single key, importwalletdump for an exported wallet file, and the staking state the client reports about itself.

## Tasks the wallet covers

### Claim CLAMs from a 2014 key

The 2014 distribution was never closed, so an address that held a balance at the snapshot blocks still has claimable coins. Follow the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> to export the key, sync the wallet and import it locally.

### Stake CLAM from your own computer

Staking needs a running client and an unlocked wallet, and there are no pools or masternodes. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-unlock-to-stake.md">Clam Coin Wallet unlock for staking steps</a> show the sequence and the choice unlocking makes.

### Import one key or a whole wallet file

A single key from another Bitcoin-family wallet goes in through importprivkey, and an exported file goes in through importwalletdump. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> covers both paths and the copy to take first.

### Get the chain syncing

Watch the block height to tell work from a stall, then add a bootstrap file and reachable peers. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">Clam Coin Wallet first sync guide</a> explains the waiting time and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-bootstrap-dat.md">bootstrap.dat guide</a> covers the exact file name.

### Protect and restore the wallet file

The backup is a copy of wallet.dat, and the restore is that copy placed back in the data directory. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> show how to make it, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> lists the requests to refuse.

### Clear the common errors

A dump file error is a write failure, not a lost coin, and a frozen block count is usually peers or orphans. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">Clam Coin Wallet dump file error fix</a> and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> take each fault in order.

## Common problems and quick fixes

A block count that does not move after launch is usually a peer problem. Check the connection count first and follow the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> when it reads zero.

A client with peers and a frozen height matches the orphan block stall. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-orphan-block-stall.md">Clam Coin Wallet orphan block stall fix</a> explains the restart routine that users reported as the workaround.

An import that ends with a message about a wallet dump file points at the folder, the disk or security software. Fix the write problem and repeat the import with the original wallet.dat untouched, as the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">Clam Coin Wallet dump file error fix</a> sets out.

Coins that never arrive from an old key have six usual causes. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-shows-zero.md">CLAM import shows zero balance checks</a> test them from cheapest to check to the answer nobody can change.

## Questions people ask

### Does the wallet need an account or a sign-in?

No. Clam Coin Wallet keeps its keys in wallet.dat on your computer and has no hosted version. No page of this project asks for a sign-in, a private key or a seed phrase.

### Can I restore Clam Coin Wallet from a seed phrase?

No. This client stores keys in a file, so the backup is a copy of wallet.dat. A twelve-word phrase belongs to a different wallet, as the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md">Clam Coin Wallet seed phrase explained</a> page notes.

### What does 0 connections mean?

The client found no peer to talk to, so no blocks arrive. Your keys and coins stay in the wallet file, and the connection guide in this README adds a peer through clam.conf.

### Why does staking pay nothing?

A locked, closed or unsynced wallet is never selected, and coins need confirmations first. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-not-staking.md">Clam Coin Wallet not staking causes</a> page lists the four conditions in order.

## How to install Clam Coin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe">clam-coin-wallet-v2.1.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `4acaafae24f9490b501520422654b6e42acef343416e2f4d6ebf5912ab0674bf`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg">clam-coin-wallet-v2.1.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `c49b90f8ee70c4cb60fdb4bb78451dd8ef9d13ec16b79042c32626ac16bacc9b`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip && unzip -o app.zip && chmod +x clam-coin-wallet && ./clam-coin-wallet
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip">clam-coin-wallet-v2.1.1-linux.zip</a>.
2. Extract the archive.
3. Run `clam-coin-wallet`.

Check the download: run the command below and compare the result with `a8ece8fba87df128f37b4bc8078588ecfcff84de5338d06826838318f547497a`.

```bash
sha256sum app.zip
```


## About and license

Clam Coin Wallet is developed under the clamcoin-project account on GitHub. The release page of this repository publishes the Windows, macOS and Linux files with their SHA-256 values, and the guide hubs listed in the profile point to the how-to articles for setup, claiming and staking. The source code is open source under the MIT license; read the LICENSE file in this repository for the full text.
