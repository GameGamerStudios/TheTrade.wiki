# Trade Command

This page documents the `/trade` command, how it behaves, and how it interacts with TheTrade's request and ban systems.

The `/trade` command is the primary way players initiate and accept trades.

---

## Base Command

```
/trade <player>
```

**Permission required:**
```
thetrade.trade
```

**Usage:**
```
/trade <player>
```

---

## Behavior Overview

The `/trade` command has two main behaviors depending on the current state:

1. ✅ Sends a new trade request  
2. ✅ Accepts an existing request  

It determines which action to take automatically.

---

## When a Player Sends a Trade Request

If no request exists yet between two players:

- `/trade <player>` will send a trade request to that player.
- The receiving player can then accept it by running `/trade <sender>`.

The request is created using:
- Sender UUID + Display Name
- Target UUID + Display Name

---

## When a Player Accepts a Trade

If a request already exists and the target runs:

```
/trade <sender>
```

Then the plugin will instead:
- Automatically accept the existing request
- Open the trade GUI
- Start the trade session

This happens when:
```
hasRequest(sender, target) == true
```

---

## Full Command Flow

This is the exact logic order used by the plugin:

1. Sender must be a player  
2. Sender must not be globally trade-banned  
3. Target must be online  
4. If sender already has a request from this player → Accept
5. Sender cannot trade with themselves  
6. Target must not be globally trade-banned  
7. Otherwise → Create a new trade request  

---

## Restrictions & Checks

### Player Only

This command cannot be run from console.

If attempted, it sends:
```
general.notPlayer
```

---

### Usage Missing

If no target is provided:
```
/trade
```

The sender receives:
```
command.trade.usage
```

---

### Trade Ban Check

If the sender is trade-banned:
```
command.trade.banned
```

If the target is trade-banned:
```
command.trade.playerBanned
```

Trade bans are managed through:
```
/tradeadmin ban
/tradeadmin unban
```

---

### Self-Trade Prevention

If a player tries to trade with themselves:
```
/trade <their own name>
```

They receive:
```
command.trade.needOtherPlayer
```

---

### Target Offline

If the target player is not online:
```
general.notOnline
```

---

## Examples

### Sending a Trade Request
```
/trade Steve
```

Result:
- Sends a trade request to Steve

---

### Accepting a Trade Request

If Steve already requested you:

```
/trade Steve
```

Result:
- Automatically accepts Steve’s request
- Opens the trade GUI

---

## Permissions

| Permission | Description | Default |
|------------|-------------|---------|
| `thetrade.trade` | Allows use of `/trade` | ✅ True |

This permission is granted by:
```
thetrade.user.*
```

---

## Notes

- Only online players can be traded with.
- Both players must not be trade-banned.
- The command automatically handles request vs accept logic.
