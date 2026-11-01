# Configuration

The config file is `ModConfig/caneconomy.json` (inside the game data folder). It is created on first start.

You can change it three ways:
- `/caneco config set <key> <value>` ([Commands](Commands))
- the [Admin GUI](Admin-GUI)
- editing the file by hand, then running `/caneco reload`

## Editable settings

These can be changed in game by command or GUI.

| Key | Type | Default | Handler | Description |
|---|---|---|---|---|
| `SELECTED_ECONOMY_HANDLER` | text | `VIRTUAL_MONEY` | both | `VIRTUAL_MONEY` or `REAL_MONEY`. See [Admin Guide](Admin-Guide#economy-handlers). **Restart required.** |
| `EXTENDED_COINS_VALUES_TO_CODE_ENABLED` | true/false | `false` | both | Use the extended coin list. See [Coins](Coins). |
| `MAX_VIRTUAL_ACCOUNT_BALANCE` | number | `100000` | virtual | Maximum balance of an account. `0` means unlimited. |
| `DEFAULT_VALUE_VIRTUAL_ACCOUNT` | number | `0` | virtual | Balance of newly created accounts. |
| `MINUTES_BETWEEN_DB_SAVED` | whole number | `1` | virtual | How often changed balances are written to the database. Restart required. |
| `SAVE_TO_GLOBAL_ACCOUNT` | true/false | `true` | both | Create a server-wide account (closed economy). |
| `GLOBAL_ACCOUNT_NAME` | text | `global_account_server` | both | Name of that account. |
| `CACHE_CHEST_BANK_CHUNKS_USED` | true/false | `true` | real | Cache balances of chest banks in unloaded chunks and settle them when the chunk loads. |
| `MAX_AMOUNT_COINS_IN_STACK` | whole number | `256` | | Stack size setting. |
| `DB_NAME` | text | `caneconomy.db` | both | Database file name. Restart required. |
| `PATH_TO_DB_AND_JSON_FILES` | text | empty | both | Folder for the database. Empty means `ModConfig`. If the folder does not exist, `ModConfig` is used. Restart required. |

## Coin settings (file or GUI/commands for the extended list)

| Key | Description |
|---|---|
| `COINS_VALUES_TO_CODE` | Simple mode: map of value to item code. File only. |
| `EXTENDED_COINS_VALUES_TO_CODE_PUBLIC` | Extended mode: list of coins with value, item code and attributes. Managed with `/caneco coin ...` or the GUI. |

See [Coins](Coins).

## Example

```json
{
  "PATH_TO_DB_AND_JSON_FILES": "",
  "DB_NAME": "caneconomy.db",
  "GLOBAL_ACCOUNT_NAME": "global_account_server",
  "SAVE_TO_GLOBAL_ACCOUNT": true,
  "CACHE_CHEST_BANK_CHUNKS_USED": true,
  "MAX_AMOUNT_COINS_IN_STACK": 256,
  "MAX_VIRTUAL_ACCOUNT_BALANCE": 100000,
  "SELECTED_ECONOMY_HANDLER": "VIRTUAL_MONEY",
  "DEFAULT_VALUE_VIRTUAL_ACCOUNT": 0,
  "MINUTES_BETWEEN_DB_SAVED": 1,
  "EXTENDED_COINS_VALUES_TO_CODE_ENABLED": true,
  "EXTENDED_COINS_VALUES_TO_CODE_PUBLIC": [
    { "CoinValue": 1, "CollectibleCode": "game:gear-rusty", "CoinAttributesStr": "{}" }
  ]
}
```

## Database

Both handlers store data in one SQLite file (`DB_NAME`, in `ModConfig` unless `PATH_TO_DB_AND_JSON_FILES` is set).

- `VIRTUAL_MONEY`: table `VIRTUAL_BANKS` (account name, balance, last known player name).
- `REAL_MONEY`: table `BANKS` (account name, chest coordinates, cached values, dirty flag).

Back the file up before upgrading or moving the server.
