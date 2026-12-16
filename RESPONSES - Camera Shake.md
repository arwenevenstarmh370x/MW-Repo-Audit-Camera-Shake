# Technical Responses: MW Repo Audit \- Camera Shake

### 1\. Mick West (x: @mickwest) Claim A:

```
“It's a full fit to Adobe's code over at least the first 240 frames (where we have good measurements). You know this.“
```

&nbsp;

### Technical Rebuttal to Claim A:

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

### Mick West (x: @mickwest) Claim B:

```
"We did execute the 2014 binary in a virtual machine, and two independent people ran it on original pre-2014 installs. You're wasting your time with this. The first 240 frames proves it. Nor do you have to take my word for it. It's trivial for you to ask any AI agent to verify it. They will even do a line-by-line breakdown with the machine code if you ask. I don't publish the full original code for copyright reasons, but you can download the binary from Adobe. Check it."
```

&nbsp;

### Technical Rebuttal to Mick West Claim B:

1\. Direct Contradiction With the Audited Repository Documentation

This claim directly contradicts the explicit statements recorded in \`MickWest/MH370x-Camera-Shake\` (\`README.md\`, downloaded December 1, 2026\) at the time of my audit:

No 2014 Binary Executed: The audited \`README.md\` explicitly stated: \*"No After Effects of 2014 was run." Effect-parameter formulas were measured in \`After Effects 26.5\` (2026), and the January 2014 \`CC 12.2.1\` installer was downloaded on November 29, 2026, via a MacUpdate old-versions link.

No External Verification: The audited \`README.md\` explicitly stated: "No person outside the work has checked it."

Unrun Script Mismatch: The repository's own ExtendScript file (\`aftereffects/dump\_wiggle.jsx\`, defining 4 rig layers) did not match its output dump (\`aftereffects/wiggle\_dump.txt\`, containing 3 rig layers and missing \`rig\_top\`) because, as documented in the repository, "the published script has not been run yet." A cleanroom audit evaluates the evidence actually present in the archived repository snapshot, not unverified assertions introduced later in a social-media thread.

2\. "Ask Any AI Agent to Reverse-Engineer Machine Code" Is Not Reproducible Peer Review

Telling reviewers to download proprietary software externally and \*"ask any AI agent to verify it" with "a line-by-line breakdown with the machine code" substitutes non-blind LLM disassembly and interpretation for self-contained, reproducible scientific documentation. If a claim depends on proprietary machine code that cannot be published or verified without asking an LLM to interpret disassembled binaries, it is not self-contained peer-reviewable evidence.

3\. Math Verification Is Not Video Provenance

Even if I grant—for the sake of argument—that external virtual-machine runs or third-party checks confirmed that Adobe's pre-June-2014 noise subroutine matches the repository's Python equation, verifying the arithmetic of a mathematical formula does not establish the provenance of the video file:

Cannot Date a 2016/2019 Re-Encode: As the repository itself documents, the pre-CC-2014 path remained accessible in later After Effects builds via \`UseBuggyWiggleMath\`, and any standalone script can evaluate the same LCG/smoothstep equation at any time. Confirming the formula cannot date a 2016 YouTube re-encode captured in 2019 (\`SHA-256: f11499cc...07d251\`) to before June 2014\.

Cannot Distinguish Real Footage From CGI: As the repository's own \`README.md\` explicitly concedes ("Could someone have added the shake to genuine footage? Yes, as far as this result goes"), a camera-shake waveform cannot establish whether the underlying depicted scene is genuine physical footage or synthetic CGI.

4\. "The First 240 Frames Proves It" Restates the Exact Flaw Under Audit Repeating "The first 240 frames proves it" does not answer the core statistical and methodological findings of my audit:&nbsp;&nbsp;

Unexplained Variance in Frames 0–239: Even within the opening 240 frames (\`10\` seconds), an unfiltered whole-frame phase-correlation measurement yields \`r \= \+0.7999\` (up-down) and \`r \= \-0.7162\` (left-right)—leaving 36% to 49% of the frame-to-frame step variance unexplained (${r}^{2}\approx 0.64$ and $0.51$), not a "full fit."&nbsp;

Scene-Dependent Edge Overfitting: The higher correlations reported in \`tools/measure\_shake.py\` rely on hardcoded \`1280×720\` pixel boxes (\`COLS 200..1092\`, \`ROWS 300..592\`) locked to the airplane's wing and nose in the opening layout rather than stationary background reference points.&nbsp;

Breakdown Beyond the Opening Window: Across the full \`3,282\`-frame bitstream without post-hoc outlier filters (\`\> 6\` robust SDs) or drift detrending, the correlation collapses (\`r \= \+0.1569\` UD / \`r \= \-0.0756\` LR full-clip; \`r \= \+0.0750\` UD / \`r \= \-0.0224\` LR in the second half). Even when restricting the analysis strictly to \`frames 0–1,488\`unfiltered, \`23.976\` fps fails at lag \`36\` (\`r \= \+0.0171\`, rank \`7,549/8,183\` UD; \`r \= \-0.0369\`, rank \`1,495/7,554\` LR), and an exact \`24.000\` fps clock yields \`r \= \+0.4719\` UD and \`r \= \-0.2665\` LR—leaving 78% to 93% of the step variance unexplained.

A localized 10-second curve alignment to a reverse-engineered formula neither proves end-to-end After Effects authorship nor rules out real-world physical, mechanical, or compression-pipeline mechanisms.

&nbsp;

### Mick West (x: @mickwest) Claim C:

```
“Well, it's now Dec 12. Various things happened.”
```

### Technical Rebuttal to Mick West Claim C:

Following the publication of my December 11 audit (which evaluated the December 1, 2026 repository snapshot), the repository author added \`tools/plain\_phase.py\` and \`docs/RESPONSES.md\` (Entry 5, written by an AI agent: \*"An AI agent (Claude) made these runs and wrote this entry. No person has checked them"\*).

### 1\. Independent Numerical Agreement & Core Concessions

Exact Numerical Confirmation: Replicating my unfiltered whole-frame phase-correlation pipeline (\`tools/plain\_phase.py\`) confirmed my numbers to within \`0.02\` (\`r \= 0.797 / 0.710\` on frames \`0–239\`; \`0.153 / 0.081\` across all \`3,282\` frames; \`0.068 / 0.021\` in the second half).

Seven Core Audit Findings Confirmed in \`docs/RESPONSES.md\`: Under **"What the audit gets right,"** the updated repository explicitly confirms that:

1. No human outside the work has manually verified the repository, and no checks were blind;  
2. The \`\> 6\` robust SD outlier filter was added after a failed GitHub CI run (and actually degrades plain whole-frame window counts when applied);  
3. After Effects \`CC 12.2.1\` (January 2014\) has still not been executed (\`CHANGES.md\`: **"a run of CC 12.2.1 is still open"**), contradicting social-media claims of running the 2014 binary in a VM;  
4. \`aftereffects/dump\_wiggle.jsx\` still has not been run and does not match \`wiggle\_dump.txt\`;  
5. The waveform match **cannot** date the video, identify the rendering software, determine whether the underlying imagery is genuine footage or CGI, or establish pre-2016 chain of custody;  
6. The extreme tail probabilities (\`1 in 10^47\`) are unverified formula extrapolations (**"assumed, not tested"**); and  
7. &nbsp;Key tolerances and thresholds were adjusted after failed runs and external challenges.

### 2\. Clarifications on Timeline & Remaining Evidentiary Boundaries

* Commit-History Precision: As noted in Entry 5, the quadratic drift removal (\`flat\` in \`tools/common.py\`, applied to frames \`0–239\`) and the \`frame 1680\` cutoff in \`whole\_clip.py\` were present in the initial November 29–30 commits (\`a175630\` / \`15b6e98\`), whereas the \`\> 6\` robust SD outlier filter (\`ca44e4f\`) and widened comparison tolerances were added post-hoc after failing runs.  
* Unexplained Variance & Breakdown Inside \`0–1488\`: Even when evaluating \`frames 0–1488\` at \`24.000\` fps (the file's nominal container rate, replacing the \`23.976\` fps rate used in the repository's own \`tools/common.py\`), unfiltered whole-frame correlations (\`r \= \+0.4719 / \-0.2665\` in my follow-up run; \`0.511 / 0.307\` in \`plain\_phase.py\`) leave **74% to 93% of the frame-to-frame step variance unexplained**, and fail to detect the pattern in \`frames 1320–1488\` ("**this measure does not find the wiggle there**").  
* Provenance Remains Unestablished: Confirming a partial curve alignment to a reverse-engineered LCG/smoothstep equation on a \`2016/2019\` YouTube re-encode (\`SHA-256: f11499cc...07d251\`) still does not prove end-to-end After Effects authorship or exclude real-world physical, mechanical, or compression-pipeline mechanisms.

### Documented Post Hoc Adjustments

In \`docs/RESPONSES.md\` (Entry 5), the repository explicitly confirms that key thresholds, tolerances, and analytical parameters were modified after failing runs and external challenges (**"Changes after runs and challenges ... Right; \`../CHANGES.md\` lists each with its reason"**):

&nbsp;

| Parameter / Rule | Original Value / Approach | Adjusted Value / Approach | Documented Trigger & Date (CHANGES.md) |
| :---- | :---- | :---- | :---- |
| **Step Outlier Rejection (tools/whole\_clip.py)** | No step-size outlier rejection (15b6e98, Nov 30, 01:35 PT) | Excluded steps exceeding **6 robust SDs** (6 × 1.4826 × MAD) (ca44e4f, Nov 30, 03:23 PT) | Added after GitHub CI failed on tools/whole\_clip.py(2026-11-30, later), ranking start frame 36 at **7,230th** in window 1200–1319 |
| **Cross-Computer Comparison Tolerance (tools/compare\_expected.py)** | 0.07 (and 0.08 in EXPECTED.md) | Widened to **0.12**(docs/EXPECTED.md/ METHOD.md: *"within about 0.1"*) | Widened after GitHub's run of commit 195b4f7failed twice (r \= 0.68vs. 0.78 expected in window 1080–1199) (2026-11-30) |
| **Falsification / Pass Threshold (docs/RESPONSES.md, Entry 3\)** | Not pre-registered prior to initial test runs | Set to **0.8** (*"A test that could show us wrong"*) | Explicitly documented in CHANGES.md(2026-11-30) as *"our choice, made after the runs"* |
| **Sampling Clock & Sub-Frame Delay (tools/fit\_wiggle.py / whole\_clip.py)** | 23.976 fps (24000/1001) at integer frame times (tools/common.py) | 24 fps with a **\+0.25-frame delay** fitted on frames 0–119 | Added after 23.976fps drifted off phase (\~0.001frame/frame) and lost lock after \~frame 720 (2026-11-29 / 2026-11-30 / 2026-12-11) |
| **Information / Chance Bit Estimate (docs/INFORMATION.md / README.md)** | 414 & 230 bits (378 & 194 above chance); combined 490 bits / "at most about 1 in 10^47" | 199 & 201 bits (157 & 78 above chance); separate directions (79 & 52 bits for later windows; "about ... under this model") | Revised on 2026-11-30, evening(after WSAdvisor\_ post on X) and 2026-12-02 (after Pull Request 4 & five AI statistics reviews) |
| **Verify Script Tolerances (aftereffects/verify\_wiggle.jsx)** | Version 1 (required file-write permissions; used 1001/24000 s) → Version 2 (showed "NEITHER" on CC 2015 due to 0.000027 offset vs. 0.00002 limit) | Version 3 (updated four comparison constants to 1/23.976s) | Revised across 2026-12-04 and 2026-12-05 after external runs on CS6 (11.0.4.2), CS5.5 (10.5.0.253), and CC 2015 (13.5.0.347); **CC 12.2.1 (Jan 2014\) remains unrun** (*"a run of CC 12.2.1 is still open"*) |
| **Evaluated Clip Span (whole\_clip.py / plain\_phase.py)** | Full 3,282-frame MP4 (0–3281) | Restricted to **frames 0–1,488** (and 0–1,319 for 120-frame windows) | Applied after unfiltered full-clip correlation collapsed (r \= \+0.157 / \-0.076 full clip; r \= \+0.014 / \-0.013 in 1489–3281) (2026-12-11) |

&nbsp;

&nbsp;

&nbsp;

### 2\. Alex Boge (x: @alexboge) claim A:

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

### Alex Boge (x: @alexboge) Claim B:

&nbsp;

```
In your technical rebuttal to me concerning Mick West’s (@MickWest) identification of the After Effects wiggle() function in the purported MH370 drone video, you provided the correlation coefficients AND rankings when testing at 23.976 fps. However, when testing at 24.000 fps, you provided the correlation coefficients but inexplicably omitted the rankings. So I went ahead and calculated them myself.
Using the identical SHA-256-verified video, your described measurement methodology, 24.000 fps, ZERO phase adjustment, ZERO outlier rejection, ZERO drift correction and retaining every single frame step from frames 0-1488.
Your results versus ours:
Vertical |r|
Yours: 0.4719
Ours: 0.472719
Horizontal |r|
Yours: 0.2665
Ours: 0.268689
Excellent agreement.
Now for those missing rankings.
Vertical: FIRST out of 8,192
Horizontal: FIRST out of 7,562
Both at precisely the starting offset of 36 originally identified by West, using the very parameters you’ve spent considerable effort attempting to discredit. But wait. There’s more. Since you’ve repeatedly characterized this as a localized ten-second correlation, I removed the first ten seconds ENTIRELY.
Frames 240-1488:
Vertical |r| = 0.518482
FIRST out of 8,192
Horizontal |r| = 0.291037
FIRST out of 7,562
Both correlations actually INCREASED in magnitude. No quarter-frame adjustment. No Gaussian pre-blurring. No outlier rejection. No drift correction. No discarded measurements within either test interval. I also tested six different temporal phase adjustments and five different global outlier rejection thresholds. The predetermined starting offset of 36 ranked FIRST on both axes under every single one of those conditions. Now, let’s address another of your repeatedly stated objections.
You claim:
“The only one claiming it’s an Adobe wiggle() formula is the repo author himself, no other source of provenance.”
Apparently, you haven’t read OUR repository. During our own independent investigation, we executed Adobe’s actual compiled numerical noise routines under emulation from TWO historical Windows versions of After Effects:
CS6 11.0.2 (2012)
CC 12.2.1 (2014)
Both produced identical noise waveforms. We also independently examined the compiled machine code in Adobe’s 2014 Mac BEE.dylib binary.For absolute clarity, we executed the relevant compiled numerical routines under emulation. We did not launch the complete historical After Effects application. That distinction matters, but it hardly supports your assertion that West is the sole source of algorithmic provenance. Furthermore, our independently measured motion data consisted of 22 previously frozen tracking measurements. Using the supplied rotation parameters, we fitted amplitude and drift using frames 0-159 and predicted frames 160-239. Predetermined RMS accuracy threshold: 0.592 pixels Achieved RMS error: 0.553 pixels
After removing slow drift and odd-even frame alternation, our held-out position correlations were:
Vertical: r = +0.988
Horizontal: r = -0.942
Of 999 phase-randomized controls, precisely ZERO achieved comparable predictive accuracy. All of this was documented and publicly available BEFORE you published your audit. I’ve now also published the additional source code, individual frame measurements, correlation coefficients for every candidate offset, sensitivity analyses and even the individual measurement windows where our results performed poorly. Everything is publicly available and reproducible. Congratulations, Mick. Your findings have now survived yet another attempt to disprove them. Now, would you please explain why you provided the rankings when your experiment failed to recover the predetermined offset, but omitted them when testing at 24.000 fps? And while you’re at it, what were your rankings?
```

&nbsp;

### Technical Rebuttal to Alex Boge Claim B:

This post makes a specific accusation ("you inexplicably omitted the rankings when testing at `24.000` fps") that is **factually false**, concedes a critical point about emulation vs. running the application, and attempts to deflect from the central evidentiary boundaries of the cleanroom audit. **Nothing was omitted:** I explicitly wrote in my reply *"Even switching to an exact `24.000` fps clock where lag 36 ranks 1st yields `r = +0.4719` UD and `r = -0.2665` LR"* (exact ranks from my terminal output: **1 / 8,192** UD and **1 / 7,561** LR). My point wasn't that it didn't rank 1st—it was that `r = +0.4719 / -0.2665` leaves **78% to 93% of the step variance unexplained** (**r²** \= 0.22 and 0.07), and `0.518 / 0.291` on `240–1488` still leaves **73% to 92% unexplained** while discarding \~55% of the video.

**Scope & Emulation:** My report is a cleanroom audit of `MickWest/MH370x-Camera-Shake`, where West's own README states *"No After Effects of 2014 was run."* Emulating an isolated math subroutine confirms the *formula's* arithmetic—it does not run an end-to-end 2014 composition, date a 2016/2019 YouTube re-encode (`UseBuggyWiggleMath` persisted in later builds), or prove whether the underlying scene is real footage or CGI.

### **1\. The False Accusation: I *Did* State the Rankings at `24.000` fps**

Alex Boge asks: *"why you provided the rankings when your experiment failed to recover the predetermined offset, but omitted them when testing at 24.000 fps? And while you’re at it, what were your rankings?"*

In my earlier reply, I **explicitly stated** that `24.000` fps ranked 1st:

> \*"Even switching to an exact `24.000` fps clock where lag 36 ranks 1st yields `r = +0.4719` UD and `r = -0.2665` LR—leaving **78% to 93% of the step variance unexplained** (**r²** \= 0.22 and 0.07)."

And in my actual output, the exact rankings were:

* **Up-Down (`12 Hz`, `prop 10`, `seed 1`, lag `36`):** `r = +0.4719` (**Rank `1 / 8,192`**)  
* **Left-Right (`13 Hz`, `prop 11`, `seed 2`, lag `36`):** `r = -0.2665` (**Rank `1 / 7,561`**)

Nothing was hidden or omitted. I explicitly acknowledged Rank 1 at `24.000` fps and pointed out what the actual correlation magnitudes mean: r=+0.4719 and r=−0.2665 correspond to **r²** ≈ 22.3% and 7.1%, leaving **78% to 93% of the step variance unexplained**.

### **2\. Why `Frames 240–1488` (`r = 0.518 / 0.291`) Does Not Rescue Provenance**

Alex Boge removes the first 10 seconds (`frames 0–239`) and celebrates that `frames 240–1488` at `24.000` fps gives `|r| = 0.518482` (UD) and `|r| = 0.291037` (LR), Rank 1 at lag `36`. Look closely at what those numbers actually show:

1. **Still Leaves \~73% to \~92% of Variance Unexplained:** **r²** for `0.518` and `0.291` is only `0.269` (`26.9%`) and `0.085`(`8.5%`). Ranking 1st out of \~8,000 offsets because of a modest correlation driven by specific sub-windows does not mean the waveform explains the video's motion—and inside that exact span (`frames 1,200–1,319`), West's own `CHANGES.md` documented that lag `36` fell to **`7,230th`** before post-hoc filtering.  
2. **Still Slices Off Over Half the File (`Frames 1,489–3,281`):** Stopping at `frame 1488` still discards **1,793 frames (\~54.6%)** of the `3,282`\-frame MP4 based on an unverified assumption about where the "original" clip ends. In order to prove these videos are a VFX composition, Alex Boge requests that I adhere to the belief that the videos are a VFX composition *a priori*. In order to preserve my cleanroom audit and Independent Image Analysis, I cannot adopt Alex Boge’s belief system prior to analysis.

### **3\. Addressing Alex Boge’s "Compiled Numerical Routines Under Emulation" & Fitted-Position Claims**

Alex Boge claims that my audit erred because a *different* repository’s findings ("OUR repository") executed compiled numerical noise routines under emulation from `CS6 11.0.2 (2012)` and `CC 12.2.1 (2014)` and fitted amplitude/drift on `frames 0–159` to predict `frames 160–239` (`r = +0.988 / -0.942` after removing slow drift and odd–even alternation).

Three cleanroom facts put this into proper perspective:

1. **Scope of Your Audit (`MickWest/MH370x-Camera-Shake`):** My report is explicitly titled and scoped as a cleanroom audit of The Camera Shake GitHub repo authored by Mick West. **`(https://github.com/MickWest/MH370x-Camera-Shake)`** (ZIP file downloaded on December 1, 2026)—where West's own `README.md` states *"No After Effects of 2014 was run"* and *"No person outside the work has checked it."* Auditing what Mick West's repository actually contains and proves is not an error because a third party claims to have run an emulator elsewhere. I respect your thoroughness here, but your repo is outside my scope.  
2. **Alex Boge Concedes the Core Point:** By admitting *"we executed the relevant compiled numerical routines under emulation. We did not launch the complete historical After Effects application,"* they confirm that **nobody has executed an end-to-end 2014 After Effects composition pipeline** producing the video. Confirming that a compiled DLL/dylib math routine matches West's reverse-engineered Python formula verifies **the math of the formula**, not that the archived 2016/2019 MP4 file was authored in After Effects or before 2014 (especially since `UseBuggyWiggleMath` persisted in later releases).  
3. **Fitting Amplitude, Drift, and Odd–Even Alternation on `Frames 0–239` Is Still Curve-Fitting on One 10-Second Window:** Fitting amplitude and drift on `frames 0–159` and removing slow drift and odd–even frame alternation to score `frames 160–239` (`+0.988 / -0.942`) still operates strictly inside the **opening 240 frames** of a 2016/2019 YouTube re-encode—and still cannot determine whether the underlying imagery is genuine physical footage or synthetic CGI, the file’s chain of custody, or which application rendered the file.

&nbsp;

### Alex Boge (x: @Alexboge) Claim C:

```
“Well, @arwenevenstarr_, you closed my previous GitHub issue without responding to my six outstanding questions.
While checking the closure, I discovered three additional documents you’d published accusing @MickWest of overfitting, manipulating the After Effects wiggle() algorithm and engaging in reverse-engineering deception.
One of those documents was particularly interesting because you proposed your own experimental verification protocol.
So we took you up on it.
You might want to sit down.
Under Section 7, Item 3 of your “Zero-Trust Verification Protocol,” you specifically recommended removing the Nyquist odd-even alternating component from both the measured video motion and the generated waveform, then recalculating the correlation.
Presumably, this would expose the supposedly manufactured agreement between the two signals.
We performed your experiment.
Using the published historical Adobe CS5.5 and CS6 numerical outputs directly, we obtained the following correlations AFTER removing the alternating component.
Vertical position: r = +0.98508
Horizontal position: r = -0.91758
Vertical frame displacement: r = +0.97362
Horizontal frame displacement: r = -0.92608
No Python-generated replacement waveform. No cross-axis blending. No fractional timing adjustment. No deleted frames.
The alternating component accounted for approximately 9.77% of the detrended vertical position variance.
Apparently, there’s still quite a bit of explaining to do.
But we went further.
Since you’ve repeatedly objected to the concentration of measurements within the opening ten seconds, we removed those ten seconds ENTIRELY and repeated the odd-even removal experiment using our independently measured frame displacements.
Frames 240-1488.
24.000 fps.
Zero fractional timing adjustment.
Zero outlier rejection.
Zero drift correction.
Zero cross-axis blending.
All 1,248 frame steps retained.
We evaluated every candidate starting offset.
Vertical |r| = 0.435752
FIRST out of 8,192
Horizontal |r| = 0.291073
FIRST out of 7,562
And would you care to guess which starting offset independently ranked FIRST on both axes?
Precisely the starting offset originally identified by Mick West.
We also investigated your accusation that West deleted inconvenient frames to manufacture his headline correlation coefficients.
We independently reproduced those calculations while retaining ALL 240 frames.
Vertical: r = 0.988559
Horizontal: r = 0.939515
Which, when rounded, are precisely the originally published 0.989 and 0.940.
Oops.
We’ve published our complete methodology, executable Python source code, numerical measurements, sensitivity analyses, limitations and even the experimental conditions under which the results deteriorate.
Everything is available for independent examination and reproduction.
Our complete technical response:
github.com/DrestinBlack/m…
I’ve also opened Issue #2 directly on your GitHub repository, containing our findings and six specific questions for you to address.
github.com/arwenevenstarm…
You proposed the experiment.
We performed it.
The waveform alignment survived.
Will you be responding to this one, Arwen, or simply marking it “Completed” as well?”
```

&nbsp;

### Technical Rebuttal to Alex Boge Claim C:

&nbsp;

GitHubIssue \#2 and Odd-Even / Nyquist Removal Claims

A third-party commenter (@alexboge) opened GitHub Issue \#2 (closed as out of scope) citing results from a separate repository (DrestinBlack) after running an odd-even (Nyquist) alternating-component removal test on frames 0-239 and frames 240-1,488, and reproducing r \= 0.988559 / 0.939515 on frames 0-239. None of these results alter the conclusions of my cleanroom audit of MickWest/MH370x-Camera-Shake (December 1, 2026 baseline, and December 13, 2026 changelog addendum):

1. Scope of the Audit My repository is a cleanroom forensic audit of MickWest/MH370x-Camera-Shake (December 1, 2026 baseline), plus an addendum documenting the changes Mick West made in his December 13, 2026 repository snapshot. Auditing third-party repositories or conducting open-ended Q\&A threads in GitHub Issues is outside the scope of this work.  
2. High Unexplained Variance Outside the Opening 10 Seconds (Frames 240-1,488) In the third-party test of frames 240-1,488 at 24.000 fps after removing the odd-even alternating component, the reported correlations are \|r\| \= 0.435752 (vertical) and \|r\| \= 0.291073 (horizontal). Squaring those correlation coefficients yields r-squared values of 0.190 and 0.085—meaning **81.0% to 91.5% of the frame-to-frame motion variance remains unexplained, even after discarding the entire second half of the 3,282-frame video** (frames 1,489-3,281). Ranking first out of roughly 8,000 candidate offsets due to a weak residual correlation does not explain the video's motion, and even West's own updated documentation (docs/RESPONSES.md, Entry 5\) confirms that plain whole-frame measurement fails to detect the pattern in frames 1,320-1,488.  
3. Why 0.989 / 0.940 Occurs Only With Scene-Locked Coordinates and Detrending Reproducing r \= 0.988559 and 0.939515 on frames 0-239 *relies on the repository's scene-locked coordinate method* (measure\_shake.py, which hardcodes 1280x720 pixel boxes locked to the airplane's wing and nose in the opening layout) combined with quadratic drift removal (flat) and fitted amplitude scaling. When measured across the whole frame without hardcoded coordinate boxes or drift subtraction, the correlation over **frames 0-239 is r \= \+0.7999 (vertical)** and **r \= \-0.7162 (horizontal), leaving 36% to 49% of the step variance unexplained**.  
4. Historical Formula Verification Is Not Video Provenance The third-party post cites external After Effects CS5.5 and CS6 text outputs uploaded between December 4 and December 6, 2026 (after my December 1 baseline). As Mick West's own December 13 CHANGES.md explicitly confirms, After Effects CC 12.2.1 (January 2014\) still has not been executed ("a run of CC 12.2.1 is still open"). More importantly, confirming that older After Effects builds evaluate the same legacy noise arithmetic does not establish video provenance: it cannot date a 2016/2019 YouTube re-encode (SHA-256: f11499cc30c23b6ab3cc3284bf601597c16f243e828b55d93a039fbecc07d251) to before June 2014 (as West's own repository documents, **UseBuggyWiggleMath** remained accessible in later versions), nor can it distinguish genuine physical footage from synthetic CGI.

&nbsp;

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

### 5\. Claim by MonkeeSage (x: @MonkeeSage) claim:

```
You claim Mick's wiggle() code is fake/altered but he specifies the exact binary files, their Adobe-signed checksums, the raw machine code dumps from the signed binary files, the translation from the dumped assembly to cpp and python, and the extracted tables from Adobe.
Can you point out which precise parts of these you think are fake or altered in the REVERSE_ENGINEERING.md document here?
Your document says the "entire 2014 wiggle() wrapper" was never run, but that's only true for CC 12.2.1. The actual function was run directly in CS6 and CS5.5, which have the same noise, and results matched.
It says Mick forced an assumption of unsigned conversion, but it's literally read from the code, and you bot even says it's there and calls it the "legacy noise table" instead of something Mick made up. It *was* the "standard wiggle()" at the time.
It says "old wiggle()" gave identical X and Y on Scale, but forum posts from 2013 show that is incorrect: https://creativecow.net/forums/thread/lock-scale-within-an-expression/
It says dropped frames, 24 fps and frame shifts were combined to reach 0.99/0.94, but that is wrong. Just correcting for slow drift on each wiggle gives 0.98/0.91.
Adobe didn't publish details on the bug, afaik, but that doesn't change what the code does.
You quote the machine code that shows the behavior.
https://github.com/arwenevenstarmh370x/MW-Repo-Audit-Camera-Shake/blob/main/MW_after_effects_wiggle_Reverse_Engineering_Deception.md#12-the-machine-code-and-python-implementation
addl writes the 32-bit register %ecx and that sets the upper half of the 64-bit register %rcx to zero.
cvtsi2sd converts all 64 bits of %rcx.
That's an unsigned 32-bit conversion... -1 turns itno the largest unsigned 32-bit integer (~4.2 billion). Doesn't happen at lookup, it happens when the table is built.
If you think the machine code disassembly is wrong, you can download the installer and disassemble BEE.dylib at 0xcf123 and show what it does instead.
Wow @WSAdvisor_ is quite insecure about their understanding of the code behind unsigned 32-bit int conversion in the wiggle() table construction. When I didn't take the red herring about whether Adobe ever announced the details of the bug and instead looked the code itself, they blocked me.
Of course, they first posted a confused reply about values at 10^9 (the code actually scales each gradient to length 1), and misunderstanding that wiggle() moves on the time axis and the other two are fixed (meaning they don't cancel and bias moves negative past the middle of a noise cell, which matches what Edelen saw)."
```

### 

### Technical Response to MonkeeSage (x: @MonkeeSage)

&nbsp;

Disassembly and CS5.5 / CS6 Arguments Have No Impact on my Independent Audit

This critic argued that because x86-64 addl zero-extends %ecx into %rcx before cvtsi2sd (producing an unsigned 32-bit integer conversion prior to unit-vector normalization) and because third-party readers ran verify\_wiggle.jsx in older CS5.5 and CS6 builds on December 4-6, 2026, my audit's critique of MickWest/MH370x-Camera-Shake is invalid. This mischaracterizes the audit and overlooks four core points already documented in my repository and confirmed in West's own December 13, 2026 changelog:

1. **No Claim of Forged Binary Checksums**&nbsp;  
   * My audit explicitly quotes the addl and cvtsi2sd instructions and explains unit-vector normalization (Section 1.2 of MW\_after\_effects\_wiggle\_Reverse\_Engineering\_Deception.md). The issue is not that Adobe's installer hashes were forged; it is that standard After Effects wiggle() stalled at r \= 0.57 / 0.70, and toggling the legacy uint32 conversion across 150,000+ search candidates flipped a weak mirror-image curve (-0.558 / \+0.672) into \+0.976 / \-0.912 by injecting a built-in 0.61 px 12 Hz odd-even Nyquist carrier step.  
2. **CC 12.2.1 (January 2014\) Remains Unexecuted and Unverified by Independent Humans As the critic concedes**, **After Effects CC 12.2.1 (the January 2014 release disassembled in the repository) has still never been executed** (West's December 13 CHANGES.md: "a run of CC 12.2.1 is still open"). The CS5.5 and CS6 text logs were submitted by third-party X users after my December 1 baseline, and West's own changelog explicitly notes: "We did not check the reader's version or system, and a file cannot show which program made it."  
3. **Even 0.98 / 0.91 Relies on Scene-Locked Coordinate Boxes, Drift Removal, and 10-Second Windowing Reproducing 0.98 / 0.91 on frames 0-239 still depends on measure\_shake.py's hardcoded 1280x720 wing/nose pixel boxes, quadratic drift subtraction (flat), fitted amplitudes, and selection across 150,000+ combinations in the opening 10 seconds**. Unfiltered whole-frame measurement drops to \+0.800 / \-0.716 in frames 0-239, collapses to \+0.157 / \-0.076 across the full 3,282-frame file, and leaves 74% to 93% of frame-to-frame motion variance unexplained even on frames 0-1,488 at 24 fps.  
4. **Legacy Math Does Not Date the Video or Prove Synthetic Origin**&nbsp;  
   * As West's own repository documents, UseBuggyWiggleMath remained accessible in After Effects debug settings through February 2021 (v17.6), neighboring property numbers fit nearly as well, and confirming an LCG/smoothstep formula neither dates a 2016/2019 YouTube re-encode (SHA-256: f11499cc30c23b6ab3cc3284bf601597c16f243e828b55d93a039fbecc07d251) nor distinguishes genuine physical footage from CGI.

&nbsp;