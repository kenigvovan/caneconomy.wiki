# Developer API

Other mods can use CanEconomy as their economy backend. This page is for mod authors.

## Getting the handler

```csharp
using caneconomy;
using caneconomy.src.interfaces;

EconomyHandler economy = caneconomy.caneconomy.getHandler();
```

The handler is created when the server reaches the `ModsAndConfigReady` phase. Don't call `getHandler()` before that. It is either the virtual or the real money implementation depending on `SELECTED_ECONOMY_HANDLER`; your code uses the same interface for both.

## EconomyHandler interface

| Method | Description |
|---|---|
| `bool newAccount(string account, Dictionary<string, object> info = null)` | Create an account. Virtual: `info["lastknownname"]` sets the display name. Real: `info["chestPos"]` (a `Vec3i`) is required and is the position of the bank chest. |
| `bool updateAccount(string account, Dictionary<string, object> info = null)` | Update an account (virtual: `lastknownname`). |
| `bool deleteAccount(string account)` | Delete an account. |
| `decimal getBalance(string account)` | Current balance. |
| `OperationResult withdraw(string account, decimal quantity)` | Take money from an account. |
| `OperationResult deposit(string account, decimal quantity)` | Add money to an account. |
| `OperationResult depositFromAToB(string a, string b, decimal quantity)` | Transfer between accounts. If the deposit fails, the money is returned to `a`. |
| `bool accountExist(string account)` | Whether the account exists. |
| `bool tryGetAccountByLastKnownName(string name, out VirtualMoneyAccount account)` | Find a virtual account by player name. Always `false` for real money. |
| `string getAccountInfoAdmin()` | Debug dump of accounts (real money only; virtual throws `NotImplementedException`). |

Player accounts in the virtual handler use the player UID as the account name. Mods are free to create their own accounts (cities, alliances, etc.) with any unique name.

## OperationResult

`OperationResult.ResultState` is one of:

`SUCCCESS` (sic, three C's), `WRONG_PARAMETER_VALUE`, `SOURCE_ACCOUNT_NOT_FOUND`, `TARGET_ACCOUNT_NOT_FOUND`, `SOURCE_NOT_ENOUGH_MONEY`, `FAILED_SOURCE_WITHDRAW`, `FAILED_TARGET_DEPOSIT`, `GREATER_THAN_MAX_BALANCE`, `NONE`.

`additionalValues` may carry extra data, e.g. `targetaccountname` after a successful virtual `depositFromAToB`.

```csharp
var result = economy.depositFromAToB(playerUid, cityAccount, 50);
if (result.ResultState != OperationResult.EnumOperationResultState.SUCCCESS)
{
    // handle the failure
}
```

## Differences between handlers

- **Virtual**: operations are instant and thread-safe per account. Amounts may be decimals. A deposit fails with `GREATER_THAN_MAX_BALANCE` if it would exceed `MAX_VIRTUAL_ACCOUNT_BALANCE`.
- **Real**: operations add or remove coin items in the chest, so amounts are cast to whole numbers. `getBalance` counts coins in the chest, or returns the cached value when the chunk isn't loaded. Account names starting with `GLOBAL_ACCOUNT_NAME` are treated as the global account, which has no chest and may go negative.

## Events and hooks

| Member | Description |
|---|---|
| `VirtualMoneyEconomyHandler.AccountBalanceChanged` (`event Action<string>`) | Fired with the account name after a successful deposit, withdraw or transfer (virtual handler). |
| `caneconomy.OnBlockRemovedBlockEntityOpenableContainer` | Delegate called after `BlockEntityOpenableContainer.OnBlockRemoved` (a chest was broken). |
| `caneconomy.OnReceivedClientPacketBlockEntitySign` | Delegate called after `BlockEntitySign.OnReceivedClientPacket` (a sign was edited). |

The two delegates are Harmony postfixes installed by CanEconomy so that other mods (for example, ones that create chest banks from signs) don't need to patch the same methods.

## Coin helpers

`caneconomy.config.EXTENDED_COINS_VALUES_TO_CODE_PRIVATE` is the active coin list, sorted by value descending. Each entry has `CoinValue`, `CollectibleCode`, `CollectibleId` and `CoinAttributes`.

`VirtualMoneyEconomyHandler.GiveCurrencyItemsToPlayer(player, amount)` and `TakeCurrencyItemsFromPlayerActiveSlot(player)` convert between balance and coin items.
