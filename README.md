# Zigbee Capabilities Scanner

Help the next person know what a Zigbee device really does before they buy it.

This small card for Home Assistant checks what your Zigbee devices support (their clusters, attributes and, where your system can ask, their commands) and shares it with the [Zigbee Capabilities Database](https://zigbee.solgaard.uk). It works with **ZHA** and **Zigbee2MQTT**.

> Tell me what works and what doesn't in [Issues](https://github.com/hsolgaard/zigbee-capabilities-scanner/issues).

## Why this exists

Zigbee is a really useful standard, but a lot of devices don't implement it fully, and binding is where it shows most: one remote works with a light directly, another accepts the binding and ignores it, a third only works through a group. This project is three connected parts, with three aims:

1. **Make binding easy.** [ZHA Bindings Manager](https://github.com/hsolgaard/zha-bindings-manager-integration) (ZHA) and [Zigbee Network Manager](https://github.com/hsolgaard/zigbee-network-manager-integration) (Zigbee2MQTT) let you create and see bindings, and spot problems in your network, without needing to know the Zigbee internals.
2. **Pool what owners find.** The [Zigbee Capabilities Database](https://zigbee.solgaard.uk) collects what happens in real homes, so you can see which devices actually work together before you buy or bind them. The [Zigbee Capabilities Scanner](https://github.com/hsolgaard/zigbee-capabilities-scanner) lets you contribute without either manager.
3. **Give manufacturers clear evidence.** When many homes report the same problem, it's hard to ignore. More in the [Guide](https://zigbee.solgaard.uk/guide.html#why).

## What it does

- Lists your Zigbee devices, by room.
- Shows which models the database already has, and which it doesn't. Those are the most useful to share.
- **Check and share** asks the device what it supports, shows you the result, and opens a prefilled GitHub issue for you to submit. Nothing is sent until you do.

That's all it does: no bindings, no network map, no settings to manage. For those, see [ZHA Bindings Manager](https://github.com/hsolgaard/zha-bindings-manager-integration) (ZHA) or [Zigbee Network Manager](https://github.com/hsolgaard/zigbee-network-manager) (Zigbee2MQTT).

## What's shared

- The device's model, firmware, clusters, attributes and commands, plus the system it ran on (ZHA or Zigbee2MQTT, versions, coordinator firmware).
- A random installation ID, so the database can count homes rather than submissions. It isn't based on any address.
- **Never** Zigbee or IP addresses, device or room names, or Home Assistant entity IDs.

It's submitted as a GitHub issue under your own account, so your GitHub username is public. Everything shared is published as open data (CC0).

## What you need

Home Assistant with an administrator account, and **one** of these, depending on which you use for Zigbee:

- **If you use ZHA:** [zha-toolkit](https://github.com/mdeweerd/zha-toolkit), installed from HACS. It's what asks the device.
- **If you use Zigbee2MQTT:** Zigbee2MQTT connected to Home Assistant through Home Assistant's MQTT integration. Nothing else to install.

## Install

### HACS (custom repository)

1. HACS → ⋮ → **Custom repositories**. Add `https://github.com/hsolgaard/zigbee-capabilities-scanner`, type **Dashboard**.
2. Search for **Zigbee Capabilities Scanner** and download it.
3. Reload your browser.

### By hand

1. Copy `zigbee-capabilities-scanner.js` into your Home Assistant `config/www/` folder.
2. Settings → Dashboards → ⋮ → **Resources** → Add resource: `/local/zigbee-capabilities-scanner.js`, type **JavaScript module**.

## Add the card

```yaml
type: custom:zigbee-capabilities-scanner-card
```

It uses ZHA if it's running, otherwise Zigbee2MQTT. If you run both, a link switches between them, or set it:

```yaml
type: custom:zigbee-capabilities-scanner-card
system: zigbee2mqtt
```

With Zigbee2MQTT on a base topic other than `zigbee2mqtt`, add `base_topic: my-zigbee`.

## Source

Built from the [ZHA Bindings Manager source](https://github.com/hsolgaard/zha-bindings-manager), which holds all three cards. This repository holds the released builds.

## Licence

Released under the [GNU Affero General Public License v3.0](LICENSE). You can use, study, change and share it. If you share a changed version, or run one for others, you must publish your source under the same licence and keep the credits intact.

Copyright © 2026 Hans Solgaard.
