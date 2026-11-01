# Commands

## Player commands

Require the `chat` privilege (default for all players). Registered only when the handler is `VIRTUAL_MONEY`.

| Command | Description |
|---|---|
| `/balance` | Show your balance. |
| `/pay <player> <amount>` | Pay another player. `amount` is a whole number above 0. |
| `/deposit` | Convert the coin stack in your active hotbar slot into balance. |
| `/withdraw <amount>` | Convert balance into coin items. |

See the [Player Guide](Player-Guide) for details.

## Admin commands

All under `/caneco`, require the `controlserver` privilege. Every change is saved to `ModConfig/caneconomy.json` immediately and the coin list is rebuilt and sent to all online players.

### Coins

| Command | Description |
|---|---|
| `/caneco coin addhand <value>` | Register the item in your active hotbar slot as a coin worth `<value>`. |
| `/caneco coin remove <itemcode>` | Remove every registered coin with that item code, whatever its attributes. |
| `/caneco coin list` | List active coins as `value \| code \| itemId`. |

```
/caneco coin addhand 1
/caneco coin addhand 10
/caneco coin remove game:gear-rusty
/caneco coin list
```

- `<value>` is a number above 0. Decimals use `.`.
- Re-adding the same item with the same attributes updates its value.
- If extended coins are off, `addhand` saves the coin but it is not active, and the command says so. See [Coins](Coins).
- `coin list` shows only active coins. The [Admin GUI](Admin-GUI) shows all of them with their status.

### Config

| Command | Description |
|---|---|
| `/caneco config show` | Print all editable settings. |
| `/caneco config set <key> <value>` | Change one setting and save it. The key is case-insensitive. |

```
/caneco config set MAX_VIRTUAL_ACCOUNT_BALANCE 500000
/caneco config set EXTENDED_COINS_VALUES_TO_CODE_ENABLED true
```

Values are parsed by type: whole numbers, decimals, `true`/`false`, or text. Unknown keys and unparsable values are rejected with a message. The list of keys is in [Configuration](Configuration).

### Other

| Command | Description |
|---|---|
| `/caneco reload` | Reload `caneconomy.json` from disk and rebuild the coin list. Use after editing the file by hand. |
| `/caneco info` | Show the selected handler, whether extended coins are on, and the number of configured and active coins. |
