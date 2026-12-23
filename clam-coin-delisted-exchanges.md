![CLAM delisted exchanges guide](assets/clam-coin-wallet-download-article-banner.png)

# Which Exchanges Delisted CLAM Coin

The 2018 and 2019 delistings, and why old listings mislead.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Hold CLAM in your own wallet from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page when a venue closes.

Four venues delisted CLAM or closed around it between 2018 and 2019. Bittrex delisted the coin in October 2018. Poloniex disabled trading on 15 October 2019 and permanently disabled withdrawals on 15 November 2019. Cryptopia collapsed in May 2019. Coinomi later delisted the coin and told users to export keys to the wallet. None of those venues is a place to hold CLAM now.

<!-- ARTICLE-BODY-BEGIN -->

## The dates in one table

| Venue | What happened | When |
| --- | --- | --- |
| Bittrex | Delisted CLAM | October 2018 |
| Poloniex | Trading disabled | 15 October 2019 |
| Poloniex | Withdrawals permanently disabled | 15 November 2019 |
| Cryptopia | Exchange collapsed | May 2019 |
| Coinomi | Delisted and told users to export keys | After 2019 |

Those dates describe a point in time. They do not confirm that any other venue supports the coin today, and this page does not recommend a venue or state a price.

## What a delisting means for a holder

Coins on an exchange belong to the exchange account, not to your wallet file. When a venue ends withdrawals, the coins that stayed on the account are out of your reach, and the client on your own computer is the only place where the keys are yours. A delisted venue is also a reminder to keep the coins where the keys are, which the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> explains.

## Move coins off a closing venue safely

1. Confirm the venue's withdrawal deadline on its own site.
2. Back up wallet.dat before you generate a receiving address.
3. Let the client finish syncing, so you can see the arrival.
4. Send a small test amount, then the rest.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md">Clam Coin Wallet backup steps</a> cover the copy before you generate a receiving address.

The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-exchange-guide.md">CLAM coin exchange wallet preparation</a> guide covers the checks before any send.

An old post or video that names a trading pair says nothing about today. Check current terms on the venue itself, and the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md">is CLAM coin a scam checklist</a> lists the signs of a page that only imitates one.

Install only files from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a>, which prints each file name with its SHA-256 value.

## FAQ

### Can I still withdraw from Poloniex?

Poloniex permanently disabled CLAM withdrawals on 15 November 2019. Coins left there are out of reach.

### Where should CLAM be held now?

In your own Clam Coin Wallet, where wallet.dat holds the keys.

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

- [CLAM coin exchange wallet preparation](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-exchange-guide.md)
- [Clam Coin Wallet backup steps](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-backup.md)
- [Is CLAM coin a scam checklist](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
