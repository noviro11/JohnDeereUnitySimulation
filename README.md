# John Deere Unity Simulation

A 3D farm harvesting simulation built with Unity and a Python multi-agent backend. A configurable number of tractor-collector pairs autonomously harvest a wheat field using A\* pathfinding, while a Unity scene visualizes the entire operation in real time.

---

## Architecture

```
Python API (Flask)          Unity 3D Frontend
┌──────────────────┐        ┌─────────────────────────────┐
│  Multi-agent sim │◄──POST─┤  SceneScript (UI input)     │
│  TractorAgent    │        │  TerrainScript (grid/obst.) │
│  RecolectorAgent │─JSON──►│  TractorScript (animation)  │
│  ObstaculoAgent  │        │  TruckScript   (animation)  │
│  A* pathfinding  │        │  CameraMovementScript       │
└──────────────────┘        └─────────────────────────────┘
     localhost:5000
```

The simulation is computed entirely by the Python backend before playback begins. Unity receives the full position history for every agent and replays it as smooth 3D animation.

---

## Requirements

### Python API
- Python 3.8+
- `flask`
- `agentpy`
- `numpy`

```bash
pip install flask agentpy numpy
```

### Unity
- Unity 2022.3 LTS (required for URP 14 packages)
- Packages are managed via the Package Manager; they install automatically on first open

---

## Running the Simulation

**Step 1 — Start the Python API**

```bash
python api.py
```

The Flask server starts on `http://127.0.0.1:5000`. Keep this terminal open.

**Step 2 — Open and build the Unity project**

Open `UnityProject/` in Unity Hub, then either:
- Press **Play** in the editor to run directly, or
- Go to **File → Build and Run** to produce a standalone `.exe`/`.app`

**Step 3 — Configure and launch**

Fill in the simulation parameters in the UI panel and press **Play**:

| Field | Description | Constraints |
|---|---|---|
| Grid X | Width of the wheat field | Positive integer |
| Grid Y | Height of the wheat field | Positive integer |
| Tractors | Number of tractor–collector pairs | 1–4 |
| Obstacles | Number of random obstacles | ≥ 0 |

Unity sends the parameters to the Flask API, waits for the simulation result, then animates the vehicles automatically.

---

## Python API (`api.py`)

### Endpoint

```
POST http://127.0.0.1:5000/start-simulation
Content-Type: application/json
```

**Request body**
```json
{
  "x": 20,
  "y": 20,
  "tractores": 4,
  "obstaculos": 10
}
```

**Response**
```json
{
  "tractors_positions": [[[0,0],[1,0],...], ...],
  "carts_positions":    [[[0,0],[0,0],...], ...],
  "posiciones_de_obstaculos": [[5,7],[12,3],...]
}
```

- `tractors_positions` — one list per tractor; each entry is a `[x, y]` grid coordinate at that simulation step
- `carts_positions` — same structure for the collector carts
- `posiciones_de_obstaculos` — fixed `[x, y]` positions of all obstacles

### Simulation constants

| Constant | Default | Meaning |
|---|---|---|
| `GRID_SIZE_X/Y` | 20 × 20 | Default field size |
| `STEPS` | 1200 | Maximum simulation steps |
| `MAX_PARES_AGENTES_POSIBLES` | 4 | Hard cap on tractor–collector pairs |
| `CARGA_MAXIMA_TRACTOR` | 90 | Tractor halts harvesting above this load |
| `CARGA_MAXIMA_RECOLECTOR` | 270 | Collector returns to base above this load |
| `TASA_TRANSFERENCIA` | 15 | Wheat units transferred per step when adjacent |
| `TRIGO_POR_METRO_CUADRADO` | 10 | Wheat gained per cell harvested |

### Agent behaviour

**TractorAgent**
- Spawns at a corner of the grid (one per corner, up to 4)
- Each step, finds the nearest unharvested cell and moves toward it via A\*
- Avoids other agents and already-harvested cells
- If completely surrounded, temporarily allows movement through harvested cells
- Pauses movement when its load exceeds `CARGA_MAXIMA_TRACTOR`

**RecolectorAgent (Collector Cart)**
- Paired with a tractor by matching ID
- Follows its tractor using A\*, staying in adjacent cells to receive wheat
- Transfers `TASA_TRANSFERENCIA` units of wheat per step when adjacent to its tractor
- Returns to its spawn corner to unload when load exceeds `CARGA_MAXIMA_RECOLECTOR`

**ObstaculoAgent (Obstacle)**
- Placed randomly in the interior of the grid at setup
- Static — does not move; treated as an impassable cell by both A\* implementations

### Field state encoding

| Value | Meaning |
|---|---|
| `0` | Unharvested wheat |
| `1` | Harvested by a tractor |
| `2–3` | Reserved |
| `4` | Obstacle |

### A\* pathfinding

A single generic `a_star(start, goal, goals, ocupadas)` function is shared by all moving agents. It uses Manhattan distance as the heuristic and accepts a set of blocked cells (`ocupadas`) so each agent avoids both static obstacles and other agents' current positions.

---

## Unity Project (`UnityProject/`)

### Scene

The main scene is `Assets/Scenes/SampleScene.unity`. It contains a flat farm plane, a UI panel for input, and prefab slots for tractors and collector trucks.

### Scripts

| Script | Role |
|---|---|
| `SceneScript.cs` | Reads UI fields, POSTs to the API, parses the JSON response, resizes the farm plane, populates terrain, and instantiates vehicles |
| `TractorScript.cs` | Animates a tractor along its pre-computed path using `Vector3.Lerp`; handles headlights and grass collection counter |
| `TruckScript.cs` | Same movement system as `TractorScript` for the collector trucks |
| `TerrainScript.cs` | Instantiates obstacle prefabs and grass/fill prefabs at every grid cell based on the obstacle list |
| `GameManager.cs` | Singleton; tracks time-stamped occupied positions and provides alternative positions for collision avoidance |
| `CameraMovementScript.cs` | Free-roam camera; tracks all vehicles; handles night mode and headlight control |
| `SimulationController.cs` | Earlier UI controller (kept for reference) |

### Camera controls (in-simulation)

| Input | Action |
|---|---|
| WASD / arrow keys | Pan camera |
| ↑ / ↓ arrow keys | Zoom in / out |
| ← / → arrow keys | Rotate left / right |
| **N** | Toggle night mode (dims scene light, turns on vehicle headlights) |
| **M** | Toggle vehicle headlights independently |

### Unity packages used

| Package | Version |
|---|---|
| Universal Render Pipeline | 14.0.11 |
| High Definition Render Pipeline | 14.0.11 |
| Shader Graph | 14.0.11 |
| TextMesh Pro | 3.0.7 |
| Newtonsoft JSON | 3.2.1 |
| ProBuilder | 5.2.3 |
| Terrain Tools | 5.0.5 |

### Assets

- **LowPolyFarmLite** — farm environment (fields, fences, soil)
- **IndustrialSmallTruck** — collector cart model
- **tractor and planter** — tractor model
- **Deco** — birch and deciduous trees, John Deere branding
- **Piedras** — stylized rock obstacle prefabs
- **Plantitas** — plant grid demo assets
- **Epic_BlueSunset** — skybox

---

## Project Structure

```
JohnDeereUnitySimulation/
├── api.py                        # Python Flask API + multi-agent simulation
├── README.md
├── PresentacionAvances.mp4       # Progress demo video
└── UnityProject/
    ├── Assets/
    │   ├── Scenes/
    │   │   └── SampleScene.unity # Main scene
    │   ├── Scripts/
    │   │   ├── SceneScript.cs
    │   │   ├── TractorScript.cs
    │   │   ├── TruckScript.cs
    │   │   ├── TerrainScript.cs
    │   │   ├── GameManager.cs
    │   │   ├── CameraMovementScript.cs
    │   │   └── SimulationController.cs
    │   ├── LowPolyFarmLite/
    │   ├── IndustrialSmallTruck/
    │   ├── tractor and planter/
    │   ├── Deco/
    │   ├── Piedras/
    │   └── ...
    └── Packages/
        └── manifest.json
```

---

## Known Limitations

- Maximum 4 tractor–collector pairs (one per corner); adding more requires extending the agent spawn logic in `api.py`
- The simulation is precomputed before playback — there is no live feedback loop between Unity and Python during animation
- Large grids or many obstacles can significantly increase API response time before the visualization starts
- `SimulationController.cs` is an earlier iteration kept alongside `SceneScript.cs`; `SceneScript.cs` is the active controller
