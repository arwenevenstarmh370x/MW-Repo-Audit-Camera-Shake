# How `wiggle()` Was "Customized" by Mick West to achieve High R

When people see a chart claiming a **99.7% (`r = 0.997`) match** between an Adobe After Effects `wiggle()` animation curve and the MH370x drone video, it sounds like an open-and-shut smoking gun.

**It isn't.**

When you look under the hood of the script used to produce that number, that 99.7% score did not come from running After Effects' standard `wiggle()` tool. Instead, it came from **25 separate tweaks, brute-force searches, frame deletions, and a custom rewrite of the After Effects noise code itself** until the curve was forced to match.

Here is what actually happened, in plain English.

### 1. Stock After Effects Failed — So He Rewrote the Code

* **What happened:** When Mick West ran the actual, standard After Effects (`2026`) `wiggle()` formula against the video, it **failed**, stalling at a weak correlation of **`r = 0.57` (vertical) and `r = 0.70` (horizontal)**.

* **The "hack":** Rather than accepting that standard After Effects didn't match, he went into his Python recreation of After Effects (`ae_wiggle.py`) and **changed a fundamental math rule**—switching how the program reads bytes from its 256-entry random noise table (flipping signed bytes to unsigned bytes) under the unverified theory that a 2014 version of After Effects did it that way.

* **Why it matters:** Flipping that single rule scrambles **half of every random wave** (turning upward slopes into downward slopes across 50% of the grid). By inventing an unverified "2014 mode" *after* seeing the real tool fail, he **doubled his pool of random curves** and forced the score to jump from `0.57` to `0.99`. He never tested an actual 2014 copy of After Effects to prove Adobe ever wrote the code that way.

### 2. He Only Tested the First 10 Seconds (Because the Rest Breaks)

* **The cherry-picked window:** The drone video is **61.7 seconds long**, yet his script **stops dead at frame 239 (the first 10.0 seconds)**.

* **Why he stopped there:** Those opening 10 seconds (`00:00–00:10`) are the **only** stretch in the entire video where the camera isn't zooming, the gimbal isn't panning after the plane, and the drone's nose stays parked like a stationary ruler in the corner of the screen.

* **The wall at frame 240:** Right after the 10-second mark, the camera zooms in, swings across the sky, hits blank blue frames, and experiences duplicate/dropped frames. If you run his "locked" `wiggle()` settings past frame 239, the match falls apart immediately.

### 3. It Wasn't One `wiggle()` — It Was a 150,000-Combo Blender

* **Brute-force guessing:** He didn't know a frequency or seed beforehand. His script brute-forced **150,000+ combinations** (`25` frequencies $\times$ `100` random seeds $\times$ `6` layer properties $\times$ time offsets) to find two curves that happened to line up.

* **Cross-blending two curves:** Instead of one `wiggle()` moving the camera up-and-down and another moving it left-and-right, he **mixed both random waves into both directions** using four custom decimal multipliers (`2.41`, `0.15`, `1.61`, `0.34`).

* **Micro-shifting time:** He changed the video's frame rate from its true `23.976 fps` to `24.000 fps` and nudged the timing by a **quarter of a frame (`+0.25f`)** just to squeeze out the last fraction of a percent (`0.99 → 0.997`).

### 4. He Deleted the Frames That Didn't Fit

* When frames `34–38` didn't match his curve, he **masked them out** of the calculation and labeled them "air turbulence."

* That creates a heads-I-win, tails-you-lose rule: every frame that matches proves After Effects, and every frame that misses gets thrown out as turbulence.

### 5. What Happens When You Test Real Aircraft Footage?

A good scientific test needs a **control group**—testing the exact same tool on real, verified airplane and helicopter videos that were **never** touched by After Effects. Mick West never ran one. **We did.**

* **Unmodified `wiggle()` matches real planes too:** Using completely unmodified `ae_wiggle.py` (no custom byte hacks, no deleted frames, no time shifts), real helicopter and Cessna footage naturally hits **`r = 0.82 to 0.92`** over multi-second bursts simply because real engines vibrate at a steady rhythm that looks like a sine wave.

* **Turning on the same knobs inflates real footage to `r = 0.91`:** Over a full 10 seconds (`250 frames`) of real Cessna flight, strict unmodified `wiggle()` naturally drifts to `r = 0.56`—almost identical to what stock After Effects scored on the MH370x clip (`0.57`). Once we apply basic filtering and outlier drops using strictly 2 `wiggle()` calls, real Cessna shake jumps to **`r = 0.91 / 0.91`**.

### The Bottom Line

If you give a computer **150,000+ tries**, let it **blend curves together**, let it **delete bad frames**, restrict it to the **only stationary 10 seconds** of a clip, and **rewrite the random-number generator itself** when the official version fails, you aren't proving a video is fake—**you are carving the ruler to fit the line.**