![What CLAM coin is explained](assets/clam-coin-wallet-download-article-banner.png)

# What Is CLAM Coin? Distribution and Proof of Stake

A 2014 coin handed to Bitcoin, Litecoin and Dogecoin holders.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Hold CLAM in the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and keep the keys in wallet.dat on your computer.

CLAM is a proof-of-stake cryptocurrency that launched in May 2014 with a distribution to holders of Bitcoin, Litecoin and Dogecoin. Addresses with a balance at three snapshot blocks received about 4.6 CLAM each. There was no sale and no premine. Blocks arrive about once a minute and pay 1 CLAM to the client that confirms them, and staking needs a running, unlocked wallet.

<!-- ARTICLE-BODY-BEGIN -->

## The 2014 distribution

The project announced the launch on 24 May 2014 with snapshots taken at Bitcoin block 300,377, Litecoin block 565,693 and Dogecoin block 218,556. Any address with a balance at those heights qualified, and the share worked out at roughly 4.6 CLAM per address. Nothing was sold to anyone.

The unclaimed part of that distribution is still on chain. A holder can import the old private key into the client and claim it, and the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> walks through the steps on a synced wallet.

## Proof of working stake instead of mining

The project called its consensus Proof-of-Working-Stake. In practice it is proof of stake with one condition: the client has to be running and unlocked to take part. There are no miners and nothing to point hardware at. A wallet that is closed, locked or offline cannot be selected, no matter how many coins it holds.

That single rule explains a large share of the questions people ask, because a wallet holding coins and earning nothing is usually locked or unsynced. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> explains the 1 CLAM block reward and how selection works.

## Names and spellings people use

The coin appears as CLAM, clamcoin, clam coin, clams coin, clam crypto and clams crypto. They all describe this one network. The client is Clam Coin Wallet, which appears in older posts as clamclient or clam-qt on the desktop and clamd on the command line.

Keys live in wallet.dat inside the data directory, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> covers how to protect that file.

The client has no web wallet, no light mode, no mobile build, no hardware wallet support and no Lightning Network. It is a desktop program for one coin.

Start from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> for the three desktop installers and their checksums.

## FAQ

### Is CLAM a token on another chain?

No. CLAM is its own proof-of-stake network with the client as the wallet.

### Does CLAM have a premine?

No. The coin began as a distribution to holders of Bitcoin, Litecoin and Dogecoin.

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

- [CLAM claiming from old keys procedure](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md)
- [CLAM coin staking guide](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md)
- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
