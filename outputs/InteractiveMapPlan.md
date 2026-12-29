# Assignment 7: Interactive California Housing Explorer

Due 3.1.2027. The graded work is Section 7.8. All code stays in `assignment7.ipynb`.

## 1. Save the plan first
- After your review, save this plan as `outputs/InteractiveMapPlan.md`. It stays unchanged; a summary is appended at the end.

## 2. Calculation cell: `summarize_cells`
- Filter `HouseAge` and `MedInc` with inclusive endpoints, combined with AND; `None` means no filter.
- `ix = floor((lon + 125) / cell_size)`, `iy = floor((lat - 32) / cell_size)`; drop rows outside the fixed domain.
- This puts points on a cell edge in the upper/right cell, as required (1,684 rows lie on an edge).
- Group into `ix, iy, n, median_usd` (`MedHouseVal` × 100,000). An empty selection returns the same columns.
- Never modify the input frame. A small helper turns the result into a 42 × 44 grid, with NaN for empty cells.

## 3. Interface cell: `launch_explorer`
- Matplotlib with `ipympl`: `draw_california`, plus a `pcolormesh` heatmap clipped to the land outline.
- Fixed colour scale from the full dataset, USD 14,999 to 500,001, with a labelled colour bar.
- Two `RangeSlider`s: age 1–52, and income 0.4999–15.0001 in original units (tens of thousands of USD).
- Slider steps must not cut off the extremes: the default has to select all 20,640 rows.
- Clicking a cell outlines it and shows its bounds, median and count. Empty cells and clicks outside the grid get clear messages.
- Ignore clicks while the pan/zoom tool is active. Filter changes refresh the selected cell's details.
- Status line with the selected count, including a "no observations" state. Reset restores filters, view and selection.
- Return an object holding the figure and controls so the callbacks stay alive.

## 4. Verify
- Tiny hand-made frames: edge points, inclusive filters, empty selection, unchanged input.
- Cell counts sum to 20,640 by default and 5,775 for age 20–40, income 3–6.
- Simulate slider, click and reset events, then run all cells in order in a fresh process.
- You try the live widget yourself in PyCharm: sliders, clicks, pan/zoom, Reset.

## 5. Deliver
- Save `outputs/map_default.png` and `outputs/map_filtered.png` from the real interface.
- Append changes made, checks actually performed and limitations to the plan file. You do the final Restart and Run All; I commit only if you ask.

## Question for you
- Should I also fill in the 7.5 histogram demo? It is not in the submission list, so I would leave it alone by default.

---

# After implementation

## Changes made
- Calculation cell: `summarize_cells` plus the helpers `in_domain`, `cell_index` and `cells_to_grid`.
- Interface cell: a `HousingExplorer` class, created and returned by `launch_explorer`.
- One new cell at the end saves the two PNG snapshots from the interface, then resets it.
- The income slider moves in steps of 0.1, plus the exact dataset minimum and maximum.
- Added later at my request: the 7.5 histogram demo, which rejects bin counts that are not positive integers.
- Added later at my request: a multi-colour price scale (yellow to dark purple) so the coast stands out more.
- The clicked cell now has a black and white outline, visible on every colour.

## Checks performed (by the coding agent)
- All code cells ran in order in a fresh Jupyter kernel with the `widget` backend, without errors.
- Tiny frames: lower/upper cell edges, inclusive filters, empty selection, unchanged input.
- Counts: 20,640 rows by default; 5,775 for age 20–40 and income 3–6.
- The filtered result matched an independent exact-arithmetic calculation in all 250 nonempty cells.
- Simulated mouse events: cell click, empty cell, click outside the grid, age slider, Reset, click ignored in pan mode.
- Details followed filter changes, and the colour scale stayed fixed. Both PNGs were inspected visually.
- Histogram demo: a tiny input, invalid bin counts, unchanged input, and bars summing to 20,640.
- After the colour change, the notebook and the checks above were run again without errors.

## Checks performed (by me, in the live widget)
- Both sliders, cell clicks, pan/zoom and Reset were tried by hand and all worked.
- They were tried again after the colour change, and all worked.
- The 7.5 histogram was displayed and checked by eye.

## Remaining limitations
- The live widget was tried by hand only on one Windows computer; other systems were not tested.
- The outline is coarse, so parts of coastal cells are hidden by clipping. They can still be clicked.
- House values are capped near USD 500,000 in the dataset, so medians at the top of the scale are understated.
- The controls work only while the Python kernel is running.
