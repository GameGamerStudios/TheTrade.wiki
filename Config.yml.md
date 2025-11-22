# Configuration

This page documents every option inside **TheTrade's** `config.yml` file and explains what each setting does, how it affects the plugin, and when you might want to change it.

All examples below are based on the default configuration.

---

## Full `config.yml`

```yaml
#The language you want the plugin to run in. Current options: 'lang_en' - English
language: 'lang_en'

#Should we log trades in 'tradeLogs.yml' ?
#Default: true
logTrades: true

#The amount of time (in seconds) a trade request will last before it expires.
#Default: 30
requestDuration: 30

#The amount of time (in seconds) to wait before completing the trade AFTER both players have clicked 'ready'.
#Default: 3
completeTimer: 3

#Should we allow an option to trade money (currency)?
#If this is false, the currency button will be hidden.
#We currently hook into Vault, which supports (most) economy plugins.
#Vault MUST BE installed for this option.
#Default: true
tradeInGameMoney: true

#Should only allow players to trade with players within a certain radius of them?
#Default: true
tradeRadiusToggle: true
#If enabled, what should the radius be? (e.g. 40 is a 40 block radius).
#Note, the Y radius is not affected. E.g. radius is 40, but the players are at Y = 100 and Y = 0,
#as long as their X and Z values are withing each other, they can still trade.
#Default 100
tradeRadiusAmount: 100

#Items in this list will be blocked from trades. Note, COMMAND is just the name for COMMAND_BLOCK in older versions. :)
#Only material names will work.
blacklistItems:
  - BARRIER
  - LIGHT
  - DEBUG_STICK
  - COMMAND_BLOCK
  - COMMAND
  - COMMAND_CHAIN
  - COMMAND_REPEATING

#Should we notify you when a new update is available for this plugin?
#We STRONGLY recommend enabling this as we push out updates with new features and bug fixes you don't want to miss.
#Default: true
updateChecker: true

#DO NOT CHANGE THIS! IT WILL BREAK THIS PLUGIN!
fileVersion: 0
```

---

## Configuration Breakdown

Below is a detailed explanation of each option found in `config.yml`.

---

## `language`

Defines the language file that TheTrade will load on startup.

Default:
```yaml
language: 'lang_en'
```

Currently supported:
- `lang_en` (English)

---

## `logTrades`

Controls whether completed trades are logged.

Default:
```yaml
logTrades: true
```

When enabled, all completed trades are stored in:

```
/plugins/TheTrade/tradeLogs.yml
```

Useful for:
- Moderation
- Player dispute resolution
- Economy auditing

---

## `requestDuration`

Controls how long a trade request remains active before expiring.

Default:
```yaml
requestDuration: 30
```

Value is in **seconds**.

Once expired:
- The request is canceled.
- A new trade request must be sent.

---

## `completeTimer`

Controls the delay before a confirmed trade completes.

Default:
```yaml
completeTimer: 3
```

This delay helps prevent:
- Accidental confirmations  
- Exploits during lag  
- Last-second item changes  

---

## `tradeInGameMoney`

Controls whether players can trade currency.

Default:
```yaml
tradeInGameMoney: true
```

Requirements:
- Vault installed
- A Vault-compatible economy plugin

If disabled:
- The currency button is completely hidden from the trade GUI.

---

## `tradeRadiusToggle`

Controls whether players must be near each other to trade.

Default:
```yaml
tradeRadiusToggle: true
```

If enabled:
- Players must be within `tradeRadiusAmount` blocks of each other (X/Z only).

If disabled:
- Distance checks are ignored.
- Trading works from anywhere.

Players with `thetrade.bypassradius` are not affected.

---

## `tradeRadiusAmount`

Defines the maximum distance players can be apart and still trade.

Default:
```yaml
tradeRadiusAmount: 100
```

Important notes:
- Only **X and Z distances** are checked.
- **Y-level difference is ignored**.

Example:
Player A at Y = 20  
Player B at Y = 200  
As long as their X/Z are close enough, they can trade.

---

## `blacklistItems`

Defines which items cannot be traded.

Default:
```yaml
blacklistItems:
  - BARRIER
  - LIGHT
  - DEBUG_STICK
  - COMMAND_BLOCK
  - COMMAND
  - COMMAND_CHAIN
  - COMMAND_REPEATING
```

Rules:
- Must be valid Spigot/Bukkit material names
- Must be uppercase
- These items cannot be placed into trade slots

---

## `updateChecker`

Controls whether the plugin checks for updates.

Default:
```yaml
updateChecker: true
```

When enabled:
Players with this permission will be notified:
```
thetrade.admin.updatenotify
```

---

## `fileVersion`

Internal configuration version.

Default:
```yaml
fileVersion: 0
```

**DO NOT MODIFY THIS VALUE.**

Used internally for:
- Config migrations
- Update detection
- Preventing breaking changes

Changing this will break your config and cause unheard-of MASSIVE server log errors.

---

## Notes

- Restart the server after editing `config.yml`.
- Always back up your config before changes.
- Invalid materials in `blacklistItems` may generate startup warnings or errors.
