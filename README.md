# Applied optimization models in Mosel

Optimization models from B.Sc. Logistics Engineering coursework (2021–2022), written in Mosel for FICO Xpress. The instances are small and synthetic; no teaching-case data is included.

| Folder | Problem | Technique |
|---|---|---|
| `shelter-location/` | Where to build a shelter so the daily trips for water, firewood and food are as short as possible | MIP: Manhattan distances linearised with absolute-value constraints, big-M "pick one source per resource", trips weighted by frequency |
| `talent-scheduling/` | Order in which an orchestra plays 7 symphonies so 9 musicians, paid from their first piece to their last, wait as little as possible | Assignment MIP with first/last-slot tracking (big-M); classic talent-scheduling problem |
| `vehicle-routing/` | Capacitated vehicle routing: 10 customers, 4 vehicles of capacity 500 | Exact two-index MIP with MTZ load constraints (`vrp_exact.mos`) against a hand-coded Clarke-Wright savings heuristic (`vrp_savings.mos`) on the same data |
| `knapsack-branch-and-bound/` | 0/1 knapsack | Branch-and-bound written from scratch: Xpress only solves each node's LP relaxation; branching, bounding, pruning and the search tree (a list of records) are hand-coded, with a node-by-node log |

## Results on the synthetic data

| Model | Result |
|---|---|
| Shelter location | Daily walk of 12 grid units |
| Talent scheduling | Paid cost 60, versus 71 when the pieces are played in the listed order (−15%). On the original course instance the optimal order cut the cost from 101 to 68 (−33%) |
| Vehicle routing | Exact MIP: cost 161 (optimal). Savings heuristic: also 161, down from 266 with one route per customer (−39%) |
| Knapsack B&B | Optimal profit 315 (items 3, 4, 5, 6, 7, 11, 12) |

## Running

Each folder has a `.mos` model and its data file. Open the model in Xpress Workbench or run `mosel exec <model>.mos` from that folder.

---

**ES:** Modelos de optimización en Mosel (FICO Xpress): localización de un refugio con distancias Manhattan, orden de sinfonías para minimizar el pago a músicos (talent scheduling), rutas de vehículos con capacidad (modelo exacto contra la heurística de ahorros de Clarke-Wright) y un ramificación y acotamiento (branch-and-bound) programado desde cero para la mochila 0/1. Datos sintéticos.
