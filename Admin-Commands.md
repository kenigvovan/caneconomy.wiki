# Admin Commands

All commands start with `/caneco` and require the `controlserver` privilege. Changes are saved immediately; you don't need to restart (except where [Configuration](Configuration) says so).

## Coins

| Command | What it does |
|---|---|
| `/caneco coin addhand <value>` | Makes the item in your hand a coin with this value. If it's already a coin, changes its value. |
| `/caneco coin remove <itemcode>` | Removes coins with this item code. |
| `/caneco coin list` | Shows active coins: value, item code, item id. |

Examples:
```
/caneco coin addhand 1
/caneco coin addhand 0.5
/caneco coin remove game:gear-rusty
```

Decimal values use a dot: `0.5`, not `0,5`.

## Settings

| Command | What it does |
|---|---|
| `/caneco config show` | Shows all settings and their current values. |
| `/caneco config set <setting> <value>` | Changes a setting. |

Examples:
```
/caneco config set MAX_VIRTUAL_ACCOUNT_BALANCE 500000
/caneco config set DEFAULT_VALUE_VIRTUAL_ACCOUNT 50
/caneco config set EXTENDED_COINS_VALUES_TO_CODE_ENABLED true
```

The setting name is not case-sensitive. For yes/no settings use `true` or `false`. The full list is in [Configuration](Configuration).

## Other

| Command | What it does |
|---|---|
| `/caneco reload` | Reloads the config file. Use it after editing `caneconomy.json` by hand. |
| `/caneco info` | Shows the economy mode, whether extended coins are on, and how many coins are set up and active. |
