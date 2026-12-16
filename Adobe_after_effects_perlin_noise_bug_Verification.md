# The After Effects Perlin Noise Bug (Fixed in CC 2014 / 13.0) Was Not an "Unsigned Integer" or "Flipped Slope" Bug

**Compiled:** 2026-12-16
**Scope:** Adobe's official announcements, Adobe's community forum, contemporaneous (2014) motion-design community discussions, and mathematical/numerical validation. Mick West's GitHub repositories, and third-party summaries of them, were excluded and not consulted.

---

## Part I: Evidence Report

### The False Claim

Some people describe the pre-June 2014 After Effects Perlin noise bug in either of two ways:

* After Effects read a signed Perlin gradient lookup table as **unsigned** integers **(uint8/uint32)**.
* After Effects **flipped negative gradient slopes to positive**.

Some of them present their own code built on that idea as "Adobe's algorithm."

**This claim is false on three independent grounds:**

1. **Adobe never said it.**
2. **It cannot produce the bug Adobe documented.**
3. **It contradicts the behavior users observed in 2014.**

---

### Ground 1: Adobe Never Said It

Adobe's official announcement, "what's new and changed in After Effects CC 2014 (13.0)" on the After Effects blog ("After Effects region of interest"), is the only public Adobe description of the bug. It reads, verbatim:

> **fixed bug in implementation of Perlin noise algorithm**
>
> We're not posting the details of all of the bugs fixed in the next version of After Effects, but this bug seemed worthy of special mention, since the fix does change the appearance and behavior of old projects.
>
> The implementation of the Perlin noise algorithm used by After Effects has had a long-standing bug that caused results to be biased toward negative results, as well as causing excessive flat regions in the function's graph. This bug has been fixed.
>
> The result is that the wiggle expression method, the Wiggle Transforms shape layer operator, and various other features that use this form of noise will render differently in this version of After Effects. In general, this should not be a concern, since it is unlikely that anyone was depending on any specific random values being generated. However, if you do have any examples where this change causes a problem, let us know.

Archived copy (snapshot of 2014-07-15):
http://web.archive.org/web/20140715030049/http://blogs.adobe.com/aftereffects/2014/04/new-changed-after-effects-cc-2014.html

**Facts:**

* Adobe stated **two symptoms**: a negative bias, and excessive flat regions.
* Adobe stated that it was **"not posting the details"** of the fix.
* Adobe **never mentions** unsigned integers, uint8, uint32, a gradient lookup table, or flipped gradient slopes.
* No 2014 community discussion mentions them either. That includes the Adobe Community forum and Creative COW.

**Therefore:** no one can cite Adobe as the source of the "unsigned / flipped-slope" explanation. Anyone calling it "Adobe's bug" is presenting their own invention as Adobe's.

---

### Ground 2: The Claimed Mechanism Cannot Produce the Bug Adobe Fixed

#### The documented bug: a negative bias

Adobe's defining symptom was results "biased toward negative results." Darby Edelen independently measured it in After Effects in January 2014, before the fix:

> found that even across a large sampling of the timeline well over 50% of the values were returning below the average.
> If I increased the number of octaves then it became even more dramatic.
> […] Most of the layers have negative bias around -2.

Source: https://creativecow.net/forums/thread/wiggle-opacity-randomly-between-50-to-100-onlyae/

Dan Ebberts, the leading After Effects expressions authority of the time, confirmed it in the same thread: "there does seem to be a bias."

#### Why a gradient-sign error cannot create that bias

Perlin noise is **gradient noise**:

* Every lattice point outputs exactly **0**.
* Between lattice points, the output is a weighted blend of the corner gradients. The weights come from the fade curve, which is symmetric: $\text{fade}(1 - t) = 1 - \text{fade}(t)$.
* Because of that symmetry, a gradient's contributions on either side of its lattice point cancel. The long-run average of Perlin noise is **zero for any gradient table**, whether the gradients are signed, all positive, flipped, or reinterpreted as unsigned.

**Consequence:** changing gradient signs, flipping slopes, or reading the table as unsigned **cannot shift the average of the output**. It cannot produce a negative bias, and it cannot produce a bias that grows with octaves.

**Measured confirmation** (standard 3D Perlin noise, full data in Part II):

| Gradient table | Octaves | Mean output |
| --- | --- | --- |
| Correct (signed) | 1 | −0.0002 |
| Correct (signed) | 4 | +0.0002 |
| All slopes flipped positive | 1 | +0.0015 |
| All slopes flipped positive | 4 | −0.0024 |

Flipped slopes produce the **same zero-centered output as correct noise**. There is no negative bias, and none appears as octaves increase.

#### Flipped slopes do not produce flat regions either

Adobe's second symptom was "excessive flat regions." Flipped-slope noise has the **same share of flat samples as correct noise** (2.7–3.3% in both cases, per Part II).

**Therefore:** slope-flipping accounts for **neither** of the two symptoms Adobe fixed.

---

### Ground 3: The Claimed Mechanism Contradicts Observed 2014 Behavior

A literal unsigned misread of a negative value turns **−1 into 255 (uint8)** or **−1 into 4,294,967,295 (uint32)**. That leaves only two possibilities, and both fail:

* **Not rescaled:** noise output explodes. Measured with uint8, the output reached about **±130** instead of staying within about ±1. With uint32 it would reach the order of $\pm 10^9$. `wiggle()` amplitudes would be wildly wrong. **Nobody reported this.** The 2014 users reported a small offset of about −2.
* **Rescaled to stay in range:** it becomes just another gradient table. By Ground 2, its average is **zero**, so it produces **no negative bias** (measured mean −0.0013 at 4 octaves).

**Therefore:** the unsigned-integer version either produces explosions nobody saw, or produces no bias at all. Either way, it is not the bug Adobe fixed.

---

### Conclusion

> Adobe documented the pre-June 2014 After Effects Perlin noise bug as causing "results to be biased toward negative results, as well as causing excessive flat regions in the function's graph," and declined to publish the technical details.
>
> The claim that the bug was an unsigned (uint8/uint32) gradient-table read, or a flipping of negative gradient slopes to positive, is false:
>
> 1. **Adobe never said it.** No Adobe document and no 2014 community discussion contains it.
> 2. **It cannot produce the documented bug.** Perlin gradient noise averages to zero for any gradient table, so a gradient-sign error cannot create the negative bias Adobe fixed, and flipped slopes create no excess flat regions.
> 3. **It contradicts observed behavior.** A raw unsigned misread would blow `wiggle()` output far beyond its normal range, which nobody reported. A rescaled one has no bias.
>
> Code built on this mechanism is not "Adobe's algorithm" and does not reproduce the behavior of After Effects before CC 2014. Anyone asserting otherwise must (a) cite the Adobe document that states it, and (b) show their code producing a negative bias that grows with octaves. Neither is possible with the mechanism they describe.

---

### Sources

**Official Adobe**
1. Adobe After Effects blog, "what's new and changed in After Effects CC 2014 (13.0)". Archived: http://web.archive.org/web/20140715030049/http://blogs.adobe.com/aftereffects/2014/04/new-changed-after-effects-cc-2014.html
2. Adobe Community, "AE CC 2014 - Wiggle Expression not assigning similar values on scale" (Aug 2014). A user cites the "fixed bug in implementation of Perlin noise algorithm" section: https://community.adobe.com/t5/after-effects-discussions/ae-cc-2014-wiggle-expression-not-assigning-similar-values-on-scale/m-p/6403779

**Contemporaneous community**
3. Creative COW, "Wiggle opacity randomly between 50 to 100 only?" (Jan 19, 2014), with Darby Edelen's bias measurements and Dan Ebberts's confirmation: https://creativecow.net/forums/thread/wiggle-opacity-randomly-between-50-to-100-onlyae/

---

## Part II: Validation Notes (Test Method, Data, Reproducible Script, Source-Retrieval Notes)

This section records how each claim in Part I was checked: source retrieval, numerical tests, the reproducible script, and the scope of each result.

### 1. Source Retrieval Log

| Source | Status on 2026-12-16 | Notes |
| --- | --- | --- |
| `http://blogs.adobe.com/aftereffects/2014/04/new-changed-after-effects-cc-2014.html` | HTTP 500 | Original Adobe URL. Dead. |
| `https://blogs.adobe.com/creativecloud/new-changed-after-effects-cc-2014/` | HTTP 503/500 or TLS certificate mismatch | Later Adobe URL for the same post. Dead. |
| Wayback snapshot `20140715030049` of the URL above | Exists (confirmed by archive.org's availability check) | Could not be fetched from the research environment because its network policy blocks the Wayback Machine. Readers can open it directly. |
| `https://blog.adobe.com/en/publish/2014/09/07/after-effects-cc-2014-1-13-1` | HTTP 200 | 13.1 post. Its extractable text has no Perlin or wiggle mention; the page is partly JavaScript-rendered. |
| Adobe Community thread `.../m-p/6403779` | HTTP 200 | Four posts read; two replies sat behind "show more" and were not read. |
| Creative COW "wiggle-opacity-randomly-between-50-to-100-onlyae" | HTTP 200 | Full thread read; quotes are verbatim. |
| Creative COW "question-for-dan-or-anyone-else-about-noise" | HTTP 200 | 2007 thread. Dan Ebberts: "Strangely, noise() returns a value in the range -1 to +1." |
| `https://adobe-after-effects-cc-2014.blogspot.com/` | HTTP 200 | Third-party copy of Adobe's 13.0 post, carrying its full text. **Piracy site: cited for text only, do not download anything.** |
| helpx.adobe.com expression-language reference | HTTP 403 to automated requests | Not read. |

#### How the verbatim Adobe text was verified

The full text of Adobe's Perlin section was taken from the blogspot copy. It matches in three independent ways:

1. An Adobe Community user quoted the heading "fixed bug in implementation of Perlin noise algorithm" in Aug 2014.
2. Search-engine snippets of Adobe's own URL return the same sentences.
3. The Wayback snapshot listed above is available for direct comparison.

#### Authorship

The post appeared on Adobe's official After Effects blog ("After Effects region of interest"), which Adobe's Todd Kopriva wrote at the time. The byline was not readable in the retrieved copy, so Part I does not name the author.

#### Search for the disputed mechanism

Terms searched, alone and combined with "After Effects", "wiggle", "Perlin" and "2014":

* "unsigned"
* "uint8"
* "uint32"
* "gradient table"
* "gradient sign"

The searches excluded github.com and metabunk.org.

**Result:** no Adobe page, Adobe Community post, or 2014 community discussion attributes the bug to an unsigned read or to slope flipping.

---

### 2. Mathematical Basis (Ground 2 of Part I)

**Zero-mean property of gradient noise.** In a lattice cell, the output is

$$
n(\mathbf{p}) = \sum_{c \in \{0,1\}^3} w_c(\mathbf{p}) \cdot (\mathbf{g}_c \cdot (\mathbf{p} - \mathbf{c}))
$$

where $w_c$ is a product of fade weights.

* The fade curve satisfies $\text{fade}(1 - t) = 1 - \text{fade}(t)$.
* So for each corner, $\int w_c(\mathbf{p})(\mathbf{p} - \mathbf{c})\,d\mathbf{p}$ over the cell is a vector of equal magnitude, pointing toward the cell's interior.
* Each axis component has sign $+k$ for corners at $0$ and $-k$ for corners at $1$.
* The gradient at a lattice point is shared by its $2^3$ neighboring cells, and it appears in each of them with an opposite-signed offset, so its contributions cancel.
* Equivalently, with gradients chosen by a position-independent hash, the long-run mean is $\mathbb{E}[\mathbf{g}] \cdot \sum_c \int w_c (\mathbf{p} - \mathbf{c})\,d\mathbf{p} = \mathbb{E}[\mathbf{g}] \cdot \mathbf{0} = 0$.

This holds for **any** gradient distribution: signed, all-positive, or unsigned-reinterpreted.

**Implication.** A systematic negative bias such as the one Adobe documented cannot come from gradient signs or table typing. It requires a different defect elsewhere, for example in coordinate handling, interpolation, or octave summation. Adobe did not disclose which.

---

### 3. Numerical Test Results

**Setup:**

* Ken Perlin's 2002 "improved noise" in 3D, with the standard 12 gradient vectors and a 256-entry permutation table (seed 1).
* 400,000 samples along a 1D path, $t \in [0, 500]$.
* Octaves summed with amplitude $\times 0.5$ and frequency $\times 2$, then normalized.
* "Flat fraction" is the share of samples whose local slope is under 5% of the median slope.

| Gradient table | Octaves | Mean | Std | Range | Flat fraction |
| --- | --- | --- | --- | --- | --- |
| Signed (correct) | 1 | −0.0002 | 0.2934 | $[−0.71, +0.79]$ | 0.029 |
| Signed (correct) | 4 | +0.0002 | 0.1814 | $[−0.53, +0.50]$ | 0.028 |
| All slopes flipped positive | 1 | +0.0015 | 0.1926 | $[−0.47, +0.47]$ | 0.033 |
| All slopes flipped positive | 4 | −0.0024 | 0.1177 | $[−0.34, +0.41]$ | 0.027 |
| int8 −1 read as uint8 (255), raw | 1 | +0.2228 | 44.4560 | $[−129.04, +132.18]$ | 0.045 |
| int8 −1 read as uint8 (255), raw | 4 | −0.3358 | 27.5635 | $[−89.11, +89.18]$ | 0.027 |
| uint8 read, rescaled $\div 255$ | 1 | +0.0009 | 0.1743 | $[−0.51, +0.52]$ | 0.045 |
| uint8 read, rescaled $\div 255$ | 4 | −0.0013 | 0.1081 | $[−0.35, +0.35]$ | 0.027 |

**Reading the results:**

* **All means are about 0 relative to the spread.** The largest is the raw uint8 case at −0.34 against a std of 27.6, which is about 0.01 standard deviations. That is sampling noise, not bias.
* **No variant shows a mean that moves negative as octaves increase.**
* **Flat fractions** of the flipped and rescaled variants are within 0.6 percentage points of correct noise at 4 octaves, and within 1.6 at 1 octave.
* **The raw uint8 output is about 150× larger than correct noise.** uint32 would be larger still, by orders of magnitude.

#### Additional test, not used in Part I

A raw uint8 read followed by clamping to $\pm 1$ makes the output sit pinned at $\pm 1$ most of the time (std 0.99). That creates large plateaus. Its mean was +0.008 at 1 octave and −0.036 at 4 octaves, small against that spread.

This variant was left out of Part I because clamping is not part of the claimed mechanism. If the claimant adds clamping to explain "flat regions," the result is noise pinned at its limits almost constantly. That is far beyond "excessive flat regions," it still has no meaningful negative bias, and no 2014 user described such output.

---

### 4. Scope of the Tests

* Adobe's actual source code is not public. The tests use standard Perlin noise as the reference implementation.
* The **zero-mean argument (Section 2) is a mathematical property of gradient noise**, not of this particular script. It applies to any Perlin-style gradient noise whose gradients are chosen independently of position.
* Edelen's "−2" figure is in degrees of rotation. He did not state the wiggle amplitude, so its size relative to the amplitude is unknown. Part I uses it only as independent confirmation that a negative bias existed, which Adobe itself stated.
* Edelen's same post found that the expression `noise()` method averaged about 0 (within $\pm 0.03$ sampled once per frame; −0.0001 at 20 subframe samples). Adobe did not state whether `noise()` shares the implementation behind `wiggle()`. Part I does not rely on this point.

---

### 5. Reproducible Script (Python 3 + NumPy)

```python
import numpy as np
rng = np.random.default_rng(1)
perm = rng.permutation(256); perm = np.concatenate([perm, perm])
G = np.array([[1,1,0],[-1,1,0],[1,-1,0],[-1,-1,0],[1,0,1],[-1,0,1],
              [1,0,-1],[-1,0,-1],[0,1,1],[0,-1,1],[0,1,-1],[0,-1,-1]], float)
fade = lambda t: t*t*t*(t*(t*6-15)+10)

def noise(P, grads):
    Pi = np.floor(P).astype(int); f = P - Pi; Pi &= 255
    u = fade(f); out = np.zeros(len(P))
    for dx in (0, 1):
        for dy in (0, 1):
            for dz in (0, 1):
                h = perm[perm[perm[Pi[:,0]+dx] + Pi[:,1]+dy] + Pi[:,2]+dz] % 12
                d = f - np.array([dx, dy, dz]); g = grads[h]
                w = ((u[:,0] if dx else 1-u[:,0]) * (u[:,1] if dy else 1-u[:,1])
                     * (u[:,2] if dz else 1-u[:,2]))
                out += w * (g*d).sum(1)
    return out

t = np.linspace(0, 500, 400000); dt = t[1] - t[0]
U = np.where(G < 0, 255.0, G)          # int8 -1 read as uint8 -> 255
cases = [("signed", G), ("flipped +", np.abs(G)), ("uint8 raw", U), ("uint8 /255", U/255)]
for name, gr in cases:
    for oc in (1, 4):
        v = np.zeros_like(t); a = 1; fr = 1; nrm = 0
        for o in range(oc):
            P = np.stack([t*fr + 0.37, np.full_like(t, 11.3)*fr, np.full_like(t, 5.71)*fr], 1)
            v += a*noise(P, gr); nrm += a; a *= .5; fr *= 2
        v /= nrm
        d = np.abs(np.diff(v))/dt
        flat = np.mean(d < 0.05*np.median(d))
        print(f"{name:12s} oct={oc} mean={v.mean():+.4f} std={v.std():.4f} "
              f"range=[{v.min():+.2f},{v.max():+.2f}] flat={flat:.3f}")
```

**Expected output:**

```text
signed       oct=1 mean=-0.0002 std=0.2934 range=[-0.71,+0.79] flat=0.029
signed       oct=4 mean=+0.0002 std=0.1814 range=[-0.53,+0.50] flat=0.028
flipped +    oct=1 mean=+0.0015 std=0.1926 range=[-0.47,+0.47] flat=0.033
flipped +    oct=4 mean=-0.0024 std=0.1177 range=[-0.34,+0.41] flat=0.027
uint8 raw    oct=1 mean=+0.2228 std=44.4560 range=[-129.04,+132.18] flat=0.045
uint8 raw    oct=4 mean=-0.3358 std=27.5635 range=[-89.11,+89.18] flat=0.027
uint8 /255   oct=1 mean=+0.0009 std=0.1743 range=[-0.51,+0.52] flat=0.045
uint8 /255   oct=4 mean=-0.0013 std=0.1081 range=[-0.35,+0.35] flat=0.027
```

---

### 6. Corrections Made During Review

These are earlier draft statements that were found to be wrong and were not used in Part I:

| Draft statement | Why it was wrong |
| --- | --- |
| "Flipping negative slopes would produce a massive positive skew" | Gradient noise stays zero-mean for any gradient sign (Part II, Sections 2 and 3). |
| "noise() centered on 0 proves the table wasn't read as unsigned" | Unsigned/flipped tables are also zero-mean, so a zero mean can't tell them apart. |
| "3,566 negative slopes" | Found in no Adobe or 2014 community source (and regardless of table size, any position-independent gradient table averages to zero). |
| "~−2 across 11 of 13 layers" | Edelen wrote "most of the layers," with 2 of 13 slightly positive. |
| Dan Ebberts's 2007 "[-1, +1]" remark as proof of bounded output | A casual remark about the `noise()` method. Replaced by the measured explosion of the raw uint8 case. |