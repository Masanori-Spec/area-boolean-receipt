# AreaBooleanReceipt

[配布ZIPをダウンロード](./AreaBooleanReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility receipts for **Java AWT Area Boolean mask geometry, holes, normalized boundaries and geometry equality**. A Boolean subtraction can leave the same bounding box yet remove a hole. A pair of regions may touch at an edge or corner without sharing any area. Choosing union instead of XOR can retain unwanted overlap. Native Area.equals(Area) compares geometry, whereas Object.equals on separately allocated Area objects compares identity. Also, native isRectangular can report false for a geometrically rectangular region assembled from unit rectangles on the measured JDK.

Specify fixed synthetic masks, old operation sequence, candidate alternatives and explicit preserved observations. The planner selects minimum permitted edits, verifies semantic observations against actual Java Area calls and an independent cell/edge/topology oracle, and exports standalone proof replay. It is a bounded geometry regression tool, not a general CAD, vector or image editor. No real drawing, SVG/CAD/PDF, artwork, image files, real document or personal data, arbitrary paths or curves, floating coordinate transforms, UI, network or arbitrary code. Distinct from MaskRectBerth (SVG luminance-mask flattening), HatchIslandBerth (DXF HATCH styles), RectangleEdgeReceipt (individual signed rectangles), RasterAliasReceipt (packed pixels), AffineOrderReceipt (coordinate transforms).

## Run

Python 3 standard library + trusted installed OpenJDK **21.0.13.1** source launcher (Linux/Python 3.12.16, headless java.desktop tested). No packages.

    python3 -B area_boolean.py plan examples/01-same-bounds-hole-vs-full.json --out receipt.json --export replay
    python3 -B area_boolean.py check examples/01-same-bounds-hole-vs-full.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir observation

Exit 0 certified/checked, 3 HOLD, 2 malformed input/I/O. Fresh paths. Standalone replay.py/AreaBooleanProbe.java, recipe, trace, observations, fixture .final/.evidence.json. .final is canonical ASCII semantic core JSON plus LF, not an image or original PathIterator segment list. Evidence JSON includes native representation diagnostics. Check recomputes whole receipt, including diagnostics. Expected invalid-index exceptions are observations. Unknown model/native mismatch, violated representation invariant, unsupported runtime, infeasible candidate, incomplete same-depth search => HOLD.

## Concrete regressions

Main example seed is full 4x4, operand the central 2x2. Subtract gives

    1111
    1001
    1001
    1111

with outer bounds [0,0,4,4], occupied area 12 vs 16, boundaries 24 unit edges, 1 component and 1 enclosed hole. Union gives full 4x4 and same bounds but query contains(central rectangle) is true instead of false. The minimum selected edit changes union to subtract, preserving old mask+query; bounding box alone misses the regression.

Diagonal unit cells can have 2 four-connected components but 1 eight-connected, contact corner and 2 subpaths. Adjacent cells sharing an edge have 1 component. Intersection of adjacent nonoverlapping rectangular masks is empty, not a line. A hollow ring has a hole and multiple subpaths, even when foreground is one component. Two masks can have the same bounds but non-equal geometry. Copy and separately constructed equal regions compare true by Area.equals(Area), false by equals(Object) on the measured API.

**Representation diagnostic:** assemble cells (0,0),(0,1) by adding unit Areas. Geometry/bounds are an exact 1x2 rectangle. Measured native isRectangular=false and 4 vertical path segments. Constructing a new Area directly from the resulting bounds yields native isRectangular=true; direct Area.equals(Area) between them is true. Native path segmentation and flag can depend on representation. The certified metric rectangular is geometric (actual coverage of bounding rectangle, or empty; cross-checked with exact mask). Native isRectangular is recorded separately in diagnostic, excluded as a selectable preservation view or from semantic state/output_hex. Never infer exact representation from region equality.

## Contract v1

JSON version=1, steps 1..8, fixtures 1..4 ASCII IDs, views 1..60 (≥1 hard). Each step old and 1..5 distinct choices (first candidate).
Each fixture seed and 1..4 operands are exactly 16-character strings of 0/1, row-major (x fastest; four rows of four cells spanning [0,4)×[0,4)). 1=unit square included, 0=excluded. Native seed built by adding actual Rectangle2D.Double unit Areas in ascending cell order, operand masks descending; a set operation clones an operand rather than sharing it. No real data or shapes. rectangles: 1..6 [x,y,w,h] integer probes, x/y=-1..5, positive w/h=1..6 (may extend outside grid). Every policy exactly op/operand/probe; operand -1..4 and probe -1..6 (including intentionally invalid indices).

- noop, reset (restore seed), clear (native reset to empty), unused operand=probe=0.
- set (clone operand), union (add), intersect, subtract, xor (exclusiveOr). Operands separately allocated and unmodified. probe=0.
- query_geometry/query_object: call equals(Area) vs equals(Object) on given operand. probe=0. Separately allocated refs, no user alias assumption.
- query_contains/query_intersects: native rectangle predicates for selected positive rectangle probe. operand=0.
- Operations return void or boolean, invalid index ArrayIndexOutOfBoundsException and retain current geometry. Nothing in the harness modifies actual external application data.

## Semantic and representation evidence

Actual native center occupancy mask from all 16 contains(x+0.5,y+0.5) calls; bounds from getBounds, empty, polygonal, geometric rectangular (actual nonempty contains bounds, or empty), singular, subpaths and closed_subpaths. Native PathIterator segments are required closed axis-aligned integer grid lines; split each long line into unit edges, sort canonical h:x:y/v:x:y keys, and reject unexpected curved/outside-grid paths. Duplicate edge count checked zero. The ordering of paths, subdivisions, and winding are not certified; the complete undirected unit boundary is compared without depending on segmentation order. rect_contains/rect_intersects for rectangle probes, geometry equal/bounds equal against every operand, actual operand masks verify no operand mutation, clone geometry equality and Object equality. Query result void/boolean/exception, status initial/ok/error, ready=true after gate.

Independent topology uses 4-neighbor and 8-neighbor cell connected components, and holes counted as background connected components excluding outside on a one-cell padding. Corner junctions are boundary degree-4 lattice vertices. Pinned native subpath count matches foreground components4 + holes8 in this finite grid family; both alternate connectivity counts reported, not a claim for arbitrary geometry. isSingular corresponds to 0 or 1 closed subpath; empty true. Geometric rectangle includes empty for this metric; check empty separately. Rectangular coverage is checked both by exact cell mask and actual direct-bounds Area geometry equality.

Derived grid_rows, area_cells, bounds_cells, bounds_missing_cells, boundary_length, components4/components8, holes4/holes8, corner_junctions, same_bounds_changed_mask, geometry_changed/mask_changed, bounds_changed, added_cells, removed_cells, operand_intersection_cells/union_cells/xor_cells from prior geometry and operand (when applicable), equal_bounds_not_geometry, retained_after_error, rect_intersects_but_not_contains, query_kind, size/output_hex. Semantic state includes all selectable fields and status/ready, excludes diagnostic and mismatch. Nonapplicable event fields null/false. Exact geometry covers unit cells and boundary edges by stated construction; no sampling-based guarantee for non-grid shapes.

Native diagnostic includes native_profile, native_rectangular, vertical_segments, bbox_geometry_equal, bbox_native_rectangular, rectangular_flag_diff. Exact segment count is **observed, not predicted from cell geometry**; independently bound it between maximal vertical unit-edge runs and number of vertical unit edges; check native flag = geometric rectangle and ≤2 vertical segments, and direct-bounds copy flag/equality. This is a tested pinned implementation relation. Unknown violation HOLD. The planner must not take diagnostic/native flag as a hard/soft metric. It may preserve geometry, bounds, edge set, area, rectangle truth, etc. Receipt replay verifies diagnostic observations reproducibly without claiming geometry determines them.

Views: id/fixture/stage (0 initial)/metric state/status/ready or any named semantic metric/target old/candidate hard exact equality, soft secondary objective. Optimize changed step indices from candidate 0, then changed declared views including soft, then lexicographic indices. Complete full first feasible depth cap 10,000. Unexpected discrepancy HOLD even after finding another candidate at same depth. Certificate only declared finite choices and observations.

## Verification

    python3 -B tests/oracle.py
    for i in 0 1 2 3; do python3 -B tests/matrix.py --shard "$i" > "matrix-$i.json"; done
    python3 -B tests/matrix_merge.py .
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Independent set algebra, XOR of cell-side boundaries, union-find topology rather than production bit masks/adjacent XOR scan/flood fill, full option vectors, actual API and outline probes. Representation diagnostic validated within independent bounds; not asserted semantic scalar equality with fixed segment count. See VALIDATION.md. MIT inherited notices preserved; JDK not bundled.

Primary sources: [Java SE 21 Area](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/Area.html), [PathIterator](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/PathIterator.html), [Shape](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/Shape.html), [Rectangle2D](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/geom/Rectangle2D.html). Observations are pinned native behavior, not a guarantee for other shapes or JVMs.
