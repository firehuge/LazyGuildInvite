# LazyGuildInvite

Forever-compliant guild inviting for **World of Warcraft: Forever** (1.60.1, Interface `16001`).

WoW Forever blocks addon guild invites. LazyGuildInvite never calls those APIs. It prepares a highlighted `/ginvite <Full Name>` Copy Box so you can paste the command yourself.

## Invite flow

```text
Click player → Click Invite → Ctrl+C → Enter → Ctrl+V → Enter
```

1. Select a player by targeting them, left-clicking their name in chat, or clicking a Whisper Queue row.
2. Click the red **Invite** button (or use the optional key binding under **AddOns → LazyGuildInvite**).
3. The Copy Box opens beside the button with `/ginvite <Full Name>` already focused and highlighted.
4. Press **Ctrl+C**. The box hides on the next frame so the clipboard keeps the command.
5. Press **Enter**, **Ctrl+V**, then **Enter** to send the invite from chat.

Press **Escape** or click outside the Copy Box to dismiss it.

## Features

- Floating **Invite** button, shown by default
  - Solid red (`#CC1F1F`) with bold white `Invite` text
  - Draggable; position is saved in `LazyGuildInviteDB`
  - Compact status line under the button: the selected player's full name (including Forever two-word names like `First Last`) or `No target`
  - If the targeted player is already in a guild, `<Guild Name>` appears in amber/gray on the status line and tooltip
  - Tiny **x** clears the current selection
- Left-click a `player:` or `playerGM:` name in chat to select that player without blocking whisper or other chat-link clicks. Combat and non-player links are ignored.
- Targeting a friendly player selects them automatically
- Optional key binding: **Open Invite Copy Box**
- Rolling **10/minute** counter (`3/10 min`). The badge turns amber at 8+ and red at 10/10 so you can stay under Forever's outgoing invite cap.
- Passive **Whisper Queue**, enabled by default (`/lgi queue`)
  - Whole-word triggers: `inv`, `ginv`, `ginvite`, `guild`, `guild invite`
  - Badge on the Invite button (`Q: 2`) and a compact clickable list
  - Clicking a queued player selects them and opens the Copy Box; they leave the queue after you copy
  - The addon never whispers or replies
- Right-click **Select for LazyGuildInvite** on player menus. That only selects the player and opens the Copy Box.
- Slash commands: `/lgi`, `/lazyguild`, `/ginv`

## Slash commands

| Command | Action |
| --- | --- |
| `/lgi` | Show or hide the Invite button |
| `/lgi <name>` | Select `<name>` and open the Copy Box |
| `/lgi reset` | Reset the button to the center of the screen |
| `/lgi queue` | Toggle the passive Whisper Queue |
| `/lgi lock` | Lock or unlock dragging |
| `/lgi autohide` | Toggle auto-hide when you cannot invite |
| `/lgi minimap` | Show or hide the minimap button |
| `/lgi minimap reset` | Restore the default minimap rim position |
| `/lgi help` | Print this help |

The circular minimap button sits on the minimap rim. Left-click shows or hides the red Invite button. Right-click toggles the Whisper Queue. Drag the button around the rim to reposition it.

## Install

See the [repository README](https://github.com/firehuge/LazyGuildInvite#install-with-wowup-auto-updates) for WowUp auto-update and manual install steps.
