# Coins

Coins are ordinary items that you mark as money and give a value. Players deposit them to get money and receive them when they withdraw.

There are two ways to set up coins. Only one is active at a time, chosen by `EXTENDED_COINS_VALUES_TO_CODE_ENABLED`.

| | Simple list (`false`, default) | Extended list (`true`) |
|---|---|---|
| Where you set it | Config file only | In game: command or Admin Window |
| How an item is recognized | By item code | By item code and attributes |

## Simple list

Coins are listed in `COINS_VALUES_TO_CODE` in the config file as value and item code. By default there is one coin, the **rusty gear**, worth 1. You can add your own:

```json
"COINS_VALUES_TO_CODE": {
  "1": "gear-rusty",
  "10": "gear-temporal"
}
```

After editing the file, run `/caneco reload`. Every item with that code counts as the coin.

## Extended list

1. Turn it on:
   ```
   /caneco config set EXTENDED_COINS_VALUES_TO_CODE_ENABLED true
   ```
   From now on the simple list is **not** used, including the rusty gear. Add the coins you want again.
2. Hold the item in your hand.
3. Run `/caneco coin addhand <value>`, or use **Add coin from hand** in the [Admin Window](Admin-Window).

The mod saves the item code and the item's attributes (if it has any). An item is accepted as this coin if it has the same code and **all** the saved attributes.

So a coin added from a plain item with no attributes accepts **every** item with that code. If you want a marked item (for example, one with a custom name from another mod) to be a separate, more valuable coin, give it a higher value than the plain one: the mod checks coins from the most valuable down.

## Change or remove a coin

- **Change the value:** hold the same item and run `/caneco coin addhand <new value>`.
- **Remove:** `/caneco coin remove <itemcode>` (removes all coins with that code), or the **Remove** button in the [Admin Window](Admin-Window) (removes just that one).
- **See active coins:** `/caneco coin list`.

## Coin status

The [Admin Window](Admin-Window) shows a status for every coin:

| Status | What to do |
|---|---|
| Active | Nothing, it works. |
| Item not found | The item doesn't exist on the server. Check that its mod is installed. Blocks can't be coins. |
| Invalid attributes JSON | The coin was edited wrongly in the config file. Remove it and add it again from your hand. |
| EXTENDED_COINS_VALUES_TO_CODE_ENABLED is off | Turn extended coins on. |

## Tips

- **Always have a coin worth 1.** When players withdraw, the full amount is taken from their account, but anything smaller than your smallest coin can't be paid out and is lost. Example: with only a 10 coin, `/withdraw 25` takes 25 and gives 20.
- Pick simple values like 1, 10, 100.
- Changing a coin's value instantly changes what all existing coins of that kind are worth.
- Removing a coin doesn't delete the items players already have. They just can't be deposited anymore.
