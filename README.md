![CLAM coin staking guides](assets/clam-coin-wallet-guides-hub-banner.png)

# Clam Staking Guides: Rewards, Coin History and Exchange Facts

Stake CLAM from your own computer and read the rules the network follows.

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


> One CLAM per block to the client that confirms it. There is no percentage rate, because weight decides selection.

## What this guide set solves

CLAM is a proof-of-stake network from 2014 with a distribution to holders of Bitcoin, Litecoin and Dogecoin. Roughly once a minute the network selects one running, unlocked client to confirm the pending transactions, and that client receives 1 CLAM. This hub answers the staking questions in full: why the wallet must be unlocked, what no mature coins means, why a wallet earns nothing, whether pools or masternodes exist and why orphaned stake blocks happen. It also covers the coin itself and the facts around it: the 2014 snapshot blocks, the exchange delistings of 2018 and 2019, the GitHub repository and the block explorer question. There is no rate of return to quote, so every page avoids one and points to the state the client reports instead.

## Guides by need

### Stake and read the reward rules

- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> - how a block is confirmed, what the reward is and what the console reports.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-unlock-to-stake.md">Clam Coin Wallet unlock for staking steps</a> - the unlock condition and the choice it carries.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-not-staking.md">Clam Coin Wallet not staking causes</a> - locked, offline, unsynced or too young to stake, in order.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-no-mature-coins.md">Clam Coin Wallet mature coins explained</a> - the status message that appears while a balance is visible.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-staking-orphan-blocks.md">Why staked CLAM blocks are orphaned</a> - selection is not a promise, and what the 2020 report counted.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-pools.md">Are there CLAM staking pools or masternodes</a> - why none exists and what a service really asks for.

### The coin and its history

- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md">What CLAM coin is explained</a> - the 2014 distribution, the snapshot blocks and the proof-of-working-stake name.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-github-repository.md">CLAM coin GitHub repository and community</a> - the repositories, the release page and the long-running thread.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-block-explorer.md">Is there a CLAM block explorer</a> - community explorers, the 2025 failure and the check inside your own client.

### Exchange and trust

- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-exchange-guide.md">CLAM coin exchange wallet preparation</a> - sync, backup and the venue checks before any send.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-delisted-exchanges.md">CLAM delisted exchanges history</a> - Bittrex, Poloniex, Cryptopia and Coinomi, with the dates.
- <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md">Is CLAM coin a scam checklist</a> - the facts that can be checked and the four requests to refuse.

## Common problems and quick fixes

The wallet holds coins and earns nothing. A locked, closed or unsynced client is never selected, and the page on why staking pays nothing lists the four causes in order.

The client reports that it holds no mature coins while the balance is visible. Coins need confirmations first, so leave the client running and let the blocks arrive.

The coins arrived on an exchange account and the venue closed. Coins left on a venue are out of reach, which is why the wallet on your own computer is the place for keys.

A page promises staking returns or asks for a key. Staking has no fixed rate, and no legitimate staking path needs your key or wallet file.

## Questions people ask

### What does staking pay?

One CLAM per block to the client that confirmed it. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> explains why no percentage can be quoted.

### Can I stake with a closed wallet?

No. The selected client has to sign the block, and a closed or locked client cannot sign. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-unlock-to-stake.md">Clam Coin Wallet unlock for staking steps</a> show the sequence.

### Are there CLAM mining pools?

No. CLAM has no miners, no pools and no masternodes. Consensus is proof of stake.

### Is CLAM a scam?

CLAM is a documented 2014 coin with an open-source client. Scams use its name, so the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md">is CLAM coin a scam checklist</a> lists the checks that settle a file in seconds.

### What does the client report about its own state?

The console reports whether the client is staking, what it considers available to stake and why it is not taking part. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> shows where to read it.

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

These guides describe CLAM staking and the coin behind Clam Coin Wallet, the desktop client published under the clamcoin-project account on GitHub. Download files come only from the release page of clam-desktop-wallet. The guides are documentation for the application and are provided under the MIT license.
