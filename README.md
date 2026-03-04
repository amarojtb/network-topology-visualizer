# Network Topology Visualizer

An interactive force-directed graph built with **D3.js** for exploring network topologies. Ships with a tech ecosystem dataset of 42 nodes and 90+ connections — easily replaceable with your own data.

## Preview

![Graph](https://img.shields.io/badge/status-ready-brightgreen) ![D3.js](https://img.shields.io/badge/D3.js-v7-orange) ![License](https://img.shields.io/badge/license-MIT-green)

## Features

- 🔗 **Force-Directed Layout** — D3.js physics simulation with realistic spring forces
- 🖱️ **Interactive** — Drag nodes, zoom/pan, hover to highlight connections
- 🔍 **Search** — Find and highlight nodes by name in real-time
- 🏷️ **Category Filters** — Toggle visibility by node category
- ✨ **Animated Particles** — Flowing particles along connections
- 🎨 **Hover Effects** — Dims unconnected nodes to focus on relationships
- 🌗 **Light/Dark Theme** — Toggle with localStorage persistence
- 📱 **Responsive** — SVG scales to any viewport size

## Quick Start

```bash
git clone https://github.com/amarojtb/network-topology-visualizer.git
cd network-topology-visualizer
open index.html
```

No build tools, no npm install — just open in a browser.

## Customization

All data lives in the `GRAPH_CONFIG` object at the top of `index.html`:

### Define Categories

```javascript
categories: {
  'Frontend':  { color: '#22d3ee' },
  'Backend':   { color: '#34d399' },
  'Database':  { color: '#a78bfa' },
  // Add your own categories...
}
```

### Add Nodes

```javascript
nodes: [
  { id: 'React',     category: 'Frontend', size: 18 },
  { id: 'Node.js',   category: 'Backend',  size: 16 },
  { id: 'PostgreSQL', category: 'Database', size: 14 },
  // Add your own nodes...
]
```

| Property | Description |
|----------|-------------|
| `id` | Unique node identifier (also used as label) |
| `category` | Must match a key in `categories` |
| `size` | Node radius in pixels (10-20 recommended) |

### Add Connections

```javascript
links: [
  { source: 'React',   target: 'Node.js',    strength: 3 },
  { source: 'Node.js', target: 'PostgreSQL',  strength: 2 },
  // Add your own links...
]
```

| Property | Description |
|----------|-------------|
| `source` | ID of the source node |
| `target` | ID of the target node |
| `strength` | Line thickness (1-5 recommended) |

### Physics Settings

```javascript
physics: {
  chargeStrength: -300,   // Repulsion between nodes (more negative = more spread)
  linkDistance: 120,       // Ideal distance between connected nodes
  collisionRadius: 35     // Minimum distance between nodes
}
```

## Use Cases

- **Tech Stack Maps** — Visualize technology relationships
- **Org Charts** — Show team/department connections
- **Knowledge Graphs** — Map concept relationships
- **Network Diagrams** — Display infrastructure topology
- **Dependency Trees** — Show package/module dependencies

## Architecture

```
index.html (single file)
├── CSS Custom Properties (theming)
├── HTML (SVG container + controls)
└── JavaScript
    ├── GRAPH_CONFIG (your data goes here)
    ├── D3 Force Simulation (physics)
    ├── SVG Rendering (nodes, links, labels)
    ├── Interaction (drag, zoom, search, filters)
    └── Particle Animation (link decorations)
```

## Dependencies

- [D3.js v7](https://d3js.org/) (loaded via CDN)

## License

MIT — free to use in personal and commercial projects.
