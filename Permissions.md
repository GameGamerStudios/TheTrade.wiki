# Permissions

This page lists **all permission nodes** used by TheTrade and what each one does.

You can assign these using your permissions plugin (LuckPerms, PermissionsEx, etc.)  
or via your server’s built-in OP system.

The permissions are intended to be given to the right people by default, but it can be useful to modify them depending on your server's staff structure.

---

## Permission Groups

TheTrade includes two wildcard permission groups to make permission management easier.

---

### `thetrade.user.*`
**Default:** `true`

Grants all default player permissions.

Currently includes:
- `thetrade.trade`

Use this if you want to give a group full regular access to trading features.

---

### `thetrade.admin.*`
**Default:** `op`

Grants **all administrative permissions** for TheTrade.

Includes:
- `thetrade.admin.command`
- `thetrade.admin.canceltrades`
- `thetrade.admin.cancelrequests`
- `thetrade.admin.ban`
- `thetrade.admin.unban`
- `thetrade.admin.updatenotify`
- `thetrade.bypassradius`

This is the recommended permission for full staff access.

---

## Player Permissions

### `thetrade.trade`
**Default:** `true`

Allows a player to:
- Send trade requests
- Accept trade requests
- Use `/trade <player>`

This is the **main permission** required for normal player trading.

---

## Admin Permissions

### `thetrade.admin.command`
**Default:** `op`

Allows the user to **access the admin command**:
```
/tradeadmin
```

Note: Some features of the admin command require additional permissions listed below.

---

### `thetrade.admin.canceltrades`
**Default:** `op`

Allows the user to:
- Force-cancel active trades between other players.

Useful when:
- Stopping suspicious trades
- Resolving disputes
- Handling stuck/bugged trade sessions

---

### `thetrade.admin.cancelrequests`
**Default:** `op`

Allows the user to:
- Cancel other players' trade requests before they are accepted.

Useful for:
- Event moderation
- Anti-spam control
- Admin intervention

---

### `thetrade.admin.ban`
**Default:** `op`

Allows staff to:
- Ban a player from **sending and accepting trades with anyone**.

This is a global trade ban.

Example use cases:
- Scammers
- Exploiters
- Temporary punishment systems

---

### `thetrade.admin.unban`
**Default:** `op`

Allows staff to:
- Remove a global trade ban from a player.

---

### `thetrade.bypassradius`
**Default:** `op`

Allows a player to **bypass the trading radius restriction** (if enabled in config).

Useful for:
- Staff
- Moderators
- Event hosts
- Test accounts

---

### `thetrade.admin.updatenotify`
**Default:** `op`

Allows a user to receive:
- In-game notifications when a new version of TheTrade is available
- Update alerts on server startup or player join (depending on config)

Ideal for:
- Owners
- Developers
- Server administrators

---

## Permission Overview Table

| Permission | Description | Default |
|------------|-------------|---------|
| `thetrade.user.*` | All default user permissions | ✅ True |
| `thetrade.trade` | Allows players to use `/trade` | ✅ True |
| `thetrade.admin.*` | All TheTrade admin permissions | OP |
| `thetrade.admin.command` | Allows access to `/tradeadmin` | OP |
| `thetrade.admin.canceltrades` | Cancel other players' active trades | OP |
| `thetrade.admin.cancelrequests` | Cancel other players' trade requests | OP |
| `thetrade.admin.ban` | Ban players from trading | OP |
| `thetrade.admin.unban` | Unban players from trading | OP |
| `thetrade.bypassradius` | Bypass trade distance restriction | OP |
| `thetrade.admin.updatenotify` | Receive update notifications | OP |

---

## Example LuckPerms Setup

```bash
# Allow all players to trade
/lp group default permission set thetrade.user.* true

# Give moderators limited admin features
/lp group moderator permission set thetrade.admin.command true
/lp group moderator permission set thetrade.admin.cancelrequests true
/lp group moderator permission set thetrade.bypassradius true

# Give admins full access
/lp group admin permission set thetrade.admin.* true
```

---

## Notes

- Wildcard permissions automatically grant all child permissions.
- You can assign admin permissions individually if you don't want full access.
- `thetrade.admin.ban` and `thetrade.admin.unban` override all player trade abilities.

---