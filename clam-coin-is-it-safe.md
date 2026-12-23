![Is CLAM coin a scam checklist](assets/clam-coin-wallet-download-article-banner.png)

# Is CLAM Coin a Scam? Facts to Check

An open 2014 coin, a MIT-licensed client and rules that keep you safe.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Start from the verified files on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page.

CLAM is a coin from 2014 with an open-source, MIT-licensed client and a documented distribution to Bitcoin, Litecoin and Dogecoin holders. The coin's history explains what it is; it does not make every file or every offer safe. Keep private keys off the web and treat a familiar project name as no proof that a download or a service can be trusted.

<!-- ARTICLE-BODY-BEGIN -->

## Historical facts, and what they do not prove

CLAM was distributed in May 2014 to addresses with a balance at three snapshot heights, at about 4.6 CLAM each. The client is open source and lives in the clamcoin-project account on GitHub. Those are checkable facts about the network and the code.

They do not verify a current website, a support desk or a price. This project promises no value, and a name on a page is not evidence. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md">official Clam Coin Wallet download check</a> shows how a checksum settles the question of a file in seconds.

## Four requests to refuse

1. A request for your private key or wallet.dat, from anyone, for any reason.
2. A remote session that wants to see a command that prints a key.
3. A wallet repair or recovery service that asks you to upload a file.
4. A build from a site that imitates this project.

A long-running digging service took the address and the private key and said on its own support page that users do need to trust it. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> covers each request and the backup that makes refusal easy.

## Names and lookalikes to keep apart

The phrase clam wallet also names a leather coin purse, and clamd is the name of an antivirus daemon as well as the command line name of this client. Neither has anything to do with the coin. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md">Clam Coin Wallet seed phrase explained</a> page notes one more test: this wallet has no seed phrase, so a page that asks for twelve words describes different software.

If a page asks for a key, it is not help. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> claims locally, without a service and without a fee.

Verify every file against the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a>, which prints each file name with its SHA-256 value.

## FAQ

### Is CLAM a scam?

CLAM is a documented 2014 proof-of-stake coin with an open-source client. Scams use its name, so check files and refuse key requests.

### Does this project guarantee any value?

No. No page here promises a price or a return, and no one should trust a page that does.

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

- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Official Clam Coin Wallet download check](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md)
- [Clam Coin Wallet seed phrase explained](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-seed-phrase.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
