# h3_hex

Pure **Blood `v0.0.26`** implementation of the **Uber H3 v4** hierarchical hexagonal geospatial indexing system (`caps: []`, `0 unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible).

## Highlights

- **100% Bit-for-Bit Parity with Uber H3 v4 & `h3o`:** Exact 64-bit `CellIndex` (mode 1), `DirectedEdgeIndex` (mode 2), and `VertexIndex` (mode 4) bitfields across all 16 resolutions (`0..=15`), all 122 base cells, all 20 icosahedron faces, and all 12 pentagons.
- **Zero-Allocation Hot Path (`@budget(max_heap_allocs: 0)` proved):** `LatLng.to_cell`, `LatLngIndexer.to_cell`, `CellIndex.to_latlng`, `CellIndex.from_u64`, `CellIndex.from_hex_bytes`, `CellIndex.to_hex_into`, `parent`, `center_child`, `children_into`, `child_position`, `child_at_position`, `grid_disk_into` (fast spiral **and** stack-backed pentagon-safe BFS for `k <= 4`), `grid_ring_into`, `grid_distance`, `is_neighbor_with`, `to_local_ij`, `from_local_ij`, `boundary`, `area_km2`, `icosahedron_faces`, `edges_into`, `edge_length_km`, and `VertexIndex.to_latlng` perform **0 heap allocations**.
- **Algebraic Gnomonic Projection Optimization:** Uses 10 antipodal icosahedron face pairs and precomputed orthonormal Class II / Class III tangent bases `(U, V)` so `acos`, `tan`, `atan2`, and `sin_cos(theta)` cancel out algebraically in `LatLng.to_cell`, and `atan2`/`sin_cos` cancel out in `CellIndex.to_latlng` and `CellIndex.boundary`, paired with exact integer aperture-7 division (`div_round_7`) and `AB = BA = 7I` matrix pair cancellation.

## Installation

Add `h3_hex` to your `package.blood` dependencies:

```blood
Package {
    name: "my_app"
    src: "."
    caps: []
    deps: [
        Dep { name: "h3_hex", git: "https://github.com/Blood-Libs/h3-hex", caps: [] }
    ]
}
```

## Quick Example

```blood
namespace example

pub fn demo() -> bool fails { h3_hex.H3Error } {
    let r9: h3_hex.Resolution = h3_hex.Resolution.from_u8(9u8)?
    let sf: h3_hex.LatLng = h3_hex.LatLng.from_degrees(37.775938728915946, -122.41795063018799)?
    let cell: h3_hex.CellIndex = sf.to_cell(r9)
    // "8928308280fffff"
    let hex_str: str = cell.to_hex()

    // Hierarchy (zero-alloc)
    let parent5: h3_hex.CellIndex = cell.parent(h3_hex.Resolution.from_u8(5u8)?) ?? cell
    let center10: h3_hex.CellIndex = cell.center_child(h3_hex.Resolution.from_u8(10u8)?) ?? cell

    // Zero-alloc k-ring disk into stack buffer
    let disk: [h3_hex.CellIndex; 19] = [cell; 19]
    let n: u64 = cell.grid_disk_into(2u32, mut disk)?

    // Geodesic area & boundary (stack-allocated, zero-alloc)
    let area: f64 = cell.area_km2()
    let bnd: h3_hex.Boundary = cell.boundary()

    hex_str == "8928308280fffff"
        && parent5.resolution().to_u8() == 5u8
        && center10.resolution().to_u8() == 10u8
        && n == 19u64
        && bnd.len() == 6u64
        && area > 0.0
}
```

## Parity & Coverage vs Uber H3 v4 / `h3o`

| Category | Uber H3 v4 / `h3o` API | `h3_hex` API | Status |
|---|---|---|---|
| Indexing | `latLngToCell` / `LatLng::to_cell` | `LatLng.to_cell`, `latlng_to_cell`, `LatLngIndexer` | Complete (0-alloc) |
| Centroid & Boundary | `cellToLatLng`, `cellToBoundary` | `CellIndex.to_latlng`, `CellIndex.boundary` | Complete (0-alloc, Class III distortion) |
| Validation & Hex | `isValidCell`, `stringToH3`, `h3ToString`, `constructCell` | `CellIndex.from_u64`, `is_valid_cell`, `from_hex_bytes`, `to_hex_into`, `from_raw_parts` | Complete (0-alloc) |
| Inspection | `getResolution`, `getBaseCellNumber`, `isPentagon`, `isResClassIII`, `getIcosahedronFaces`, `maxFaceCount`, `getIndexDigit` | `resolution`, `base_cell`, `is_pentagon`, `is_res_class3`, `icosahedron_faces`, `max_face_count`, `direction_at` | Complete (0-alloc) |
| Hierarchy | `cellToParent`, `cellToCenterChild`, `cellToChildren`, `cellToChildrenSize`, `cellToChildPos`, `childPosToCell` | `parent`, `center_child`, `children_into`, `children`, `children_count`, `child_position`, `child_at_position` | Complete |
| Compaction | `compactCells`, `uncompactCells`, `uncompactCellsSize` | `compact_cells`, `uncompact_cells`, `uncompact_size` | Complete |
| Grid Traversal | `gridDisk`, `gridDiskDistances`, `gridRing`, `gridDistance`, `gridPathCells`, `areNeighborCells`, `cellToLocalIj`, `localIjToCell` | `grid_disk_into`, `grid_disk`, `grid_disk_distances_into`, `grid_ring_into`, `grid_ring`, `grid_distance`, `grid_path_cells`, `is_neighbor_with`, `to_local_ij`, `from_local_ij` | Complete (pentagon-safe) |
| Directed Edges | `cellsToDirectedEdge`, `originToDirectedEdges`, `isValidDirectedEdge`, `getDirectedEdgeOrigin`, `getDirectedEdgeDestination`, `directedEdgeToBoundary`, `edgeLength*` | `CellIndex.edge_to`, `edges_into`, `edges`, `DirectedEdgeIndex.*`, `edge_length_km`, `edge_length_rads` | Complete (0-alloc) |
| Vertices | `cellToVertex`, `cellToVertexes`, `vertexToLatLng`, `isValidVertex`, `isValidIndex` | `CellIndex.vertex`, `vertexes`, `VertexIndex.*`, `is_valid_vertex`, `is_valid_index` | Complete (0-alloc) |
| Geodesic Metrics | `cellArea*`, `getHexagonAreaAvg*`, `getHexagonEdgeLengthAvg*`, `greatCircleDistance*`, `getNumCells`, `getRes0Cells`, `getPentagons` | `area_rads2/km2/m2`, `Resolution.area_*`, `Resolution.edge_length_*`, `LatLng.distance_*`, `Resolution.cell_count`, `base_cells`, `pentagons` | Complete (0-alloc) |
| Polygon Rasterization | `polygonToCells` / `cellsToMultiPolygon` (`h3o` `geo` feature) | — | Deferred to phase 2 |

## Known Limitations

- Arbitrary GeoJSON/polygon rasterization (`polygonToCells`) and multi-polygon dissolving (`cellsToMultiPolygon`, gated behind the optional `geo` feature in `h3o`) are intentionally outside v0.1.0 scope and planned for a future release.
- As in the Uber H3 v4 specification, `to_local_ij` and `grid_distance` fail with `H3Error.HexGrid` or `H3Error.PentagonDistortion` when cells span non-adjacent base cells or opposite sides of a pentagon distortion zone.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

## License & Attribution

Licensed under the **Apache License, Version 2.0** ([LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for upstream credits to Uber H3 (Apache-2.0) and HydroniumLabs `h3o` (BSD-3-Clause).
