![Clam Coin Wallet not staking fix](assets/clam-coin-wallet-download-article-banner.png)

# Clam Wallet Not Staking: Four Causes

Locked, offline, unsynced or too young to stake.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Check the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and the staking state in that order.

A Clam Coin Wallet that is not staking is usually locked, closed, behind the chain or holding coins that are too young. The network selects only a client that can sign the block it is asked to confirm, so a wallet with coins and no rewards is nearly always locked or offline. Work through the four causes before you suspect the network.

<!-- ARTICLE-BODY-BEGIN -->

## Cause one: the wallet is locked or closed

A locked wallet cannot sign, so it is never selected, however many coins it holds. Unlocking it puts it back in the selection, and the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-unlock-to-stake.md">Clam Coin Wallet unlock for staking steps</a> show how to do that with care. A closed client earns nothing at all, because nothing runs on your machine.

## Cause two: the chain fell behind

An unsynced client is looking at a chain that ended in the past. If it is selected while behind, it can build a block on a chain the network left years ago, and the result looks like coins that do not exist. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-not-syncing.md">Clam Coin Wallet not syncing checks</a> run peers, clock and folder permissions in order.

With zero peers the client cannot see the chain at all, and the <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md">Clam Coin Wallet zero connections fix</a> adds one host through clam.conf.

## Cause three: the coins are too young

Coins need confirmations before they can take part in staking. A client can report that it holds no mature coins while a balance is visible, which is a status message rather than an error. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-no-mature-coins.md">Clam Coin Wallet mature coins explained</a> page describes the message and what clears it.

## Cause four: the balance is small

Selection is a matter of weight against the whole network's weight, so a small balance is selected rarely. That is not a fault. The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> explains how the reward and the selection work.

If all four are clear and blocks still do not arrive, look in the console at the staking state the client reports. Start from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> when you compare builds.

## FAQ

### Can I stake with a closed wallet?

No. A closed client cannot be selected, because it cannot sign a block.

### Does a small balance mean staking is broken?

No. A small balance is selected rarely. That is the normal behavior of selection.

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
- [Clam Coin Wallet mature coins explained](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-no-mature-coins.md)
- [Clam Coin Wallet zero connections fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-zero-connections.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
