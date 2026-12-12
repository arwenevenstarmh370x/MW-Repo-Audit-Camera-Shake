# Technical Responses: MW Repo Audit \- Camera Shake

### 1\. Mick West (x: @mickwest) Claim:

```
“It's a full fit to Adobe's code over at least the first 240 frames (where we have good measurements). You know this.“
```

&nbsp;

### Technical Rebuttal

Why This Claim Fails on the Facts:

1. **You Cannot Independently Verify "Adobe's Code" Without Running the 2014 Binary:**  
   1. By the repository's own admission (`README.md`), **no 2014 After Effects binary was ever executed**—its parameters were measured in a 2026 build (`AE 26.5`) and reconstructed in Python by AI agents (`Claude` and `Codex`) without any external human verification.  
   2. Furthermore, the repository's own ExtendScript file (`aftereffects/dump_wiggle.jsx`, defining 4 rig layers) **does not match** its output dump (`aftereffects/wiggle_dump.txt`, containing 3 rig layers and missing `rig_top`). Calling a custom Python approximation "Adobe's code" requires trusting the author's unverified reverse-engineering claim.  
2. **`r = +0.7999 / -0.7162` Is Not a "Full Fit":**  
   1. Even if you accept his formula as an input, an unfiltered correlation of `r = +0.7999` (up-down) and `r = -0.7162` (left-right) over `frames 0–239` corresponds to r2≈64%r2≈64% and 51%51%—leaving **36% to 49% of the frame-to-frame step variance unexplained**, not a "full fit."  
   2. The repository only achieved `0.99 / 0.94` or `0.93 / 0.83` after introducing hardcoded coordinate boxes (`tools/measure_shake.py`), Gaussian pre-blurring, and post-hoc tolerances widened after initial mismatches.  
3. **"Where We Have Good Measurements" Is Circular Selection:**  
   1. Restricting the claim to *"at least the first 240 frames (where we have good measurements)"* defines "good measurements" circularly as **the 10-second window where the curve fits**, while dismissing the rest of the `3,282`\-frame recording (`r = +0.4719 / -0.2665` on `0–1,488` at `24 fps`; `r = +0.0750 / -0.0224` in the second half) whenever the correlation breaks down.

The repository's primary camera-shake measurement script (`tools/measure_shake.py`) is **strictly scene-dependent**, and this is addressed in my report. These fixed pixel coordinates represent an obvious experimental design flaw: the script only works on this particular scene in this particular video.

### **Why the Repository's Methodology Is Scene-Dependent**

In `tools/measure_shake.py`, the repository does not measure global camera motion across the frame. Instead, it hardcodes specific `1280×720` pixel boxes (`COLS 200..1092`, `ROWS 300..592`, and fixed brightness windows) tailored exclusively to the geometry of the airliner's horizontal wing edge (`wing_y`) and vertical nose edge (`nose_x` / `nose_x_robust`) during the opening 240 frames (`10` seconds).

This creates three major methodological flaws:

* **Non-Generalizable / Overfitted to One Scene Layout:** If you run `tools/measure_shake.py` on any other video (such as a tripod recording, handheld footage, or aerial video without a high-contrast airplane silhouette sitting in those exact pixel boxes), those hardcoded windows simply track arbitrary background texture or brightness transitions rather than true camera motion.  
* **Measures Object \+ Camera Motion Together (Not Pure Camera Shake):** Because `wing_y` and `nose_x` track the edges of a moving aircraft silhouette against moving clouds—rather than stationary background reference points—any sub-pixel flight-path movement, roll/pitch change, or cloud-edge gradient shift inside those boxes is mixed directly into the "camera shake" measurement.  
* **Breaks Down Whenever the Aircraft Moves Out of Those Boxes:** As soon as the camera pans, zooms, or tracks the aircraft away from its initial `frames 0–239` framing later in the video, those hardcoded pixel boxes lose the wing/nose edges. That is why `tools/measure_shake.py` only covers the first `240` frames (`data/measured_shake.csv`) and why the author had to switch to whole-frame phase correlation (`tools/test_other_video.py` / `whole_clip.py`) plus post-hoc outlier filters (`> 6` robust SDs) and drift detrending for the rest of the clip.

### This Independent Analysis has already identified **coordinate-locked edge overfitting** in five places in the report:

* **Purpose and Goal (Bullet 2):** Explicitly lists *"coordinate-locked edge overfitting"* as a core experimental vulnerability.  
* **Stage 1 (`tools/measure_shake.py`):** Notes that it measures edge positions across the first `240` frames within *"hardcoded 1280×720 pixel regions (COLS 200..1092, ROWS 300..592, and fixed brightness boxes) tied to the disputed video's layout"*.  
* **Methodological Limitations ("Coordinate-Locked Overfitting & Synthetic Warping"):** Explains that `tools/measure_shake.py` *"hardcodes 1280×720 pixel windows tied to one specific scene layout"*.  
* **Three Key Insights From This Full-Clip Result (Section 3):** Lists *"hardcoded 1280×720 edge boxes (tools/measure\_shake.py)"* among the repository's post-hoc/scene-locked adjustments.  
* **Bottom Line for Peer Review & Key Takeaways:** Reiterates *"coordinate-locked edge overfitting (tools/measure\_shake.py)"* as a primary reason the repository falls short of peer-review standards.

### What is meant by *"Where We Have Good Measurements"*

When the repo author says *"over at least the first 240 frames (where we have good measurements)"*, he is implicitly admitting that his primary edge tracker (`tools/measure_shake.py`) **only works when the airplane's wing and nose happen to sit inside his hardcoded `1280×720` pixel boxes during the opening 10 seconds**. A scene-dependent edge tracker that tracks a moving aircraft silhouette in fixed pixel boxes (rather than stationary background points) and breaks down as soon as the framing shifts is not a generalizable camera-shake instrument—and even in those 240 frames, an unfiltered whole-frame measurement leaves **36% to 49% of the step variance unexplained** (`r = +0.7999 / -0.7162`).

&nbsp;

### 2\. Alex Boge (x: @alexboge) claim:

```
1. THE FUNDAMENTAL EXPERIMENTAL DESIGN ERROR
The author divides the entire 3,282-frame video into two approximately equal samples, using the second half as a blind hold-out to establish whether the deterministic pseudorandom waveform remains synchronized.
Unfortunately, the author appears to have overlooked the actual structure of the video.
Frames 0-1280 - Original sequence
Frames 1290-1488 - Post-disappearance clouds
Frames 1500-2370 - Enlargements of earlier footage
Frames 2370-2583 - 5× slow-motion replay
Frames 2612-3131 - 20× slow-motion replay
The author’s second-half hold-out begins at frame 1641, well into the edited excerpts. Consider what happens when a composition containing procedurally generated camera shake is rendered, subsequently enlarged, rearranged and replayed at 20× slow motion. Each original frame, including its existing displacement and grain, is repeated twenty times. The pseudorandom sequence has already been baked into those frames. Expecting it to continue advancing according to the timeline of the subsequently edited video demonstrates a fundamental misunderstanding of the rendering and editing pipeline. The author’s experimental design effectively tests whether the camera shake was applied AFTER the final edit was assembled. The reported decorrelation is entirely consistent with the shake having been applied BEFORE that edit.
2. INCORRECT TEMPORAL SAMPLING
The author explicitly implements a sampling cadence of 24000/1001 fps (approximately 23.976 fps). West’s whole_clip.py explicitly documents the superior temporal model of 24.000 fps with a sampling phase offset of +0.25 frame, established using the initial 120 frames. The discrepancy between these two sampling rates produces a cumulative temporal displacement of approximately 0.001 frame per frame.
Consequently, the accumulated discrepancy becomes:
Frame 500 - 0.5 frame
Frame 1000 - 1 frame
Frame 1500 - 1.5 frames
Frame 2000 - 2 frames
Frame 3000 - 3 frames
For a deterministic pseudorandom waveform sampled at 12 and 13 noise units per second, this is a significant synchronization error. West explicitly documents the loss of synchronization around frame 720 when using the 23.976 fps model. Interestingly, the auditor independently recovers a starting offset of 36 using the first 240 frames, but an offset of 35 when extending the search across the first 1,640 frame steps. That displacement is consistent with the expected accumulation of temporal sampling error. The author appears to have independently rediscovered a limitation already identified, explained and addressed in the repository being audited.
3. STATISTICAL PSEUDOREPLICATION
The author claims that expanding the experiment from 239 to 3,281 frame steps increases statistical power by more than 13 times. Increasing sample count by a factor of 13 does not automatically increase statistical power by that factor. Even under ideal independent-sample assumptions, the reduction in standard error scales approximately with the square root of the sample size ratio.
√(3281/239) ≈ 3.71
Furthermore, twenty consecutive copies of an identical frame do not constitute twenty independent observations of camera vibration. The effective sample size is compromised by temporal autocorrelation, duplicated frames, reused source footage and editorial discontinuities. The author has substantially increased the number of observations while simultaneously violating the assumptions necessary to interpret those observations as additional independent evidence.
4. THE AUDITOR INDEPENDENTLY CORROBORATES WEST’S FINDINGS
Perhaps the most extraordinary aspect of this entire audit is the author’s own blind parameter-search experiment. Approximately 1.15 MILLION candidate trajectories per axis were evaluated using an independently implemented NumPy FFT-based motion measurement pipeline.
The winning parameters were:
Vertical frequency - 12 Hz
Horizontal frequency - 13 Hz
Vertical property index - 10
Horizontal property index - 11
Vertical seed - 1
Horizontal seed - 2
Vertical starting offset - 36
Horizontal starting offset - 36
Eight parameters. Eight exact matches to West’s findings.
Having established those parameters using the training sample, the author locked them and evaluated the remaining portion of the initial ten-second window without refitting.
Vertical correlation:
Training r = +0.7389
Hold-out r = +0.8641
Horizontal correlation:
Training r = -0.5709
Hold-out r = -0.8398
The absolute correlation IMPROVED on both axes using held-out data. Meanwhile, the real-world flight controls subjected to the same parameter search produced hold-out correlations ranging from -0.0417 to +0.1058. Although the search space was informed by West’s published findings, the independent recovery of the exact parameters and subsequent predictive performance constitute substantial corroborating evidence.
5. THE MECHANICAL VIBRATION ARGUMENT
The author introduces engine harmonics, rotor vibrations and gimbal oscillations as possible alternative explanations.
A periodic mechanical vibration might be represented by:
x(t) = A sin(2πft + φ)
After Effects’ wiggle() expression generates a deterministic pseudorandom waveform using a noise function.
The frequency parameter determines the rate at which the function traverses its noise field. A 12 Hz wiggle does not simply produce a 12 Hz sinusoidal oscillation. A mechanical system exhibiting similar spectral characteristics would hardly be surprising. Reproducing the specific sequence of pseudorandom displacements generated by a particular lookup table, interpolation function, property index, seed and temporal offset, independently across two axes, is an entirely different mathematical proposition. The author offers no demonstrated physical mechanism capable of reproducing that result.
6. OUTLIER REJECTION AND SIGNAL PROCESSING
The author repeatedly characterizes West’s outlier rejection as suspicious post-hoc engineering.
The actual implementation employs a robust dispersion estimator based on the median absolute deviation:
σᵣ = 1.4826 × median(|x - median(x)|)
Measurements exceeding six robust standard deviations from the window median are excluded equally across candidate offsets. When attempting to extract subpixel displacement from footage containing rapid pans, zooms and scene transitions, an image-registration algorithm can occasionally return erroneous displacements of tens or hundreds of pixels. A handful of such measurements can dominate the variance and severely suppress Pearson correlation. The appropriate scientific response is to independently validate tracking failures, evaluate alternative robust estimators and perform threshold sensitivity analysis.
Removing all preprocessing, retaining registration failures and interpreting the resulting degradation as evidence against the underlying signal is methodologically inadequate.
7. THE CONCLUSION
The audit successfully demonstrates that West’s deterministic waveform can be independently recovered from the disputed footage, that its predictive performance improves on held-out data, and that comparable results were absent from the physical controls.
It then attempts to undermine those findings using an incorrect sampling clock, temporally discontinuous footage, duplicated frames and an inappropriate assumption of continuous procedural generation across an edited timeline.
Quite an extraordinary way to corroborate somebody else’s research.
```

&nbsp;

### Technical Rebuttal:

&nbsp;

Two fair technical notes first: in Section IV, my bullet header said "Statistical Power by \>13×" when the sentence itself noted the $\sqrt{N}\approx 3.7\times$ standard-error scaling (`13.7×` is the nominal step count), and testing inside `frames 0–1,488` directly avoids any later slow-motion/enlarged excerpts (`1,500–3,131`). I should have worded this as “Increases Nominal Sample Span by \>13x (\~3.7 Theoretical Noise Floor Reduction” so as not to create any confusion.

Everything else in your critique either misstates the tests, the findings or dodges the core evidentiary flaws:

1. **Even inside `frames 0–1,488` alone—using your exact `24.000` fps clock—the correlation still degrades sharply:** On `frames 0–1,488` unfiltered, `23.976` fps collapses at lag 36 (`r = +0.0171`, rank `7,549/8,183` UD; `r = -0.0369`, rank `1,495/7,554` LR), and switching to `24.000` fps yields `r = +0.4719` UD and `r = -0.2665` LR—leaving **78% to 93% of the step variance unexplained**. Adding a custom `+0.25`\-frame phase offset tuned on the first `120` frames is post-hoc parameter fitting. This fitting requires that I adhere to your pre-determined self-confirming hypothesis that the entire scene is VFX. You’re telling me you’re trying to prove the video is fake, but first I have to assume a priori the entire video is fake. No.  
2. **West's own `CHANGES.md` confirms the `> 6` MAD outlier filter was post-hoc—and failed inside `0–1,488`:** That filter was added *after* GitHub CI ranked start frame `36` at **`7,230th`** in window `1200–1319`—which sits **inside** `frames 0–1,488`, not in the slow-motion replays. Calling real camera pans/translations "registration failures" and filtering out high-step frames without any published threshold-sensitivity curve is textbook post-hoc tuning.  
3. **Recovering West's 8 parameters inside a grid built from West's own reverse-engineered formula is circular consistency, not provenance:** My audit report explicitly noted that the search grid (`6–17 Hz`, `props 8–11`, `seeds 0–2`, `LCG 0x496347CD` Variant A `+2^32` cast, `3t^2 - 2t^3` smoothstep) came directly from the Mick West repository, not independently verified as an Adobe proprietary algorithm. Your claim that I am corroborating anything is false. The only thing I’m confirming is that `frames 0–239` do align with Mick West’s repo formula (`r = +0.7999 / -0.7162`) and my report stated this clearly, and was never disputed—it is the exact starting premise of the audit. However, this formula lacks statistical substance. The only one claiming it's an Adobe wiggle() formula is the repo author himself, no other source of provenance.  
4. **Burden of proof:** Nobody needs to "demonstrate a physical mechanism" to point out that a 10-second curve correlation on a 2016/2019 YouTube re-encode—with **no executed 2014 binary**, a **mismatched `dump_wiggle.jsx` / `wiggle_dump.txt`**, and West's own concession that shake correlation **cannot distinguish genuine footage from CGI**—does not prove pre-2014 After Effects provenance.

&nbsp;

### 3\. Tony Adams (x: @adams\_at\_mh370) claim:

&nbsp;

```
"There is no verifiable evidence that a synthetic vibration pattern was applied by an Adobe After Effects generator (aka "wiggle()").
Really, @arwenevenstarr_?“
```

&nbsp;

### Technical Rebuttal

Yes, Really\! Here is why your Side-by-Side "Shake Removed" Video Is Not Evidence of Adobe `wiggle()`

1. **Mathematical Stabilization Works on *Any* Jittery Video:** If you measure frame-to-frame pixel shifts (dx,dy)(dx,dy) in **any** shaky video—whether genuine handheld phone footage, real airframe turbulence, or CGI—and apply the inverse shift (−dx,−dy)(−dx,−dy) to each frame, the resulting video looks smooth and locked down. Showing that subtracting a measured motion curve removes the visible shake is a tautology (like subtracting a thermometer's reading from a temperature log and getting zero); it demonstrates **video stabilization**, not what physically or digitally caused the shake in the first place.  
2. **Unverified Bitstream & Visual-Only Presentation:** Without cryptographic hashes (`SHA-256`) or raw files, your compressed side-by-side videos of unknown provenance cannot be verified, and have an unknown chain of custody. Moreover, as the repository's own `README.md` concedes, even if a synthetic shake layer were stripped away, it still cannot determine whether the underlying imagery is genuine physical footage or synthetic CGI. I feel the need to remind everyone that visual effects can be applied to genuine footage, so we shouldn’t conflate the two. This is all your post demonstrates.&nbsp;  
3. **Still Zero Execution of a 2014 Proprietary Binary:** Your visual demonstration of stabilization does not answer any of the actual evidentiary gaps documented in my cleanroom audit of Mick West’s Camera shake Repo: no 2014 After Effects binary was ever run, `dump_wiggle.jsx` (4 rig layers) still mismatches `wiggle_dump.txt` (3 rig layers), the archived file is a `2016` YouTube re-encode captured in `2019`, and the unfiltered correlation collapses across the full `3,282`\-frame clip (`r = +0.1569 / -0.0756`) and degrades inside `frames 0–1,488` (`r = +0.4719 / -0.2665` at `24 fps`).

&nbsp;

### 4\. Warren (x: @hometownbuffett) claim:

&nbsp;

```
“She hasn't fixed the problems with her first audit but has decided to do another one. Here's what's wrong with Arwen's (@arwenevenstarr_) "audit" of the MH370 camera shake. Her own test found the After Effects wiggle.
Then she tested it at the wrong frame rate and counted replayed footage. Feel free to check it yourself.“
```

### Technical Rebuttal

Warren’s Critique Misses the point of a Cleanroom Audit on Every Count:

1. **False Claim That I "Found the After Effects Wiggle":** My audit never verified an After Effects `wiggle()`binary—because **not even the repository author ever ran a 2014 After Effects binary** (and his published `dump_wiggle.jsx` doesn't even match his own `wiggle_dump.txt`). What my cleanroom test actually checked was the **repository author's own reverse-engineered Python formula**—and finding a partial statistical correlation on a 10-second slice (`frames 0–239`) against an unverified formula is neither proof of proprietary software authorship nor proof of scene origin.  
2. **The "Wrong Frame Rate" Distraction (`23.976` vs. `24.000` fps):** My audit tested **both** `23.976` (`24000/1001`) fps—which is the exact cadence used in the repository's own core scripts—and `24.000` exact fps on `frames 0–1,488`. Under `23.976` fps, lag 36 collapses (`r = +0.0171 / -0.0369`), and under `24.000` fps on `frames 0–1,488` unfiltered, correlation drops to `r = +0.4719` UD and `r = -0.2665` LR—leaving **78% to 93% of the step variance unexplained**. Requiring a custom-tuned `+0.25`\-frame phase offset after looking at the data is post-hoc parameter fitting, not an objective test.  
3. **Circular Frame Exclusion ("Counted Replayed Footage"):** Demanding that an auditor exclude everything after frame `1,488` because "the rest is replayed footage" assumes the very CGI/editing hypothesis they are trying to prove—there is no authenticated master file ending at frame `1,488`, only a single `3,282`\-frame `2016` YouTube re-encode captured in `2019` (`f11499cc...07d251`). Even more damaging, West's own `CHANGES.md` admits that start frame `36` ranked **`7,230th` out of `8,183`** in `frames 1,200–1,319`—which is **inside** `frames 0–1,488`—until he added his post-hoc `> 6` robust SD outlier filter.&nbsp;  
4. **Unverified Side-by-Side Videos Have Zero Forensic Chain of Custody:** Posting a compressed side-by-side clip with no `SHA-256` verification proves nothing. I will not adopt your pre-determined assumption that the video is entirely VFX, simply because you want to confirm the video is VFX. Excluding 55% of the video to save a hypothesis isn't science.

&nbsp;