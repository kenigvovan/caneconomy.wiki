# Admin Guide

All admin features require the **`controlserver`** privilege.

## Economy modes

The mode is set with `SELECTED_ECONOMY_HANDLER`. After changing it, **restart the server**.

### VIRTUAL_MONEY (default)

The normal mode for most servers.

- Every player gets an account when they first join.
- Money is stored in the database.
- Players use `/balance`, `/pay`, `/deposit` and `/withdraw` (see [Player Guide](Player-Guide)).
- Coins are used to put money in and take it out.

### REAL_MONEY

Money exists only as coin items in chests. An account is a chest, and its balance is the coins inside.

- There are **no player commands** in this mode.
- C&N Economy does not create these accounts itself. They are created by other mods that use C&N Economy. Use this mode only if such a mod tells you to.

If you are not sure, keep `VIRTUAL_MONEY`.

## First setup (VIRTUAL_MONEY)

By default the only coin is the **rusty gear**, worth 1. You can list other items in the config file (see [Coins](Coins#simple-list)), or set coins up in game:

1. Turn on the extended coin list (this replaces the default list, including the rusty gear):
   ```
   /caneco config set EXTENDED_COINS_VALUES_TO_CODE_ENABLED true
   ```
2. Hold the item that should be your smallest coin and run:
   ```
   /caneco coin addhand 1
   ```
3. Repeat with your other coins, for example `/caneco coin addhand 10`, `/caneco coin addhand 100`.
4. Check the result:
   ```
   /caneco coin list
   ```

You can also do all of this in the [Admin Window](Admin-Window) (press `Numpad 0`).

Optional settings:
- Starting money for new players: `/caneco config set DEFAULT_VALUE_VIRTUAL_ACCOUNT 50`
- Maximum balance: `/caneco config set MAX_VIRTUAL_ACCOUNT_BALANCE 100000` (`0` means no limit)

See [Configuration](Configuration) for all settings.

## Backups

All accounts are in `caneconomy.db`. Back it up before updating the mod or moving the server. Balances are saved every minute and when the server stops.
