# Logging System

This page documents **TheTrade’s logging system**, which records completed trades and moderation actions into a single log file for auditing, tracking, and staff review.

This page covers **only the log format and behavior**, not how data is stored internally.

---

## Log File

TheTrade stores all logs inside:

```
logs.yml
```

This file is created automatically when the plugin starts if it does not already exist.

Do **not** edit this file while the server is running.

---

## Log Sections

The log file is divided into two main sections:

```
trades:
bans:
```

This page focuses primarily on **trade logs**, with only high-level mention of ban logging since it is part of the same file.

---

## Trade Logs

Every successfully completed trade is saved under:

```
trades.<id>
```

Each trade has a unique numeric ID that increases for every new trade.

---

## Trade Log Format

Example structure:

```yaml
trades:
  0:
    date: "2025-11-21 19:42:31"

    players:
      0:
        name: PlayerOne
        uuid: aaaa-bbbb-cccc
        location: world,100,64,200
      1:
        name: PlayerTwo
        uuid: dddd-eeee-ffff
        location: world,120,64,210

    items:
      0:
        tradedFrom: "PlayerOne : aaaa-bbbb-cccc"
        material: DIAMOND_SWORD
        name: "&bSharp Sword"
        lore:
          - "&7Legendary blade"
        amount: 1

      1:
        tradedFrom: "PlayerTwo : dddd-eeee-ffff"
        material: DIAMOND
        amount: 16

    money:
      0:
        tradedFrom: "PlayerOne : aaaa-bbbb-cccc"
        amount: 1000.0
      1:
        tradedFrom: "PlayerTwo : dddd-eeee-ffff"
        amount: 250.0
```

---

## Logged Trade Information

Each trade records the following:

### Players
For both players involved:
- Display name
- UUID
- Location at time of trade

Example:
```yaml
players:
  0:
    name: PlayerOne
    uuid: UUID-HERE
    location: world,x,y,z
```

---

### Items

All items traded are logged with:

- Which player provided it  
- Material type  
- Custom name *(if present)*  
- Lore *(if present)*  
- Amount  

Example:
```yaml
items:
  0:
    tradedFrom: "PlayerOne : UUID"
    material: GOLDEN_APPLE
    name: "&6Golden Apple"
    lore:
      - "&7Shiny and rare"
    amount: 3
```

If an item has no custom name or lore, those fields are simply not included.

---

### Currency

If in-game currency trading is enabled, money exchanges are also logged.

Each side that traded money produces one entry.

Example:

```yaml
money:
  0:
    tradedFrom: "PlayerOne : UUID"
    amount: 1500.0
```

Money is only logged when:
- Currency trading is enabled in config
- A player actually deposits money into the trade

---

## Ban / Moderation Logs

The logging system also tracks administrative actions such as trade bans and unbans.

These are stored under:

```
bans.<id>
```

Each entry includes:
- Date & time
- Action taken (BANNED / UNBANNED)
- Affected player
- Staff member or console

---

## Example Ban Log Entry

```yaml
bans:
  1:
    date: "2025-11-21 20:15:03"
    action: BANNED
    affectedPlayer:
      name: PlayerX
      uuid: UUID-HERE
    byUser:
      name: ModTom
      uuid: UUID-HERE
```

If the console performs the action, it will appear as:

```yaml
byUser:
  name: console
  uuid: console
```

---

## Purpose of Logs

The log system is designed for:

- Staff auditing  
- Scam investigations  
- Economy tracking  
- Trade dispute resolution  
- Moderation accountability  

Logs are stored permanently unless manually removed.

---

## Important Notes

- Logs are append-only (they do not automatically delete old entries).
- Deleting `logs.yml` while the server is offline will reset all logging history.
- Logs are intended for reading and auditing, not editing.
- Editing this file while the server is running may corrupt data.