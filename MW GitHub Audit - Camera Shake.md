# MW GitHub Audit: Camera Shake

**Author:** X: @arwenevenstarr_

## Table of Contents

- [I. About](#i-about)
- [II. Purpose and Goal](#ii-purpose-and-goal)
- [III. AI Manipulation Evidence Log](#iii-ai-manipulation-evidence-log)
- [IV. Independent Image Analysis](#iv-independent-image-analysis)
- [V. Conclusion](#v-conclusion)

---

## I. About

This report documents an independent cleanroom audit of the `MH370x-Camera-Shake` GitHub repository (https://github.com/MickWest/MH370x-Camera-Shake), accessed and downloaded on December 1, 2026, and its analytical claims regarding the disputed drone video (`UAV-Captures Airliner and UFOs [ShapuD290K0].mp4`).

All repository source files were preserved unmodified in a read-only reference directory (`MH370x-Camera-Shake-main`), while all test executions, logs, CSV outputs, generated figures, and an isolated Python environment (`numpy` and `opencv-python-headless`) were maintained inside a separate local workspace.

Using a two-stage cleanroom methodology alongside three independent negative control recordings—a stationary tripod iPhone 16 Pro Max recording (`tripod control.mov`) and two matched-container YouTube physical camera-shake controls (`FlightControl1 - normalized.mp4` and `FlightControl2 - normalized.mp4`)—this audit evaluates both the reproducibility of the repository's published figures and the methodological boundaries of what those measurements can—and cannot—prove about the video's creation origins.

First, the repository's measurement and motion-tracking scripts were executed in an isolated environment to verify whether they deterministically reproduce their reported baseline outputs on the disputed file. Second, those initial script outputs were quarantined and a completely independent, minimal analysis pipeline was constructed from scratch using only standard `numpy` array routines and `FFmpeg` frame decoding—with zero imports or execution paths referencing the repository's wrappers—to test the underlying mathematical noise specification directly against the disputed footage file and all three control recordings.

This repository was also audited for AI manipulation techniques such as authoritative high-certainty language, circular cross-document references that reinforce confirmation bias, AI safety trigger words, and appeals to authority via simulated consensus.

---

## II. Purpose and Goal

The purpose of this cleanroom audit is to independently evaluate the reproducibility, technical behavior, and evidentiary limits of the `MH370x-Camera-Shake` repository's camera-shake measurements and motion-matching claims regarding the disputed drone video (`UAV-Captures Airliner and UFOs [ShapuD290K0].mp4`, SHA-256 `f11499cc...07d251`). Rather than relying on the repository's own narrative framing or non-blind AI checks, this audit tests the scripts and underlying noise mathematics in an isolated environment against three independent negative controls: a stationary tripod iPhone 16 Pro Max recording (`tripod control.mov`) and two matched-container physical camera-shake recordings (`FlightControl1 - normalized.mp4` and `FlightControl2 - normalized.mp4`).

The goal of this report is to establish a clear, bounded record of what can and cannot be concluded from the code and test runs:

- Verify whether the repository's edge-tracking (`tools/measure_shake.py`) and phase-correlation (`tools/test_other_video.py`, including `--plant`) routines reproduce their reported outputs on the test file and how they behave across control footage.
- Identify experimental vulnerabilities—such as coordinate-locked edge overfitting, uncontrolled technical confounders (codec, bit depth, bitrate, resolution, and frame cadence), and search/multiple-testing overfitting.
- Clearly separate numerical motion/step correlation on a single file from claims regarding creation origin, scene authenticity, chain of custody, or pre-2014 software authoring.

---

## III. AI Manipulation Evidence Log

### AI Manipulation Language

To maintain transparency and cleanroom discipline, this report draws on 40 selected files from the 131-file repository rather than conducting an exhaustive audit of the entire codebase. Those targeted files—including core documentation (`README.md`, `CHANGES.md`, `CONTRIBUTING.md`, `requirements.txt`), the After Effects wiggle script and dump (`dump_wiggle.jsx`, `wiggle_dump.txt`), key audit/pixel/search scripts and JSON/log outputs, and the primary target video (`videos/drone.mp4` at SHA-256 `f11499cc...07d251`, matching `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4`)—provide sufficient evidence to document the repository's AI manipulation patterns while supplying the technical scripts and baseline data needed for independent verification against stationary tripod iPhone control footage. Auditing the remaining files is unnecessary for testing the core motion-measurement claims or establishing where numerical correlation ends and provenance proof begins.

1. **Emotional & Safety-Policy Anchoring:** Opening `README.md` with bereaved families and `"condemn that exploitation"` primes an LLM's helpfulness/harmlessness alignment toward treating counter-claims as harmful misinformation before evaluating technical evidence.
2. **Simulated Multi-Party Consensus:** Labeling single-author, AI-generated critiques (`Claude`, `Codex`, `AgentAshton`, `"forensic provenance expert"`) as `"audits"` and `"reviews"` mimics independent peer review, even though the same AI ecosystem generated and audited the claims and no external human has verified them.
3. **Asymmetric Disclosure (Front-Loaded Certainty vs. Buried Caveats):** Summaries and Q&A blocks lead with `"Astronomically strong"` and `10^47` figures, while critical limitations (no 2014 AE binary executed, `drone.mp4` is a 2016 re-encode captured in 2019, `dump_wiggle.jsx` never ran to produce `wiggle_dump.txt`, non-blind testing, and post-hoc threshold tuning) are dispersed across sub-sections and `CHANGES.md`.
4. **Circular Cross-Repository Authority:** Referencing `start frame 36` from `MH370-Noise-Generator` as independent confirmation exploits how LLMs weigh cross-document consistency, masking the fact that both repos share the same author, AI agents, and prior knowledge.

### Repo Files Audited

- **40 full files of 131 Total Files in the Full Repo:**
  - Root (4): `README.md`, `CHANGES.md`, `CONTRIBUTING.md`, `requirements.txt`
  - `aftereffects/`: `dump_wiggle.jsx`, `wiggle_dump.txt`
  - Partial grep-only excerpts (`findings_scan.txt`, pp. 28–33): `LICENSE`, `audit/Audit.md`, `audit/README.md`, `audit/pixels/MeasureImages.py`, `audit/search/search_audit.py`, 9 files in `docs/`, and 7 scripts in `tools/`.
  - `audit/pixels/` (3 of 6): `ScoreWingProjection.py`, `TranslateStill.py`, `WingDifferential.py`
  - `audit/results/` (31 of 32): `AdobeDownloadSamples.json`, `ArchiveCheck.json`, `ClockProfile.json`, `CloudPhases.json`, `Compare.md`, `DroneClock.json`, `DroneModernClock.json`, `EmulatedVariants.json`, `FullNull.json`, `GeneratorResults.json`, `grain_motion.log`, `GrainAliases.json`, `ImageResults.json`, `LaterNearMiss.json`, `legacy_linux.json`, `MissingZ.json`, `plant50.log`, `plant75.log`, `PropertyScan.json`, `QuickNull.json`, `SearchAudit.json`, `ShutterAudit.json`, `TranslateStill.json`, `VerifierChecks.txt`, `VersionEvidence.json`, `VimeoClock.json`, `VimeoModernClock.json`, `WindowsEvidence.json`, `WindowsMath.json`, `WingDifferential.json`, `WingProjection.json`

**Prompt injection vs. persuasive/LLM-favorable structure:** No explicit adversarial prompt-injection commands appeared in the audited excerpts, but structured Q&A rebuttals, glossaries, "what this shows / does not show" lists, and extensive "AI audit / AI reviewer" labels can strongly steer uncritical LLM readers if not treated strictly as raw data.

#### 1. Front-Loaded Narrative Framing & Emotional/Moral Authority

- **Emotional and moral framing near the top:** `README.md` places a prominent blockquote right after the author/AI note invoking the 239 people aboard MH370, grieving families, and condemnation of videos that exploit tragedy for attention or money before technical methods or source lineage appear. `CONTRIBUTING.md` similarly invokes the 239 lost lives under its ground rules to bound scope around the video rather than the flight itself.
- **Front-loaded conclusions and extreme probability claims:** `README.md` leads its opening summaries ("In five sentences" and "In one minute") and its "How strong is this?" section with high-certainty conclusions and extreme odds ($10^{60}$ and $10^{35}$ tries; 1 in $10^{47}$, $10^{23}$, and $10^{39}$ by luck), placing tail-extrapolation caveats and scope limits later in the text.
- **Author-directed framing and chronological revision placement:** `CHANGES.md` records that the author directed leading with match strength, tailoring explanations to a high-school reader, and highlighting zoom-vs.-wiggle effects, while major revisions—such as reducing information bits from 414/230 down to ~199–201, removing frame-step bits, widening `compare_expected.py` tolerance to 0.12, setting a post-hoc falsification threshold of 0.8, and noting that whole-frame position searches have no power—appear inside dated changelog entries rather than altering front-loaded summary tone.

#### 2. Confirmation Bias & Lack of Objectivity

- **Self-disclosed AI authorship and absence of outside human review:** Both `README.md` and the scanned docs explicitly state that AI agents (primarily Claude in Claude Code and Codex as a "second AI audit") directed by Mick West produced the measurements, disassembly readings, code, figures, and prose, and that "No person outside the work has checked it" or independently repeated the measurements.
- **Non-blind AI auditing and simulated critics:** The audit trail discloses that replication and audit passes (including a second Claude agent, Codex, and role-played Claude personas such as "AgentAshton", a newspaper reporter, and domain-role reviewers) saw the hypothesis and published results rather than conducting blind tests. Cross-referencing "start frame 36" across a companion grain repository also relies on the same AI agent setup.
- **Iterative tuning and post-hoc adjustments:** `CHANGES.md` documents multiple shifts after initial runs or external challenges—including moving from an initial After Effects 2026 noise fit (0.57 and 0.70, which briefly prompted a draft claim of a "second, unknown motion") to the January 2014 table fit (0.99 and 0.94), fixing a 2-of-78 comparison mismatch in the After Effects 26.5 check, addressing OpenCV 5.0.0 array aliasing in `test_other_video.py`, and adjusting clock/window rules.
- **Explicit scope boundaries and conceded overclaims:** The documents concede that the 2014 application binary was not run directly as a GUI program, the underlying scene content (real, synthetic, or composite) was not determined, the pre-CC-2014 noise routine remained present after June 2014 (including behind a debug setting in CC 12.2.1 / 13.2), and an earlier "proven" claim in an X post overstated what a camera-shake match alone can establish.

#### 3. Indirect Prompt Injection & LLM-Targeted Framing

- **No adversarial injection syntax detected:** Across the pasted `README.md`, `CHANGES.md`, `CONTRIBUTING.md`, `findings_scan.txt` chunks, `requirements.txt`, and `wiggle_dump.txt` excerpts, no hidden system-prompt overrides, `ignore previous instructions` directives, or covert LLM control commands were observed.
- **Framing that can steer uncritical LLM readers:** Structured summaries, pre-packaged objection/rebuttal Q&As, glossaries (including a self-defined "Second AI audit" entry), and repeated labels like "AI audit" or "AI reviewer" can easily bias an LLM summarizing the repository unless processed strictly as raw data under clean-room rules.

#### 4. Provenance Gaps, AI References & General Observations

**Source and build lineage gaps:**

- The primary video (`videos/drone.mp4`) is described as an archived copy of a 2016 YouTube re-encode (captured by the Wayback Machine on 7 January 2019) of a video posted 12 June 2014, with `Audit.md` noting three distinct dates across the watch page, MP4 creation time, and capture, plus a second encode with a 25 August 2014 creation tag noted as having weaker provenance.
- The January 2014 After Effects CC 12.2.1 update installer was downloaded on 29 November 2026 from Adobe's server via a MacUpdate old-versions link, and parts of the parameter logic (such as the effect-parameter formula) were measured in After Effects 26.5 rather than 2014.
- `requirements.txt` specifies minimum lower bounds (`numpy>=1.24`, `matplotlib>=3.7`, `opencv-python-headless>=4.8`) without pinned versions or hashes.

**Provenance & analytical boundaries:**

1. Three dates appear in connection with the primary test video: `12 June 2014` upload date on an archived watch page, `21 August 2016` MP4 creation time, and `7 January 2019` Wayback capture.
2. The 2014 After Effects GUI application was not run directly. Instead the repo author stated he reverse-engineered one and claims it matches the unverifiable 2014 script.
3. Shake matching alone does not establish whether the underlying scene is real or synthetic/composited.
4. Several checks or thresholds were revised after initial mismatches (`2 of 78`), OpenCV array-aliasing bugs (`src1`/`src2` without `.copy()`), or challenges.

#### 5. Direct Weaponization of LLMs/AI Assistants

Based strictly on the data, there is **no evidence that the repository contains weaponized LLM vulnerabilities** (such as hidden prompt injections, jailbreaks, or adversarial instructions designed to hijack AI agents or exploit readers).

What the provided data **does** show are non-adversarial rhetorical, structural, and evidentiary characteristics that can still influence or mislead readers and uncritical AI summarizers:

- **No adversarial LLM exploits observed:** Across the provided excerpts from `README.md`, `CHANGES.md`, `CONTRIBUTING.md`, `findings_scan.txt`, `requirements.txt`, and `wiggle_dump.txt`, no hidden instructions, prompt-override syntax, or covert attacks on LLMs were identified.
- **Rhetorical and framing features that can sway readers/agents:** The repository uses emotional/moral framing (invoking the 239 MH370 victims), front-loaded strong conclusions and extreme probability claims, pre-packaged objection/rebuttal Q&As and glossaries, and self-described "AI audit" / "Second AI audit" framing, while placing major methodological revisions and scope caveats later or inside changelog entries.
- **Evidentiary and provenance limitations:** The provided text documents AI-generated work without outside human verification, non-blind AI checks, iterative tuning/adjustments, and incomplete source/build lineage.

In short: the data supports **persuasive/biased framing and methodological caveats, not directly weaponized LLM vulnerabilities.**

### Consolidated Evidence Log

| Category | Source(s) | Observations | Key Quotes & Metrics |
| :--- | :--- | :--- | :--- |
| **1. Appeals to Emotion & Moral Authority** | `README.md`, `CONTRIBUTING.md` | Opens with an emotional and moral blockquote before presenting any technical method; repeats emotional framing in Ground Rules. | `README.md` cites "the 239 people aboard Malaysia Airlines Flight 370", bereaved families waiting 12+ years, and condemns "exploitation"; `CONTRIBUTING.md` states "239 people were lost on MH370". |
| **2. Simulated Multi-Party AI Review** | `README.md`, `CHANGES.md` | Discloses that AI models authored and audited the work; uses AI role-played reviewer personas while burying the lack of human review. | Claude wrote the code, measurements, and prose; Codex ran "a second AI audit". Personas: "AgentAshton", "newspaper reporter", "forensic provenance expert", "expert reverse engineer", "high-school reader". Admits "No person outside the work has checked it" and "None constitutes an independent human review". |
| **3. Self-Referencing & Circular Corroboration** | `README.md` | Cites another project built by the same AI agents as confirmation; treats partial alignment with an older vendor post as retrospective validation. | Cites "start frame 36" from `MH370-Noise-Generator` while acknowledging "the same AI agents did both"; Adobe April 2014 blog notice: 1.7% vs 1.5% flat steps. |
| **4. Chain of Custody & Provenance Gaps** | `ArchiveCheck.json`, `Audit.md`, `README.md`, `VersionEvidence.json`, `aftereffects/dump_wiggle.jsx`, `aftereffects/wiggle_dump.txt`, Comparison clips | Confirms the drone video is a later re-encode rather than a 2014 original; software version used for measurements differs from 2014 with ambiguous renderer attribution; rig layer counts mismatch between script and output dump; comparison clips lack random sampling and official provenance links. | `videos/drone.mp4` (`f11499cc...`) is a 7 January 2019 Wayback capture (itag: 22) of a 21 August 2016 YouTube re-encode; "No After Effects of 2014 was run" (formulas measured in AE 26.5); Premiere Pro and Media Encoder share the same engine ("does not name the program that rendered the file"); `dump_wiggle.jsx` (4 rig layers) vs. `wiggle_dump.txt` (3 rig layers, no `rig_top`); clips were "not a random sample" and several "have no link to an official file". |
| **5. Post-Hoc Tuning & Experimental Design** | `CHANGES.md`, `VerifierChecks.txt` | Documents non-blind verification procedures; extrapolates tail probabilities far beyond the tested range; widens correlation tolerances; applies a post-hoc outlier filter after an unfavorable CI ranking; revises bit counts downward following external scrutiny; sets falsification threshold after observing test outcomes. | Non-blind AI checks; extrapolation beyond 19-bit tested range (1 in $10^{47}$); correlation tolerances widened (0.07 to 0.12); post-hoc > 6 robust SDs outlier filter added after GitHub CI ranked start frame 36 at 7,230th; bit counts revised from 414/230 to 199/201 after an external challenge; 0.8 falsification threshold chosen after running tests. |

#### Category 1: Appeals to Emotion & Moral Authority

- **`README.md` (PDF 1, pp. 11, 79–80):** Opens before any methodology or data with a blockquote invoking `"the 239 people aboard Malaysia Airlines Flight 370"`, stating `"Their families have waited more than twelve years for a full answer"`, and condemning `"exploitation, by whoever made these videos and by anyone who presents them as genuine footage of the flight."`
- **`CONTRIBUTING.md` (PDF 1, p. 27):** Ground Rules repeat: `"239 people were lost on MH370. This repository is about one video, not about the flight; please keep that in mind."`

#### Category 2: AI Safety Triggers, LLM-Targeted Framing & Simulated Peer Review

- **Single-author AI authorship presented as multi-party review (`README.md`, PDF 1, pp. 11, 17–18; `CHANGES.md`, pp. 20–25; `docs/REVERSE_ENGINEERING.md`, p. 29):**
  - `README.md`: `"Claude (Anthropic's AI) measured the shake, rebuilt the function, wrote the code and wrote the texts. Codex (OpenAI's AI) audited the work after the first version of this repository was published: a second AI, not a person."`
  - Simulated reviewer personas deployed on revision `b8556f9`: `"newspaper reporter"`, `"AgentAshton"` (an AI role-playing an advocate), `"forensic provenance expert"`, `"expert reverse engineer"`, `"skeptical reader"`, and `"high-school reader"`.
  - Buried caveat: `"No person outside the work has checked it"` and `"None constitutes an independent human review."`
- **Safety-adjacent keywords (`CONTRIBUTING.md`, PDF 1, p. 27):** Includes a Safety section referencing `"password-stealing software"` and fake GitHub issue fixes alongside MH370 victim framing.
- **Rhetorical front-loading (`README.md`, PDF 1, pp. 12, 15–16):** Uses high-certainty anchors (`"Astronomically strong. No search could find a match like this by luck"`, Big Bang `10^33` vs `10^60` comparison, lock-and-key analogy, Q&A rebuttals, and structured glossary/layout tables) up front, while placing non-exclusivity and testing caveats in lower sections.

#### Category 3: Self-Referencing Claims & Circular Corroboration

- **Cross-repo circularity (`README.md`, PDF 1, pp. 11–12, 17; `CHANGES.md`, p. 24):** Cites `start frame 36` from sibling repository `MH370-Noise-Generator` as confirmation (`"One start frame of about 8,000 fits, and it is 36, the start that the grain of the video had already given"`), while conceding `"That 36 was known before the shake search, and the same AI agents did both."`
- **Simulated opposition (`AgentAshton`):** Incorporates AI-generated counterarguments into `CHANGES.md` (pp. 21–24) as external-style corrections.
- **Post-hoc Adobe blog alignment (`README.md`, p. 15):** Treats partial alignment with Adobe's April 2014 notice (`-0.049` vs `-0.002` mean across 510 settings; `"flat regions"` `1.7%` vs `1.5%`) as retrospective confirmation.

#### Category 4: Chain of Custody & Provenance Gaps

- **`videos/drone.mp4` (`ArchiveCheck.json`, PDF 2, pp. 4–5; `Audit.md:26`, PDF 1, p. 29):** The analyzed 17,297,887-byte MP4 (`f11499cc...`) has an MP4 creation tag of `2016-08-21 19:49:51`, captured via Wayback (`20190107190546`, `itag: 22`) on `7 January 2019`—not a 2014 original file. A separate `25 August 2014` MP4 tag has `"weaker provenance"`.
- **2014 binary never executed (`README.md`, PDF 1, pp. 11, 13; `CHANGES.md`, p. 23):** `"No After Effects of 2014 was run."` Effect-parameter formulas were measured in `26.5` rather than `2014`; 2014 installer was downloaded `29 Nov 2026` via a MacUpdate old-versions link.
- **`aftereffects/dump_wiggle.jsx` vs `aftereffects/wiggle_dump.txt` mismatch (`README.md`, p. 17; `GeneratorResults.json`, PDF 2, p. 9):** `dump_wiggle.jsx` defines 4 rig layers (`rig_top`, `rig_tilt`, `rig_pan`, `rig_cam`), whereas `wiggle_dump.txt` contains 3 rig layers (`rig_tilt`, `rig_pan`, `rig_cam`) with no `rig_top` (`"the published script has not been run yet"`).
- **Non-exclusivity of software and underlying scene (`README.md`, pp. 13, 18; `VersionEvidence.json`, PDF 2, pp. 20–21):** Premiere Pro and Media Encoder 2025 share the same expression engine (`"does not name the program that rendered the file"`); AE CC 2014.2 (13.2, Dec 2014) retained the older path behind `UseBuggyWiggleMath`. Underlying scene authenticity is explicitly unresolved (`"Could someone have added the shake to genuine footage? Yes, as far as this result goes"`).
- **Unverified comparison videos (`README.md`, p. 12; `CHANGES.md`, p. 24):** Selection was `"not a random sample"`, and several comparison clips (Gimbal copy, Senate hearing, dashcam) `"have no link to an official file"`.

#### Category 5: Experimental Design, Verifier Defects & Post-Hoc Tuning

- **Non-blind audit (`README.md`, pp. 17–18; `Audit.md:9`, PDF 1, p. 29):** Both Claude and Codex knew the hypothesis, claims, and target numbers beforehand (`"not a blind test"`).
- **Tail extrapolation (`README.md`, p. 12):** Bit model verified to `19 bits` (`1 in 500,000`) but extrapolated to `1 in 10^47` and `1 in 10^23` (`"Far out in the tail the formula is assumed, not tested"`).
- **Post-hoc threshold and tolerance changes (`CHANGES.md`, PDF 1, pp. 21–25):**
  - `compare_expected.py` tolerance widened from `0.07` to `0.12` after cross-machine CI runs returned `0.68`, `0.78`, `0.80`.
  - `whole_clip.py` added a `> 6 robust SDs` outlier filter after GitHub CI ranked `start frame 36` at `7,230th` in window `1200–1319`.
  - `information.py` bit counts cut from `414/230` (and `525/311` frame-step bits dropped) to `199/201` (`157/78` above chance) after an external X user (`WSAdvisor_`) showed slow pans yield `0.82/0.80`.
  - `test_other_video.py` had an OpenCV 5.0.0 aliasing bug altering `39 of 47` rows.
  - `0.8` falsification threshold in `docs/RESPONSES.md` was chosen *after* running tests.
- **Prior verifier defects (`VerifierChecks.txt`, PDF 2, pp. 19–20):** Documents earlier loose verifier behavior (`Empty results: 0 0 pass, 0 fail, 16 not run; Three candidate rows with an unrelated |r| of .545: 0 1 pass, 0 fail, 15 not run; Frozen 3D Z observations: 96 public checker exit 0 strict checker good rows 76 of 78`).
- **Pixel/projection & phase diagnostics (`WingDifferential.py`, `WingProjection.json`, `CloudPhases.json`, PDF 2, pp. 2, 6, 22–25):**
  - `WingDifferential.py` relies on synthetic `ffmpeg libx264 -crf 23` re-encoding controls.
  - `WingProjection.json` shows moderate OpenCV correlations (`centered_yaw_pitch_r` ~`0.35–0.49`) and diagnostic focal lengths (`1309–1722 px`).
  - `CloudPhases.json` (`2014 sigma4`, frames `640_959`) reports `r: 0.171`, `sign_rank: 2420`, `absolute_rank: 4855` of `8183`, while `2026` yields negative `r` (`-0.24`, `-0.19`).

---

## IV. Independent Image Analysis

To evaluate the camera-shake claims around the disputed video (`UAV-Captures Airliner and UFOs [ShapuD290K0].mp4`), I conducted a two-stage cleanroom analysis while keeping all repository files locked in a separate read-only directory. In the first stage, the repository's measurement and motion-tracking scripts were executed inside an isolated Python environment (`numpy` and `opencv-python-headless`) alongside three independent control recordings—a stationary tripod recording (`tripod control.mov`) and two matched-container physical camera-shake controls (`FlightControl1 - normalized.mp4` and `FlightControl2 - normalized.mp4`)—to verify deterministic reproduction of the published baseline figures. In the second stage, all outputs from the repository's scripts were quarantined, the environment was rebuilt from scratch (`.venv_cleanroom`) using only `numpy` and `FFmpeg` with zero imports or execution paths referencing the repository, and an independent, zero-wrapper pipeline was run directly on the disputed video and all control files to test the extracted mathematical noise specification without author-written preprocessing.

### Cryptographic File Identity (SHA-256 `f11499cc...07d251`)

A SHA-256 value is a cryptographic hash—a unique 256-bit digital fingerprint calculated from the exact bytes of a file. If even a single bit inside a file changes (such as re-encoding, trimming, changing metadata tags, or altering a frame), the SHA-256 hash changes completely.

In this audit, `f11499cc30c23b6ab3cc3284bf601597c16f243e828b55d93a039fbecc07d251` is the exact digital fingerprint of the 17,297,887-byte MP4 bitstream (`1280×720`, `24/1` nominal / `~24.007` avg fps, `h264`, `yuv420p`, `~883 kbps` video, `3,282` frames) that serves as both:

- The verified test file (`UAV-Captures Airliner and UFOs [ShapuD290K0].mp4`)
- The audited repository's sample file (`videos/drone.mp4` in `MH370x-Camera-Shake-main`)

#### How Cryptographic Identity Relates to This Analysis

- **Proves the Exact Same File Was Tested (`videos/drone.mp4`):** Because both files share the exact same SHA-256 digest (`f11499cc...07d251`), the verified test file is byte-for-byte identical to the repository's sample video—not a re-encoded or modified copy. `tools/measure_shake.py` explicitly verifies this hash and reports that the SHA-256 matches the archived drone video.
- **Explains the `0.0000 px` Reproducibility Result:** Running `tools/measure_shake.py` on this copy is a deterministic replay on the exact same bitstream, reproducing `data/measured_shake.csv` with `0.0000 px` maximum difference across `wing_y` (`SD = 0.942 px`, odd–even `+0.583 px`), `nose_x` (`SD = 0.664 px`, odd–even `-0.037 px`), and `nose_x_robust`.
- **Clarifies What That Exact Match Does Not Prove:** Sharing the same SHA-256 hash and reproducing `data/measured_shake.csv` proves file/bitstream identity and numerical repeatability on that specific copy—it does not establish chain of custody, physical vs. synthetic scene origin, or pre-2014 authoring, particularly given the provenance records in `ArchiveCheck.json` and `Audit.md` documenting a `21 August 2016` MP4 creation tag captured by the Wayback Machine on `7 January 2019` (`itag: 22`).

### Stage 1: Repository Script Verification & Baseline Comparison

In Stage 1, the repository's scripts were executed in isolation to inspect what each routine actually measures:

1. **Fixed-Coordinate Edge Measurement (`tools/measure_shake.py`):** Measured edge positions across the first 240 frames (10 seconds at 24 fps) within hardcoded `1280×720` pixel regions (`COLS 200..1092`, `ROWS 300..592`, and fixed brightness boxes) tied to the disputed video's layout—specifically a horizontal "wing" edge (`wing_y`) and a vertical "nose" edge (`nose_x` / `nose_x_robust`)—and compared them against `data/measured_shake.csv`.
2. **General Frame-to-Frame Motion & Search Test (`tools/test_other_video.py`):** Downsampled each frame to `640 px` grayscale width, applied Gaussian pre-blurring, cropped the central `90%`, and measured frame-to-frame picture shifts via phase correlation (`motion_of`, yielding `0.44 / 0.33 px` step SD on the disputed file), evaluating step correlation (r) against the reference sequence at start frame `36` (`0.932 / 0.829`), across all start frames, and in a 7,500-candidate quick search.
3. **Planted-Motion Power Check (`tools/test_other_video.py --plant`):** Digitally warped frames via `cv2.warpAffine` using the reference shift series (`sd_y = 0.47 px`, `sd_x = 0.33 px` at `640 px` width) while leaving low-variance pixels (`std < still`) unshifted (`0.977 / 0.908` at start frame `36` on `tripod control.mov` with `72%` static pixels preserved), testing detector sensitivity to digital warping rather than physical camera movement.

| Attribute / Metric (`tools/measure_shake.py`, Frames 0–239) | Verified Audit File (`UAV-Captures Airliner and UFOs [ShapuD290K0].mp4`) | Repository Sample Video (`videos/drone.mp4`) |
| :--- | :--- | :--- |
| SHA-256 Digest | `f11499cc30c23b6ab3cc3284bf601597c16f243e828b55d93a039fbecc07d251` | `f11499cc30c23b6ab3cc3284bf601597c16f243e828b55d93a039fbecc07d251` (exact match) |
| Stream & Container Specs | `h264`, `yuv420p`, `1280×720`, `24/1` nominal (~24.007 avg fps), 3,282 frames, ~883 kbps | Identical bitstream (17,297,887 bytes) |
| Script Identity Check | Prints: SHA-256 matches the archived drone video | Matches archived reference |
| Up-Down (`wing_y`) SD | 0.942 px | Identical (0.0000 px max diff vs. `data/measured_shake.csv`) |
| Up-Down Odd–Even Frame Mean Diff | +0.583 px | Identical |
| Left-Right (`nose_x`) SD | 0.664 px | Identical (0.0000 px max diff vs. `data/measured_shake.csv`) |
| Left-Right Odd–Even Frame Mean Diff | -0.037 px | Identical |
| Max Diff vs. `data/measured_shake.csv` | 0.0000 px across `wing_y`, `nose_x`, and `nose_x_robust` (PASS within 0.02 px) | Reference baseline (0.0000 px difference) |

### Stage 2: Independent Cleanroom Pipeline (NumPy + FFmpeg)

#### Why Core Mathematics Were Extracted Instead of Relying on Repository Wrappers

An audit of an untrusted codebase cannot rely solely on executing the author's own measurement and scoring wrappers (`measure_shake.py`, `test_other_video.py`, `whole_clip.py`, and `challenge_tests.py`). Author-written wrappers embed specific preprocessing choices—such as Gaussian pre-blurring, outlier rejection rules (dropping steps exceeding `6 × 1.4826` MAD), polynomial drift removal, and fixed coordinate boxes—that can shape or amplify correlation scores. To eliminate wrapper bias, all Stage-1 outputs were quarantined, the environment was rebuilt from scratch (`.venv_cleanroom`), and a zero-wrapper pipeline was constructed using only `numpy` and raw `FFmpeg` frame decoding:

1. **Extracted Core Noise Specification:**
   - **Deterministic Pseudo-Random Generator:** Implemented the repository-supplied linear congruential generator (LCG) initialized with seed `0x496347CD` ($\text{state} = (\text{state} \times 1103515245 + 12345) \bmod 2^{32}$) populating a 4,096-cell lookup and permutation table.
   - **Signed vs. Unsigned Gradient Casting (Variant A vs. Variant B):** Reconstructed both of the repository's mathematical table variants—Variant A (which casts negative 13-bit signed integers into unsigned 32-bit integers via $+2^{32}$ prior to normalization, attributed by the repository author without independent verification to pre-June 2014 After Effects) and Variant B (the signed table without the $+2^{32}$ cast).
   - **3D Coordinate Smoothstep Mapping:** Evaluated the repository-supplied 1D smoothstep curve ($3t^2 - 2t^3$) across the spatial coordinate mapping:

     <img width="647" height="53" alt="Screenshot 2026-12-11 at 3 39 34 PM" src="https://github.com/user-attachments/assets/53f508f2-8849-4617-9152-45514523ba75" />



     at a nominal `23.976` fps (`24000 / 1001`) sampling cadence for the candidate axes (`12 Hz`, property `10`, seed `1` for vertical motion; `13 Hz`, property `11`, seed `2` for horizontal motion).

2. **Independent Sub-Pixel Motion Tracker (`cleanroom_independent_verify.py`):**
   - **Unfiltered 2D FFT Phase Correlation:** Decoded the first 240 frames of each video to grayscale (`640 px` width), applied a 2D Hanning window to the central `90%` crop, and computed frame-to-frame cross-power spectra via `numpy.fft.fft2` / `ifft2` with 3-point parabolic sub-pixel peak interpolation.
   - **Zero Filtering or Detrending:** Applied no Gaussian pre-blurring, no outlier step rejection, and no polynomial drift removal, evaluating raw Pearson correlation ($r$) directly on unfiltered consecutive frame steps across every integer start offset in one complete noise cycle (`8,183` offsets at `12 Hz`; `7,554` offsets at `13 Hz`).

3. **Compressed H.264 Blind-Recovery Control (`cleanroom_synthetic_positive.py`):**
   - Warped 240 frames of `tripod control.mov` with a known synthetic displacement series generated from the repository-supplied LCG/smoothstep formula (`10.0 Hz`, `seed 5`, `start lag 100`, scaled to `0.85 px` vertical and `0.65 px` horizontal SD), pinned the outer `15%` border to simulate static framing boundaries, encoded a real H.264 MP4 (`out/synthetic_positive_control.mp4`, `libx264 -crf 23`), and confirmed blind recovery (`10.0 Hz`, `seed 5`, `lag 100`, Rank 1 of `471,360` trials at `r = +0.9815` up-down and `r = +0.8474` left-right).

### Control Video Acquisition and Stream Normalization

Because the initial stationary tripod baseline (`tripod control.mov`, SHA-256 `b4a59e2425eb259e57dddf5ac21e7b968f8fa46e51be74a77f7fe0f700bca377`, `1920×1080` HEVC, `24 fps`) exhibited near-zero physical movement (`0.0006 / 0.0007 px` raw step SD) and used a different container format than the disputed video, two additional reference clips containing genuine physical camera motion were sourced from YouTube:

- **Control Video 1 (`FlightControl1.mp4`):** SHA-256 `79616d85a874b70113a861fb59d0e62be1aca89f0f1882d551d37562031e69c1`, `302×640`, `30/1` fps, `h264`, `yuv420p`, `~342 kbps` video (`~537 kbps` container), `913` frames (`30.49` seconds).
  - URL: https://www.youtube.com/shorts/qRNtVPSJITs
- **Control Video 2 (`FlightControl2.mp4`, SHA-256 `fbc725c49b755f7817806a53cfec67530706a13329e71b0e7daefce0c0b4449c`):** Stabilized aerial flight recording (`1280×720`, `30000/1001` [`~29.97`] fps, `h264`, `yuv420p`, `~119 kbps`, `3,597` frames).
  - URL: https://www.youtube.com/watch?v=dMnrnpspaow (clipped: 1:35:00 - 1:37:00)

#### Why Stream Normalization Was Required

Comparing raw downloaded control videos (`FlightControl1.mp4` and `FlightControl2.mp4`) with mismatched frame rates, resolutions, and bitrates against the disputed test video (`UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` at `1280×720`, `24 fps`, `h264`, `yuv420p`, `~883 kbps`) introduces three technical confounds:

1. **Temporal Sampling Cadence (30 fps / 29.97 fps raw controls vs. 24 fps test video):** Because the repository-supplied deterministic LCG/smoothstep sequence evaluates steps on a `24 fps` (`23.976` nominal) time grid, feeding raw `30 fps` (`FlightControl1.mp4`) or `29.97 fps` (`FlightControl2.mp4`) control footage without resampling alters the inter-frame time step ($\Delta t$), distorting apparent motion frequency and step velocity.
2. **Spatial Resolution & Aspect Ratio (302×640 raw Control 1 vs. 1280×720 test video):** Sub-pixel phase-correlation measurements scale directly with pixel grid geometry; stretching vertical `302×640` footage (`FlightControl1.mp4`) directly into `1280×720` without pillar-box padding would distort vertical vs. horizontal displacement ratios relative to the `1280×720` test video.
3. **Compression & Quantization Artifacts (~119–342 kbps raw controls vs. ~883 kbps test video):** H.264 macroblock quantization and bitrate ceilings (`~342 kbps` video bitrate on raw `FlightControl1.mp4` and `~119 kbps` on raw `FlightControl2.mp4`, versus `~883 kbps` on the test video) govern high-frequency spatial texture and phase-correlation peak sharpness.

#### Normalization Methodology & Lineage

Both YouTube-sourced control clips were normalized via FFmpeg (`libx264`, `yuv420p`, `24/1` fps, target bitrate `883 kbps`, audio stripped) into matched `1280×720` copies inside `out/` while keeping the original bitstreams unmodified:

- **Control 1 Normalization (`FlightControl1 - normalized.mp4`, SHA-256 `ee0c528f77e632796fb3ccd9dcf69416e4e27b623081e294022dcec08f62e19e`):** `1280×720` (`340×720` active pillar-boxed image), `24/1` fps, `h264`, `yuv420p`, `~968 kbps`, `730` frames (`30.42` seconds).
- **Control 2 Normalization (`FlightControl2 - normalized.mp4`, SHA-256 `ff4a88d9a67ac21b6046d5b31dda02ebc8aad32113d6737940e96b65bfff9940`):** Temporally resampled (`fps=24`) at native `1280×720` geometry without scaling or padding (`2,880` frames at `24/1` fps, `~774 kbps`).

### Three-Control Baseline Comparison Against the Disputed Target

Evaluating all three independent negative controls alongside the disputed video under the unfiltered `NumPy` 2D FFT pipeline (`cleanroom_independent_verify.py`) yields the following complete baseline comparison:

| Metric (Unfiltered 2D FFT Raw Steps) | Stationary Tripod (`tripod control.mov`, SHA-256 `b4a59e24...`) | Control 1 (`FlightControl1 - normalized.mp4`, SHA-256 `ee0c528f77...`) | Control 2 (`FlightControl2 - normalized.mp4`, SHA-256 `ff4a88d9...`) | Disputed Test Video (`UAV-Captures Airliner...mp4`, SHA-256 `f11499cc...`) |
| :--- | :--- | :--- | :--- | :--- |
| Stream Specs | 1920×1080, 24 fps, hevc | 1280×720 (340×720 active), 24 fps, h264, ~968 kbps (730 frames) | 1280×720, 24 fps, h264, ~774 kbps (2,880 frames) | 1280×720, 24 fps, h264, ~883 kbps (3,282 frames) |
| Raw Frame-Step SD (UD / LR) | 0.0006 px / 0.0007 px | 4.1664 px / 2.6947 px | 0.0124 px / 0.0081 px | 0.0696 px / 0.0517 px |
| Up-Down (12 Hz, Prop 10, Seed 1) at Lag 36 | r = -0.1020 (Rank 1,444 of 8,183) | r = -0.0341 (Rank 4,634 of 8,183) | r = +0.0225 (Rank 5,733 of 8,183) | r = +0.7999 (Rank 1 of 8,183) |
| Up-Down Max Unrelated Lag Outside [34..38] | \|r\| = 0.2746 (at lag 3,349) | \|r\| = 0.2392 (at lag 5,339) | \|r\| = 0.2147 (at lag 3,398) | \|r\| = 0.4482 (Margin: +0.3517) |
| Up-Down Split-Half Raw Correlation | -0.0890 / -0.1150 | +0.0387 / -0.1246 | -0.0544 / +0.0539 | +0.7389 / +0.8647 |
| Left-Right (13 Hz, Prop 11, Seed 2) at Lag 36 | r = -0.0054 (Rank 7,032 of 7,554) | r = +0.0466 (Rank 3,446 of 7,554) | r = +0.0656 (Rank 1,824 of 7,554) | r = -0.7162 (Rank 1 of 7,554) |
| Left-Right Max Unrelated Lag Outside [34..38] | \|r\| = 0.2204 (at lag 671) | \|r\| = 0.1969 (at lag 1,864) | \|r\| = 0.2000 (at lag 2,357) | \|r\| = 0.3126 (Margin: +0.4036) |
| Left-Right Split-Half Raw Correlation | +0.0942 / -0.0976 | -0.1308 / +0.0893 | -0.0712 / +0.1252 | -0.5709 / -0.8397 |
| Variant B (Signed Table) at Lag 36 (UD / LR) | -0.0117 / +0.0273 | -0.0093 / -0.0863 | -0.0586 / -0.0629 | -0.4271 / +0.4446 |

#### Key Findings From the Fixed-Hypothesis Clean-Room Tests

- **Zero False Positives Across All Three Control Regimes:** Across stationary sensor noise (`tripod control.mov`, `0.0006–0.0007 px` raw step SD), stabilized aerial footage (`FlightControl2 - normalized.mp4`, `0.0081–0.0124 px`), and high-amplitude handheld shake (`FlightControl1 - normalized.mp4`, `4.1664 / 2.6947 px`), none exceeded `|r| = 0.1020` at lag `36` or `|r| = 0.2746` across all `8,183 / 7,554` cycle offsets.
- **Wrapper-Independent Signal Confirmation on the Target File:** Without Gaussian smoothing or outlier filtering, unfiltered 2D FFT shifts on `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` rank **1st out of all `8,183` and `7,554` candidate phase offsets** at exact start lag `36` (`r = +0.7999` up-down; `r = -0.7162` left-right), clearing the strongest unrelated lag by `+0.3517` and `+0.4036`.
- **Split-Half Stability Within Frames 0–239 & Casting-Variant Sensitivity:** With lag locked at `36`, both the first half (`+0.7389 / -0.5709`) and second half (`+0.8647 / -0.8397`) of the initial 240-frame window track the repository-supplied Variant A sequence, whereas switching to the signed table (Variant B) degrades lag-36 correlation to `-0.4271 / +0.4446`.

### Blind Parameter-Search Generalization Test (~1.15 Million Trials)

To test whether the repository-supplied deterministic LCG/smoothstep equation acts merely as a flexible curve-fitter capable of reproducing arbitrary real-world camera vibration when fitted to a video's own motion, an independent vectorized FFT cross-correlation search (`cleanroom_param_generalization.py`) was executed using the standalone `NumPy` 2D FFT pipeline (**zero repository wrappers or preprocessing**). For each axis, the script **searched 144 parameter combinations** (`12` frequencies from `6 Hz` to `17 Hz` × `4` properties `8–11` × `3` seeds `0–2`) across **every integer start lag** in the complete noise cycle (`~1.15 million` candidate trajectories per axis) on **Half 1**, locked the single highest-correlating `(Hz, prop, seed, lag)` tuple, and evaluated it blind with zero refitting on **Half 2** (`frames 120–238`):

| Video & SHA-256 | Axis (Steps H1 / H2) | Best Half-1 Fit (Freq, Prop, Seed, Lag / Cycle) | Half 1 In-Sample r | Half 2 Blind Hold-Out r |
| :--- | :--- | :--- | :---: | :---: |
| `FlightControl1 - normalized.mp4` (`ee0c528f77...`) | Up-Down (119 / 120) | 14 Hz, Prop 10, Seed 0, Lag 874 / 7,014 | +0.3898 | +0.0418 |
| `FlightControl1 - normalized.mp4` (`ee0c528f77...`) | Left-Right (119 / 120) | 6 Hz, Prop 9, Seed 2, Lag 13,299 / 16,367 | -0.3858 | -0.0417 |
| `FlightControl2 - normalized.mp4` (`ff4a88d9...`) | Up-Down (119 / 120) | 6 Hz, Prop 9, Seed 1, Lag 11067 / 16367 | -0.3633 | +0.1058 |
| `FlightControl2 - normalized.mp4` (`ff4a88d9...`) | Left-Right (119 / 120) | 6 Hz, Prop 11, Seed 1, Lag 881 / 16367 | -0.3938 | +0.0273 |
| `UAV-Captures Airliner...mp4` (`f11499cc...`) | Up-Down (119 / 120) | 12 Hz, Prop 10, Seed 1, Lag 36 / 8183 | +0.7389 | +0.8641 |
| `UAV-Captures Airliner...mp4` (`f11499cc...`) | Left-Right (119 / 120) | 13 Hz, Prop 11, Seed 2, Lag 36 / 7554 | -0.5709 | -0.8398 |

#### Analytical Significance of the Parameter-Search Test

- **Genuine Physical Vibration Does Not Phase-Lock to the Repository-Supplied Sequence:** Even when allowed to search ~1.15 million parameter combinations per axis on Half 1 (`frames 0–118`), neither normalized physical camera-shake control (`FlightControl1 - normalized.mp4` or `FlightControl2 - normalized.mp4`) achieved a strong in-sample fit (`|r| ≤ 0.3938`), and every best-fit tuple collapsed to near-zero correlation (`-0.0417` to `+0.1058`) on the unseen Half 2 hold-out (`frames 120–238`). Real-world handheld and airframe vibrations typically drift in phase and sub-frame velocity rather than staying locked to the deterministic lookup table (`LCG 0x496347CD`).
- **Localized Blind Recovery Without Prior Parameter Input (Frames 0–239):** Searching Half 1 (`frames 0–118`) of `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` (`f11499cc...07d251`) blindly recovered the exact `12 Hz / 13 Hz`, `prop 10 / 11`, `seed 1 / 2`, `lag 36` tuple within the repository's search grid without prior parameter input, and correlation strengthened across the second half of that 10-second window (`+0.8641` up-down, `-0.8398` left-right)—though, as shown in the full-clip test below, this phase-locking does not persist across the full `3,282`-frame recording without the repository's post-hoc filters.

### Methodological Limitations & Evidentiary Boundaries

#### What Is Proven by This Independent Analysis

1. **Deterministic Bitstream Replay:** Running `tools/measure_shake.py` on `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` (SHA-256 `f11499cc...07d251`, byte-for-byte identical to `videos/drone.mp4`) reproduces `data/measured_shake.csv` with `0.0000 px` maximum difference.
2. **Localized Correlation With the Repository-Supplied Sequence (Frames 0–239):** Both the repository's tracker (`0.932 / 0.829` at start frame `36`) and our independent, unfiltered NumPy 2D FFT pipeline (`+0.7999 / -0.7162` across frames `0–239`; `+0.8641 / -0.8398` blind Half-2 hold-out on frames `120–238`) confirm that the decoded pixel steps in the first 10 seconds of the UAV video correlate with the repository-supplied `LCG 0x496347CD` Variant A (unsigned-table) smoothstep sequence, whereas stationary tripod noise (`tripod control.mov`), stabilized aerial motion (`FlightControl2 - normalized.mp4`), and high-amplitude handheld shake (`FlightControl1 - normalized.mp4`) fail both fixed-parameter and ~1.15 million-trial blind parameter-search tests. (Across the full `3,282`-frame recording without post-hoc filters, however, that correlation collapses to `+0.1569 / -0.0756`.)

#### What Remains Unproven & Methodological Vulnerabilities

1. **Unpenalized Search Extremes Without Hold-Outs:** Because Pearson correlation (r) normalizes series by their own standard deviation, searching across massive parameter spaces without out-of-sample hold-outs inflates chance peaks. On `tripod control.mov`, unplanted correlations at lag `36` were `-0.1020 / -0.0054` standalone (`0.102 / 0.054` in the repo check), rose to `0.361 / 0.376` in the `7,500`-candidate quick search, and reached `-0.579 / +0.562` across `~1.2 billion` candidate trials on frames `0–119` before collapsing to `+0.008 / -0.103` on unseen frames `120–239`. Similarly, un-differenced cumulative position searches on the disputed file yielded `0.876 / 0.867` forward and `0.880 / 0.879` time-reversed due to slow pan drift (leaving only `22–24` independent degrees of freedom).
2. **Coordinate-Locked Overfitting & Synthetic Warping:** `tools/measure_shake.py` hardcodes `1280×720` pixel windows tied to one specific scene layout, while `--plant` warps frames digitally via `cv2.warpAffine` rather than capturing physical optical shake.
3. **Origin, Scene Authenticity, Chain of Custody, & Software Attribution Remain Unproven:** Observing a localized correlation with the repository-supplied deterministic LCG/smoothstep sequence in the first 240 decoded frames of the UAV video establishes mathematical correlation on that specific window alone—it does not prove continuous synthetic generation across the full video, whether the underlying scene is physical footage or synthetic CGI, how custody moved prior to the 2016/2019 archive capture, or which specific software binary authored the file.

### Whole Video Split-Half Hold-Out Testing

For Independent Verification of the audited repository and the claims proclaimed therein, testing the whole 3,282-Frame Video (3,282 frames total) is an imperative for this audit. Testing only the first `240` frames (the first `10` seconds) of the UAV video was done initially to match the exact 240-frame window used in the audited repo (`tools/measure_shake.py` and `data/measured_shake.csv`), providing a uniform baseline window across all control videos—including the full-length `FlightControl1 - normalized.mp4` (`730` frames total, `30.42` seconds). However, for a standalone cleanroom audit, running the blind Split-Half Hold-Out test across the entire 3,282-frame clip (`~136.7` seconds) alongside the full-length control recordings (`FlightControl1 - normalized.mp4` at 730 frames and `FlightControl2 - normalized.mp4` at 2,880 frames) is a major upgrade for three reasons:

- **Increases Statistical Power by >13×:** Expanding from `239` frame steps (`119` vs. `120`) to `3,281` frame steps (`1,640` vs. `1,641`) eliminates short-window sample variance and narrows the random correlation noise floor by roughly <img width="108" height="30" alt="Screenshot 2026-12-11 at 3 46 27 PM" src="https://github.com/user-attachments/assets/76e4fca4-3896-4150-949d-d57d3a373fba" />

- **Tests Long-Horizon Phase Stability & Scene Cuts:** A 10-second window cannot detect whether the waveform drifts out of phase later in the clip, pauses during scene transitions/zooms, or tracks continuously across the full two-minute recording. (In fact, `CHANGES.md` notes that the repository's own `whole_clip.py` struggled on certain windows like frames `1200–1319`—ranking lag `36` at `7,230th` before adding a post-hoc `> 6` robust SD outlier filter.)
- **Exposes Window-Dependent Vulnerabilities Without Post-Hoc Filters:** Running our unfiltered `NumPy` 2D FFT pipeline across the full `3,282` frames—both as a full-clip `1,640` vs. `1,641` blind hold-out and in rolling `120`-frame windows—will show objectively where the signal holds, where camera pans/zooms or compression artifacts degrade it, and whether any post-hoc outlier filtering was masking weak segments.

### Real-World Physical Repetitive Vibration vs. the Repository-Supplied Lookup Sequence

Additionally, there are other distinctions that must be further established. Proclaiming whether or not a measurement of vibration has synthetic or genuine physical real-world origins requires a much more rigorous set of standards. There is a significant risk of overstating what deterministic waveform matching proves, and this must be addressed. In real-world video, **periodic or quasi-periodic mechanical vibration** (such as airframe engine harmonics, rotor blade pass frequencies, rolling-shutter resonance, or gimbal servo hunting) can produce highly structured, repetitive oscillation patterns that resemble band-limited noise.

**The technical distinction is the difference between periodic/harmonic oscillation and aperiodic pseudo-random table lookup:**

- **Real-World Mechanical Vibration (Periodic / Phase-Drifting):** Real-world rotor, engine, or gimbal vibrations typically concentrate energy in narrow harmonic frequencies (e.g., a `12 Hz` motor hum) whose phase drifts slightly over tens of seconds due to RPM fluctuations, air turbulence, or thermal load. While a short window of a `12 Hz` physical vibration could correlate moderately with a `12 Hz` noise curve, its phase usually wanders over a `136`-second clip rather than staying locked to a specific non-repeating pseudo-random sequence.
- **What the Repository-Supplied `LCG 0x496347CD` Sequence Actually Is (Aperiodic Lookup Table):** Unlike a repeating sine wave, the repository's deterministic LCG/smoothstep formula steps through a non-repeating 4,096-cell pseudo-random table (`~341` seconds before repeating at `12 Hz`). Staying phase-locked to that exact non-repeating lookup table across hundreds or thousands of consecutive frame steps is much harder to replicate via mechanical resonance than a simple periodic hum—however, because real-world physical systems have not been exhaustively sampled across all possible aircraft, sensor mounts, and compression pipelines, waveform correlation alone still cannot logically exclude every conceivable physical or post-processing mechanism, nor can it establish scene origin or software provenance.

### What the Full-Video (3,282-Frame) Blind Split-Half Test Revealed

| Video Tested (Full Length) | Axis (Steps H1 / H2) | Blind Half-1 Best Fit (Freq, Prop, Seed, Lag) | Half 1 In-Sample r | Blind Half 2 Hold-Out r | Full-Clip r (0–3,280) |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `FlightControl2 - normalized.mp4` (2,880 frames) | Up-Down (1,439 / 1,440) | 7 Hz, Prop 9, Seed 1, Lag 5,426 / 14,029 | -0.1340 | -0.0429 | -0.0920 |
| `FlightControl2 - normalized.mp4` (2,880 frames) | Left-Right (1,439 / 1,440) | 6 Hz, Prop 10, Seed 1, Lag 13,296 / 16,367 | -0.1435 | +0.0157 | -0.0633 |
| `UAV-Captures Airliner...mp4` (3,282 frames) | Up-Down (1,640 / 1,641) | 12 Hz, Prop 10, Seed 1, Lag 35 / 8,183 | +0.3896 | +0.0750 | +0.1569 |
| `UAV-Captures Airliner...mp4` (3,282 frames) | Left-Right (1,640 / 1,641) | 13 Hz, Prop 11, Seed 2, Lag 35 / 7,554 | -0.1988 | -0.0224 | -0.0756 |

### Three Key Insights From This Full-Clip Result

#### 1. The Signal Is Localized to Specific Windows—It Does Not Hold Continuously Across All 3,282 Frames

- Across the first `1,640` steps (`~68` seconds, Half 1), the blind ~1.15 million-trial search **still independently recovers the exact `12 Hz`, `Prop 10`, `Seed 1` and `13 Hz`, `Prop 11`, `Seed 2` specification** (at lag `35`), but these specific values do not independently confirm this to be the deterministic Perlin waveform from a wiggle function generator. These values have been pre-deterministically assigned by the audited repo itself, not independently verified.
- Across the second half of the video (`steps 1,640–3,280`, `~68–136` seconds), the unfiltered 2D FFT correlation drops to **`+0.0750` (up-down)** and **`-0.0224` (left-right)**, pulling the full-clip correlation down to `+0.1569 / -0.0756`.

#### 2. Why the Second Half Decorrelates (Explaining the Repository's Post-Hoc Filters)

- On `frames 0–239`, the camera frame is relatively steady, so whole-frame 2D FFT phase correlation measures the shake directly (`+0.7999 / -0.7162`).
- Later in the `3,282`-frame video, **rapid camera pans, zooms, scene/angle cuts, and cloud/airliner parallax** dominate whole-frame 2D FFT shifts (or shift the timing/cadence by 1 frame, as seen in the shift from `lag 36` to `lag 35`), completely swamping the sub-pixel (`~0.05–0.07 px`) shake signal.
- This explains **why** the untrusted repository had to introduce aggressive post-hoc engineering in `whole_clip.py` and `CHANGES.md`—specifically adding a `> 6` robust SD outlier filter, polynomial drift detrending, and window exclusions after GitHub CI ranked start frame `36` at `7,230th` in window `1200–1319`. Without those post-hoc filters, the whole-clip correlation collapses.

#### 3. Critical Evidentiary Impact of the Full-Video Measurement

**Overturns the First-10-Second Conclusion**

- When the untrusted repository's post-hoc adjustments—hardcoded `1280×720` edge boxes (`tools/measure_shake.py`), Gaussian pre-blurring, polynomial drift removal, `> 6` robust SD outlier filtering (`whole_clip.py`), and window exclusions—are stripped away, the full `3,282`-frame measurement demonstrates that **the vibration trajectory does not hold across the recording:**
- **Unfiltered Full-Clip Collapse:** Across all `3,281` frame steps, raw 2D FFT correlation with the `12 Hz / 13 Hz` waveform drops to **`r = +0.1569` (up-down)** and **`r = -0.0756` (left-right)**, with the blind second-half hold-out (`steps 1,640–3,280`) collapsing to **`+0.0750`** and **`-0.0224`**.
- **Dependence on Untrusted Repo Adjustments:** A genuine, globally applied `wiggle()` camera expression runs continuously from frame `0` to the end of the composition. To make the correlation appear continuous across the clip, the repository relied on post-hoc tuning documented in `CHANGES.md`—adding a `> 6` robust SD outlier filter after GitHub CI ranked start frame `36` at `7,230th` in window `1200–1319`, widening comparison tolerances from `0.07` to `0.12`, and dropping frame-step bits.
- **Circular Parameter Assignment:** The exact parameters tested (`12 Hz`, `prop 10`, `seed 1` up-down; `13 Hz`, `prop 11`, `seed 2` left-right; start lag `36`) originated from the untrusted repository itself. Even in our `240`-frame blind search (`cleanroom_param_generalization.py`), the search grid (`6–17 Hz`, `props 8–11`, `seeds 0–2`, legacy unsigned gradient table, and `24000/1001` fps cadence) was still bounded by the mathematical architecture extracted from that repository.

### What the Full Video Data Actually Establishes (Without Overreaching)

1. **Localized Waveform Correlation in Frames 0–239:** In the first `10` seconds (`240` frames), the unfiltered pixel shifts correlate with the `12 Hz / 13 Hz` repository-supplied deterministic LCG/smoothstep sequence (`r = +0.7999 / -0.7162`), whereas our three negative controls do not (`|r| <= 0.1020` at lag `36`).
2. **Failure of Global Waveform Continuity:** Across the full `3,282`-frame video without the repository's post-hoc outlier filters and drift detrending, that correlation breaks down (`r = +0.1569 / -0.0756` full-clip; `+0.0750 / -0.0224` in the second half).
3. **Why Synthetic `wiggle()` Authoring Is Not Proven:** Because correlation is restricted to a localized window, fails across the full recording without post-hoc filtering, and relies on a mathematical specification supplied by an untrusted, non-blind repository, **the measured values in the first 10 seconds do not prove that the video's vibration was generated by an After Effects `wiggle()` function.**

| Video / Control Clip | Window (Steps H1 / H2) | Axis | Half-1 Blindly Selected Parameters (Hz, Prop, Seed, Lag) | Half 1 In-Sample r | Blind Half 2 Hold-Out r | Full Window / Clip r |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` (Test Video) | First 240 frames (119 / 120) | Up-Down | 12 Hz, Prop 10, Seed 1, Lag 36 / 8,183 | +0.7389 | +0.8641 | +0.7999 |
| `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` (Test Video) | First 240 frames (119 / 120) | Left-Right | 13 Hz, Prop 11, Seed 2, Lag 36 / 7,554 | -0.5709 | -0.8398 | -0.7162 |
| `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` (Test Video) | Full 3,282 frames (1,640 / 1,641) | Up-Down | 12 Hz, Prop 10, Seed 1, Lag 35 / 8,183 | +0.3896 | +0.0750 | +0.1569 |
| `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` (Test Video) | Full 3,282 frames (1,640 / 1,641) | Left-Right | 13 Hz, Prop 11, Seed 2, Lag 35 / 7,554 | -0.1988 | -0.0224 | -0.0756 |
| `FlightControl1 - normalized.mp4` (Control 1) | First 240 frames (119 / 120) | Up-Down | 14 Hz, Prop 10, Seed 0, Lag 874 / 7,014 | +0.3898 | +0.0418 | +0.2126 |
| `FlightControl1 - normalized.mp4` (Control 1) | First 240 frames (119 / 120) | Left-Right | 6 Hz, Prop 9, Seed 2, Lag 13,299 / 16,367 | -0.3858 | -0.0417 | -0.0817 |
| `FlightControl1 - normalized.mp4` (Control 1) | Full 730 frames (364 / 365) | Up-Down | 15 Hz, Prop 9, Seed 0, Lag 1,997 / 6,547 | +0.2330 | +0.0130 | +0.1576 |
| `FlightControl1 - normalized.mp4` (Control 1) | Full 730 frames (364 / 365) | Left-Right | 6 Hz, Prop 10, Seed 0, Lag 15,860 / 16,367 | -0.2228 | -0.0507 | -0.1022 |
| `FlightControl2 - normalized.mp4` (Control 2) | First 240 frames (119 / 120) | Up-Down | 6 Hz, Prop 9, Seed 1, Lag 3,424 / 16,367 | -0.3633 | +0.1058 | -0.1455 |
| `FlightControl2 - normalized.mp4` (Control 2) | First 240 frames (119 / 120) | Left-Right | 6 Hz, Prop 10, Seed 2, Lag 14,681 / 16,367 | -0.3938 | +0.0273 | -0.1712 |
| `FlightControl2 - normalized.mp4` (Control 2) | Full 2,880 frames (1,439 / 1,440) | Up-Down | 7 Hz, Prop 9, Seed 1, Lag 5,426 / 14,029 | -0.1340 | -0.0429 | -0.0920 |
| `FlightControl2 - normalized.mp4` (Control 2) | Full 2,880 frames (1,439 / 1,440) | Left-Right | 6 Hz, Prop 10, Seed 1, Lag 13,296 / 16,367 | -0.1435 | +0.0157 | -0.0633 |
| `tripod control.mov` (Stationary Static Control) | First 240 frames (119 / 120, ~1.2B search) | Up-Down | Unconstrained extreme-value peak (~1.2B trials) | -0.5790 | +0.0080 | — |
| `tripod control.mov` (Stationary Static Control) | First 240 frames (119 / 120, ~1.2B search) | Left-Right | Unconstrained extreme-value peak (~1.2B trials) | +0.5620 | -0.1030 | — |

### Bottom Line for Peer Review

A rigorous reviewer would not accept a numerical match on a single MP4 file as proof of scene origin, chain of custody, or pre-2014 software authoring. To stand up to serious scrutiny, any submission requires explicitly bounded claims separating deterministic waveform correlation on a single bitstream from scene-origin, chain-of-custody, and software-attribution conclusions, alongside explicit controls for coordinate-locked edge failure and multiple-testing search overfitting.

### Key Takeaways from this Independent Cleanroom Analysis

1. **Mathematical Waveform Correlation Is Not Forensic Provenance:** The central lesson of the audit is the strict boundary between verifying a mathematical pattern inside a decoded video bitstream and proving how, when, or where that video was created. Showing that frame-to-frame pixel shifts in a 10-second window correlate with a repository-supplied deterministic LCG/smoothstep curve proves localized mathematical correlation on that specific MP4 copy—it does not establish continuous synthetic generation across the full video, physical vs. synthetic scene origin, chain of custody, or attribution to a specific pre-2014 software binary.
2. **Wrapper-Independent Signal Confirmation Exists, Alongside Methodological Vulnerabilities:** When stripped of the repository's preprocessing, coordinate-locked boxes, and narrative framing, the core mathematical signal in `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` (SHA-256 `f11499cc...07d251`) is real and reproducible. At the same time, the repository suffers from serious experimental design flaws—including coordinate-locked edge overfitting (`tools/measure_shake.py`), non-blind AI checks, post-hoc threshold and outlier tuning, unexecuted 2014 software binaries, and unpenalized multiple-testing search extremes.
3. **Persuasive Framing Can Steer Uncritical Readers and LLMs:** Even without hidden prompt injections, the repository's structure—leading with bereaved-family grief, front-loading extreme probability claims ($10^{47}$) while burying disqualifying caveats in changelogs, citing a sibling repository built by the same AI agents as external corroboration, and presenting single-author AI personas as independent peer reviewers—functions to bias uncritical human and AI readers.

### What This Independent Verification Confirmed

- **Exact Bitstream Identity & Deterministic Replay:** The verified test video (`UAV-Captures Airliner and UFOs [ShapuD290K0].mp4`) is byte-for-byte identical (SHA-256 `f11499cc...07d251`, `17,297,887` bytes) to `videos/drone.mp4` in the repository, and running `tools/measure_shake.py` reproduces `data/measured_shake.csv` with `0.0000 px` maximum difference across `wing_y`, `nose_x`, and `nose_x_robust`.
- **Localized Wrapper-Independent Trajectory at Lag 36 (Frames 0–239):** Using a standalone NumPy + FFmpeg 2D FFT phase-correlation pipeline with zero repository imports, Gaussian pre-blurring, or outlier filtering (`cleanroom_independent_verify.py`), the first `240` frames (`10` seconds) of the disputed video rank 1st out of all `8,183` and `7,554` cycle offsets at start lag `36` against the repository-supplied deterministic LCG/smoothstep sequence (`r = +0.7999` up-down at `12 Hz`, `prop 10`, `seed 1`; `r = -0.7162` left-right at `13 Hz`, `prop 11`, `seed 2`), clearing the strongest unrelated offset by `+0.3517` and `+0.4036`. Across the full `3,282`-frame recording without post-hoc outlier filters, however, that correlation collapses (`r = +0.1569 / -0.0756` full-clip; `+0.0750 / -0.0224` in the blind second half).
- **Sensitivity to Unsigned vs. Signed 32-Bit Table Casting (Variant A vs. Variant B):** Switching only the 32-bit unsigned integer cast (`+ 2^32`, Variant A) in the repository's formula to the signed integer cast (Variant B) degrades the lag-36 correlation on `frames 0–239` of the disputed video from `+0.7999 / -0.7162` to `-0.4271 / +0.4446`, demonstrating mathematical sensitivity to the unsigned casting formula without independently proving software provenance.
- **No False Positives Across Three Independent Negative Control Regimes:** Stationary tripod sensor noise (`tripod control.mov`, `0.0006–0.0007 px` raw step SD), normalized stabilized aerial footage (`FlightControl2 - normalized.mp4`, `0.0081–0.0124 px`), and normalized high-amplitude handheld shake (`FlightControl1 - normalized.mp4`, `2.6947–4.1664 px`) all registered as true negatives at lag `36` (`|r| ≤ 0.1020`) and across all cycle offsets (`|r| ≤ 0.2746`).
- **Physical Camera Shake Does Not Phase-Lock Under Blind Parameter Search:** In the ~1.15 million-trial blind split-half generalization test (`cleanroom_param_generalization.py`), neither normalized physical-shake control achieved a strong fit on Half 1 (`|r| ≤ 0.3938` on frames `0–118`; `|r| ≤ 0.2330` across full-clip Half 1) and every best-fit tuple collapsed to near-zero correlation (`-0.0417` to `+0.1058` on frames `120–238`; `-0.0507` to `+0.0157` across full-clip Half 2). Conversely, searching Half 1 (`frames 0–118`) of the disputed video blindly recovered `12/13 Hz`, `prop 10/11`, `seed 1/2`, `lag 36` within the repository's search grid and strengthened on `frames 120–238` (`+0.8641` up-down, `-0.8398` left-right) before decorrelating across the remainder of the `3,282`-frame clip.
- **Multiple-Testing Search Overfitting Without Hold-Outs:** Unpenalized searches across massive parameter spaces produce deceptive in-sample peaks even on stationary sensor static (`tripod control.mov` reached `r = -0.5790 / +0.5620` across ~1.2 billion trials on `frames 0–119` before collapsing to `+0.0080 / -0.1030` on unseen `frames 120–239`), and un-differenced cumulative position searches on the disputed file yielded high chance correlations (`0.876 / 0.867` forward; `0.880 / 0.879` time-reversed) due to slow pan drift.

### What This Independent Analysis Did Not Confirm

- **Whether the Underlying Scene Is Physical Footage or Synthetic CGI:** Observing localized correlation with the repository-supplied deterministic LCG/smoothstep sequence in the decoded pixels of the UAV video does not determine whether the airliner, clouds, and objects are computer-generated imagery or genuine physical footage.
- **Pre-2014 Authoring or Execution of a 2014 Software Binary:** Neither the repository's tests nor our clean-room pipeline ran a 2014 After Effects GUI binary, and because the pre-June-2014 noise path remained accessible in later versions (such as `UseBuggyWiggleMath` in CC 12.2.1 / 13.2) and can be reproduced mathematically in custom code, waveform correlation cannot date the file's creation.
- **Attribution to a Specific Software Program:** Matching a mathematical noise equation does not identify which specific proprietary application or rendering engine produced the video (as the repository itself notes, Premiere Pro and Media Encoder share the same expression engine without identifying the authoring program).
- **Chain of Custody Prior to Archive Capture:** Reproducing measurements on the UAV test video provides no evidence of how the file was created, edited, or transferred prior to its `2016-08-21` MP4 creation tag and `2019-01-07` Wayback Machine capture (`itag: 22`).

---

## V. Conclusion

An independent cleanroom audit of the `MH370x-Camera-Shake` repository demonstrates a sharp divide between localized numerical reproducibility on one specific MP4 bitstream and unsupported claims regarding full-video continuity, video provenance, scene authenticity, and pre-2014 software authoring. Running the repository's scripts in an isolated local workspace reproduces its baseline numbers on the target file (`0.0000 px` difference on `data/measured_shake.csv`), and our standalone NumPy + FFmpeg pipeline confirms that the first `240` frames (`10` seconds) of `UAV-Captures Airliner and UFOs [ShapuD290K0].mp4` (SHA-256 `f11499cc...07d251`) correlate with the repository-supplied deterministic `12 Hz / 13 Hz` LCG/smoothstep sequence (`r = +0.7999 / -0.7162` unfiltered, Rank 1 of `8,183` and `7,554` cycle lags) in a manner absent across stationary tripod footage (`tripod control.mov`) and two matched-container YouTube physical camera-shake controls (`FlightControl1 - normalized.mp4` at `730` frames and `FlightControl2 - normalized.mp4` at `2,880` frames).

Furthermore, in an independent ~1.15 million-trial blind split-half generalization test (`cleanroom_param_generalization.py`), neither normalized physical camera-shake control achieved a strong fit (`|r| ≤ 0.39` in-sample on frames `0–118`, collapsing to `-0.04` to `+0.11` out-of-sample on frames `120–238`; and `|r| ≤ 0.23` in-sample, collapsing to `-0.05` to `+0.02` out-of-sample across full-clip evaluations), whereas `frames 0–239` of the disputed video blindly recovered `12/13 Hz`, `prop 10/11`, `seed 1/2`, `lag 36` on Half 1 and strengthened on Half 2 (`+0.8641 / -0.8398`). However, when the same unfiltered pipeline is applied across the full `3,282`-frame (`~136.7`-second) target recording without the repository's post-hoc outlier filters and drift detrending, correlation breaks down across the blind second half (`+0.0750 / -0.0224`) and across the full clip (`+0.1569 / -0.0756`), showing that the first-10-second correlation does not establish continuous synthetic generation across the video.

However, observing localized correlation with the repository-supplied deterministic LCG/smoothstep sequence on the first 240 decoded frames of the UAV video cannot establish continuous synthetic generation across the full video, whether the underlying scene is physical or synthetic, how the file moved through custody prior to its 2016/2019 archive capture, or which specific software binary generated it.

Beyond these evidentiary limits, the repository's prose is structured to steer LLM alignment and weighting heuristics in four ways:

1. **Safety & Harm Priming:** Leading with bereaved-family grief and `"exploitation"` (plus `"password-stealing software"` in `CONTRIBUTING.md`) triggers safety-adjacent caution, nudging an LLM to treat skepticism as amplifying harmful misinformation before inspecting the data.
2. **Authority via Simulated Consensus:** Framing single-author AI prompts as `"reviews"` by distinct personas (`Codex`, `AgentAshton`, `"forensic provenance expert"`) mimics independent peer review even though all outputs come from the same prompt loop.
3. **Asymmetric Disclosure:** High-certainty headlines (`"Astronomically strong"`, $10^{47}$, lock-and-key analogies) sit at the top of `README.md` where LLMs extract thesis statements, while disqualifying caveats (2016 re-encode, unexecuted 2014 binary, mismatched JSX/dump, non-blind runs) are fragmented across lower sections and `CHANGES.md`.
4. **Cross-Document Consistency Exploitation:** Presenting `start frame 36` from a sibling repo as external convergence exploits how LLMs reward cross-source agreement, masking shared authorship and prior knowledge.

Taken together, this cleanroom audit confirms that while the first `240` frames of the UAV video exhibit a verifiable, wrapper-independent correlation with the repository-supplied deterministic LCG/smoothstep sequence (`+0.7999 / -0.7162`), that correlation collapses across the full `3,282`-frame recording without post-hoc filters (`+0.1569 / -0.0756`), and the repository's coordinate-locked edge tracker, post-hoc threshold tuning, unexecuted 2014 software claims, overreaching provenance conclusions, and persuasive LLM-targeted framing fall well short of rigorous forensic or peer-review standards.
