# Changelog

All notable changes to `h3_hex` are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **64-Bit H3 v4 Index Core & Strict Validation (`bits.blood`, `types.blood`, `cell.blood`, `error.blood`):**
  - Full 64-bit bitfield layout for `CellIndex` (mode 1), `DirectedEdgeIndex` (mode 2), and `VertexIndex` (mode 4) across all 16 resolutions (`0..=15`) and all 122 base cells (`0..=121`).
  - Branch-minimal SWAR `CellIndex.from_u64` validator rejecting tainted reserved bits, invalid modes, base cells `> 121`, broken unused `0b111` tails, unexpected `0b111` digits inside active resolutions, and deleted `K`-axis subsequences on the 12 pentagons.
  - Zero-allocation hexadecimal parsing (`from_hex_bytes`, `from_hex`) and formatting (`to_hex_into`, `to_hex`).
  - Hierarchical `Ord` matching `h3o` (ignoring resolution bits so children sort adjacent to ancestors), plus `first`, `last`, `succ`, `pred`, `base_cells`, `Resolution.pentagons`, `from_raw_parts`, and `is_valid_index`.
- **Exact Algebraic Gnomonic Icosahedral Projection (`tables.blood`, `coord.blood`):**
  - Complete 20-face icosahedron geometry, 122 base cell metadata/rotation/neighbor tables, 540-entry packed `FACE_IJK_BASE_CELLS` L1-compact table, and antipodal 10-pair closest-face selection.
  - Precomputed orthonormal Class II and Class III tangent bases `(U, V)` eliminating `acos`, `tan`, `atan2`, and `sin_cos(theta)` from forward `LatLng.to_cell` and eliminating `atan2` and `sin_cos` from inverse `CellIndex.to_latlng` and `CellIndex.boundary`, achieving bit-for-bit parity with Uber H3 v4 and `h3o`.
  - Exact integer aperture-7 upward quantization (`div_round_7`) and pair-canceling downward matrix evaluation (`AB = BA = 7I`).
  - Full cell boundaries (`Boundary`, stack-allocated, zero-alloc) including Class III icosahedron edge-crossing distortion vertices for both hexagons (6–7+ vertices) and pentagons (5 or 10 vertices).
  - Multi-resolution `LatLngIndexer` reusing sphere projection and closest-face lookup across resolutions.
- **Hierarchy & Compaction (`cell.blood`):**
  - `parent`, `center_child`, `children_count`, `children_into` (zero-alloc), `children`, `child_position`, `child_at_position`, `compact_cells`, `uncompact_cells`, and `uncompact_size` with full pentagon deleted-`K` handling.
- **Grid Traversal & Local IJ (`grid.blood`):**
  - `grid_disk_into` (zero-alloc fast spiral + zero-alloc stack-backed pentagon-safe BFS for `k <= 4`), `grid_disk`, `grid_disk_distances_into`, `grid_disk_distances`, `grid_disk_safe`, `grid_disk_distances_safe`, `grid_ring_into`, `grid_ring`, `max_grid_disk_size`, `max_grid_ring_size`.
  - `is_neighbor_with` (fast same-parent sibling lookup + zero-alloc 1-ring fallback), `to_local_ij`, `from_local_ij`, `grid_distance`, `grid_path_cells_size`, and `grid_path_cells`.
- **Directed Edges, Vertices & Geodesic Metrics (`edge.blood`, `coord.blood`, `types.blood`):**
  - `DirectedEdgeIndex` validation, `edge_to`, `edges_into`, `edges`, `origin`, `destination`, `cells`, `reverse`, `boundary`, `vertexes`, `length_rads`, `length_km`, `length_m`.
  - `VertexIndex` canonical owner resolution, validation, and `to_latlng`.
  - Kahan-summed Cagnoli spherical polygon area (`area_rads2`, `area_km2`, `area_m2`), resolution average tables, and Haversine great-circle distances (`distance_rads`, `distance_km`, `distance_m`).
- **Verification Suite (`cell_tests.blood`, `grid_edge_tests.blood`, `property_budget_tests.blood`):**
  - 21 test suites verifying 67 official Uber H3 `latLngToCell` dataset vectors, world cities/poles/antimeridian/face centers across `0..=15`, all 12 pentagons across `0..=15`, all 122 base cells covering `4 * pi` steradians to `< 1e-10`, `@budget(max_heap_allocs: 0)` proofs across the full hot path, and `std.Tape` property/fuzz tests.
