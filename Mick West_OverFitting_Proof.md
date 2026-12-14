## Methodological Critique: Overfitting, Selective Windowing, and Unverified Generator Tuning

Presented as an objective forensic match, the curve-fitting pipeline used to claim an After Effects `wiggle()` signature relies on an extraordinary stack of post-hoc adjustments, selective data exclusions, and an unverified code modification. Rather than testing a locked, falsifiable hypothesis against raw video motion, the workflow systematically reshapes both the measured data and the synthetic generator until a high correlation coefficient ($r = 0.99$) is forced out of a narrow 10-second slice.

Key breaches of rigorous scientific and statistical standards include:

* **Severe Overfitting (`~1.2 Billion` Candidate Checks + Stacked Free Parameters):** Before claiming a match, the pipeline strips out quadratic trajectory curves (`6` fitted polynomial coefficients), sweeps `150,000` parameter combinations across `~8,000` timeline start offsets, blends two distinct frequencies across orthogonal axes (`4` OLS weights), and adjusts fractional frame timing (`+0.25` frame). With this many degrees of freedom, high correlation measures curve-fitting flexibility rather than physical or software provenance.
* **Cherry-Picking & Post-Hoc Data Exclusion:** The analysis truncates the footage at **frame 240** (`10.0 seconds`), stopping immediately before cadence changes and dropped frames break the alignment later in the clip. Within that window, inconvenient spikes (`frames 34–38`) are manually excluded as tracker errors to inflate the horizontal correlation from `0.94` to `0.97`.
* **Circular Tuning of an Unverified Generator:** When standard After Effects `wiggle()` logic failed to match the trace ($r = 0.57$ and $0.70$), the reconstructed script itself was altered—flipping a signed byte read to unsigned without verification against an authentic 2014 After Effects binary—to manufacture the jump to $r = 0.99$. Modifying the test instrument to fit the target trace invalidates the result as independent confirmation and renders the claim intellectually and methodologically indefensible.

---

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
