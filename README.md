# Campus Emergency Evacuation AI

A multi-agent simulator that evacuates a campus during an emergency. It plans routes with A*, assigns exits with OR-Tools CP-SAT, reasons about uncertain hazards with Bayes’ rule and replans while the simulation runs. A Streamlit dashboard lets you watch and change the emergency live.

![Sample campus map](results/campus_map.png)

## Features

- **Route planning:** A* search over distance, travel time and congestion, checked against Dijkstra.
- **Exit allocation:** CP-SAT places as many students as possible within exit capacity, then minimises total route cost. Groups are never split.
- **Uncertainty:** each corridor has a probability of being clear, smoky or blocked, updated from reports.
- **Multi-agent simulation:** a coordinator, evacuee agents and a hazard agent running on SimPy, with queues at full corridors.
- **Live dashboard:** block or smoke corridors, add crowds, edit capacities and compare planners.

## How It Works

```mermaid
flowchart LR
    Campus[Campus JSON] --> Allocator[A* + CP-SAT] --> Coordinator --> Groups --> Metrics
    Hazards[Hazard events] --> Campus
    Hazards --> Beliefs[Bayesian beliefs] --> Coordinator
    Metrics --> Dashboard
    Metrics --> Experiments
```

See [FLOW.md](FLOW.md) for a step-by-step description of one run.

The sample campus, Greenfield University, is synthetic: 9 buildings, 5 junctions, 4 emergency exits, 2 assembly points and 29 corridors.

## Tech Stack

Python 3.10+, NetworkX, NumPy, OR-Tools, SimPy, Streamlit, Plotly, Matplotlib and pytest.

## Getting Started

```bash
git clone <your-repo-url>
cd <repo-folder>
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

## Command Line Usage

Run these from the project root.

| Command | Purpose |
|---|---|
| `python -m src.campus_evac.environment` | Summarise the campus and redraw the map |
| `python -m src.campus_evac.planning` | Compare A* and Dijkstra |
| `python -m src.campus_evac.planning.csp_allocator` | Show the exit allocation |
| `python -m src.campus_evac.reasoning` | Show belief updates |
| `python -m src.campus_evac.agents` | Run the agent demo |
| `python -m src.campus_evac.simulation fire` | Run a scenario |
| `python -m src.campus_evac.simulation random --seed 7` | Run a reproducible random scenario |
| `python -m src.campus_evac.evaluation.experiments` | Regenerate the CSV files and charts in `results/` |

## Scenarios

| Name | Events |
|---|---|
| `calm` | No hazards |
| `blocked_exit` | North Exit corridor closes at 10 s |
| `smoke` | Smoke near the East Exit (0 s) and North Exit (8 s) |
| `fire` | North side smoke (5 s) then closure (10 s); East corridor closed from 12 s to 60 s |

## Results

The system is compared with two baselines: **Shortest path** (nearest exit by distance, replans only when blocked) and **Fixed route** (never replans).

Evacuation time in seconds for the named scenarios:

| Scenario | AI system | Shortest path | Fixed route |
|---|---|---|---|
| `calm` | 41.4 | 41.4 | 41.4 |
| `blocked_exit` | 114.3 | 111.4 | Incomplete (85.4% out) |
| `smoke` | 41.4 | 57.1 | 57.1 |
| `fire` | 111.4 | 142.9 | Incomplete (85.4% out) |

Over 100 random scenarios:

| Planner | Fully evacuated | Average time (s) | Average wait (s) |
|---|---|---|---|
| AI system | 100 / 100 | 43.89 | 2.75 |
| Shortest path | 100 / 100 | 43.83 | 2.78 |
| Fixed route | 89 / 100 | 43.83 | 2.98 |

Average time counts only the scenarios that every planner finished.

The AI system’s clearest gains are in the `smoke` and `fire` scenarios. Across random scenarios it performs about the same as Shortest path, and both do better than Fixed route on completion.

With one wave per exit, the AI system respects exit capacity and evacuates 80.5% of students. Both baselines evacuate everyone but exceed capacity by 20.

![Named scenario comparison](results/named_scenarios.png)

## Project Structure

```
├── app.py                  Streamlit dashboard
├── data/                   Campus graph (JSON)
├── src/campus_evac/
│   ├── environment/        Graph model, hazards, map drawing
│   ├── planning/           A*, Dijkstra, CP-SAT allocator
│   ├── reasoning/          Probabilistic model
│   ├── agents/             Coordinator, evacuee and hazard agents
│   ├── simulation/         SimPy engine, scenarios, metrics
│   ├── evaluation/         Baselines and experiments
│   └── viz/                Live simulation, plots, settings
├── tests/                  pytest suite
└── results/                Saved maps, CSV files and charts
```

## Testing

```bash
pytest
```

## Limitations

- The campus is synthetic and the probability values are assumed, not measured.
- This is an educational simulator, not a real emergency guidance system.
