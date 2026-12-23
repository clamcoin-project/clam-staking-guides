![Clam Coin Wallet mature coins guide](assets/clam-coin-wallet-download-article-banner.png)

# What No Mature Coins Means in Clam Wallet

A status message, not a fault: the coins need confirmations.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Keep the wallet on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> and read the staking state in the console.

"No mature coins" means the coins in the wallet have not yet gathered enough confirmations to take part in staking. It is a status message that can appear while a balance is visible, not an error. Selection follows the weight the wallet can stake, so coins start to count when they mature.

<!-- ARTICLE-BODY-BEGIN -->

## Why maturity exists

A coin that arrived a moment ago is not yet eligible weight. The client waits for confirmations before it counts the coin, which protects the chain from coins being staked at once. Users have reported the message while a balance was visible, and the reply is always the same: the coins are present and simply not mature.

Maturity is not a wallet setting. There is nothing to change in the interface, and the status clears as the blocks arrive.

## How to clear the message

1. Confirm the chain is synced to the network height.
2. Confirm the client is running and the wallet is unlocked.
3. Leave the client open so confirmations accumulate.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md">Clam Coin Wallet first sync guide</a> explains how the sync runs and how progress shows. A wallet that is still catching up reports the state of a chain from the past.

## What to check next if the message stays

A client with no peers cannot see new blocks, so the <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-wallet-not-staking.md">Clam Coin Wallet not staking causes</a> page covers the four conditions in order.

The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-staking-guide.md">CLAM coin staking guide</a> explains the reward of 1 CLAM per confirmed block and how the console reports staking state.

Once coins are mature, selection is a matter of weight against the whole network, and a small balance is selected rarely. Check the build in the client console report against the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> when you open a support question.

## FAQ

### Is no mature coins an error?

No. It is a status message. Coins need confirmations before they can stake.

### Can I force coins to mature?

No. Maturity depends on confirmations, so leaving the client running is the only step.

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
- [Clam Coin Wallet first sync guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-first-sync.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
