# Preparing DXF Files for Web‐Based JuPedSim

## Goal

Prepare a DXF so the app can import geometry without parser errors and generate usable simulation elements.

## 1. Layer Naming Convention

Use these layer names (lowercase recommended):

| Layer | Needed for DXF import | Needed to run a simulation | Geometry type |
|---|---|---|---|
| `jps-walkablearea-*` (or `walkablearea-*`) | Yes | Yes | Closed `LWPOLYLINE` |
| `jps-obstacles-*` (or `obstacles-*`) | No | No | Closed `LWPOLYLINE` or `CIRCLE` |
| `jps-distributions-*` (or `distributions-*`) | No | Yes | Closed `LWPOLYLINE` |
| `jps-exits-*` (or `exits-*`) | No | Yes | Closed `LWPOLYLINE` |
| `jps-waypoints-*` (or `waypoints-*`) | No | No | `CIRCLE` |
| `jps-journeys-*` (or `journeys-*`) | No | No | `LINE` or `LWPOLYLINE` |

> [!NOTE]
>- Keep layers **visible** and **not frozen**. Hidden/frozen layers are ignored.
>- Prefixes can include suffixes like `-0`, `-main`, etc.
>- For best compatibility, prefer the `jps-...` names exactly.

## 2. Geometry Rules the Parser Enforces

- Walkable area must be a **closed** polyline.
- Exits and distributions must be **fully inside** the walkable area.
- Exits/distributions must **not touch or cross** the walkable boundary.
- Polygons must be **simple** (no self-intersections).
- Open polylines in required polygon layers cause conversion failure.
- Unsupported entity types are skipped with warnings.

## 3. Recommended CAD Workflow

1. Create layers using the naming convention above.
2. Draw one closed boundary on `jps-walkablearea-*`.
3. Draw obstacles on `jps-obstacles-*`.
4. Draw start areas on `jps-distributions-*`.
5. Draw exits on `jps-exits-*`.
6. Optional: draw waypoint circles on `jps-waypoints-*`.
7. Optional: draw journey lines on `jps-journeys-*` from a distribution to an exit (via waypoints).
8. Purge/clean geometry: remove duplicates, close open polylines, avoid self-intersections.
9. Ensure all required layers are visible, then export as DXF.

## 4. Pre-Upload Checklist

- At least one visible `walkablearea` layer exists.
- All polygon layers use closed `LWPOLYLINE`.
- Exits/distributions are entirely inside walkable area.
- No self-intersecting polygons.
- No important geometry on frozen/off layers.
- Optional journey lines start in a distribution and end in an exit.

## 5. Troubleshooting

- **“Could not auto-detect walkable area layer”**  
  Rename layer to include `walkablearea` (prefer `jps-walkablearea-*`) and make it visible.

- **“Polygon ... is not closed”**  
  Close the polyline in CAD before export.

- **“Exits must be fully contained within the walkable area”** or **distribution equivalent**  
  Move/resize shapes so they are strictly inside the boundary.

- **“Detected non-simple polygons ... not supported”**  
  Fix self-intersections (clean/rebuild polygon).

- **Journey imported but not resolved**  
  Ensure journey endpoints lie inside distribution/exit geometries and use `jps-*` layer names.

## 6. Template
Start from: [templates](https://github.com/PedestrianDynamics/Web-Based-Jupedsim-issues/tree/main/test-cases/dxf)