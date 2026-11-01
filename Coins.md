# Coins

Coins are normal items that CanEconomy treats as money. Each coin has a value. `/deposit` turns coin stacks into balance, `/withdraw` turns balance into coins (largest value first). In the `REAL_MONEY` handler, the coins inside a chest are the balance.

There are two ways to define coins.

## Simple mode (default)

`EXTENDED_COINS_VALUES_TO_CODE_ENABLED` is `false`. Coins come from `COINS_VALUES_TO_CODE` in `caneconomy.json`, a map of value to item code:

```json
"COINS_VALUES_TO_CODE": {
  "1": "gear-rusty"
}
```

The default is a single coin: a rusty gear worth 1. The code is searched among all items and the first match is used. Attributes are not checked in this mode.

## Extended mode

Set `EXTENDED_COINS_VALUES_TO_CODE_ENABLED` to `true`. Coins now come from `EXTENDED_COINS_VALUES_TO_CODE_PUBLIC`, which you normally manage in game:

1. Hold the item in your active hotbar slot.
2. Run `/caneco coin addhand <value>`, or use **Add coin from hand** in the [Admin GUI](Admin-GUI).

The item's code and attributes are both stored. Two items with the same code but different attributes can be different coins. When a player deposits, the stack must carry every attribute of the coin. Perish timers (`transitionstate`) are ignored, so spoiling items still match.

Example of the file:

```json
"EXTENDED_COINS_VALUES_TO_CODE_ENABLED": true,
"EXTENDED_COINS_VALUES_TO_CODE_PUBLIC": [
  { "CoinValue": 1,  "CollectibleCode": "game:gear-rusty",    "CoinAttributesStr": "{}" },
  { "CoinValue": 10, "CollectibleCode": "game:gear-temporal", "CoinAttributesStr": "{}" }
]
```

`CoinAttributesStr` is a JSON string of required attributes (`{}` means none). If it is not valid JSON, the coin is shown as invalid and skipped. After hand-editing the file, run `/caneco reload`.

## Coin status

| Status | Meaning |
|---|---|
| Active | The coin works. |
| Inactive: item not found | The item does not exist (mod not installed, or the code is a block, not an item). |
| Inactive: invalid attributes JSON | `CoinAttributesStr` is not valid JSON. |
| Inactive: `EXTENDED_COINS_VALUES_TO_CODE_ENABLED` is off | Extended mode is disabled. |

## Tips

- Always have a coin worth 1. `/withdraw` pays greedily and the full amount is charged, so a remainder smaller than your smallest coin is lost. With only a 10 coin, `/withdraw 25` costs 25 but gives 20.
- Use values that divide nicely: 1, 10, 100.
- Removing a coin does not delete existing items from the world. They just stop being accepted.
- Changing a coin's value immediately changes the worth of all existing copies.
- Only items can be coins, not blocks.
