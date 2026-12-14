# 🎮 ModelFramework

A lightweight, extensible Paper plugin framework that turns **BetterModel** models into interactive world objects — crates, furniture, machines, doors, decorations, or anything else you can define in YAML.

> **ModelFramework is not a crate plugin.** It is a generic framework; crates are just one example.

[![Latest release](https://img.shields.io/github/v/release/rconpilot/ModelFramework)](https://github.com/rconpilot/ModelFramework/releases/latest)

---

## ⚠️ Premium Plugin

> **This repository contains a LIMITED public version of ModelFramework.**
>
> The complete version, with the full feature set, future updates, priority support, and a commercial server usage license, is the proprietary Premium edition.
>
> **What's different in Premium?**
> - Complete feature set
> - Priority support and updates
> - Commercial server usage license

---

## 🎬 Demo

![ModelFramework Demo](assets/demo.gif)

---

## ✨ Features

- **YAML-based object definitions** — define objects entirely through configuration files, no code needed
- **BetterModel integration** — built on the BetterModel 3.3.0+ API
- **Animation system** — trigger model animations on interaction, with looping control
- **Smart interaction** — `RIGHT_CLICK`, `LEFT_CLICK`, and shift variants, with optional item requirements
- **Item providers** — Vanilla, Oraxen, ItemsAdder, and Nexo items as interaction keys
- **Item check modes** — require the item in hand (`HAND`) or anywhere in the inventory (`INVENTORY`), with optional consumption
- **State machine** — per-instance states; animations can require a state and move the object to a new one
- **Permission conditions** — gate any animation behind a permission node
- **Smart rotation** — placed models automatically face the player
- **Scale & offset** — per-object model scale, XYZ offset, and rotation offset
- **Category GUI** — browse and pick objects from an in-game menu
- **Instance persistence** — placed objects survive server restarts and chunk reloads
- **Security** — OP-only placement by default; framework items are removed from non-OP inventories
- **Action system** — play sounds, send messages, and run commands (as console or player) on triggers
- **Cooldowns** — per-player, per-instance interaction cooldowns
- **Performance** — fully event-driven, no tick loops
- **Smart dual-engine rendering** — with ViaVersion + ModelEngine installed, clients below 1.21.4 see the ModelEngine rendering while modern clients see BetterModel
- **Resource generator** — auto-generates item resource files for Nexo, ItemsAdder, and Oraxen

---

## 📋 Requirements

| Dependency | Version | Required |
|---|---|---|
| **Paper** | 1.21.1+ | ✅ Yes |
| **Java** | 25+ | ✅ Yes |
| **BetterModel** | 3.3.0+ | ✅ Yes |
| **Oraxen** | 1.207.0+ | ❌ Optional (item provider) |
| **ItemsAdder** | 3.6.x | ❌ Optional (item provider) |
| **Nexo** | 1.0.0+ | ❌ Optional (item provider) |
| **PlaceholderAPI** | 2.11.6+ | ❌ Optional |
| **ViaVersion** | 5.0.0+ | ❌ Optional (dual-engine) |
| **ModelEngine** | R4.2.0+ | ❌ Optional (dual-engine) |

---

## 📥 Installation

1. Install **BetterModel** 3.3.0+ on your Paper 1.21.1+ server (Java 25).
2. Download `ModelFramework-1.1.1.jar` from the [latest release](https://github.com/rconpilot/ModelFramework/releases/latest) and drop it into `plugins/`.
3. Restart the server. ModelFramework creates its config and example objects on first start.
4. Add your BetterModel models (`.bbmodel` files) as usual, then define objects that reference them — see the quick start below.

---

## 🚀 Quick Start

1. Put a model in BetterModel, e.g. `common_crate` with animations `animation.common_crate.open` and `animation.common_crate.idle`.
2. Define an object in `plugins/ModelFramework/objects/` (any `.yml` file in that folder is loaded):

```yaml
common_crate:
  display:
    name: "&f✦ Common Crate"
    material: CHEST
    lore:
      - "&7Right-click to place"
    slot: 10

  model:
    id: common_crate
    scale: 1.0
    offset-x: 0.0
    offset-y: 0.0
    offset-z: 0.0
    rotation-offset: 0

  placement:
    type: BLOCK
    base-material: BARRIER

  state:
    initial: DEFAULT

  animations:
    open:
      animation: animation.common_crate.open
      loop: false
      trigger:
        type: RIGHT_CLICK
      item:
        provider: oraxen
        id: "Common Key"
        consume: true
        check: HAND
      cooldown:
        time: 2
      actions:
        - type: SOUND
          sound: entity.firework_rocket.blast
          volume: 1.0
          pitch: 1.2

    idle:
      animation: animation.common_crate.idle
      loop: false
      trigger:
        type: RIGHT_CLICK
      item:
        required: false
      cooldown:
        time: 1
      actions:
        - type: SOUND
          sound: entity.villager.no
          volume: 0.5
          pitch: 1.2
```

3. Run `/model reload`, then `/model gui` to pick the object, or `/model give common_crate` to get its placement item.
4. Place it in the world (OP by default). Players can now right-click it: with a Common Key in hand it plays the open animation and consumes the key; without one it plays the idle response.

The shipped `objects/examples.yml` contains four ready-made crate definitions (common, rare, epic, legendary) you can copy and adapt.

---

## 📁 File Structure

```text
plugins/
└── ModelFramework/
    ├── config.yml
    ├── objects/
    │   ├── examples.yml
    │   └── your-objects.yml
    └── data/
        └── instances.yml
```

---

## ⚙️ Configuration

### `config.yml`

```yaml
debug: false

gui:
  title: "&8⬛ Model Selector"
  size: 54

defaults:
  cooldown: 3

storage:
  auto-save: 5

messages:
  prefix: "&7[&bModelFW&7] "
  no-permission: "&cYou don't have permission!"
  object-not-found: "&cObject not found: &e%object%"
  placed: "&aObject &e%object% &aplaced successfully!"
  removed: "&cObject removed!"
  cooldown: "&cPlease wait &e%time% &cseconds!"
  reload: "&aConfiguration reloaded! &7(%time%ms)"
  item-given: "&aYou received &e%object%&a!"
  missing-item: "&cYou need &e%item% &cto do this!"
  no-console: "&cThis command can only be used by players!"
  inspect-header: "&7&m----------&r &bInstance Info &7&m----------"
  inspect-none: "&cNo instance found at target location."
  debug-enabled: "&aDebug mode enabled!"
  debug-disabled: "&cDebug mode disabled!"
```

### Object definition reference

| Section | Key | Default | Meaning |
|---|---|---|---|
| `display` | `name` | `&f<id>` | Item display name (legacy `&` colors) |
| | `material` | `STONE` | Placement item material |
| | `lore` | — | Placement item lore lines |
| | `slot` | `0` | GUI slot |
| `model` | `id` | object id | BetterModel model id |
| | `scale` | `1.0` | Model scale |
| | `offset-x/y/z` | `0.0` | Position offset |
| | `rotation-offset` | `0.0` | Extra yaw in degrees |
| `placement` | `type` | `BLOCK` | Placement type |
| | `base-material` | `BARRIER` | Block placed under the model |
| `state` | `initial` | `DEFAULT` | State new instances start in |
| `animations.<name>` | `animation` | animation name | BetterModel animation id |
| | `loop` | `false` | Loop the animation |
| | `trigger.type` | `NONE` | See trigger types below |
| | `item.required` | `true` | Whether an item is needed |
| | `item.provider` | `vanilla` | `vanilla`, `oraxen`, `itemsadder`, or `nexo` |
| | `item.id` | — | Item id within the provider |
| | `item.consume` | `false` | Consume one item on use |
| | `item.check` | `INVENTORY` | `HAND` or `INVENTORY` |
| | `state.required` | — | Instance must be in this state |
| | `state.after` | — | State the instance moves to after playing |
| | `conditions.permission` | — | Permission the player must have |
| | `cooldown.time` | `defaults.cooldown` | Cooldown in seconds |
| | `actions` | — | List of actions, see below |

### Trigger types

| Trigger | Description |
|---|---|
| `RIGHT_CLICK` | Right-click on the object |
| `LEFT_CLICK` | Left-click on the object |
| `SHIFT_RIGHT_CLICK` | Shift + right-click |
| `SHIFT_LEFT_CLICK` | Shift + left-click |
| `NONE` | No player trigger |

### Action types

| Action | Fields | Description |
|---|---|---|
| `SOUND` | `sound`, `volume`, `pitch` | Play a Minecraft sound |
| `MESSAGE` | `message` | Send a message to the player |
| `COMMAND` | `command`, `executor` (`CONSOLE` or `PLAYER`) | Run a command |

---

## 🎯 How It Works

```text
YAML object definition
        ↓
GUI → select object → receive placement item
        ↓
Place item in world (OP only by default)
        ↓
BetterModel model spawns on the placed block
        ↓
Player interacts → checks (state / item / permission / cooldown)
        ↓
Animation plays + actions run + state updates
```

---

## 🔧 Commands

Aliases: `/mf`, `/modelfw`

| Command | Description |
|---|---|
| `/model gui` | Open the object selector GUI |
| `/model give <object>` | Get an object's placement item |
| `/model reload` | Reload configuration and object definitions |
| `/model list` | List registered objects and active instance count |
| `/model inspect` | Inspect the instance at the block you're looking at |
| `/model remove` | Remove the instance at the block you're looking at |
| `/model debug` | Toggle debug mode |

## 🔐 Permissions

| Permission | Default | Description |
|---|---|---|
| `modelframework.admin` | OP | Full access, including all `/model` subcommands |
| `modelframework.gui` | OP | Access to the object selector GUI |
| `modelframework.place` | OP | Permission to place objects |
| `modelframework.interact` | Everyone | Permission to interact with placed objects |

---

## 📊 Use Cases

| Use case | How |
|---|---|
| Crates | Model + open animation + key requirement |
| Doors | Model + open/close animations + state toggle |
| Furniture | Model + scale/offset |
| Machines | Model + start/stop animations + item fuel |
| Decorations | Model + looping idle animation |
| NPCs | Model + click response + command actions |
| Shops | Model + click trigger + command |

## 🔒 Security

- Only players with `modelframework.place` (OP by default) can place framework objects.
- Framework items found in the inventories of players without placement permission are removed automatically.

---

## 🔨 Building from Source

Requires **JDK 25** and Maven:

```bash
mvn package
```

The plugin jar is produced in `target/`. All integrations (BetterModel, Oraxen, ItemsAdder, Nexo, PlaceholderAPI, ViaVersion, ModelEngine) are `provided`-scope dependencies.

---

## 📄 License

This project is provided under the ModelFramework License — see [LICENSE](LICENSE) for the full text.

Summary:

- ✅ View source code
- ✅ Use on personal/private servers
- ✅ Modify privately
- ❌ Redistribute or republish
- ❌ Resell or sublicense
- ❌ Use in commercial projects without permission
- ❌ Claim as your own work

The complete Premium version is proprietary.

---

## 🙏 Credits

- **BetterModel** — model rendering engine
- **Paper** — server platform
- **Oraxen / ItemsAdder / Nexo** — custom item support (optional)
- **ViaVersion / ModelEngine** — dual-engine rendering for older clients (optional)

## 📞 Support

- **Issues:** [GitHub Issues](https://github.com/rconpilot/ModelFramework/issues)
- **Changelog:** [CHANGELOG.md](CHANGELOG.md)

---

*ModelFramework — turn any BetterModel model into an interactive world object.*
