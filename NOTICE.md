# Third-Party Notices and Upstream Attribution

`h3_hex` (`github:Blood-Libs/h3-hex`) is an independent, clean-room implementation of the **Uber H3 v4** hierarchical hexagonal geospatial indexing system written in pure Blood `v0.0.26` (`caps: []`, `0 unsafe`, zero external dependencies, zero OS/disk/network I/O, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream References

### 1. Uber H3 Specification & Reference Implementation
- **Repository:** <https://github.com/uber/h3>
- **Specification:** H3 v4 Hierarchical Hexagonal Geospatial Indexing System (20 icosahedral faces, 122 base cells, 12 pentagons per resolution, 16 resolutions `0..=15`, 64-bit index bit layout, gnomonic projection, aperture-7 Class II/III hierarchy, local IJ coordinates, directed edges, canonical vertices, and geodesic metrics).
- **License:** Apache License 2.0 (see [LICENSE](LICENSE)).

### 2. HydroniumLabs `h3o` (Rust Reference & Constant Verification)
- **Repository:** <https://github.com/HydroniumLabs/h3o>
- **Version / Commit Studied:** `h3o` v0.12.1, commit `990905ef4658266f6a299d203068ceb025976b4d`
- **Author:** Sylvain Laperche (`<sylvain.laperche@gmail.com>`)
- **License:** BSD-3-Clause (full original license text reproduced below)

```text
Copyright (c) HydroniumLabs / Sylvain Laperche and contributors.

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
   may be used to endorse or promote products derived from this software without
   specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## License

This Blood implementation (`h3_hex`) is licensed under the **Apache License, Version 2.0** — see [LICENSE](LICENSE).
