# Admin Gui

The admin window lets you change settings and coins without typing commands.

## Opening

Press **`Numpad 0`**. Press it again to close.

To use another key, open the game's **Settings → Controls** and find **C&N Economy Admin**.

You need the `controlserver` privilege. Without it the window shows nothing and you get a message in chat.

## Settings

At the top is a list of all settings with their current values. Edit the fields you want and click **Save config**. The result appears in chat, starting with `[caneconomy]`. If a value is wrong (for example, text where a number is expected), it is not saved and the chat says why.

See [Configuration](Configuration) for what each setting does.

## Coins

Below the settings is the list of coins. Each row shows:
- the item icon (hover over it to see the item),
- the value and item code,
- the status: green if the coin works, red if not and why (see [Coins](Coins#coin-status)),
- a **Remove** button.

## Adding a coin

1. Hold the item in your hand.
2. Type the value in the field at the bottom of the window.
3. Click **Add coin from hand**.
