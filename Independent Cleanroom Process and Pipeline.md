# Independent Cleanroom Audit Methodology & Verification Pipeline

## 1\. Repository Scripts used in this Independent Analysis

**Two-Stage Execution Boundary:**

* **Stage 1 (Baseline Reproduction):** Repository measurement scripts (`tools/measure_shake.py`, `tools/test_other_video.py`) were executed in a dedicated virtual environment (`numpy`, `opencv-python-headless`) strictly to test deterministic replay on the target bitstream (`0.0000 px` max difference vs. `data/measured_shake.csv`) and inspect hardcoded coordinate regions and preprocessing rules.  
* **Stage 2 (Zero-Wrapper Independent Verification):** A clean virtual environment (`.venv_cleanroom`) was built from scratch containing only `numpy` and external `FFmpeg` binary decoding—with zero OpenCV wrappers, zero Gaussian pre-blurring, zero outlier step rejection, and zero polynomial detrending.

&nbsp;

---

## 2\. Extracted Mathematical Specification

From the inspected technical documentation and expression logic, only the raw mathematical noise generator was re-implemented independently in `NumPy`:

1. **Deterministic Pseudo-Random Generator (LCG):** $$\text{state}_{n+1} = (\text{state}_n \times 1103515245 + 12345) \bmod 2^{32}, \quad \text{state}_0 = \text{0x496347CD}$$ Used to populate the 4,096-entry permutation and gradient lookup tables.  
2. **Legacy Unsigned vs. Modern Signed Gradient Table:**  
   * **Pre-June 2014 Legacy Path:** Negative 13-bit signed gradient values are cast into unsigned 32-bit integers via $+{2}^{32}$ prior to floating-point normalization.  
   * **Post-2014 Modern Path:** Standard signed gradient normalization (evaluated as an ablation check to verify sensitivity to the unsigned cast).  
3. **3D Perlin Coordinate Mapping & Smoothstep Interpolation:** Evaluated 1D Perlin noise using cubic smoothstep interpolation ($3{t}^{2}-2{t}^{3}$) across the spatial mapping: $$x = f \cdot (t + 0.761234) + S \cdot 0.5123, \quad y = S \cdot 0.3373 + 0.47512, \quad z = \frac{P}{7.3923} + 0.17312$$ sampled at a nominal `23.976` fps (`24000 / 1001`) cadence, taking first differences of consecutive positions to obtain frame-to-frame step trajectories.

&nbsp;

---

## 3\. Independent Verification & Generalization Pipeline

1. **Raw Frame Decoding & Unfiltered 2D FFT Phase Correlation:**  
   * Decoded frames `0–239` of each video via `FFmpeg` raw grayscale pipe (`640 px` width).  
   * Applied a 2D Hanning window to the central `90%` crop and computed consecutive frame-to-frame cross-power spectra via standard `NumPy` 2D Fast Fourier Transforms (`fft2` / `ifft2`) with 3-point parabolic sub-pixel peak interpolation.  
   * Evaluated raw Pearson correlation ($r$) directly on unfiltered frame-to-frame steps without Gaussian smoothing, outlier rejection, or drift detrending.  
2. **Exhaustive Single-Cycle Lag Scan:**  
   * Evaluated the extracted legacy unsigned 3D Perlin waveform (`12 Hz`, prop `10`, seed `1` up-down; `13 Hz`, prop `11`, seed `2` left-right) across every integer start offset in a complete cycle (`8,183` offsets up-down; `7,554` offsets left-right) and checked blind split-half stability (`frames 0–118` vs. `frames 120–238`).  
3. **Blind Out-of-Sample Parameter Generalization Test (\~1.15 Million Trials/Axis):**  
   * To test whether `wiggle()` acts as a flexible curve-fitter capable of matching arbitrary real-world camera vibration, a vectorized FFT cross-correlation search evaluated **144 parameter tuples** (`12` frequencies `6–17 Hz` $\times$ `4` properties `8–11` $\times$ `3` seeds `0–2`) across **every integer cycle lag** (\~`1.15 million` candidate trajectories per axis) on **Half 1** of each video.  
   * The single highest-correlating `(Hz, prop, seed, lag)` tuple from Half 1 was locked and evaluated blind with zero refitting on **Half 2**, separating genuine phase-locked deterministic trajectories from in-sample multiple-testing luck peaks.

---

## 4\. Evidentiary Scope & Methodological Boundaries

* **What This Pipeline Establishes:** Whether a video's decoded frame-to-frame pixel displacements track a deterministic 3D Perlin motion trajectory across time and blind out-of-sample hold-outs, independent of author-written preprocessing wrappers.  
* **What This Pipeline Does Not Establish:** Isolating an algorithmic motion waveform on a decoded MP4 bitstream does **not** prove whether the underlying scene is physical footage or synthetic CGI, establish pre-archive chain of custody, date the file's creation prior to 2014, or attribute rendering to a specific proprietary software binary.