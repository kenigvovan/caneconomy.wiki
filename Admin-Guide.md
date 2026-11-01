# Admin Guide

Admin commands and the admin window require the `controlserver` privilege.

## Economy handlers

Set with `SELECTED_ECONOMY_HANDLER` (restart required). Only one is active at a time.

| | `VIRTUAL_MONEY` (default) | `REAL_MONEY` |
|---|---|---|
| Where the money is | A number in the database | Physical coins inside a chest ("chest bank") |
| Accounts | One per player, created on first join | Created by other mods and bound to a chest position |
| Player commands | `/balance`, `/pay`, `/deposit`, `/withdraw` | None |
| Balance | Stored value, capped by `MAX_VIRTUAL_ACCOUNT_BALANCE` | Counted from the coins in the chest |
| Typical use | Standalone server economy | Backend for other mods (e.g. city/claim banks), where money must physically exist |

### VIRTUAL_MONEY

Balances live in the database and are saved every `MINUTES_BETWEEN_DB_SAVED` minute(s) and on shutdown. Coins are only a way to move money in and out of the balance.

### REAL_MONEY

- A bank account is a chest. Its balance is the total value of the configured coins inside it.
- Deposits and withdrawals add or remove coin items in the chest. Amounts are whole numbers.
- If the chest's chunk is unloaded, the mod uses the last cached balance and applies the difference when the chunk loads again (`CACHE_CHEST_BANK_CHUNKS_USED`).
- If an account is created again with a different chest position, the account moves to the new chest.
- The optional global account (`SAVE_TO_GLOBAL_ACCOUNT`) has no chest and can go negative.
- Players do not use it directly. Accounts, chests and commands come from the mod that uses CanEconomy (see [Developer API](Developer-API)).
- Coins are configured the same way as for the virtual handler, but there is no `/deposit` or `/withdraw`; coins are put into the chest by hand.

## Quick setup (VIRTUAL_MONEY)

1. Install the mod on the server and on clients (the admin window is client-side).
2. Start the server once. It creates `ModConfig/caneconomy.json` and the database `ModConfig/caneconomy.db`.
3. Enable extended coins: `/caneco config set EXTENDED_COINS_VALUES_TO_CODE_ENABLED true`
4. Hold an item and run `/caneco coin addhand 1`. Repeat for other denominations. Always include a coin worth 1.
5. Check with `/caneco coin list`.
6. Optionally set a balance limit: `/caneco config set MAX_VIRTUAL_ACCOUNT_BALANCE 100000` (`0` = unlimited).

## More

- [Commands](Commands)
- [Configuration](Configuration)
- [Coins](Coins)
- [Admin GUI](Admin-GUI)
