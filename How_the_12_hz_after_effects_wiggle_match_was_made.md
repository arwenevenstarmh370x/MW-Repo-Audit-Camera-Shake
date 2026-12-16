# How the 12 Hz After Effects `wiggle()` Match Was Made

> **Note:** *Subject to change based on new findings from Adobe, Inc.*

**Purpose:** A clear, non-technical explanation of what Adobe's `BEE.dylib` (`12.2.1`) code actually does, how the unsigned-bit bug was used to force a `0.93` correlation on a `12 Hz` video shake, and why a standalone Python script diverges dramatically frame-by-frame from real Adobe After Effects `12.2.1`.

## 1. The Core Finding: How the Unsigned-Bit Bug Was Used (`r = 0.57 → 0.93`)

In Adobe's January 2014 `BEE.dylib` engine file (`12.2.1`), memory address `0xcf123` contains a genuine register conversion quirk (an "unsigned-bit" read) that turns negative numbers into huge positive numbers when building After Effects' internal random-direction lookup table. A third-party comparison with a later `13.x` Adobe binary also indicates Adobe labeled that old path `UseBuggyWiggleMath`, though full confirmation of the post-fix patch still requires direct validation from Adobe.

**The key takeaway is how that specific quirk was exploited to make the `12 Hz` video match:**

* **12 Hz at 24 fps is a simple up-down toggle:** In a video running at `23.976` or `24` frames per second, a `12 Hz` shake hits the absolute speed limit of the frame rate—alternating up on odd frames and down on even frames (one full wave every 2 frames).
* **Why standard Perlin noise only gets `r = 0.57`:** In normal, bug-free Perlin noise, internal direction arrows point evenly in all 8 compass quadrants (`12.5%` in each). Because neighboring grid cells point in opposite directions, stepping forward at `12 Hz` constantly breaks the rhythm, capping the correlation with a 12 Hz shake around `r = 0.57`.
* **How the unsigned-bit bug jumps correlation to `r = 0.93`:** Because the `0xcf123` unsigned-bit bug turns every negative draw positive, **100% of the 4,096 internal direction arrows get forced into a single positive quadrant**, and nearly **40% point almost straight along a single axis**. Stepping through that one-sided grid at `12 Hz` (`~0.5005` grid steps per frame) turns random noise into a **clean, steady odd-up / even-down alternating wave**.
* **Locking it onto the video:** Once the unsigned-bit bug creates that steady 2-frame alternating wave, searching through random seeds, start-frame offsets (like jumping to frame 36), octaves, and amplitudes over a short 240-frame clip lines up the peaks and troughs with the video's jitter—pushing `r` from `0.57` to `0.93`.

## 2. Statistically Similar, Frame-by-Frame Different: Why Python `wiggle()` Doesn't Match Real Adobe 12.2.1

When we executed the **actual `BEEp_Noise3` code inside Adobe's real `12.2.1` binary** and compared it directly against a Python reconstruction of the `0xcf123` unsigned-bit math, we found a massive gap between **overall averages** and **individual frame values**:

* **On average, they look like twins:** Both the real `12.2.1` binary and the Python script average out to zero (`-0.000048` vs. `+0.00165`), have the same overall spread (`std ≈ 0.39` once scaled by `3.0`), and have the same share of low-slope samples (`2.97%` vs. `2.80%`).
* **Frame by frame, their numbers diverge by `±0.5` to `±0.8`:** Across the entire `12.2.1` binary, values swing between **`-1.38` and `+1.41`** (a total span of `2.79`). When tested at the exact same coordinates, the Python script's numbers miss real Adobe `12.2.1` by **`±0.5` to `±0.8`**—an error equal to **20% to 55% of the entire signal height**. They only match at whole-number grid corners like `(2, 2, 2)` where both equal `0`.
* **What this means:** Even though both functions share the same "statistical flavor," subtle differences in how the lookup table is shuffled, indexed, and seeded cause the Python script to draw a **completely different curve over time** than real After Effects `12.2.1`. You cannot prove a video's frame-by-frame motion came from After Effects using a Python script whose actual numbers miss real After Effects by up to half the signal's amplitude.

## 3. What Else Was Left Out of the Python Script

Beyond diverging frame-by-frame from real `12.2.1`, the standalone Python `wiggle()` script fails to reproduce the actual symptoms documented when Adobe fixed the bug in June 2014 (CC 2014 / 13.0):

1. **Failed to reproduce the documented 2014 symptoms:**
   * **Adobe's June 2014 Release Notes:** Explicitly stated that the old bug caused ***"results to be biased toward negative results, as well as causing excessive flat regions in the function's graph."***
   * **January 2014 User Measurements (Darby Edelen, Creative COW):** Measured well over 50% of `wiggle()` values falling below average with a negative drift around `-2`, noting that increasing octaves made the negative bias ***"even more dramatic."***
   * **What the Python script actually outputs:** Zero negative drift (`+0.00165` on 1 octave; `-0.0017` on 4 octaves—never drifting negative as octaves increase) and normal slope smoothness (`2.8%` low-slope samples, identical to `2.7%` in bug-free noise).
2. **Left out the full After Effects engine & multi-axis behavior:**
   * Real After Effects `wiggle()` evaluates X, Y, and Z axes independently using internal property-path seeds (`BEEp_StreamIDPathToSeed`) inside the full compositing pipeline, rather than fitting a single isolated curve to one 240-frame slice.
3. **Left out negative controls and full-clip verification:**
   * Because `12 Hz` is the Nyquist limit at `24 fps`, any real-world physical vibration at `36 Hz`, `60 Hz`, or `84 Hz` folds directly into a `12 Hz` up-down frame flicker. Without testing whether the same parameter search gets high correlations on unrelated `24 fps` videos—and without matching real `12.2.1` binary test vectors across the entire video—a 240-frame fit proves curve-fitting, not After Effects origin.

## 4. Side-by-Side Summary

| Aspect | Real Adobe After Effects `12.2.1` | Mick's Python `wiggle()` Script | What It Proves |
| --- | --- | --- | --- |
| **Uses the `0xcf123` unsigned-bit table?** | **Yes** — built into `BEE.dylib` (`BEEp_Noise3`). | **Yes** — copied specifically to turn `12 Hz` noise into an alternating wave. | The bug was used as a directional oscillator (`r = 0.57 → 0.93`). |
| **Point-by-point numerical values** | **Ground truth** (`[-1.38, +1.41]`). | **Misses real `12.2.1` by `±0.5–0.8`** (20%–55% of total amplitude). | Statistical twin only — **does not produce real `12.2.1` frame values**. |
| **Documented 2014 symptoms** | Adobe reported **negative bias** & **excessive flat regions**; 2014 users measured `-2` drift worsening with octaves. | **Zero negative drift** (`+0.00165`) and **no excess flat spots** (`2.8%` vs. `2.7%`). | Stripped-down model omits key behaviors of the 2014 engine. |
| **How the `12 Hz` video match was made** | N/A (not executed on the footage). | Swept seeds, frame offsets (e.g., frame 36), and amplitudes on a 240-frame slice using the unsigned-bit wave. | Demonstrates **post-hoc curve-fitting**, not After Effects provenance. |