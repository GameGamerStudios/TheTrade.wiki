# Permissions

This page lists **all permission nodes** used by TheTrade and what each one does.

You can assign these using your permissions plugin (LuckPerms, PermissionsEx, etc.)  
or via your server’s built-in OP system.

The permissions are intended to be given to the right people by default, but it can be useful to modify some things depending on your setup.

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

### `thetrade.admin`
**Default:** `op`

Grants access to all administrative functions of TheTrade, including:
- `/tradeadmin` command
- Admin monitoring tools
- Player trade management
- Override controls

This permission also includes the following sub-permissions:

#### Children:
- `thetrade.bypassradius`
- `thetrade.admin.updatenotify`

---

### `thetrade.bypassradius`
**Default:** `op`

Allows a player to **bypass the trading radius restriction** (if enabled).

Useful for:
- Staff members
- Server moderators
- Event helpers
- Anyone who needs to initiate trades at any distance

---

### `thetrade.admin.updatenotify`
**Default:** `op`

Allows a player to receive:
- In-game notifications when a new version of TheTrade is available
- Update alerts on server startup or player join (depending on config)

Ideal for:
- Owners
- Developers
- Admins who manage plugin updates

---

## Permission Overview Table

| Permission | Description | Default |
|------------|-------------|---------|
| `thetrade.trade` | Allows a player to trade and use `/trade` | ✅ True |
| `thetrade.admin` | Full admin control | OP |
| `thetrade.bypassradius` | Bypass the trading distance limitation | OP |
| `thetrade.admin.updatenotify` | Receive update notifications | OP |

---

## Example LuckPerms Setup

```bash
# Allow all players to trade
/lp group default permission set thetrade.trade true

# Give moderators bypass permission
/lp group moderator permission set thetrade.bypassradius true

# Give admins full control
/lp group admin permission set thetrade.admin true
