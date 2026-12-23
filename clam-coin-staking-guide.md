![CLAM Coin staking guide](assets/clam-coin-wallet-download-article-banner.png)

# CLAM Coin Staking: Rewards and Selection

One CLAM per block, paid to a synced and unlocked wallet.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Stake on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> with a synced chain and an unlocked wallet.

CLAM coin staking has no miners. Roughly once a minute the network selects one synced, unlocked client to confirm the pending transactions, and that client receives 1 CLAM. Selection follows the weight your wallet can stake against the weight of the whole network, so there is no fixed percentage to quote. A locked, closed or unsynced wallet earns nothing.

<!-- ARTICLE-BODY-BEGIN -->

## How a block is confirmed and paid

Each block pays 1 CLAM to the client that confirmed it. That is a quantity rather than a rate, and it is the only reward figure the network produces. Selection moves with the coins that are old enough and available, so a larger balance is selected more often and a small balance still stakes.

Proof-of-working-stake was the project's own name for its consensus rule. In practice it is proof of stake with one extra condition: the client must be running and unlocked to take part. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-unlock-to-stake.md">Clam Coin Wallet unlock for staking steps</a> cover that condition and the risk it carries.

## What changes your chance of selection

Three things decide whether a wallet is selected. The weight it can stake, which moves with coins that are mature and available. Whether the client is running, synced and unlocked when a block is due. And the total staking weight on the network, which nobody controls.

A bigger balance does not guarantee a block in a given week, and a smaller balance does not mean staking is broken. Both are the same process with different weights. When no block arrives, the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-not-staking.md">Clam Coin Wallet not staking causes</a> page lists the four conditions that stop it.

## What the client reports about its own state

The console is where the staking information actually lives. It reports whether the client is staking, what it considers available to stake and why it is not taking part. Check the state after the chain has finished syncing, so the answer is about staking rather than about sync, and check it again after any change you make.

The local keys and addresses sit in wallet.dat inside the data directory, and the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-no-mature-coins.md">Clam Coin Wallet mature coins explained</a> page covers the status message that surprises new holders.

For the coin itself, the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md">what CLAM coin is explained</a> page covers the 2014 distribution and the launch.

Staking runs on the current build. Check the files on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> before you change settings.

## FAQ

### Does CLAM have mining?

No. There are no miners, no pools and no hardware to point at the network. Consensus is proof of stake.

### What does staking pay?

One CLAM per block to the client that confirmed it. There is no fixed percentage rate.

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

- [Clam Coin Wallet unlock for staking steps](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-unlock-to-stake.md)
- [Clam Coin Wallet not staking causes](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-not-staking.md)
- [Clam Coin Wallet mature coins explained](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-no-mature-coins.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
