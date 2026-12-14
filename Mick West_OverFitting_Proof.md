## Methodological Critique: Overfitting, Selective Windowing, and Unverified Generator Tuning

Presented as an objective forensic match, the curve-fitting pipeline used to claim an After Effects `wiggle()` signature relies on an extraordinary stack of post-hoc adjustments, selective data exclusions, and an unverified code modification. Rather than testing a locked, falsifiable hypothesis against raw video motion, the workflow systematically reshapes both the measured data and the synthetic generator until a high correlation coefficient ($r = 0.99$) is forced out of a narrow 10-second slice. https://github.com/MickWest/MH370x-Camera-Shake/blob/main/docs/figures/wiggle_fit.png

Key breaches of rigorous scientific and statistical standards include:

* **Severe Overfitting (`~1.2 Billion` Candidate Checks + Stacked Free Parameters):** Before claiming a match, the pipeline strips out quadratic trajectory curves (`6` fitted polynomial coefficients), sweeps `150,000` parameter combinations across `~8,000` timeline start offsets, blends two distinct frequencies across orthogonal axes (`4` OLS weights), and adjusts fractional frame timing (`+0.25` frame). With this many degrees of freedom, high correlation measures curve-fitting flexibility rather than physical or software provenance.

* **Cherry-Picking & Post-Hoc Data Exclusion:** The analysis truncates the footage at **frame 240** (`10.0 seconds`), stopping immediately before cadence changes and dropped frames break the alignment later in the clip. Within that window, inconvenient spikes (`frames 34–38`) are manually excluded as tracker errors to inflate the horizontal correlation from `0.94` to `0.97`.

* **Circular Tuning of an Unverified Generator:** When standard After Effects `wiggle()` logic failed to match the trace ($r = 0.57$ and $0.70$), the reconstructed script itself was altered—flipping a signed byte read to unsigned without verification against an authentic 2014 After Effects binary—to manufacture the jump to $r = 0.99$. Modifying the test instrument to fit the target trace invalidates the result as independent confirmation and renders the claim intellectually and methodologically indefensible.

| Stage | Degree of Freedom Used | Parameters / Search Space | Effect on Fit | 
| ----- | ----- | ----- | ----- | 
| **1. Window & ROI Selection** | Tracked 2 moving drone edges (wing bottom, nose edge) and truncated at **frame 240** (`0–239`). | `2` edges, `1` hard cutoff (`240f`) | Avoids post-frame-239 duplicate/dropped-frame cadence breaks. | 
| **2. Quadratic Detrending** | Fitted and subtracted a separate parabola (`deg=2`) from each axis before scoring. | **`6` continuous params** (`3` per axis) | Strips out flight-path arc, banking roll, and slow camera pan. | 
| **3. Combinatorial Grid Search** | Exhaustive sweep across properties, seeds, integer frequencies, and frame rates. | **`150,000` combinations** (`6 × 200 × 25 × 5`) | Finds the best-matching random noise trajectory (`12 Hz s1`, `13 Hz s2`). | 
| **4. Timeline Offset Search** | Slid every candidate across thousands of start frames (`~1.2B` total checks). | **`~8,000` start offsets** (lands on `frame 36`) | Aligns random Perlin peaks/plateaus with the clip's envelope. | 
| **5. Cross-Axis OLS Blending** | Fitted a 2-seed weighted sum (`a·own + b·other`) to each axis instead of 1 `wiggle()` per axis. | **`4` continuous weights** (`2.41/0.15`, `1.61/0.34`) | Mixes `12 Hz` and `13 Hz` across axes to absorb cross-axis projection. | 
| **6. Sub-Frame Timing Shift** | Switched `23.976 → 24.000 fps` and shifted sample phase by **`+0.25 frame`** (`~10.4 ms`). | **`2` continuous timing params** (rate + phase) | Moves samples off Perlin lattice zeros; lifts `r` from `0.99/0.94` to **`0.997/0.951`**. | 
| **7. Manual Outlier Removal** | Dropped **frames `34–38`** from the horizontal score after a `7 px` edge-finder jump. | **`5` masked frames** (`~2%` of window) | Lifts horizontal `r` from **`0.94` to `0.97`**. | 
| **8. Noise Table Byte Rule** | Changed a signed byte read to unsigned in the reconstructed 2014 noise routine. | **`1` discrete code switch** | Lifts `r` on the same settings from **`0.57 / 0.70`** to **`0.99 / 0.94`**. | 

---

## Complete Itemized Breakdown: All 25 Degrees of Freedom & Tuning Choices

Expanding the 8 summary stages above exposes **25 distinct degrees of freedom, parameter selections, and post-hoc adjustments** used between raw video pixels and the final reported correlation scores:

### A. Video, ROI & Window Selection (1–6)
1. **Target clip selection:** Testing only the drone clip (`0–239`) while excluding the rest of the footage and independent flight-footage negative controls.
2. **Hard `240`-frame cutoff (`0–239`):** Stopping right before post-frame-239 duplicate/dropped-frame cadence changes break phase lock.
3. **Vertical feature choice:** Tracking the **lower edge of the wing** for vertical (`Y`) motion rather than a fixed sensor frame or static background reference.
4. **Horizontal feature choice:** Tracking a separate moving feature—the **edge of the nose**—for horizontal (`X`) motion.
5. **Custom edge-finder scanline window:** Selecting specific row bands and edge thresholds (which produced the `7 px` tracker jump at frames `36–37`).
6. **Manual outlier frame masking (`frames 34–38`):** Dropping 5 frames from the horizontal score after inspecting residuals, lifting `r` from `0.94` to `0.97`.

### B. Quadratic Detrending — `6` Continuous Parameters (7–12)
7. **Vertical quadratic curvature ($c_2$):** Strips curved flight-path arc from the vertical wing track.
8. **Vertical linear slope ($c_1$):** Strips constant vertical drift from the vertical wing track.
9. **Vertical DC offset ($c_0$):** Centers the vertical trace around zero.
10. **Horizontal quadratic curvature ($c_2$):** Strips horizontal banking/turn arc from the horizontal nose track.
11. **Horizontal linear slope ($c_1$):** Strips constant horizontal pan/drift from the horizontal nose track.
12. **Horizontal DC offset ($c_0$):** Centers the horizontal trace around zero.

### C. Generator Code & Property Selection (13–15)
13. **Signed-to-unsigned byte switch:** Modifying one noise-table byte read in the reconstructed Jan 2014 (`CC 12.2.1`) routine after modern AE (`2026`) only scored `r = 0.57 / 0.70`, jumping the score to `0.99 / 0.94`.
14. **AE property selection (`6` properties):** Sweeping `X Rotation`, `Y Rotation`, `Z Rotation`, `Orientation`, `Position`, and `Scale` to pick `X Rotation` and `Y Rotation`.
15. **Octave lock (`octaves = 1`):** Fixing single-octave Perlin noise rather than multi-octave harmonic sums.

### D. Combinatorial Search & Clock Alignment (16–20)
16. **Seed search (`200` seeds, `0–199`):** Selecting `seed 1` (vertical) and `seed 2` (horizontal).
17. **Frequency search (`25` frequencies, `1–25 Hz`):** Selecting `12 Hz` (vertical) and `13 Hz` (horizontal).
18. **Frame-rate selection (`5` rates):** Sweeping `23.976`, `24.000`, `25.000`, `29.97`, and `30.000 fps`—finding `23.976 fps` initially, then switching to `24.000 fps` in post-refinement.
19. **Timeline start-frame offset (`~8,000` offsets):** Sliding across ~8,000 start frames (`~1.2B` total checks) to land on `video frame 0 = timeline frame 36`.
20. **Sub-frame timing shift (`+0.25 frame` / `~10.4 ms`):** Shifting sample ticks a quarter-frame late off the Perlin lattice zeros, lifting `r` from `0.99 / 0.94` to `0.997 / 0.951`.

### E. Two-Seed Cross-Axis OLS Blending (21–25)
21. **Vertical primary amplitude ($w_1$):** `2.41 px` scaling on `12 Hz (seed 1)`.
22. **Vertical cross-axis leakage ($w_2$):** `+0.15 px` of `13 Hz (seed 2)` blended into the vertical wing track.
23. **Horizontal primary amplitude ($w_3$):** `1.61 px` scaling on `13 Hz (seed 2)`.
24. **Horizontal cross-axis leakage ($w_4$):** `+0.34 px` of `12 Hz (seed 1)` blended into the horizontal nose track.
25. **Independent polarity (`±` sign) on all 4 weights:** Allowing OLS regression to freely invert phase on each component.
