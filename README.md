# h3_hex

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/h3-hex/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/h3-hex/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/h3-hex@v0.1.0 --name h3_hex`
> **Docs & Benchmarks:** [blood-libs.github.io/h3-hex/](https://blood-libs.github.io/h3-hex/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.178 ms | 0.724 ms | **Blood 4.07× faster** |
| WASM32 `Oz` gz | 15.1 KiB | 32.4 KiB | -53% |
| Native ELF / RSS | 190.3 KiB / 1604 KiB | 351.8 KiB / 1940 KiB | -46% ELF |
| LLVM Tests | 21/21 passed (1.54s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `h3o` 0.12.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`17602281749415531011`), ABBA interleaving, and `5×` liveness gates. Full harness and all 116 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 112-h3-hex Benchmark Workload (Uber H3 v4 Hexagonal Geospatial Indexing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.178 ms/call | 0.724 ms/call | **Blood 4.07× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1604 KiB | 1940 KiB | -17% |
| **Native ELF binary** (stripped release) | 190.3 KiB | 351.8 KiB | -46% |
| **Release build time** (cold) | 2.5s | 5.4s | 2.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.289 ms/call | 1.005 ms/call | **Blood 3.48× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 50.9 KiB / **19.5 KiB** | 80.4 KiB / 34.0 KiB | -43% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 27.6 KiB / **15.1 KiB** | 66.9 KiB / 32.4 KiB | -53% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=21 executed=21 passed=21 failed=0 skipped=0 refused=0` (1.54s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.07× faster natively** (`0.178 ms` vs `0.724 ms`) and **Blood is 3.48× faster in WASM32** (-53% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -17% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the **Apache License, Version 2.0** ([LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for upstream credits to Uber H3 (Apache-2.0) and HydroniumLabs `h3o` (BSD-3-Clause).
