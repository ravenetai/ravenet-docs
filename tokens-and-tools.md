# Create & Manage Tokens

## Create a token

Page: [https://ravenetai.app/app/token](https://ravenetai.app/app/token)

Deploy a standard ERC-20 token (`RavenetToken`, built on OpenZeppelin Contracts) on an EVM testnet directly from your wallet. It has no fees, no blocklist, and no pause switch.

1. Choose the network and enter name, symbol, total supply, and decimals (most tokens use `18`).
2. Choose whether **minting** and **burning** are enabled. Both are fixed at deployment and cannot be changed later.
3. Choose the owner address (your connected wallet or another address).
4. Optional: add a description and logo (PNG, JPEG, or WebP, up to 300 KB). Sign in first to save them to the token list.
5. Review the details and estimated cost, press **Deploy token**, and confirm in your wallet.

The full initial supply is sent to the deployer wallet. Descriptions and logos are not stored on-chain.

## Manage tokens

Page: [https://ravenetai.app/app/tokens](https://ravenetai.app/app/tokens)

1. Pick a token from the list, or paste any ERC-20 contract address on a supported testnet and press **Look up**.
2. Inspect supply, decimals, owner, and mint/burn flags.
3. As the owner, mint additional tokens (when enabled), burn your own tokens (when enabled), or transfer/renounce ownership.

Renouncing ownership cannot be undone and permanently disables minting.
