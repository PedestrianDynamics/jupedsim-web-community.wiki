# Web-Based JuPedSim: Browser-Based Pedestrian Crowd Simulation

**A free, browser-based interface for pedestrian crowd dynamics research and evacuation analysis.**

[![Watch the video](https://img.youtube.com/vi/5uIujwpb09o/maxresdefault.jpg)](https://www.youtube.com/watch?v=5uIujwpb09o)

---

## Overview

Web-Based JuPedSim brings the power of the established [JuPedSim](https://www.jupedsim.org) crowd simulation engine directly to your browser. Designed for researchers, safety engineers, and educators, it enables rapid prototyping of pedestrian scenarios without software installation or configuration.

**Try it now:** [app.jupedsim.org](https://app.jupedsim.org)

---

## Key Capabilities

### Geometry Creation
- Intuitive drawing tools for walkable areas, walls, obstacles, exits, and start zones
- **DXF import** from CAD software
- **IFC (BIM) import** for architectural geometry extraction from building information models
- Blender-style precision drawing with axis locking (X/Y), typed dimensions, and snap-to-origin
- Background image overlay with scale calibration

### Simulation Models
Five pedestrian models covering different fidelity levels:

| Model | Best For |
|-------|----------|
| **Collision Free Speed (v1/v2)** | General crowd flow, egress analysis |
| **Generalized Centrifugal Force Model** | Dense crowds, turning scenarios |
| **Social Force Model** | Detailed pedestrian dynamics |
| **Anticipation Velocity Model** | Forward-looking path planning |

### Journey & Checkpoint System
- Define agent routes through waypoints
- **Waiting areas** with configurable pause durations
- **Throughput throttling** for modeling door flows (e.g., max 2 persons/sec)
- Visual indicators for rate-limited checkpoints

### Analytics & Visualization
- Real-time trajectory playback with adjustable speed
- **Density heatmaps** (Gaussian kernel method via PedPy)
- Speed distributions and evacuation curves
- Export to **SQLite** for custom analysis
- Batch simulations with multiple seeds for statistical robustness

---

## Recent Updates (February 2026)

- **IFC Import**: Full BIM workflow with storey selection and slice-based geometry extraction
- **Project Drag-and-DDrop**: Drop `.ifc`, `.dxf`, `.wkt` files directly onto canvas
- **Context-Aware Help**: FAB with dynamic help content based on current interaction mode
- **Copy/Paste**: Keyboard shortcuts (Ctrl+C/V) for duplicating elements with metadata
- **Improved Playback**: Memoized agent coloring eliminates frame drops
- **Distribution Enhancements**: Gaussian sampling for agent radius and speed
- **Results Export**: One-click ZIP download with agents.csv and trajectory.csv
- **Scenario Management**: Save scenarios as private or public; restore full simulation state

---

## Video Demonstrations

### Geometry Creation & Simulation Workflow

https://youtu.be/QmXZXGBNQdQ

Build a complete simulation from scratch: draw geometry, configure agent journeys, and run the simulation.

---

### Data Workflow: Simulation & IFC Imports

https://youtu.be/jGefsFr7pnE

Import existing JuPedSim results for visualization, parse IFC (BIM) files, and manage project files.

---

### Floating Action Button: Context-Aware Help

https://youtu.be/LYmQi43ENLg

The FIB provides real-time help text that updates as you switch contexts, plus built-in search.

---

### Journeys & Checkpoints

https://youtu.be/ya8x1S5MQIw

Define agent routes with checkpoints to control flow and waiting behavior.

---

### Blender-Style Precision Drawing

https://youtu.be/xPcirHnzqWc

Axis locking, typed dimensions, snap-to-origin, and live distance/angle tooltips for accurate geometry.

---

## Scientific Applications

- **Evacuation Analysis**: Test worst-case scenarios, compute evacuation times, identify bottlenecks
- **Bottleneck Identification**: Locate congestion points in floor plans before construction
- **Model Comparison**: Run identical scenarios across different pedestrian models to understand behavioral differences
- **Teaching & Research**: No installation barrier makes it ideal for courses on pedestrian dynamics
- **Integration**: Export to SQLite/Python (PedPy) for custom analysis pipelines

---

## Technical Details

- **Frontend**: React 19, Canvas-based drawing, Material-UI
- **Backend**: FastAPI (Python), Express/Node.js, JuPedSim simulation engine
- **Data Storage**: MongoDB for scenarios, German research infrastructure
- **Authentication**: Helmholtz AAI for institutional access
- **AI Assistant**: Helmholtz Blablador LLM with RAG-based knowledge retrieval

---

## Getting Started

1. Visit [app.jupedsim.org](https://app.jupedsim.org)
2. Log in with Helmholtz AAI (or continue as guest for basic features)
3. Draw your geometry or import a DXF/IFC file
4. Add start areas and define journeys
5. Select a model and run the simulation
6. Analyze results and export data

---

*Web-Based JuPedSim is an open-source experimental platform. Feedback and contributions welcome.*
