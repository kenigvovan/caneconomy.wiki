# Player Guide

Your account is created automatically when you first join the server.

> These commands exist only when the server uses the `VIRTUAL_MONEY` economy (the default). On servers using `REAL_MONEY`, money is physical coins in chests and is handled by other mods; ask your admin.

## Commands

| Command | Description |
|---|---|
| `/balance` | Show your balance. |
| `/pay <player> <amount>` | Send money to another player. Amount is a whole number above 0. |
| `/deposit` | Turn the coin stack in your **active hotbar slot** into balance. |
| `/withdraw <amount>` | Turn balance into coin items. |

## Notes

- `/pay`: use the recipient's exact player name (case-sensitive). They must have joined the server at least once.
- `/deposit`: takes the **whole stack** you are holding. If the item is not a coin, nothing happens (`No money in the hand`).
- `/withdraw`: gives the largest coins first. If your inventory is full, coins drop at your feet.
- Which items are coins is decided by the server admins.
- The server may limit the maximum balance. Payments and deposits that exceed it are refused.

## Messages

| Message | Meaning |
|---|---|
| `Not enough money` | Your balance is too low. |
| `Need number greater than 0` | Amount must be positive. |
| `Deposit failed` | Recipient not found or can't receive the money. |
| `Account not found` | You have no account. Rejoin or ask an admin. |
| `No money in the hand` | The held item is not a coin. |
