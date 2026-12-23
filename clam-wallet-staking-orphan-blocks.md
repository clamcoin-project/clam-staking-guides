![Clam Coin Wallet orphan staked blocks fix](assets/clam-coin-wallet-download-article-banner.png)

# Why Staked CLAM Blocks Are Orphaned

Being selected does not guarantee that the block survives.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Stake on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> with a synced chain and an unlocked wallet.

An orphaned block is a block the network did not build on, so the client that confirmed it does not keep the reward. In 2020 one holder reported six to eight orphaned blocks out of twenty-four stakes and attributed the pattern to a single large staking wallet on the network. That attribution is theirs rather than the project's, and it is a reminder that selection is not a promise.

<!-- ARTICLE-BODY-BEGIN -->

## What an orphaned stake means

Two clients can find a block at almost the same moment, and the network then follows one chain and drops the other. A wallet that was selected can lose its block that way. Nothing about the coins is lost: the stake weight stays with the wallet and the next block is a fresh chance.

Being selected is not a queue position. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> explains the 1 CLAM reward and how weight decides selection.

## Keep the local state clean

An unsynced client can build on a chain the network left behind years ago, and the result looks like a block that never counted. Let the chain reach the network height before you judge staking results, and the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-not-staking.md">Clam Coin Wallet not staking causes</a> page lists the conditions that stop selection entirely.

Restarting after a long wait is normal. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md">Clam Coin Wallet slow sync fixes</a> cover the case where the chain fell behind and needs help catching up again.

## What you control and what you do not

You control the wallet state: synced, unlocked, running and holding mature coins. You do not control the rest of the network's weight or which of two competing blocks wins. A bigger balance raises how often the wallet is selected, and it changes nothing about the race at the moment of confirmation.

Watch the console report of the staking state to see what the client considers available. The build matters too, and the files on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> carry their checksums.

## FAQ

### Do I lose coins when a staked block is orphaned?

No. The coins stay in the wallet. The block reward for that round does not arrive.

### How often are blocks orphaned?

Reports vary with network activity. One 2020 holder counted six to eight out of twenty-four stakes.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [CLAM coin staking guide](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md)
- [Clam Coin Wallet not staking causes](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-not-staking.md)
- [Clam Coin Wallet slow sync fixes](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-slow-sync.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
