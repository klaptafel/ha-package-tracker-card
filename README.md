[![Made for Home Assistant](https://img.shields.io/badge/Made%20for-Home%20Assistant-blue?style=for-the-badge&logo=homeassistant)](https://www.home-assistant.io/)
[![marketplace_badge](https://img.shields.io/badge/Marketplace-Custom-orange.svg?style=for-the-badge)](https://contributors.home-assistant.io/marketplace/)
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/klaptafel/ha-package-tracker-card/total?style=for-the-badge)


# Package Tracker Card: Home Assistant parcel tracking card

> [!NOTE]
> This card is vibe coded

A Home Assistant Lovelace card that shows your packages from multiple carrier integrations in one clean, unified view.

[![Package Tracker Card](images/preview.png)](images/preview.png)

---

## Features

- **Works out of the box**: add the card with no configuration at all and it shows every package it recognizes automatically, no `sources` list required.
- **One card, multiple sources**: combine integrations from multiple carriers side by side, deduplicated automatically when the same parcel shows up through more than one source.
- **Expandable detail per package**: tracking code (tap to copy), full event timeline, and package size/weight when the carrier provides it.
- **Auto-detecting editor**: want to narrow the card down to specific integrations or accounts instead? Open the editor, click **+** next to a detected one, done. Multiple accounts of the same integration are detected and managed separately. No YAML required either way.
- **Recipient chip**: see whose package is whose on a shared, household card, auto-detected from the carrier where it reports one, or a name you set per account.
- **Filter & layout options**: filter by carrier, status, direction, or delivery window; single combined card or split incoming/outgoing cards.

---

## Installation

<!-- ha-marketplace:exclude-start -->
[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=klaptafel&repository=ha-package-tracker-card&category=plugin)

1. Go to **Marketplace** → three-dot menu → **Custom repositories**.
2. Enter `https://github.com/klaptafel/ha-package-tracker-card`, category **Dashboard**, click **Add**.
3. Find **Package Tracker Card** and click **Download**.
<!-- ha-marketplace:exclude-end -->

---

## Configuration

The visual editor covers everything: **Sources**, **Filter**, **Appearance**.

### Sources

`sources` is optional. Leave it empty (or omit it) and the card shows everything it recognizes automatically; use `filter` (below) to narrow that down per card instance. Add specific sources here instead to limit a card to just those.

- Any integration/carrier from [ha-parcel-integrations](https://github.com/ha-parcel-integrations) (e.g. PostNL, DHL, DPD) is detected automatically the moment it's installed.
- [jmdevita/parcel-ha](https://github.com/jmdevita/parcel-ha): a third-party aggregator covering several carriers generically; works alongside a carrier's own integration too, the card merges parcels automatically.

| Option    | Default  | Description                                                                                          |
| --------- | -------- | ----------------------------------------------------------------------------------------------------- |
| `sources` | `[]` | List of sources. An ha-parcel-integrations source just needs `entity`; others also need `type`. Empty or omitted shows everything auto-detected instead. |

Sharing one card between several people? Some carriers already report who a package is addressed to, shown automatically as a chip. Set a **Recipient** per account in the editor's **Sources** tab to override that, or to add a name where the carrier doesn't provide one.

### Filter

| Option        | Default | Description                                                                                  |
| ------------- | ------- | ---------------------------------------------------------------------------------------------- |
| `state`       | `all`   | `all`, `enroute`, or `delivered`.                                                               |
| `direction`   | -       | `incoming` or `outgoing`.                                                                      |
| `carriers`    | -       | Filter by one or more carrier codes, e.g. `[dpdgpcode]`. The editor offers these as a dropdown populated from your own sources; easier than looking codes up. The older singular `carrier` (string) still works for existing configs. |
| `slot_active` | `false` | Active delivery window only.                                                                   |
| `date_from`   | -       | Relative day, range start. `0` = today, `1` = tomorrow, `-1` = yesterday. Leave empty for no lower bound. The older single-day `date` still works for existing configs (same value on both ends). |
| `date_to`     | -       | Relative day, range end. Same scale as `date_from`. Leave empty for no upper bound.             |

### Hiding packages

| Option               | Default | Description                                                                                  |
| -------------------- | ------- | ---------------------------------------------------------------------------------------------- |
| `hide_tracker_entity` | -      | Entity ID of a to-do list helper used to remember which packages you've hidden.                |

Each item's expandable detail panel (packages and PostNL mail items alike) gets a "Hide"
button once `hide_tracker_entity` is set (tap it twice within a few seconds to confirm, to
guard against hiding one by accident). This card has no dedicated backend of its own, so
it borrows Home Assistant's built-in to-do list feature purely as storage: hiding an item
adds it as an item on that list, noting the date it was hidden in its description, and the
card simply filters out anything whose entry is on that list.

To set this up, create a new, empty to-do list first (**Settings > Devices & services >
Add integration > Local to-do**, or use this
[direct link](https://my.home-assistant.io/redirect/config_flow_start?domain=local_todo)),
then pick it in the card's editor (Filter tab). Use a list dedicated to this purpose, not
an existing shopping list or similar.

To bring a hidden package back, open that to-do list's own entity (its more-info dialog
shows the usual checklist) and check the item off -- the card treats only unchecked items
as hidden, so checking one off is all "unhiding" takes. You can clear out checked-off items
whenever you like; the card doesn't need them removed, that's just tidying.

### Editing a package's name

If a package's source integration offers an `update_contents` action (part of the shared
ha-parcel-integrations contract; most carriers in that family have it), its detail panel
gets an "Edit name" button. It opens a small dialog to type your own name for it; saving
calls that action, so the name is stored by the integration itself, not by this card.
Leaving it empty and saving resets it back to the automatically detected name.

### Appearance

**Layout**

| Option    | Default  | Description                                    |
| --------- | -------- | ---------------------------------------------- |
| `layout`  | `single` | `single` or `split`.                           |
| `max`     | `5`      | Maximum packages to show.                      |

**Show**

| Option            | Default | Description                                                                                   |
| ----------------- | ------- | ----------------------------------------------------------------------------------------------- |
| `recipient`       | `true`  | Recipient chip next to the carrier name, auto-detected or set per account (see the Sources section above). |
| `status`          | `true`  | Status line.                                                                                     |
| `carrier`         | `true`  | Carrier name.                                                                                    |
| `brand_icon`      | `true`  | Carrier logo. Requires [custom-brand-icons](https://github.com/elax46/custom-brand-icons).        |
| `details`         | `true`  | Expandable chevron with extra info per package: event timeline, tracking code, package size, or letter scan. |
| `badge`           | `true`  | Days until delivery on the icon.                                                                 |
| `location`        | `false` | Last known location.                                                                              |

**Behaviour**

| Option            | Default | Description                                |
| ----------------- | ------- | ------------------------------------------- |
| `dim_delivered`   | `true`  | Delivered packages at reduced opacity.      |
| `hide_when_empty` | `false` | Hide the card when there are no packages.   |
