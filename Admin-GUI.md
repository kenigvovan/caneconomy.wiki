# Admin GUI

An in-game window for editing settings and coins without typing commands.

## Requirements

- The `controlserver` privilege. The server ignores requests from anyone else.
- The mod installed on your client.

## Opening it

Press **Numpad 0**. The key is registered as "CanEconomy Admin" and can be rebound in the game's Controls menu. Press it again, or click the close button, to close the window.

## Sections

### Config

One text field per editable setting, filled with the current server values (see [Configuration](Configuration)). Change what you need and click **Save config**. The server validates every value, saves the valid ones, and reports problems in chat with the prefix `[caneconomy]`.

### Coins

One row per configured coin:

- the item icon (hover for the normal item tooltip)
- the value and item code
- the status, in green if active and red if not (see [Coins](Coins#coin-status))
- a **Remove** button, which removes only that coin (code and attributes)

Inactive coins are listed too, so you can see why they don't work.

### Add coin from hand

1. Hold the item in your active hotbar slot.
2. Type its value in the field.
3. Click **Add coin from hand**.

This is the same as `/caneco coin addhand <value>`.

## Notes

- All actions run on the server and the result appears in chat.
- Changes to coins are sent to all online players right away.
- Some settings need a restart (see [Configuration](Configuration)).
