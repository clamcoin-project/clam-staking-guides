![CLAM coin GitHub repository guide](assets/clam-coin-wallet-download-article-banner.png)

# Clam Coin GitHub Repository and Community

Where the code, the release files and the long-running thread live.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


The source and the files sit on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">clam-desktop-wallet release page</a> under the clamcoin-project account.

The CLAM code lives on GitHub in the clamcoin-project account, and the current application is the clam-desktop-wallet repository. Its release page publishes the files for Windows, macOS and Linux. The long-running discussion is the announcement thread on Bitcointalk, and the Reddit community is r/Clamcoin, which is quiet.

<!-- ARTICLE-BODY-BEGIN -->

## The repositories that belong to this project

Three repository names cover the project. clam-desktop-wallet is the application and the source of the current release. clamcoin-old holds older material from the project's past. The clamcoin-project account itself carries a profile page that points to the current application.

Searches for clam wallet github, clamcoin github and clam client github all point at this account, because older posts used those names for the same client. The program is clam-qt with a window and clamd on the command line.

## What the release page gives you

The release page lists one file per platform with a SHA-256 value and describes the version in prose. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md">what CLAM coin is explained</a> page covers the coin that this code serves.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md">official Clam Coin Wallet download check</a> explains how to compare a downloaded file with the value on the release page.

The files are the thing to trust. A copy of a repository name on another site proves nothing, and a build from a lookalike page fails the checksum comparison even when the name matches.

## The community, and how to read it

The announcement thread on Bitcointalk dates from the 2014 launch and is the reference for old release reports, forum answers and the claim discussions. r/Clamcoin on Reddit is much quieter. Both are worth reading for history and neither replaces a check of the current files.

Older posts quote events that still explain questions today, such as the 2015 mass dig of eligible addresses. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> uses those events to explain a zero balance.

A repository and a forum post do not prove that a download is safe. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md">is CLAM coin a scam checklist</a> lists the checks that do.

The current files stay on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">clam-desktop-wallet release page</a>, under the account that owns the code.

## FAQ

### Where is the CLAM source code?

In the clamcoin-project account on GitHub, in the clam-desktop-wallet repository.

### Is there an official Reddit community?

r/Clamcoin exists and is quiet. It is a community space rather than a support desk.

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
- [Official Clam Coin Wallet download check](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-official-download.md)
- [Is CLAM coin a scam checklist](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-is-it-safe.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
