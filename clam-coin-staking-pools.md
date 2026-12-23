![CLAM Coin staking pools guide](assets/clam-coin-wallet-download-article-banner.png)

# Are There CLAM Staking Pools or Masternodes?

No pools, no cloud staking and no masternodes exist for CLAM.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Stake from your own computer on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and keep custody of the coins.

There is no CLAM staking pool, no cloud staking service and no masternode. Staking happens when a running, unlocked wallet on your own computer is selected to confirm a block and receives 1 CLAM. Anything that offers to stake your coins for you is asking for custody of them.

<!-- ARTICLE-BODY-BEGIN -->

## Why none of the three exists

Mining, pools and masternodes belong to other coins and other years. CLAM consensus is proof of stake with a rule that the client must be running and unlocked. There is no pool software, no pool operator role and no masternode collateral, so a search for a CLAM mining pool or a CLAM masternode has no product behind it.

A function that looks like a pool is custody. Handing coins to somebody else to stake means they hold the keys, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> explains why a key in somebody else's hands ends your control of those coins.

## What staking on your own looks like

1. Run the desktop client on a computer you control.
2. Let the chain sync, then unlock the wallet.
3. Keep the client running so the wallet can be selected.
4. Read the staking state in the console to confirm the client takes part.

The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> explains the reward and how the network selects one client to confirm a block.

The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-not-staking.md">Clam Coin Wallet not staking causes</a> page helps when no block arrives for weeks.

A service that promises pooled CLAM staking usually asks for keys, for wallet.dat or for a deposit to an account it controls. Each of those arrangements keeps your coins in somebody else's hands, and the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md">is CLAM coin a scam checklist</a> lists the signs that a page is offering an account rather than staking.

There is no rate to compare between services because there is no rate at all. Selection moves with weight, and the client reports its own state. Use the current build from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a>.

## FAQ

### Is there a CLAM staking calculator?

No. A rate of return moves with the network's staking weight, so a percentage would be invented.

### Can I join a masternode?

No. CLAM has no masternodes and no collateral requirement for one.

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
- [Is CLAM coin a scam checklist](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
