![CLAM coin block explorer guide](assets/clam-coin-wallet-download-article-banner.png)

# Is There a CLAM Block Explorer?

Community explorers come and go, and the client is the reliable check.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Read your own block height in the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> rather than trusting a link.

CLAM has had community block explorers, and the one people used failed in 2025. A third-party explorer is what forum posts point to now. This project does not run an explorer and does not vouch for any of them, so a link found elsewhere may be dead and a working explorer may be somebody's hobby.

<!-- ARTICLE-BODY-BEGIN -->

## What an explorer tells you and what it cannot

A working explorer shows block heights and transactions on the CLAM chain. It cannot tell you whether a wallet file is safe, whether a download is current or what your balance is inside your client. Those questions belong to the client and the release page.

The coin itself is described in the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md">what CLAM coin is explained</a> page, including the 2014 distribution and the 1 CLAM block reward.

## Check the chain without an explorer

Your own client gives the same numbers you need. Its block height, compared over ten minutes, shows whether sync moves. If the height has not changed in an hour while peers are connected, the client needs help and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> run peers, clock and folder permissions in order.

The console also reports the staking state and the addresses in the wallet, which no explorer shows. A wallet file in the data directory holds the addresses, and the keys stay on your computer.

## Treat explorer links with care

A site that claims to check whether an address holds claimable CLAM is asking for more than an address. The import into a synced wallet is the only check, and this project never asks for a key. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md">is CLAM coin a scam checklist</a> sets out which requests to refuse.

A dead explorer link is expected rather than alarming, because community services have been switched off before. Start any lookup from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> when you want to confirm the files you run.

## FAQ

### Does the project run a block explorer?

No. Community explorers exist and the project does not vouch for any of them.

### How do I see the current block height?

In your own synced client. Compare the height with the network height from a working explorer.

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

- [What CLAM coin is explained](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md)
- [Clam Coin Wallet not syncing checks](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md)
- [Is CLAM coin a scam checklist](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
