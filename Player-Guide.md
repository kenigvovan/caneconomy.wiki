# Player Guide

When you join the server for the first time, you get a money account automatically. Your money is stored on the server, so you can't lose it on death and nobody can steal it.

To put money in, you deposit **coins**: items that the server admins have chosen to be money. To get coins back, you withdraw.

## Commands

| Command | What it does |
|---|---|
| `/balance` | Shows how much money you have. |
| `/pay <player> <amount>` | Sends money to another player. |
| `/deposit` | Turns the coins in your hand into money on your account. |
| `/withdraw <amount>` | Takes money from your account and gives you coins. |

## Check your balance

```
/balance
```
```
Balance: 150
```

## Pay another player

```
/pay Steve 25
```
```
Successfully paid 25 to Steve
```

- Type the player's name **exactly**, including capital letters.
- The player must have joined the server at least once.
- The amount must be a whole number above 0.

## Deposit coins

1. Pick the coin stack in your hotbar so you are holding it.
2. Type `/deposit`.

```
/deposit
```
```
120 added to account
```

The **whole stack** in your hand is deposited. To deposit several stacks, select each one and run `/deposit` again.

## Withdraw coins

```
/withdraw 75
```
```
Withdrawn 75 from account
```

You get the largest coins first, so you carry as few items as possible. If your inventory is full, the coins drop at your feet.

## Messages

| Message | What it means |
|---|---|
| `Not enough money` | You don't have that much money. |
| `Need number greater than 0` | The amount must be above 0. |
| `Deposit failed` | The player name is wrong, or that player can't receive more money. |
| `No money in the hand` | The item you are holding is not a coin. |
| `Account not found` | Your account is missing. Rejoin the server; if it continues, tell an admin. |

