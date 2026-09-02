# Cartography, Map Design, and Topology Visualization for Fleet Mapping

**Date:** 2026-09-02
**Tags:** `#fleet` `#cartography` `#visualization` `#topology` `#data-information` `#hummbl`

---

## Table of Contents

1. [Cartographic Design Principles](#1-cartographic-design-principles)
2. [Historical Map Aesthetics](#2-historical-map-aesthetics)
3. [Modern Data Cartography](#3-modern-data-cartography)
4. [Network Topology Visualization](#4-network-topology-visualization)
5. [Subway Map Design](#5-subway-map-design)
6. [Organizational Charts and Flow Diagrams](#6-organizational-charts-and-flow-diagrams)
7. [Space and Infrastructure Mapping](#7-space-and-infrastructure-mapping)
8. [Real-Time Mapping](#8-real-time-mapping)
9. [HUMMBL Fleet Mapping Needs](#9-hummbl-fleet-mapping-needs)
10. [Synthesis: Recommended Fleet Topology Visualization for HUMMBL](#synthesis-recommended-fleet-topology-visualization-for-hummbl)
11. [Sources](#sources)

---

## 1. Cartographic Design Principles

### Overview

Cartographic design is the discipline of making maps that communicate spatial information effectively — not merely "putting features on a map" but making deliberate decisions about projection, scale, generalization, and symbolization. The foundational insight is the **cartographic communication model**: a map is a channel transmitting information from a source through a cartographic encoding to a reader who decodes it. Arthur Robinson's *The Look of Maps* (1952) established that maps function to communicate to people. Successive models by Moles (1964), Board (1967), Koláčný (1969), and Ratajski (1971) formalized cartography as a communication science. Koláčný's model describes the map-maker transforming reality into symbols, the map as artifact, and the reader reconstructing a mental image — with "noise" (ambiguity, poor design, reader inexperience) degrading the signal at each stage.

ESRI identifies five primary design principles: **legibility**, **visual contrast**, **figure-ground organization**, **visual hierarchy**, and **proportion**. Generalization — selecting, simplifying, smoothing, aggregating, and classifying features — is the heart of cartography: tuning abstraction to suit the map's purpose. Scale (the ratio of map distance to ground distance) constrains detail and dictates generalization requirements.

### Key Examples

- **ESRI's five primary design principles** — legibility, visual contrast, figure-ground, visual hierarchy, proportion form a system for understanding relative importance on a map.
- **Koláčný's cartographic communication model (1969)** — reality → cartographic symbols → map → reader's mental image, with noise at each transformation. Eye-tracking studies have since verified this model by comparing map authors' reading strategies with novices'.
- **Generalization operations** — selection/omission, simplification, smoothing, aggregation, and classification each reduce detail while preserving essential character.

### Technical Details

- **Projection**: Transforming 3D surfaces to 2D. Choice (Mercator, Robinson, azimuthal) determines which properties (area, shape, distance, direction) are preserved vs. distorted.
- **Scale**: Expressed as a ratio (e.g., 1:250,000). Large scale = small area, high detail; small scale = large area, low detail.
- **Symbolization**: Point, line, area symbols; color schemes (sequential, diverging, qualitative); Bertin's visual variables (position, size, shape, value, color, orientation, texture).
- **Visual hierarchy**: Ordering elements by importance through size, color value, line weight, and placement.
- **Tools**: QGIS, ArcGIS Pro, Mapbox Studio, Maputnik; D3.js and MapLibre GL JS for programmatic web cartography.

### HUMMBL Crosswalk

The cartographic communication model maps directly onto fleet topology: "reality" is live fleet state; the "cartographer" is the visualization system; the "map" is the fleet display; the "reader" is the operator or monitoring agent. Noise enters when the visualization omits context, uses ambiguous symbols, or overwhelms with undifferentiated detail. Generalization is essential: at fleet-wide view, individual bus messages aggregate into flow bands; at host-detail view, individual messages become visible. Visual hierarchy should place the operator's current focus (a BLOCKED agent, a degraded host) at maximum contrast, with healthy background nodes receding. The fleet "scale" concept — fleet-wide overview vs. single-host detail vs. single-agent trace — should be an explicit zoom level with appropriate generalization at each.

---

## 2. Historical Map Aesthetics

### Overview

Historical cartography provides deep aesthetic inspiration. Old maps are beautiful because of functional constraints: limited surveying forced creative generalization, copperplate engraving imposed particular line quality, and the need to communicate power and commerce produced rich decorative elements.

**Portolan charts** (13th–16th century Mediterranean) used rhumb lines radiating from compass roses — an early network overlay on a geographic base. **Mappa mundi** placed a sacred center (Jerusalem) at the map's heart, organizing the world around a conceptual rather than geographic center. **Dutch Golden Age cartography** (late 16th–17th century) is the apex of copperplate atlas tradition: Gerardus Mercator (1512–1594) coined "atlas" and pioneered the Mercator projection; Joan Blaeu's 1648 *Nova Totius Terrarum Orbis Tabula* measured ~7 × 10 feet across 21 copperplate sheets, owned by Dutch East India Company merchants. **Japanese Edo-period cartography** produced maps of striking scale: Buddhist monk Rokashi Hotan's world maps placed Lake Anavatapta at the universe's center; Inō Tadataka (1745–1818) conducted the first scientific survey of Japan over 16 years, producing 214 sheets at three scales. **Polar projections** (azimuthal from a pole) appear across traditions, useful for showing radial relationships from a central point.

### Key Examples

- **Joan Blaeu, *Nova Totius Terrarum Orbis Tabula* (1648)** — wall map in two hemispheres, 21 copperplate sheets, ~7 × 10 feet. Convergence of commerce, science, and art.
- **Inō Tadataka's survey maps (1800–1816)** — 214 sheets at three scales (1:36,000, 1:216,000, 1:432,000) via traverse surveying. A model of multi-scale generalization.
- **Rokashi Hotan's Buddhist world map** — centers on Lake Anavatapta, reconciling geography with cosmology. A map's "center" is a design choice, not a geographic inevitability.

### Technical Details

- **Mercator projection**: Cylindrical conformal projection preserving angles but distorting area toward poles. Basis for web map tile pyramids (Web Mercator / EPSG:3857).
- **Copperplate engraving**: Fine line work, hatched terrain, decorative cartouches. Reproducible digitally with engraved-style fonts, hatched fills, ornamental borders.
- **Polar/azimuthal projections**: Project from a single point. Azimuthal equidistant preserves distance and direction from center — ideal for radial networks from a hub.
- **Rhumb lines**: Constant-bearing lines radiating from compass roses on portolan charts. Could inspire bus-message flow visualization.

### HUMMBL Crosswalk

The Dutch atlas tradition models HUMMBL's fleet atlas: a bound collection of maps at consistent style, each covering a different "region" (host, namespace, agent cluster). Inō's three-scale approach maps to fleet zoom levels: agent-level trace, host-level overview, fleet-wide view. The polar projection concept suggests a "bus-centric" radial map where the coordination bus sits at the pole and agents radiate outward — angular position encoding role, radial distance encoding activity. Portolan rhumb lines could visualize multi-path message routing. The mappa mundi lesson — choosing a conceptual center — suggests the fleet map's center should be context-dependent: the operator's focus, the bus, or a specific incident.

---

## 3. Modern Data Cartography

### Overview

Modern data cartography adapts traditional principles to statistical and thematic data on interactive web platforms. Core thematic map types: **choropleth maps** shade areas by a variable's value; **heat maps** show density as continuous color gradients; **flow maps** use directed lines of varying width for movement between origins and destinations; **dot density maps** place one dot per unit; **cartograms** distort geography so area encodes a variable's magnitude. The web stack is dominated by **D3.js** (geographic projections, path generation, scales), **MapLibre GL JS** (WebGL vector tile rendering with 3D terrain, globe projection, dynamic styling), and **Leaflet** (lightweight tile library). Newer tools like **cartokit** provide direct-manipulation interfaces generating MapLibre/Mapbox code.

### Key Examples

- **D3.js choropleth of US unemployment** — the canonical example: counties shaded by unemployment rate using a sequential color scale. Area = geography, fill color = data value.
- **MapLibre GL JS globe with heatmap and terrain** — MapLibre 6.x supports globe projection with terrain elevation, hillshade, and heatmap layers composited together.
- **GeoMorpher (MapLibre cartogram morphing)** — animates between regular geography and cartogram geometry using `flubber` interpolation, with position-synced multivariate glyph overlays.

### Technical Details

- **D3.js**: `d3-geo` provides projections and `d3.geoPath` for SVG path generation; `d3.scaleSequential`/`d3.scaleQuantize` for color encoding; `d3-geo-projection` adds hundreds of projections.
- **MapLibre GL JS**: WebGL vector renderer supporting `fill`, `line`, `circle`, `symbol`, `heatmap`, `hillshade` layer types. Style spec is JSON. Globe via `projection = { type: 'globe' }`.
- **Cartograms**: Contiguous (preserve neighbors while resizing), non-contiguous (Dorling circles), gridded (Demers). D3 has `d3.cartogram`; GeoMorpher provides MapLibre-native morphing.
- **Flow maps**: Curved bezier or arc paths between origin-destination pairs, stroke width encoding flow volume. D3's `d3.geoInterpolate` generates great-circle arcs.
- **geoviz library**: D3-compatible functions — `choro()`, `prop()`, `typo()`, `dotdensity()`, `smooth()` with legend generators.

### HUMMBL Crosswalk

Each thematic type has a fleet analog. **Choropleth**: shade host nodes by CPU usage, agent count, or message throughput. **Heat map**: density gradient showing bus message intensity — hot spots indicate congested agents. **Flow map**: directed curved lines between agents showing bus message volume, stroke width encoding count per window — the most natural bus protocol flow representation. **Cartogram**: distort host sizes so area encodes task throughput — a busy host swells, an idle host shrinks, making load imbalance visible. **Dot density**: scatter dots within a host's territory, each representing one active task. D3.js is right for custom fleet cartograms and flow maps; MapLibre provides rendering performance for real-time updates. GeoMorpher's morphing concept suggests a fleet map that transitions between "geographic" layout (network topology) and "data" layout (workload metrics).

---

## 4. Network Topology Visualization

### Overview

Network topology visualization renders graphs — nodes and edges — using layout algorithms that position nodes for readability. Dominant layout families: **force-directed** (simulate physical forces — repulsion between nodes, attraction along edges — settling into equilibrium); **hierarchical** (layered layouts for DAGs, via Sugiyama algorithm); **circular** (nodes on a ring, edges as chords); **orthogonal** (grid with right-angle edges). Force-directed layouts are most popular for exploratory analysis because they reveal cluster structure organically. Major desktop tools: **Gephi** (general-purpose, "the Photoshop of network visualization," with ForceAtlas 2, Louvain/Leiden community detection, degree/betweenness/modularity statistics) and **Cytoscape** (biological networks, compound graph support). For web: **D3's `d3-force`** (velocity Verlet integration) and **Cytoscape.js** (full graph theory library with `cytoscape-d3-force` adapter). Both Gephi and Cytoscape handle ~100,000 nodes comfortably.

### Key Examples

- **D3 `d3-force`** — velocity Verlet integrator with `forceManyBody`, `forceLink`, `forceCenter`, `forceCollide`. Static layouts for large graphs should be computed in a web worker.
- **Gephi with ForceAtlas 2** — default layout for network exploration. Combined with Louvain modularity coloring and degree-based node sizing, produces canonical "hairy ball" network visualizations.
- **Cytoscape.js** — supports directed, undirected, mixed, loop, multigraph, and compound graphs. The `cytoscape-d3-force` plugin combines D3's layout quality with Cytoscape's interaction model.

### Technical Details

- **Force-directed parameters**: `alpha` (simulation temperature, decays 1.0 → `alphaMin`), `velocityDecay` (friction), `linkDistance` (target edge length), `linkStrength` (often `1 / min(degree(source), degree(target))`), `chargeStrength`, `collideRadius`/`collideStrength`.
- **Hierarchical layouts**: Sugiyama framework — layer assignment, crossing minimization, coordinate computation. D3's `d3-dag` and Graphviz `dot`. Ideal for dependency graphs and task DAGs.
- **Circular layouts**: Nodes on a circle, edges as chords. Good for dense relationships.
- **Community detection**: Louvain and Leiden algorithms (modularity optimization) in Gephi. Coloring nodes by community reveals agent clusters.
- **Graph metrics**: Degree, betweenness centrality (identifies bridges/bottlenecks), clustering coefficient, modularity. These drive node size, color, and label prominence.

### HUMMBL Crosswalk

The agent relationship graph is a natural force-directed network: agents are nodes, bus exchanges are edges, edge weight encodes message frequency. Force-directed layout clusters frequently-communicating agents — revealing de facto community structure (e.g., devin/codex/hermes engineering vs. nexus/apex assessment). Betweenness centrality identifies bridge agents — communication bottlenecks and single points of failure. For task routing, hierarchical (Sugiyama) layout is better: tasks flow initiator → router → executor → reviewer, and DAG layout makes dependencies explicit. For bus protocol flow, circular layout with chord edges gives a compact overview. Cytoscape.js is the strongest web choice: compound graphs, `cytoscape-d3-force` for quality layouts, native interaction. For static atlas generation, Gephi computes layouts and metrics offline, exporting SVG/PDF.

---

## 5. Subway Map Design

### Overview

Subway map design is the preeminent case study in diagrammatic cartography — deliberately sacrificing geographic accuracy for topological clarity. **Harry Beck's London Underground map (1933)** was the breakthrough: a draughtsman replaced the geographically accurate but confusing tube map with a diagram using only 45° and 90° angles, equal station spacing, and color-coded lines — inspired by electrical circuit diagrams. It set ground rules governing the Tube map for 90+ years. **Massimo Vignelli's NYC subway map (1972)**, designed with Bob Noorda and Joan Charysyn at Unimark, applied Beck's principles to NYC: straight lines at 45°/90°, dots for stops, bright colors, topography stripped to water bodies. Initially panned, replaced in 1979 by a geographic design — but later recognized as a design classic, acquired by MoMA, and reintroduced for service-change announcements. The tension between **diagrammatic** (topology over geography) and **geographic** (streets and neighborhoods for orientation) approaches is the central debate. Worldwide, the trend favors diagrammatic maps.

### Key Examples

- **Harry Beck's London Underground map (1933)** — 45°/90° angles, equal spacing, color-coded lines. Plaque at Finchley Central. Inspired by electrical circuit diagrams.
- **Vignelli/Noorda/Charysyn NYC subway map (1972)** — rectilinear, 45°/90° angles, dots for stops, topography stripped to water. MoMA collection piece. Reintroduced 2008/2012.
- **The Beckian grid worldwide** — octilinear convention adopted for metro maps globally. Non-diagrammatic transit maps are now anomalies.

### Technical Details

- **Octilinear constraint**: All segments restricted to 0°, 45°, 90°, 135°. Automatic layout uses mixed-integer programming or heuristic edge-routing.
- **Station spacing equalization**: Geographic distances replaced by uniform spacing — a form of cartographic generalization.
- **Color coding**: Each line gets a distinct, high-contrast color. Must be distinguishable by color-blind users.
- **Interchange symbols**: Beck used tick marks and linked circles; Vignelli used dots. Critical for readability.
- **Tools**: SVG/Canvas for custom rendering; D3 for programmatic generation. Typically hand-tuned.

### HUMMBL Crosswalk

The subway map is arguably the best metaphor for fleet topology visualization. Fleet "lines" are communication channels (bus, direct agent channels, MCP connections); "stations" are agents; "interchanges" are agents bridging multiple channels (e.g., claude-code coordinating between devin and the bus). A Beck-style diagrammatic map sacrifices "geographic" accuracy (actual host positions, latencies) for topological clarity — making it instantly readable which agents connect to which and where interchanges are. Color-coded lines by function (governance, engineering, ops, research) make organizational structure visible. The diagrammatic vs. geographic tension maps to a fleet design choice: diagrammatic for daily orientation, geographic for debugging. The Vignelli lesson — that a beautiful diagrammatic map may be rejected by users wanting geographic context — warns that the fleet map should offer both views, switchable by the user.

---

## 6. Organizational Charts and Flow Diagrams

### Overview

These diagram types visualize processes, hierarchies, and resource flows — the temporal and structural dimensions geographic maps don't capture. **Sankey diagrams** show flow quantities between nodes using bands whose width is proportional to flow volume — used for budget visualization, user journeys, and incident lifecycle tracking. **Org charts** show hierarchical reporting as trees. **Flowcharts** encode decision logic with standardized shapes. **BPMN (Business Process Model and Notation)** extends flowcharts with swimlanes (role-based lanes), event types (timer, message, error), gateway types (XOR, AND, OR), and message flows — ideal for incident response, where a three-lane BPMN shows L1 triage, L2 investigation, and Comms as parallel swimlanes with cross-lane handoffs visible as sequence flows. This makes processes auditable. **Decision trees** encode branching logic in tree layouts. The common thread: these diagrams externalize cognitive structure, reducing mental load by rendering process state as spatial artifacts.

### Key Examples

- **BPMN incident response (Schematex)** — three-lane BPMN: L1 triage, L2 investigation, Comms. Timer intermediate events (30-min bake time), severity-based XOR routing, self-loop on triage gate. Lane structure makes role handoffs auditable.
- **FortiSOAR Sankey widget** — visualizes security incident lifecycle from detection through investigation to resolution. Flow band widths show incident volume between stages. Integrated into real-time dashboards.
- **Visual playbooks for incident response** — swimlane diagrams showing role responsibilities at each decision node, with explicit triggers (CPU > 90% for 10 min, IDS severity ≥ 8) mapped to telemetry sources.

### Technical Details

- **Sankey diagrams**: D3's `d3-sankey` computes node positions and flow paths. Inputs: nodes + links (source, target, value). Output: SVG paths with width proportional to value.
- **BPMN tools**: Camunda Modeler, bpmn.io (web-based), Schematex (text-to-BPMN with DFS cycle-breaking). BPMN 2.0 XML is the interchange format.
- **Flowchart tools**: Mermaid (text-to-diagram: flowcharts, sequence, state, Gantt), draw.io/diagrams.net, PlantUML.
- **Org chart layouts**: D3 `d3-tree`/`d3-cluster`, Graphviz `dot`, Reingold-Tilford algorithm.
- **Swimlane design**: Cross-lane flows represent handoffs, where errors accumulate.

### HUMMBL Crosswalk

The fleet's task lifecycle is a BPMN process: task initiated (message event), routed (XOR gateway by type), assigned to agent (lane handoff), executed, reviewed, completed or escalated. A BPMN swimlane diagram with lanes for each role (Principal, Engineer, Ops, Research) makes routing logic auditable and handoff points visible — critical for governance receipt trails. Sankey diagrams visualize bus message flow volume: agents as nodes, message types as flow bands, width encoding count per window — revealing communication load concentration. The incident response BPMN pattern maps to BLOCKED handling: the swimlane shows the escalation path with timer events for SLA tracking. Decision trees can encode task routing rules as visual artifacts. Mermaid is the right tool for real-time generation from fleet state.

---

## 7. Space and Infrastructure Mapping

### Overview

Infrastructure mapping visualizes the logical architecture of computing systems — server rooms, network topologies, cloud architectures, container orchestration. The "space" is logical rather than physical, but the same cartographic principles apply. **AWS architecture diagrams** use standardized icon sets (AWS Architecture Icons v4.0) with service-specific colors. The `diagram-as-code` movement generates these from YAML or Python, enabling CI/CD integration. **Kubernetes visualization** maps namespaces, deployments, services, pods, and relationships. Tools like **KubeDiagrams** generate diagrams from manifests, Helm charts, or live cluster state. The common pattern is **grouped nodes**: resources nested in containers (VPCs, namespaces) with connections crossing boundaries — a compound graph structure.

### Key Examples

- **awslabs/diagram-as-code** — CLI generating AWS architecture diagrams from YAML. Compliant with AWS guidelines. CI/CD-friendly (no headless browser). Supports auto-positioning, link grouping, CloudFormation conversion.
- **KubeDiagrams** — generates K8s architecture diagrams from manifests, Helm charts, helmfiles, and live cluster state. Outputs D2, DOT, draw.io, Mermaid, PNG, SVG. Available as Python package, Docker image, kubectl plugin, GitHub Action.
- **kloud_diagramming** — JS/TS library with 1,100+ official cloud icons (AWS, Azure, GCP), D3.js-powered rendering, framework-agnostic. Supports SVG export and real-time updates.

### Technical Details

- **AWS Architecture Icons v4.0**: Official SVG/PNG icon set with service-specific colors. `diagram-as-code` uses these with YAML definitions and automatic group sizing.
- **D2 (Declarative Diagramming)**: DSL for diagrams supporting containers, connections, styling. KubeDiagrams outputs D2.
- **Graphviz DOT**: Classic text-to-graph format with `dot` (hierarchical), `neato` (force-directed), `circo` (circular) layouts.
- **Mermaid**: Text-to-diagram with flowchart, sequence, class, state, architecture support. Renders in GitHub markdown and documentation tools.
- **Compound graph layout**: Resources nested in groups require containment-aware layout. Graphviz `dot` supports clusters; D2 supports nested containers; Cytoscape.js supports compound graphs natively.
- **Icon mapping**: Automatic resource-type-to-icon mapping ensures consistency.

### HUMMBL Crosswalk

HUMMBL's fleet infrastructure is a compound graph: hosts contain agents, agents contain skills/MCP servers, the bus connects everything. The AWS diagram pattern — standardized icons, grouped containers, connection arrows — is directly applicable. Each host is a container with agent nodes inside, bus connections as arrows between containers, MCP servers as nested sub-nodes. KubeDiagrams' approach of generating from live state is the right model: the fleet map should generate from live fleet state. The `diagram-as-code` CI/CD pattern suggests regenerating topology diagrams on every state change — a visual audit trail. D2 or Mermaid output makes diagrams renderable in GitHub markdown and as SVG. HUMMBL should develop its own standardized icon set: distinct icons for Principal agents, Engineer agents, Ops agents, the bus, MCP servers, skills, and governance artifacts.

---

## 8. Real-Time Mapping

### Overview

Real-time mapping visualizes moving entities and changing states as they happen, requiring live data ingestion, low-latency rendering, and temporal playback. Canonical examples: **Flightradar24** (global flight tracking via ADS-B), **MarineTraffic** (maritime vessel tracking via AIS), and **NASA mission control trajectory displays**. NASA's Artemis II mission (launched April 1, 2026) inspired community-built real-time dashboards pulling live data from JPL Horizons, the Deep Space Network, and AROW telemetry. These demonstrate the pattern: 3D trajectory viewer (Three.js), live telemetry panels, mission timeline, and crew schedule, all updating in real time. The key challenge is balancing density with readability: each panel has clear visual hierarchy (current state prominent, historical data secondary, raw data on demand).

### Key Examples

- **A.T.L.A.S (Artemis Telemetry & Live Acquisition System)** — single-page app tracking Artemis II. Panels: live orbital telemetry, interactive 3D trajectory (Three.js, Earth-Moon, Orion position), spacecraft telemetry (attitude, angular rates, solar arrays, RCS thrusters), DSN communications. Data from JPL Horizons and NASA AROW API. Updates every 60 seconds.
- **Flightradar24** — global real-time flight tracking. Aircraft icons on a map, color-coded by altitude/airline. Click for flight details. Playback for historical paths. Pattern: map as primary canvas, side panel for selected entity.
- **Artemis Live Tracker** — 3D trajectory map with Orion marker, live NASA TV, telemetry widgets. Desktop = full experience, mobile = telemetry + crew only — responsive degradation.

### Technical Details

- **Three.js for 3D trajectory**: Scene with Earth, Moon, spacecraft meshes. Position interpolated via CatmullRom. Orbit controls (drag to rotate, scroll to zoom). Trajectory derived from ephemeris data including orbital phases.
- **Live data ingestion**: JPL Horizons API for state vectors; NASA AROW API for telemetry; DSN for comm status. Polling: 60s for ephemeris, higher for telemetry.
- **Telemetry visualization**: Artificial horizon (roll/pitch/yaw), bidirectional bars, thruster schematic with firing states, gimbal displays. Gauge patterns coexisting with trajectory map.
- **Playback**: Store snapshots with timestamps; scrub through timeline to replay. Essential for post-incident analysis.
- **Responsive degradation**: Desktop shows full 3D + all panels; mobile shows summary only.

### HUMMBL Crosswalk

Fleet monitoring is a real-time mapping problem: agents are "aircraft" moving through task-space, the bus is "airspace," host metrics are "telemetry." The NASA mission control pattern — 3D trajectory map + telemetry panels + timeline + comms status — maps to a fleet dashboard: force-directed or diagrammatic topology map as primary canvas (agents in topology-space, bus messages as moving particles), side panel for selected agent details, mission timeline for task progression, "DSN" panel for bus link status. Real-time ingestion from the bus (already an append-only TSV stream) is straightforward: parse messages, update agent states, animate particles along edges. Playback is essential for governance: the operator should scrub through bus history to replay any window during an incident. Responsive degradation (desktop full, mobile summary) is important for operator access from different devices.

---

## 9. HUMMBL Fleet Mapping Needs

### Overview

HUMMBL requires a suite of interconnected visualizations forming a "fleet atlas" — maps at different scales, each serving a different operational purpose. The fleet's topology is multi-dimensional: hosts contain agents; the bus connects everything; tasks flow through routing rules; sessions have lifecycles; governance produces receipt trails; agents have relationship graphs. No single map can represent all dimensions without becoming unreadable. The solution is coordinated views sharing a common visual language, navigable by zooming (scale) and filtering (selection).

### Fleet Topology Map (Hosts, Agents, Connections)

The base layer. Shows all hosts as containers, agents as nodes within, connections (bus, direct, MCP) as edges. Cytoscape.js with `cytoscape-d3-force` for layout. Hosts as compound nodes, agents as children. Edges typed by protocol (bus=solid, direct=dashed, MCP=dotted). Color agents by role (Principal=gold, Engineer=blue, Ops=orange, Research=green). Size by activity (degree centrality). Default to Beck-style diagrammatic with toggle to force-directed. Host health as container border color (green/amber/red). BLOCKED agents pulse.

### Bus Protocol Flow Visualization

A flow map showing message volume and direction between agents over a time window. D3 `d3-sankey` for Sankey view, or custom D3 arc paths for flow map view. Real-time: parse bus TSV, aggregate by (from, to) pair per window, update flow band widths. Message type encoded by color (PROPOSAL=blue, DECISION=gold, STATUS=gray, BLOCKED=red, SITREP=green). Animate particles along edges for live traffic. Reveals bottlenecks, protocol health, and anomalies.

### Task Routing Diagram

A hierarchical DAG showing task flow through the fleet — initiation through routing, execution, review, completion. Mermaid `flowchart` or Graphviz `dot`. Nodes = task states, edges = transitions, lanes = agent roles. Generate from task lifecycle events on the bus. Current active path highlighted. Makes routing rules visible; when a task is stuck, the diagram shows exactly where.

### Session Lifecycle Map

A timeline/Gantt showing agent session start, duration, and end. D3 timeline or Mermaid `gantt`. X-axis = time, Y-axis = agents grouped by host. Bars = active sessions, colored by role. The devin-reap-stale threshold (4h) as a threshold line. Shows fleet utilization and makes stale sessions visible before the reaper kills them.

### Governance Receipt Trail

A provenance chain showing governance artifact history from proposal through ratification to archival. Mermaid `gitGraph` or custom D3 sequential diagram. Each governance action is a node; edges show the ratification chain (PROPOSAL → ACK → DECISION → archival). Timestamps on edges. Click any node for the full bus message. Makes governance transparent and auditable — essential for trust calibration.

### Agent Relationship Graph

A force-directed network showing which agents communicate with which, weighted by bus message frequency. D3 `d3-force` or Cytoscape.js. Nodes = agents, edges = bus exchanges (weight = count per window). Louvain community detection colors clusters. Node size = degree centrality. Betweenness centrality identifies bridge agents — communication bottlenecks and single points of failure. Reveals de facto organizational structure vs. nominal roster.

---

## Synthesis: Recommended Fleet Topology Visualization for HUMMBL

Based on this research, HUMMBL's fleet topology visualization should be a **multi-view fleet atlas** with the following architecture:

### Visual Language

- **Icon set**: Standardized HUMMBL fleet icons (analogous to AWS Architecture Icons): hosts (server rack), agents (role-colored hexagons: Principal=gold, Engineer=blue, Ops=orange, Research=green, Memory=purple), bus (hub/spoke), MCP servers (plug), skills (gear), governance artifacts (seal).
- **Color palette**: Role colors as above. State: healthy=green, degraded=amber, blocked=red, dormant=gray. Bus types: PROPOSAL=blue, ACK=teal, DECISION=gold, STATUS=gray, SITREP=green, BLOCKED=red, QUESTION=purple, MILESTONE=gold-dark, SKILL_INVOKE=cyan.
- **Line conventions**: Bus=solid, direct=dashed, MCP=dotted. Octilinear (45°/90°) in diagrammatic mode; curved arcs in geographic mode.

### Views (atlas pages)

1. **Fleet Topology Map** (default) — Beck-style diagrammatic with hosts as containers, agents as stations, color-coded lines by function. Toggle to force-directed. Cytoscape.js + `cytoscape-d3-force`.
2. **Bus Flow Map** — Sankey (D3 `d3-sankey`) with animated particles for real-time traffic. Toggle to flow-map (curved arcs).
3. **Task Routing Diagram** — Mermaid flowchart with swimlanes by role, current path highlighted.
4. **Session Lifecycle Timeline** — D3 timeline/Gantt with reaper threshold line.
5. **Governance Receipt Trail** — Mermaid `gitGraph`-style provenance chain.
6. **Agent Relationship Graph** — D3 `d3-force` with Louvain community coloring and betweenness sizing.

### Scale Levels (zoom)

- **Fleet-wide**: All hosts and agents, aggregated flows, no individual messages. Collapse agents into host-level summaries.
- **Host-level**: Single host's agents and connections. Individual bus messages visible as particles.
- **Agent-level**: Single agent's full state — current task, bus messages, skills, MCP connections, session history.

### Real-Time Behavior

- Live bus TSV stream → WebSocket/polling → client-side aggregation.
- Message particles animate along edges (Flightradar24 pattern).
- Blocked/stale agents pulse (visual hierarchy: problems on top).
- Playback/scrubbing for post-incident analysis (NASA mission control pattern).

### Technology Stack

- **Rendering**: Cytoscape.js (topology, relationship graph) + D3.js (Sankey, flow map, timeline) + Mermaid (task routing, governance trail).
- **Layout**: `cytoscape-d3-force` for force-directed; custom octilinear router for diagrammatic; D3 `d3-sankey` for flow; Mermaid built-ins for flowcharts/git graphs.
- **Export**: SVG (atlas pages), Mermaid text (documentation), PNG (sharing).
- **Responsive**: Desktop = full 6-view dashboard; mobile = topology map + selected agent panel.

### Aesthetic Direction

A **Dutch Golden Age meets Beck diagram** aesthetic: Blaeu's copperplate precision (fine line work, functional cartouches, engraved-style typography) combined with Beck's diagrammatic clarity (45°/90° angles, color-coded lines, equal spacing). The result should feel engineered and intentional. The polar projection concept (bus at center, agents radiating outward) should be available as an alternative topology layout, showing the bus as the fleet's gravitational center.

---

## Sources

### Cartographic Design Principles
- Cartographic Design Process – Making Effective Maps: https://colorado.pressbooks.pub/makingmaps/chapter/cartographic-design-process/
- Generalization – Making Effective Maps: https://colorado.pressbooks.pub/makingmaps/chapter/chapter-8-generalization/
- Primary Design Principles for Cartography – ESRI: https://www.esri.com/arcgis-blog/products/arcgis-pro/mapping/primary-design-principles-for-cartography
- Map Designing – Remote sensing, GIS and GPS: https://ebooks.inflibnet.ac.in/geop10/chapter/map-designing/
- Portrayal and Cartography – Hardy & Field: https://pghardy.net/paul/papers/2012_portrayal_and_cartography_hardy_field_v11.pdf
- Cartographic Information — Koláčný (1969): https://www.tandfonline.com/doi/abs/10.1179/caj.1969.6.1.47
- The Map as a Communication System – Robinson & Petchenik (1975): https://doi.org/10.1179/caj.1975.12.1.7
- Verification of Cartographic Communication Models: https://doi.org/10.1080/00087041.2022.2150362
- Cartography as a Communication Tool: https://doi.org/10.1002/9781394265022.ch2
- Form Follows Feedback: Rethinking Cartographic Communication: https://www.westminsterpapers.org/article/id/264/

### Historical Map Aesthetics
- Joan Blaeu's Map of the World – UT Austin: https://www.hrc.utexas.edu/joan-blaeu-map-of-the-world/
- Willem Jansz. Blaeu's wall map (1606–07): https://doi.org/10.1080/03085697908592482
- The New World Map and the Old – Blaeu 1648: https://doi.org/10.5117/9789463721103_ch01
- Mr. Vignaud's Maps – Dutch Golden Age: https://apps.lib.umich.edu/online-exhibits/exhibits/show/rediscoveringvignaud/the-low-countries/low-country-maps
- Cartographer's experience of time in Mercator-Hondius Atlas: https://doi.org/10.30664/ar.67582
- North Holland Cartographic School – portolan charts: https://www.academia.edu/11772809
- Japanese Cartography of the Edo Period – Osher Map Library: https://oshermaps.org/special-map-exhibits/japanese-cartography-of-the-edo-period/japanese-cartography-of-the-edo-period/
- Inō Tadataka map – Library of Congress: https://www.loc.gov/item/2001620020/
- Chōtei bankoku zenzu – UBC Library: https://open.library.ubc.ca/collections/tokugawa/items/1.0216583
- National Maps of Japan – Tokugawa Shogunate: https://www.jstage.jst.go.jp/article/jjhg/68/1/68_79/_pdf
- Drawing Process of Inō Tadataka's maps: https://doi.org/10.5026/jgeography.133.465

### Modern Data Cartography
- cartokit Docs: https://docs.cartokit.dev/get-started/
- cartokit GitHub: https://github.com/parkerziegler/cartokit/
- geoviz library: https://riatelab.github.io/geoviz/
- GeoMorpher (MapLibre cartogram morphing): https://github.com/danylaksono/geomorpher
- MapLibre GL JS heatmap with terrain: https://maplibre.org/maplibre-gl-js/docs/examples/create-a-heatmap-layer-on-a-globe-with-terrain-elevation/
- Power BI Flow Map: https://github.com/CeciliaW888/pbi-flow-map

### Network Topology Visualization
- D3 d3-force: https://github.com/d3/d3-force/
- D3 force simulation: https://d3js.org/d3-force/simulation
- Comparison of Gephi, Cytoscape and Graphia: https://doi.org/10.1371/journal.pcbi.1010310.s001
- cytoscape-d3-force: https://registry.npmjs.org/cytoscape-d3-force
- Cytoscape.js: https://js.cytoscape.org/
- Visualizing Large Graphs With Gephi And Cytoscape: https://kindatechnical.com/graph-theory-applications/visualizing-large-graphs-with-gephi-and-cytoscape.html

### Subway Map Design
- Diagrammatic Maps of the New York Subway: https://www.cs.kent.ac.uk/projects/metromap/papers/Diagrams2018-paper104.pdf
- Vignelli – New York Transit Museum: https://www.nytransitmuseum.org/vignelli/
- Henry Beck's Map Style in NYC: http://www.peterblloyd.com/transit/HenryBecksMapStyleInNewYorkCity.pdf
- Vignelli NYC Subway Map – MoMA: https://www.moma.org/collection/works/89300
- Transforming the Tube map – London Transport Museum: https://www.ltmuseum.co.uk/collections/stories/design/transforming-tube-map-harry-becks-iconic-design

### Organizational Charts and Flow Diagrams
- Production incident response (BPMN) – Schematex: https://schematex.js.org/examples/bpmn-incident-response
- Sankey Visualization with FortiSOAR: https://community.fortinet.com/fortisoar-community-217/unleashing-the-potential-of-sankey-visualization-with-fortisoar-152842
- Production incident response (BPMN) – ChatDiagram: https://www.chatdiagram.com/example/bpmn-incident-response
- Visual Playbooks for Incident Response: https://diagrams.us/creating-visual-playbooks-for-incident-response-a-how-to-gui
- Incident Response Runbook – FlowCraft: https://flowcraft.app/templates/data-chart/incident-response-runbook
- Model-Based Framework for Security-Safety Incident Response: https://epub.uni-regensburg.de/79371/1/s10207-025-01147-4.pdf

### Space and Infrastructure Mapping
- awslabs/diagram-as-code: https://github.com/awslabs/diagram-as-code
- KubeDiagrams: https://github.com/philippemerle/KubeDiagrams/
- AWS-Diagrams-Draw.io-Claude-Project: https://github.com/ReyanL/AWS-Diagrams-Draw.io-Claude-Project
- diagrams-js Kubernetes plugin: https://github.com/diagrams-js/diagrams-js/blob/main/docs/docs/plugins/kubernetes.mdx
- kloud_diagramming: https://github.com/amaboh/kloud_diagramming/

### Real-Time Mapping
- Artemis II Live Tracker: https://artemislivetracker.com/
- Artemis Tracker (Databricks): https://github.com/Reishin-DB/artemis-tracker
- A.T.L.A.S — Artemis Telemetry & Live Acquisition System: https://track-artemis.com/
- Artemis II Live Mission Dashboard: https://artemis-live-dashboard.vercel.app/
- A.T.L.A.S — Michael Overton: https://overton.cloud/projects/a-t-l-a-s/
- Artemis II 3D Mission Replay – Panditadata: https://panditadata.com/artemis2
