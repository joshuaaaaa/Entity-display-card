# Entity Display Card

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/custom-components/hacs)
[![License](https://img.shields.io/github/license/joshuaaaaa/Entity-display-card)](https://github.com/joshuaaaaa/Entity-display-card/blob/main/LICENSE)

[Česká verze](README.cs.md) | **English**

Advanced custom card for Home Assistant with automatic filters, graphs and entity visualizations.

<img width="554" height="335" alt="image" src="https://github.com/user-attachments/assets/bad9f85e-217b-4b83-904a-b7c87298bcef" />

## ✨ Features

- 🔍 **Automatic filters** - Filter entities by device_class, domain, area, floor
- 📊 **Historical graphs** - Display history with smooth curves (inspired by mini-graph-card)
- 🎨 **5 layouts** - List, Grid, Gauge, Compact, Detailed
- 🌈 **Color ranges** - Automatic colors and icons based on values
- ⚠️ **Warnings** - Alerts for critical values (low battery, high CO₂, etc.)
- 🌐 **Multilingual** - Czech / English
- 📱 **Responsive** - Adapts to screen size
- 🚫 **Entity exclusion** - Option to exclude specific entities from display
- ⚙️ **Fully configurable** - Editor with 5 tabs for easy configuration

## 📦 Installation

### HACS (recommended)

1. Open HACS in Home Assistant
2. Go to "Frontend"
3. Click "..." in the top right
4. Select "Custom repositories"
5. Add URL: `https://github.com/joshuaaaaa/Entity-display-card`
6. Category: `Lovelace`
7. Click "Add"
8. Find "Entity Display Card" in the list and click "Download"
9. Restart Home Assistant
10. Clear browser cache (Ctrl+F5)

### Manual installation

1. Download `entity-display-card.js` from [latest release](https://github.com/joshuaaaaa/Entity-display-card/releases)
2. Copy the file to `config/www/entity-display-card.js`
3. Add to `configuration.yaml`:

```yaml
lovelace:
  resources:
    - url: /local/entity-display-card.js
      type: module
```

4. Restart Home Assistant
5. Clear browser cache (Ctrl+F5)

## 🚀 Quick Start

> ⚠️ **Performance Warning**: If many entities are found (50+), it may slow down the system. Use `max_entities` to limit the number of displayed entities or add more specific filters.

### Basic example

```yaml
type: custom:entity-display-card
title: "Home Temperatures"
layout: list
filter:
  device_class:
    - temperature
```

### With graphs

```yaml
type: custom:entity-display-card
title: "Home Climate"
layout: detailed
show_graph: true
graph_hours: 24
group_by: area
filter:
  device_class:
    - temperature
    - humidity
```

### Grid layout

```yaml
type: custom:entity-display-card
title: "Sensors"
layout: grid
columns: 2
group_by: type
filter:
  device_class:
    - temperature
    - humidity
    - battery
```

## 📖 Configuration

### Basic parameters

| Parameter | Type | Default | Description |
|----------|-----|---------|-------|
| `type` | string | **required** | `custom:entity-display-card` |
| `title` | string | - | Card title |
| `layout` | string | `list` | Layout type: `list`, `grid`, `gauge`, `compact`, `detailed` |
| `columns` | number | `2` | Number of columns (for grid and compact) |
| `group_by` | string | `none` | Group by: `type`, `area`, `floor`, `none` |
| `show_header` | boolean | `true` | Show header |
| `show_icon` | boolean | `true` | Show icons |
| `show_name` | boolean | `true` | Show entity names |
| `show_state` | boolean | `true` | Show states |
| `show_unit` | boolean | `true` | Show units |
| `show_last_changed` | boolean | `false` | Show last changed time |
| `show_graph` | boolean | `false` | Show graphs (detailed layout only) |

### Sorting

| Parameter | Type | Default | Description |
|----------|-----|---------|-------|
| `sort_by` | string | `name` | Sort by: `name`, `state`, `last_changed`, `area` |
| `sort_reverse` | boolean | `false` | Reverse order |
| `max_entities` | number | `10` | Maximum number of displayed entities |
| `ignore_invalid` | boolean | `false` | Ignore invalid states (unknown, unavailable, etc.) |

> ⚠️ **Performance Warning**: If many entities are found (50+), it may slow down the system. Use `max_entities` to limit the number of displayed entities or add more specific filters.

### Filters

```yaml
filter:
  device_class:
    - temperature
    - humidity
  domain:
    - sensor
  include:
    - domain: sensor
      device_class: temperature
      area: living_room
  exclude:
    - entity_id: sensor.temp_outside
```

### Entity exclusion

You can directly select entities that should not be displayed:

```yaml
entities:
  - sensor.temp_bedroom
  - sensor.temp_kitchen
exclude_entities:
  - sensor.temp_outside  # Don't want to display this entity
  - sensor.temp_garage
```

### Graph configuration

| Parameter | Type | Default | Description |
|----------|-----|---------|-------|
| `graph_type` | string | `line` | Graph type: `line`, `area`, `bar` |
| `graph_hours` | number | `24` | Number of history hours |
| `graph_height` | number | `100` | Graph height in pixels |
| `graph_line_color` | string | `var(--primary-color)` | Line color (hex or CSS variable) |
| `graph_fill` | boolean | `true` | Fill area under curve |

## 🎨 Layouts

### List
Classic list of entities with icons and values.

```yaml
type: custom:entity-display-card
layout: list
```

### Grid
Grid of cards with icons and values.

```yaml
type: custom:entity-display-card
layout: grid
columns: 2
```

### Gauge
Visualization with progress bars.

```yaml
type: custom:entity-display-card
layout: gauge
```

### Compact
Compact display with icon and value only.

```yaml
type: custom:entity-display-card
layout: compact
columns: 3
show_name: false
```

### Detailed
Detailed display with graphs and metadata.

```yaml
type: custom:entity-display-card
layout: detailed
show_graph: true
graph_hours: 24
```

## 📊 Supported Sensor Types

The card has preset configurations for these types:

| Type | Device Class | Icon | Color Ranges |
|-----|--------------|-------|-----------------|
| 🌡️ Temperature | `temperature` | mdi:thermometer | 5 ranges (-∞ to 10°C: ❄️, 10-18°C: 🥶, 18-24°C: ✅, 24-28°C: 🌡️, 28+°C: 🔥) |
| 💧 Humidity | `humidity` | mdi:water-percent | 5 ranges (0-30%: ⚠️, 30-40%: ↓, 40-60%: ✅, 60-70%: ↑, 70+%: ⚠️) |
| 🔋 Battery | `battery` | mdi:battery | 5 ranges (0-10%: 🚨, 10-20%: ⚠️, 20-50%: 📊, 50-80%: ✅, 80+%: 🔋) |
| 📊 Pressure | `pressure` | mdi:gauge | 4 ranges |
| 💡 Illuminance | `illuminance` | mdi:brightness-5 | 5 ranges |
| ⚡ Power | `power` | mdi:flash | 4 ranges |
| 🔌 Energy | `energy` | mdi:lightning-bolt | 4 ranges |
| 🌫️ CO₂ | `carbon_dioxide` | mdi:molecule-co2 | 5 ranges (0-600: ✅, 600-800: 📊, 800-1000: ⚠️, 1000-1500: 🚨, 1500+: ☠️) |
| 🌬️ VOC | `volatile_organic_compounds` | mdi:air-filter | 5 ranges |
| 🌫️ PM2.5 | `pm25` | mdi:dots-hexagon | 4 ranges |
| 📶 Signal Strength | `signal_strength` | mdi:wifi | 4 ranges |

Each type has:
- ✅ Preset icon
- 🎨 Color ranges by value
- ⚠️ Automatic warnings at critical values
- 📊 Graph support (where it makes sense)

## 💡 Usage Examples

### All temperature sensors

```yaml
type: custom:entity-display-card
title: "Home Temperatures"
layout: grid
columns: 2
filter:
  device_class:
    - temperature
```

### Home climate (temperature + humidity)

```yaml
type: custom:entity-display-card
title: "Home Climate"
layout: detailed
group_by: area
show_graph: true
filter:
  device_class:
    - temperature
    - humidity
```

### Low batteries

```yaml
type: custom:entity-display-card
title: "Batteries to Replace"
layout: list
sort_by: state
filter:
  device_class:
    - battery
```

### Gauge display of all sensors

```yaml
type: custom:entity-display-card
title: "Sensor Overview"
layout: gauge
group_by: type
filter:
  device_class:
    - temperature
    - humidity
    - pressure
    - illuminance
    - battery
```

### Compact overview

```yaml
type: custom:entity-display-card
title: "Quick View"
layout: compact
columns: 3
show_name: false
filter:
  device_class:
    - temperature
    - humidity
    - battery
```

### With specific entity exclusion

```yaml
type: custom:entity-display-card
title: "Temperatures (without outdoor)"
layout: list
filter:
  device_class:
    - temperature
exclude_entities:
  - sensor.temp_outside
  - sensor.temp_garage
```

## 🛠️ Development

### Requirements

- Node.js 18+
- npm

### Build

```bash
npm install
npm run build
```

### Watch mode

```bash
npm run watch
```

## 📝 Changelog

### v1.0.0
- ✨ First release
- 📊 Graphs with smooth curves
- 🎨 5 layouts
- 🌈 Color ranges for 11 sensor types
- 🌐 Czech and English localization
- 🚫 Option to exclude specific entities

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

## 📄 License

[MIT](LICENSE)

## 🙏 Acknowledgments

- Inspired by [mini-graph-card](https://github.com/kalkih/mini-graph-card) for graphs
- Inspired by (https://github.com/thomasloven/lovelace-auto-entities)) 
- Thanks to the Home Assistant community

---


## Support

If you like this card, please ⭐ star this repository!

Found a bug or have a feature request? Please open an issue.



## http://buymeacoffee.com/jakubhruby


<img width="150" height="150" alt="qr-code" src="https://github.com/user-attachments/assets/2581bf36-7f7d-4745-b792-d1abaca6e57d" />
