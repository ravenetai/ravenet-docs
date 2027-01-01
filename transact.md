# Swap, Bridge, Liquidity & Vault

Actions are offered only on networks marked **Active**, and every transaction is confirmed in your own wallet.

## Swap tokens

Page: [https://ravenetai.app/app/swap](https://ravenetai.app/app/swap)

Trade testnet tokens through Uniswap v3 with live pool quotes.

1. Choose an **Active** network.
2. Pick the token you pay and the token you receive, then enter an amount.
3. Review the rate, price impact, minimum received, and slippage tolerance.
4. Approve the token allowance if prompted, then confirm the swap in your wallet.
5. Wait for network confirmation; results come directly from the receipt.

Keep some of the network's native coin for gas — do not swap your entire balance.

## Bridge between networks

Page: [https://ravenetai.app/app/bridge](https://ravenetai.app/app/bridge)

Move testnet ETH between supported networks.

- **RAVENET route (Ethereum Sepolia ↔ Base Sepolia):** When available, transfers a fixed `0.0005 ETH` with no bridge fee (network gas still applies).
- **Across fallback:** When the RAVENET route is unavailable, Across may be offered before you sign with variable amounts, live limits, fees, and delivery estimates.

**Important**
- Source confirmation is **not** destination delivery. Track delivery under **Your bridge transfers** or **Activity**.
- An already-sent RAVENET deposit is not switched to Across and has no user-operated refund or claim function in the current contracts.
- Daily bridge PTS are checked after the source deposit succeeds and is verified for your signed-in wallet.

## Add or withdraw liquidity

Page: [https://ravenetai.app/app/liquidity](https://ravenetai.app/app/liquidity)

1. Choose the network and the token paired with ETH.
2. Enter the ETH amount (the token amount follows the pool price).
3. Choose a price tolerance, approve the token if prompted, and confirm in your wallet.
4. Manage or withdraw existing positions from the positions panel.

## Deposit into the vault

Page: [https://ravenetai.app/app/vault](https://ravenetai.app/app/vault)

`RavenetVault` has no owner, no fees, and no admin function — only your wallet can withdraw your deposit.

1. Choose a supported network, keep **Deposit** selected, enter an amount, and confirm in your wallet.
2. To withdraw, select **Withdraw**, enter an amount (or press **Max**), and confirm in your wallet.

A deposit of at least `0.001` of the network's native coin earns the Daily deposit reward once per UTC day. Testnet coins have no market value and the vault pays no interest.

## Check your activity

Page: [https://ravenetai.app/app/activity](https://ravenetai.app/app/activity)

- Filter confirmed transactions by network or status.
- Copy a transaction hash or open it directly on the network's block explorer.
