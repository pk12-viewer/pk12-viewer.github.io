# Interactive Network Visualization

A dynamic, interactive network visualization built with p5.js and D3.js. This tool visualizes a graph-based system, loading data dynamically from a JSON source (`graph.json`) and simulating influence diffusion with real-time node interactions.

## Quick Reference: Code Structure

The [`index.html`](index.html) file (1103 lines) is organized into the following sections:

### Core Sections
- **[CONFIG & GLOBALS](index.html#L39-L88)** (Lines 39-88): Constants, state variables, DOM references
- **[SETUP & DATA](index.html#L99-L243)** (Lines 99-243): Initialization, data loading, event handlers
- **[PHYSICS](index.html#L343-L496)** (Lines 343-496): Diffusion algorithms, force calculations, weight decay
- **[GUI & INTERACTION](index.html#L500-L962)** (Lines 500-962): Rendering, user input, search, selection
- **[HELPERS](index.html#L1001-L1099)** (Lines 1001-1099): Visual rendering, utilities, image caching

### Key Functions by Category

#### Physics & Simulation
- [`updateForces()`](index.html#L250-L263) - Configure D3 force simulation
- [`diffusion(steps)`](index.html#L345-L367) - Local weight propagation
- [`globalDiffusion()`](index.html#L385-L421) - Random walk-based diffusion
- [`reseed()`](index.html#L472-L496) - Iterative decay to maintain hierarchy
- [`decayNodes()`](index.html#L447-L455) - Apply soft decay to all nodes
- [`softDecayWeight(w, maxw, isSelected)`](index.html#L437-L445) - Hyperbolic tangent decay function

#### Visual & Rendering
- [`draw()`](index.html#L501-L542) - Main p5.js render loop
- [`drawNodeVisual(n)`](index.html#L1003-L1048) - Render individual nodes with glow/images
- [`drawTooltip(n)`](index.html#L1063-L1077) - Render hover tooltips
- [`normalizeVisual()`](index.html#L369-L383) - Update visual properties from weights

#### User Interaction
- [`selectNode(node, selectOnly, center)`](index.html#L927-L951) - Handle node selection/deselection
- [`searchNodes(query)`](index.html#L885-L902) - Real-time search with fuzzy matching
- [`updatePanel(n)`](index.html#L544-L591) - Update side panel with node details

#### Data Management
- [`importGraph(data, silent)`](index.html#L768-L883) - Merge external graph data
- [`exportSelection()`](index.html#L703-L766) - Export selected subgraph
- [`trimLeafNodes()`](index.html#L265-L340) - Remove low-priority nodes for performance

#### UI Updates
- [`updateSelectedNodesList()`](index.html#L628-L675) - Refresh selected nodes display
- [`updateTopNodesList()`](index.html#L677-L701) - Refresh top nodes ranking
- [`createNodeListItem(node)`](index.html#L605-L626) - Create clickable list item

---

## Features

### 🎯 Core Functionality
- **Dynamic Data Loading**: Loads network data (nodes and links) from `graph.json`.
- **Interactive Network Graph**: Force-directed layout powered by D3.js.
- **Search System**: Real-time search to find nodes by name or ID, with keyboard navigation support.
- **Click-to-Reseed**: Click any node to trigger a diffusion process, spreading influence across the network.
- **Real-time Diffusion**: Weight propagation algorithm that simulates the spread of influence.
- **Focus System**: High-weight nodes are automatically drawn toward the center and highlighted.
- **Drag & Drop**: Manipulate nodes by dragging them around the canvas.
- **Export/Import**: Save your current selection (subgraph) and reload it later.
- **Static Toolbar**: Quick access to common actions (Import, Reload, Export).

### 🎨 Visual Design
- **Dark Theme**: Sleek black interface with green accent colors (`#00ff82`).
- **Dynamic Styling** - [`normalizeVisual()`](index.html#L369-L383): Node size (4-20px) and opacity scale with their calculated weight/influence.
  - **Radius**: `R_MIN + norm * (R_MAX - R_MIN)` (Line 375)
  - **Opacity**: `ALPHA_MIN + norm * (ALPHA_MAX - ALPHA_MIN)` (Line 376)
- **Glow Effects** - [`drawNodeVisual()`](index.html#L1003-L1048): High-weight nodes emit a subtle glow (Lines 1006-1011).
  - Shadow blur: `8-32px` based on weight above threshold
  - Only applied when `norm > THRESH_WEIGHT`
- **Image Integration** (Lines 1013-1028): Strong nodes display profile images if available in the data.
  - Circular clipping mask (Lines 1018-1022)
  - Image scaled to cover node area
  - Name overlay with shadow (Lines 1025-1027)
- **Responsive Layout**: Adapts to window size, with a side panel for detailed node information.
  - Canvas: `window.innerWidth - 320` (Line 125)
  - Resize handler: [`windowResized()`](index.html#L245-L248)
- **Visual Hierarchy**:
    - **Selected Nodes**: Strongest visual presence, bright green outline (Lines 1034-1041), centered.
    - **Strong Nodes**: High weight, larger size, glow effect, centered.
    - **Weak Nodes**: Smaller, dimmer, pushed to periphery.

### 📊 Data Visualization
- **Weight-based Scaling** - [`normalizeVisual()`](index.html#L369-L383): Visual properties (radius, opacity) directly reflect node influence.
- **Link Visualization** - [`draw()`](index.html#L511-L522): Connections fade based on the average weight of connected nodes.
  - Opacity: `0.03 + 0.35 * avg_norm` (calculated by [`linkRGBA()`](index.html#L1086-L1089))
  - Dimming: 35% opacity when hovering non-connected nodes (Line 521)
- **Tooltips** - [`drawTooltip()`](index.html#L1063-L1077): Hover over nodes to see quick labels.
  - Shown for selected, strong (`norm > THRESH_WEIGHT`), and hovered nodes (Lines 531-539)
  - Auto-positioned to stay within canvas bounds (Lines 1072-1073)
- **Detailed Side Panel** - [`updatePanel()`](index.html#L544-L591): Displays comprehensive information for the selected node.
  - Title and description (Line 549)
  - Profile image with lazy loading (Lines 550-553)
  - External links (Lines 554-556)
  - **Top 20 Relationships** (Lines 558-587): Sorted by edge weight descending
  - Metadata: degree, normalized weight, ID (Line 590)
- **Top Nodes List** - [`updateTopNodesList()`](index.html#L677-L701): Automatically displays the top 10 most influential unselected nodes.
  - Sorted by raw weight descending (Line 681)
  - Clickable to select and center (Lines 621-623 in [`createNodeListItem()`](index.html#L605-L626))
- **Selected Nodes List** - [`updateSelectedNodesList()`](index.html#L628-L675): Shows all currently selected nodes with unselect buttons.
  - Click to view details (Lines 651-658)
  - Click × to deselect (Lines 661-674)

## Technical Architecture

### Libraries Used
- **p5.js**: Canvas rendering and user interaction.
- **D3.js**: Force simulation (charge, collision, links), data manipulation, and scaling functions.

### Engineering Details

#### Data Format (`graph.json`)
The application expects a JSON file with the following structure:

```json
{
  "entities": [
    {
      "id": "unique-node-id",
      "meta": {
        "card": {
          "title": "Display Name",
          "description": "Short description",
          "image": "https://example.com/image.jpg",
          "links": [
            { "text": "Website", "href": "https://example.com" }
          ]
        },
        "weight": 0.5, // Optional initial weight
        "selected": false // Optional selection state
      }
    }
  ],
  "links": [
    {
      "source": "source-node-id",
      "target": "target-node-id",
      "w": 1.0 // Link weight
    }
  ]
}
```

#### Simulation Mechanics

The physics simulation uses `d3-force` with a custom hierarchy of forces implemented in [`updateForces()`](index.html#L250-L263):

##### 1. **Charge Force (Repulsion)** - Lines [252-256](index.html#L252-L256)
Nodes repel each other with varying strength based on their state:
- **Selected Nodes**: `-1000` (Very strong repulsion) - Constant [`SELECTED_BODY_CHARGE`](index.html#L68)
- **Strong Nodes** (norm > 0.5): `-400` (Medium repulsion) - Constant [`STRONG_BODY_CHARGE`](index.html#L67)
- **Normal Nodes**: `-80` (Weak repulsion) - Constant [`BODY_CHARGE`](index.html#L66)

The charge is dynamically calculated per node based on selection state and normalized weight.

##### 2. **Collision Force** - Line [257](index.html#L257)
Prevents node overlap using `d3.forceCollide()`:
- **Radius**: Node radius + 1.5px buffer
- **Strength**: `0.90` - Constant [`COLLIDE_STRENGTH`](index.html#L69)

##### 3. **Center Force** - Line [258](index.html#L258)
Global centering force that pulls all nodes toward the canvas center at `(width/2, height/2)`.

##### 4. **Focus Forces (X/Y)** - Lines [259-260](index.html#L259-L260)
Additional centering for high-weight nodes, calculated by [`focusStrength()`](index.html#L423-L428):
- **Threshold**: Nodes with `norm > THRESH_WEIGHT` (0.5)
- **Strength**: Scales linearly from 0 to [`FOCUS_STRENGTH_MAX`](index.html#L47) (0.5) based on how far above threshold
- **Formula**: `strength = 0.5 * (norm - 0.5) / (1 - 0.5)`

##### 5. **Selected Forces (X/Y)** - Lines [261-262](index.html#L261-L262)
Strong centering for selected and strong nodes, calculated by [`selectedStrength()`](index.html#L430-L435):
- **Selected Nodes**: [`SELECTED_CENTER_STRENGTH`](index.html#L48) = `0.8`
- **Strong Nodes** (norm > 0.5): `0.4` (50% of selected strength)
- **Normal Nodes**: `0`

##### 6. **Link Force** - Line [132](index.html#L132)
Maintains connections between linked nodes:
- **Distance**: [`LINK_DISTANCE`](index.html#L64) = `56px`
- **Strength**: [`LINK_STRENGTH`](index.html#L65) = `0.60`

---

#### Diffusion Algorithms

The system implements three distinct diffusion processes for weight propagation:

##### 1. **Local Diffusion** - [`diffusion(steps)`](index.html#L345-L367)
Spreads influence from selected nodes to their neighbors over multiple iterations.

**Process** (Lines 346-365):
1. For each step (default [`DIFFUSION_STEPS`](index.html#L51) = 4):
   - Snapshot current weights (Line 347)
   - For each node (Lines 348-364):
     - Get all neighbor weights multiplied by edge weights (Lines 353-356)
     - Sort neighbors by weighted value (Line 357)
     - Take top 10 neighbors (Line 359)
     - Calculate target: `sum(top10) / max(count(top10), 3)` (Lines 360-362)
     - Update weight: `new_weight = (target + old_weight) / 2` (Line 363)
2. Normalize visual properties (Line 366)

**Key Constants**:
- **Top N neighbors**: 10 (hardcoded, Line 359)
- **Minimum divisor**: 3 (prevents extreme values for low-degree nodes, Line 361)

##### 2. **Global Diffusion** - [`globalDiffusion()`](index.html#L385-L421)
Random walk-based diffusion that distributes weight based on network centrality.

**Phase 1: Standard Global Diffusion** (Lines 390-401):
- **Iterations**: `nodes.length / 4` (Line 387)
- **Process** (Lines 391-401):
  1. Pick random node
  2. Pick random neighbor from top 70% of adjacency list (Line 397, [`GLOBAL_DIFFUSION_LINK_TOPW`](index.html#L57) = 0.7)
  3. Add `0.05` to neighbor's weight (Line 399)

**Phase 2: Selected Node Diffusion** (Lines 403-418):
- **Iterations**: 30% of global steps (Line 405)
- **Process** (Lines 407-417):
  1. Pick random selected node
  2. Pick random neighbor from entire adjacency list
  3. Add `0.05` to neighbor's weight (Line 415)
- **Purpose**: Amplifies influence around user-selected nodes

**Trigger Points**:
- Initial setup (Line 138)
- Reload button click (Lines 156-158)
- Background canvas click (Line 237)
- During reseed iterations (Line 484)

##### 3. **Reseed Process** - [`reseed()`](index.html#L472-L496)
Iterative decay and diffusion to maintain visual hierarchy with limited strong nodes.

**Process**:
1. Identify strong unselected nodes (Lines 473-479): `norm > THRESH_WEIGHT && !selected`
2. While strong nodes exceed [`MAX_STRONG_NODES`](index.html#L55) (5) and iterations < [`MAX_RESEED_ITERATIONS`](index.html#L56) (20):
   - Decay all nodes (Line 483, calls [`decayNodes()`](index.html#L447-L455))
   - Run global diffusion (Line 484)
   - Normalize visuals (Line 485)
   - Recount strong nodes (Lines 487-493)
   - Increment iteration counter (Line 494)

**Triggered by**: [`reseedFromNode(node)`](index.html#L465-L470) when selecting a node (Line 946)

---

#### Weight Decay Mechanism

##### **Soft Decay Function** - [`softDecayWeight(w, maxw, isSelected)`](index.html#L437-L445)
Uses hyperbolic tangent for smooth, non-linear decay:

**Formula** (Lines 438-444):
```javascript
wn = w / maxw                                    // Normalize to 0..1
s = tanh(DECAY_GAIN * (wn - 0.5))               // -1..1, centered at 0.5
soft = (s + 1) / 2                               // Map to 0..1
decayed = DECAY_RESIDUAL + (1 - DECAY_RESIDUAL) * soft * wn
factor = isSelected ? SELECTED_DECAY_FACTOR : 1.0
return decayed * maxw * WEIGHT_RESEED_DECAY * factor
```

**Constants**:
- [`DECAY_GAIN`](index.html#L53) = `0.271828` (controls steepness of tanh curve)
- [`DECAY_RESIDUAL`](index.html#L54) = `0.037` (minimum weight floor)
- [`WEIGHT_RESEED_DECAY`](index.html#L52) = `0.45` (global decay multiplier)
- [`SELECTED_DECAY_FACTOR`](index.html#L60) = `0.9` (selected nodes decay slower)
- [`SELECTED_MIN_WEIGHT`](index.html#L61) = `0.3` (minimum weight for selected nodes)

##### **Decay Application** - [`decayNodes()`](index.html#L447-L455)
Applies soft decay to all nodes (Lines 448-454):
- Calculates max weight across all nodes
- Applies `softDecayWeight()` to each node
- Enforces minimum weights: `SELECTED_MIN_WEIGHT` for selected, `DECAY_RESIDUAL` for others

#### Node Trimming - [`trimLeafNodes()`](index.html#L265-L340)

To maintain performance with large datasets, the graph automatically trims itself when exceeding [`MAX_NODES`](index.html#L73) (4000).

**Algorithm** (Lines 265-340):
1. **Identify candidates** (Lines 266-278): Nodes with degree ≤ 2
2. **Sort by priority** (Lines 280-284):
   - Primary: Degree ascending (0 → 1 → 2)
   - Secondary: Weight ascending (lowest first)
3. **Calculate removal count** (Line 287): `min(candidates, nodes.length - MAX_NODES)`
4. **Build index mapping** (Lines 296-304): Map old indices to new indices
5. **Filter nodes** (Lines 306-312): Remove low-priority nodes
6. **Remap links** (Lines 314-327): Update source/target indices, remove orphaned links
7. **Rebuild adjacency list** (Lines 329-334): Reconstruct from filtered links
8. **Update globals** (Lines 336-339): Replace `nodes`, `links`, `adj` arrays

**Triggered by**: Initial setup if `nodes.length > MAX_NODES` (Lines 141-151)

#### Import/Export Logic

##### **Export** - [`exportSelection()`](index.html#L703-L766)
Creates a JSON file of the **selected nodes** + **1-hop neighbors** + **all internal links**.

**Process** (Lines 703-766):
1. **Validate selection** (Lines 704-707): Require at least one selected node
2. **Collect nodes** (Lines 709-724):
   - Add all selected nodes to export set (Line 714)
   - Add all 1-hop neighbors (Lines 717-724)
3. **Filter links** (Lines 729-747): Include only links where both endpoints are in export set
4. **Construct JSON** (Lines 749-756):
   - `entities`: Array of node objects with full metadata
   - `links`: Array of `{source, target, w}` objects
5. **Download** (Lines 758-765): Create data URL and trigger download as `graph_selection.json`

**Triggered by**: Export button click (Line 154)

##### **Import** - [`importGraph(data, silent)`](index.html#L768-L883)
Merges an external JSON file into the current graph.

**Process** (Lines 768-883):
1. **Validate format** (Lines 769-772): Check for `entities` and `links` arrays
2. **Merge nodes** (Lines 776-802):
   - Create map of existing nodes by ID (Line 777)
   - For each imported entity:
     - If ID exists: Skip (preserve existing, Line 781-782)
     - If new: Create node with random position, copy metadata (Lines 784-801)
   - Initialize weight to [`DECAY_RESIDUAL`](index.html#L54) if missing (Line 797)
3. **Merge links** (Lines 804-843):
   - Create map of existing links by `source-target` pair (Lines 805-816)
   - For each imported link:
     - If pair exists: Average weights (Lines 827-829)
     - If new: Add link (Lines 831-838)
4. **Rebuild adjacency list** (Lines 845-851): Reconstruct from merged links
5. **Update simulation** (Lines 853-856): Assign new nodes/links to D3 simulation
6. **Refresh visuals** (Lines 858-860): Run global diffusion and normalize
7. **Update UI** (Lines 862-863): Refresh selected/top nodes lists
8. **Show confirmation** (Lines 865-882): Alert with import statistics (unless silent mode)

**Triggered by**:
- Initial data load (Line 116, silent mode)
- Import button click (Lines 160-180)

## Configuration

Key parameters can be adjusted in the **CONFIG & GLOBALS** section of [`index.html`](index.html#L39-L88):

### Physics & Forces
| Parameter | Line | Default | Description |
|-----------|------|---------|-------------|
| [`LINK_DISTANCE`](index.html#L64) | 64 | 56 | Target distance between connected nodes (px) |
| [`LINK_STRENGTH`](index.html#L65) | 65 | 0.60 | Strength of link force (0-1) |
| [`BODY_CHARGE`](index.html#L66) | 66 | -80 | Repulsion strength for normal nodes |
| [`STRONG_BODY_CHARGE`](index.html#L67) | 67 | -400 | Repulsion strength for high-weight nodes |
| [`SELECTED_BODY_CHARGE`](index.html#L68) | 68 | -1000 | Repulsion strength for selected nodes |
| [`COLLIDE_STRENGTH`](index.html#L69) | 69 | 0.90 | Collision prevention strength (0-1) |
| [`ALPHA_DECAY`](index.html#L70) | 70 | 0.10 | Simulation cooling rate |

### Diffusion & Weight
| Parameter | Line | Default | Description |
|-----------|------|---------|-------------|
| [`DIFFUSION_STEPS`](index.html#L51) | 51 | 4 | Iterations for local weight propagation |
| [`WEIGHT_RESEED_DECAY`](index.html#L52) | 52 | 0.45 | Global decay multiplier on reseed |
| [`DECAY_GAIN`](index.html#L53) | 53 | 0.271828 | Steepness of tanh decay curve |
| [`DECAY_RESIDUAL`](index.html#L54) | 54 | 0.037 | Minimum weight floor for normal nodes |
| [`GLOBAL_DIFFUSION_LINK_TOPW`](index.html#L57) | 57 | 0.7 | Fraction of adjacency list used in global diffusion |

### Selection & Focus
| Parameter | Line | Default | Description |
|-----------|------|---------|-------------|
| [`THRESH_WEIGHT`](index.html#L46) | 46 | 0.5 | Normalized weight threshold for focus/glow effects |
| [`FOCUS_STRENGTH_MAX`](index.html#L47) | 47 | 0.5 | Maximum centering strength for high-weight nodes |
| [`SELECTED_CENTER_STRENGTH`](index.html#L48) | 48 | 0.8 | Centering strength for selected nodes |
| [`SELECTED_DECAY_FACTOR`](index.html#L60) | 60 | 0.9 | Decay multiplier for selected nodes (slower) |
| [`SELECTED_MIN_WEIGHT`](index.html#L61) | 61 | 0.3 | Minimum weight floor for selected nodes |
| [`MAX_STRONG_NODES`](index.html#L55) | 55 | 5 | Target count of strong nodes during reseed |
| [`MAX_RESEED_ITERATIONS`](index.html#L56) | 56 | 20 | Maximum reseed iterations to reach target |

### Visual
| Parameter | Line | Default | Description |
|-----------|------|---------|-------------|
| [`R_MIN`](index.html#L42) | 42 | 4 | Minimum node radius (px) |
| [`R_MAX`](index.html#L42) | 42 | 20 | Maximum node radius (px) |
| [`ALPHA_MIN`](index.html#L43) | 43 | 0.10 | Minimum node opacity (0-1) |
| [`ALPHA_MAX`](index.html#L43) | 43 | 0.99 | Maximum node opacity (0-1) |

### Performance
| Parameter | Line | Default | Description |
|-----------|------|---------|-------------|
| [`MAX_NODES`](index.html#L73) | 73 | 4000 | Maximum nodes before trimming triggers |

## File Structure

```
front/
├── index.html          # Main application (HTML/CSS/JS)
├── css.css             # Stylesheet
├── graph.json          # Data source (generated by scraper)
└── README.md           # Documentation
```

## Usage

1.  **Search** - [`searchNodes()`](index.html#L885-L902): Use the search bar in the side panel to find specific nodes.
    - Real-time fuzzy matching on node titles and IDs (Lines 886-900)
    - Keyboard navigation: Arrow keys, Enter, Escape (Lines 964-998)
2.  **Explore**: Hover over nodes to identify them.
    - Hover detection: [`pickNode()`](index.html#L1050-L1061)
    - Tooltip display: [`drawTooltip()`](index.html#L1063-L1077)
3.  **Interact** - [`selectNode()`](index.html#L927-L951): Click a node to select it. This triggers the diffusion process.
    - Adds to selection set (Line 944)
    - Triggers [`reseedFromNode()`](index.html#L465-L470) (Line 946)
    - Updates panel and lists (Lines 948-949)
    - Click again to deselect (Lines 935-941)
4.  **Inspect**: View detailed attributes, images, and links in the side panel.
    - Panel updated by [`updatePanel()`](index.html#L544-L591)
5.  **Tools**:
    - **Import (🢙)** (Lines 160-180): Load a JSON file to merge into the graph.
    - **Reload (⟳)** (Lines 156-158): Trigger a global diffusion reseed.
    - **Export (🖫)** (Line 154): Download the current selection as JSON.
6.  **Pan & Zoom**:
    - **Pan**: Click and drag on empty canvas (Lines 184-226)
    - **Drag Nodes**: Click and drag individual nodes (Lines 183-226)
    - Pan offset stored in `offsetX`, `offsetY` globals (Line 85)

## Browser Compatibility

- Requires a modern browser with Canvas and ES6 support.
- Tested on Chrome, Firefox, Safari, and Edge.
- **Note**: For local development, you must run this via a local server (e.g., `python3 -m http.server`) to allow loading `graph.json` due to CORS policies.

