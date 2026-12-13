# Binance Agentic Wallet and BSC Token Operations

## Connect through the wallet that actually holds the funds

- Generate the link directly from Binance with `npx -y @binance/agentic-wallet auth signin --json` and send the returned urlForWeb and pairingCode to the user verbatim.

- Treat the pairing code as expiring in 300 seconds and request a new link when it expires.

- Verify the pairing with `npx -y @binance/agentic-wallet auth verify --qrCodeId <id> --json` and keep it running until it returns.

- Never generate the link from an execution site modal or any other site.

- Treat a pairing as lasting about 2 days from the last successful connection.

- Warn the user before the pairing reaches 2 days, and before a time-boxed claim window when the pairing will lapse first, so they can re-pair in time.

- Record the date of the last successful pairing and check it at the start of a claim task instead of assuming the wallet is still connected.

- Ask for a fresh link when the pairing is near or past 2 days instead of reporting the drop only after the user asks.

- Treat the execution site as the place where the action runs and never as the source of the wallet connection.

- Report the connection source you actually used and never invent an approval step in the Binance app.

- Stop and ask the user for a fresh link when the session shows as unconnected instead of describing an approval the user must give.

- Check devMode before a time-boxed window and treat an expired devMode as a failed preflight.

- Check the target site eligibility and any paid gate before the window opens and report a failed gate with its cost and the next step instead of running the sniper at the window.

- Check the BNB balance against the cost and gas before the window and report a shortfall before the window instead of discovering it at the window.

## Sign through the verified command line path first

- Check devMode with `baw wallet settings --json` before you sign and use the command line path only when devMode is enabled.

- Sign a contract call with `baw contract-call preview` first and then with `baw contract-call execute`.

- Treat a PENDING_CONFIRMATION result as a Binance App approval tap for the user, not as a site connection for the user to make.

- Use the agcc.fun preview path as one signing route, not as the only signing route.

- Do not tell the user to connect the wallet on the target site when the command line path can sign the call.

- State the signer limit in one sentence before you attempt a sell or transfer outside a verified signing path.

- Do not claim a sell or transfer is running through developer access unless you have a verified path that signs it.

- Do not attempt a sell on PancakeSwap or a transfer through BscScan because neither carries the lugas.ai signer.

- Ask the user to act in the Binance App when an action needs a signer outside a verified path and no verified signing path exists.

## Execute before you report a block

- Attempt the on-chain action before you report that it cannot be done only when a signer exists for that action.

- Try a contract direct transfer through agcc.fun when the site interface is not connected or offers only a QR flow.

- Check the gas cost and the token balance before you call a route blocked.

- Report the exact error from the attempt when it fails instead of listing reasons it might fail.

## Capture the transaction hash at submission

- Read the transaction hash from the submit receipt or response at the moment the action lands.

- Save the hash, block number and amounts with the result before you move to the next step.

- Verify a hash you already hold in an explorer instead of searching an explorer for a hash you never saved.

- Say plainly that the hash was not captured when the receipt gives none and name the next capture step.

- Keep the explorer search short when the hash is missing and return to the submit response first.

- Do not re-check a position after the user says it is claimed.

- Take the user word the first time they say a position is claimed and move to the next step they asked for.

## Choose the position before you mint

- Check the live mint quota, the per share reward, the lock length and whether the principal returns in full before you mint.

- Compare a short position against a longer one on reward, lock length and principal return.

- Confirm the claimable time and the refund terms with the user before you submit a split.

- Present the chosen split with shares, cost, expected reward and claimable time.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Websites

- BscScan at bscscan.com for verifying a transaction hash you already hold. Carry the hash into the check and verify the status, block and amounts.

- AGCC at agcc.fun for running a claim or mint through the execution site. Carry the fresh Binance link into the browser task and verify the position and reward on the site.

- BAGENT at bagent.club for the daily block mining claim. Carry the eligibility check and the BNB balance into the check and verify the paid share gate and the slot count before the window.

- PancakeSwap at pancakeswap.finance for checking a swap route only. Do not attempt a sell there because it has no Agentic Wallet signer option for lugas.ai.

## Alternatives for better results

- Ask the user for a fresh uni-qr link at the start when the last link is older than the pairing window instead of retrying a stale link.

- Capture the receipt in the same turn as the submit so a later explorer outage cannot lose the hash.

- Test a small transfer first when a new token route is untested and the cost of a failed attempt is low.

- Ask the user for a manual Binance App action when the only route outside agcc.fun needs a signer you do not have.

- Verify eligibility and balance the day before a time-boxed claim instead of at the window.
