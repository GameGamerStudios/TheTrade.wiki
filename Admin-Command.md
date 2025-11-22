# TradeAdmin Command

This page documents the `/tradeadmin` command and all its subcommands.

The TradeAdmin command allows staff members to monitor, manage, and moderate trading activity across the server, including canceling trades, handling requests, and banning players from trading.

---

## Base Command

```
/tradeadmin
```

Alias:
```
/ta
/tradea
```

To access the command at all, the sender must have:

```
thetrade.admin.command
```

---

## Available Subcommands

```
/tradeadmin help
/tradeadmin activetrades
/tradeadmin activerequests
/tradeadmin canceltrade <player>
/tradeadmin cancelrequest <player>
/tradeadmin ban <player>
/tradeadmin unban <player>
```

---

## `/tradeadmin help`

**Permission:**  
`thetrade.admin.command`

Displays a list of all admin commands and descriptions.

This command pulls its output from:
```
command.admin.help (messages file)
```

---

## `/tradeadmin activetrades`

**Permission:**  
`thetrade.admin.command`

Displays all currently active trades on the server.

### Player View

When executed by a player:
- Shows a clickable list of active trades
- Hover text appears when hovering entries
- Clicking a trade cancels it automatically

Each trade shows:
- Trade ID
- Player 1
- Player 2

Clicking a trade runs:
```
/tradeadmin canceltrade <player>
```

---

### Console View

When executed from console:
- Displays plaintext list without click/hover features
- Uses the console-specific message formatting

---

## `/tradeadmin activerequests`

**Permission:**  
`thetrade.admin.command`

Displays all currently pending trade requests.

### Player View

For in-game senders:
- Entries are clickable
- Hover text displays cancel tooltip
- Clicking cancels the request

Click action:
```
/tradeadmin cancelrequest <requester>
```

Each entry shows:
- Request ID
- Request sender
- Request receiver

---

### Console View

From console:
- Displays plain formatted list
- No interactive features

---

## `/tradeadmin canceltrade <player>`

**Permission:**  
`thetrade.admin.canceltrades`

Force-cancels an active trade involving the given player.

Behavior:
- The specified player must be online
- The player must currently be in a trade
- Cancels the trade immediately

Usage:
```
/tradeadmin canceltrade <player>
```

If the player is not trading:
```
command.admin.nottrading
```

---

## `/tradeadmin cancelrequest <player>`

**Permission:**  
`thetrade.admin.cancelrequests`

Cancels an outgoing trade request from the specified player.

Behavior:
- Target must be online
- Target must have an active outgoing trade request
- Request is force-removed

Usage:
```
/tradeadmin cancelrequest <player>
```

If no outgoing request exists:
```
command.admin.nooutgoingrequest
```

---

## `/tradeadmin ban <player>`

**Permission:**  
`thetrade.admin.ban`

Prevents a player from trading with anyone.

Behavior:
- Works for online and offline players
- Ban persists until manually undone
- Blocked from sending or receiving trades

Usage:
```
/tradeadmin ban <player>
```

If the player is already banned:
```
command.admin.alreadyBanned
```

---

## `/tradeadmin unban <player>`

**Permission:**  
`thetrade.admin.unban`

Removes a trade ban from a player.

Behavior:
- Works with online and offline players
- Restores ability to trade normally

Usage:
```
/tradeadmin unban <player>
```

If the player is not banned:
```
command.admin.notBanned
```

## Permission Requirements Summary

| Action | Permission |
|--------|------------|
| Access admin command | `thetrade.admin.command` |
| Cancel trades | `thetrade.admin.canceltrades` |
| Cancel trade requests | `thetrade.admin.cancelrequests` |
| Ban players from trading | `thetrade.admin.ban` |
| Unban players | `thetrade.admin.unban` |

---

## Notes

- Clicking interactive messages only works in-game.
- Console output is simplified and not interactive.
- Player names are resolved using display names for consistency with how TheTrade handles players.
