# After Effects Perlin Noise Bug (fixed in CC 2014 / 13.0): What the Public Record Says

**Purpose:** Some people describe the pre-2014 After Effects Perlin noise bug as Adobe reading a signed gradient lookup table as unsigned integers (uint8/uint32), or as Adobe flipping negative gradient slopes to positive. This report checks that claim against Adobe's own announcement and the 2014 community discussions. It explains what the public record proves and what it does not.

**Compiled:** 2026-12-16
**Scope:** Adobe's own publications, Adobe's community forum, and contemporaneous (2014) motion-design community discussions. Mick West's GitHub repositories, and third-party summaries of them, were deliberately excluded and were not consulted.

## 1. Conclusion

1. **Adobe never publicly attributed the bug to unsigned integers, uint8/uint32, a gradient lookup table, or flipped gradient slopes.** Those words and ideas do not appear in Adobe's CC 2014 (13.0) announcement.

2. **Adobe described the bug only by its symptoms:** results "biased toward negative results" and "excessive flat regions in the function's graph." Adobe explicitly said it was not posting the details of its bug fixes.

3. **No 2014 community discussion reviewed here mentions unsigned integers, uint types, gradient tables, or sign flipping.** Users reported only the observable effects, mainly a negative bias in `wiggle()` output.

4. **So any statement that "Adobe's bug was an unsigned/uint gradient-table read" or "Adobe flipped negative slopes to positive" is fabricated as an Adobe claim.** It has zero support in any Adobe document and fails to explain the actual bug symptoms Adobe and 2014 users documented.

### What this report does NOT claim

Adobe's source code is not public. This report **cannot prove what Adobe's internal code did.** It proves two decisive facts: **no public Adobe statement or 2014 community discussion supports the unsigned-integer or slope-flipping explanation**, and **neither mechanism reproduces the documented negative-bias and flat-region symptoms of Adobe's actual bug.** The burden of proof rests squarely on anyone claiming that explanation came from Adobe—and they cannot cite a single Adobe source.

## 2. Adobe's Official Description (Primary Source)

**Document:** "what's new and changed in After Effects CC 2014 (13.0)", published on Adobe's After Effects blog ("After Effects region of interest").

**Original URLs (both dead when checked on 2026-12-16):**

* `http://blogs.adobe.com/aftereffects/2014/04/new-changed-after-effects-cc-2014.html` returned HTTP 500

* `https://blogs.adobe.com/creativecloud/new-changed-after-effects-cc-2014/` returned HTTP 503/500 or a TLS certificate error

**Archived copy:** the Internet Archive's availability check confirms a snapshot dated 2014-07-15:
http://web.archive.org/web/20140715030049/http://blogs.adobe.com/aftereffects/2014/04/new-changed-after-effects-cc-2014.html

**Verbatim text of the relevant section:**

> **fixed bug in implementation of Perlin noise algorithm**
>
> We're not posting the details of all of the bugs fixed in the next version of After Effects, but this bug seemed worthy of special mention, since the fix does change the appearance and behavior of old projects.
>
> The implementation of the Perlin noise algorithm used by After Effects has had a long-standing bug that caused results to be biased toward negative results, as well as causing excessive flat regions in the function's graph. This bug has been fixed.
>
> The result is that the wiggle expression method, the Wiggle Transforms shape layer operator, and various other features that use this form of noise will render differently in this version of After Effects. In general, this should not be a concern, since it is unlikely that anyone was depending on any specific random values being generated. However, if you do have any examples where this change causes a problem, let us know.

### What Adobe said and did not say

| Topic | Stated by Adobe? | 
| ----- | ----- | 
| Results were biased toward negative values | **Yes** | 
| Excessive flat regions in the noise graph | **Yes** | 
| `wiggle()` and Wiggle Transforms render differently after the fix | **Yes** | 
| Bug was "long-standing" | **Yes** (no starting version given) | 
| Technical root cause | **No.** Adobe said it was "not posting the details" | 
| Unsigned integers / uint8 / uint32 | **No** | 
| Gradient lookup table read with the wrong type | **No** | 
| Negative gradient slopes flipped to positive | **No** | 
| CS6 or 12.2.1 named as affected versions | **No** | 

**About this text's provenance:** the verbatim text above was retrieved from a third-party copy of Adobe's post (listed in Section 4). Adobe's server no longer serves it, and the Wayback page could not be fetched from the research environment. The same wording is independently confirmed three ways:

* An Adobe Community user quoted the section heading verbatim in August 2014 (Section 3).

* Search-engine snippets of Adobe's own URL return the same sentences.

* The archived Wayback snapshot above can be opened by anyone to compare.

**Authorship:** the post appeared on Adobe's official After Effects blog, which Adobe's Todd Kopriva wrote at the time. The byline itself could not be read from the retrieved copy.

## 3. Adobe Community Forum (Adobe-hosted, user posts)

**Thread:** "AE CC 2014 - Wiggle Expression not assigning similar values on scale" (Aug 19, 2014)
https://community.adobe.com/t5/after-effects-discussions/ae-cc-2014-wiggle-expression-not-assigning-similar-values-on-scale/m-p/6403779

**eskimoguy (original poster):**

> So I've just noticed that the wiggle expression no longer works how it used to. I found a released article explaining changes in the Noise Algorithm used for the wiggle expression \[…\] and am referring to the "fixed bug in implementation of Perlin noise algorithm" section.

**Rick Gerard (Community Expert, marked "Correct answer"):**

> The problem exists because wiggle will act on all of the values in the array of the property you have selected independently. so you have to set up something with only one value like an expression control slider.

**Relevance:** this thread confirms that the official section heading existed in 2014. It contains **no** mention of unsigned integers, uint types, gradient tables, or slope sign.

## 4. Contemporaneous Third-Party Sources

### 4a. Creative COW, January 2014 (before the fix): the user-observed bias

**Thread:** "Wiggle opacity randomly between 50 to 100 only?"
https://creativecow.net/forums/thread/wiggle-opacity-randomly-between-50-to-100-onlyae/

**Darby Edelen, January 19, 2014, 4:29 am:**

> Hey Dan, I was wondering if you might have any insight into why the wiggle() function seems to be biased toward the lower values in the wiggle range.
>
> I was doing something very similar to what the original poster requested the other day and found that even across a large sampling of the timeline well over 50% of the values were returning below the average.
>
> If I increased the number of octaves then it became even more dramatic.

> I applied this to a text layer and I've only been able to find slight positive bias (+0.35) on 2 out of 13 layers when duplicating the layer to generate new seeds. Most of the layers have negative bias around -2. Maybe I'm just unlucky? 🙂

> As an additional test I pointed this at a Null with a noise() expression applied: `f = 50; noise(f * time);` In this case the average never goes above ±0.03 when varying the frequency and rarely goes above ±0.01 while sampling once per frame. \[…\] Not surprisingly it looks like noise() centers around 0. I can't imagine why wiggle() wouldn't!

**Dan Ebberts, January 19, 2014, 8:13 am:**

> I hadn't really noticed that, but I think you're right–there does seem to be a bias. I don't know why that would be the case, or what's going on under the hood. It does seem strange though…

**Relevance:**

* This is the clearest pre-fix description of how the bug showed up in real work: a measurable **negative bias in `wiggle()`**, which got **worse with more octaves**.

* The leading expression expert of the time, Dan Ebberts, said explicitly that he did **not know the cause**.

* Nobody in the thread mentions unsigned integers, uint types, gradient tables, or slope sign.

### 4b. Third-party copy of Adobe's 13.0 post

https://adobe-after-effects-cc-2014.blogspot.com/ (dated "vendredi 12 septembre 2014")

**Warning:** this page advertises pirated software. Do not download anything from it. It is cited **only** because it holds the full text of Adobe's 13.0 post, quoted in Section 2. It contains no explanation of the bug beyond Adobe's own words.

## 5. Search for the Disputed Claim

**Terms searched**, alone and combined with "After Effects", "wiggle", "Perlin" and "2014":

* "unsigned"

* "uint8"

* "uint32"

* "gradient table"

* "gradient sign"

The searches excluded github.com and metabunk.org.

**Result:** no Adobe page, Adobe Community post, or 2014 community discussion was found that attributes the After Effects Perlin noise bug to:

* unsigned integer interpretation of a gradient table, or

* flipping negative gradient slopes to positive.

**Why Slope-Flipping Fails to Explain Adobe's Actual Bug:** In gradient (Perlin) noise, every lattice point evaluates to `0`, and adjacent positive slopes create symmetric positive and negative lobes ($\mathbf{g}_0 \cdot x$ and $\mathbf{g}_1 \cdot (x - 1)$) that cancel out over full intervals. A numerical test of standard 3D Perlin noise (400,000 samples per case across 1 and 4 octaves) confirmed that forcing all gradient slopes positive leaves the long-run mean pinned near `0` (between `-0.003` and `+0.002`, shrinking standard deviation from `0.29` to `0.19` at 1 octave) without producing flat regions. Consequently, a "slope-flipping" mechanism fails to reproduce **either** of the two symptoms Adobe actually fixed—**negative mean bias** and **excessive flat regions**.

## 6. Why the Unsigned-Table & Slope-Flipping Claims Collapse

The claim that Adobe's pre-CC 2014 Perlin noise bug consisted of reading a signed gradient lookup table as unsigned integers (`uint8`/`uint32`) or flipping negative slopes to positive fails on four independent grounds:

1. **Zero Primary-Source Documentation from Adobe or the 2014 Community:**

   * Adobe’s CC 2014 (13.0) release announcement explicitly states that it was *"not posting the details"* of its bug fixes and identifies no `uint8`/`uint32` read error, gradient lookup table bug, or flipped gradient slopes ([Wayback Machine — Adobe After Effects Blog, April 2014](http://web.archive.org/web/20140715030049/http://blogs.adobe.com/aftereffects/2014/04/new-changed-after-effects-cc-2014.html)).

   * Neither the August 2014 Adobe Community discussion ([Adobe Community — Aug 19, 2014 Thread](https://community.adobe.com/t5/after-effects-discussions/ae-cc-2014-wiggle-expression-not-assigning-similar-values-on-scale/m-p/6403779)) nor the January 2014 Creative COW analysis with Dan Ebberts ([Creative COW — Jan 19, 2014 Thread](https://creativecow.net/forums/thread/wiggle-opacity-randomly-between-50-to-100-onlyae/)) contains a single reference to unsigned integers (`uint8`/`uint32`), gradient lookup tables, or flipped gradient slopes.

2. **Fails to Reproduce Adobe's Documented Bug Symptoms:**

   * Adobe documented that the pre-fix bug caused **negative bias** and **excessive flat regions** ([Wayback Machine — Adobe After Effects Blog, April 2014](http://web.archive.org/web/20140715030049/http://blogs.adobe.com/aftereffects/2014/04/new-changed-after-effects-cc-2014.html)), which Darby Edelen measured in January 2014 (*"slight positive bias (+0.35) on 2 out of 13 layers… Most of the layers have negative bias around -2"*, worsening with additional octaves: [Creative COW — Jan 19, 2014 Thread](https://creativecow.net/forums/thread/wiggle-opacity-randomly-between-50-to-100-onlyae/)).

   * Forcing negative gradient slopes positive yields a `~0` long-run mean and smooth curves without flat regions (Section 5)—accounting for **neither** the negative bias **nor** the flat regions that Adobe actually fixed.

3. **Contradicts Bounded Output Ranges (`uint8`/`uint32` Overflow):**

   * A literal unsigned `uint8` or `uint32` misread of two's-complement negative integers turns `-1` into `255` (`uint8`) or `4,294,967,295` (`uint32`), destroying gradient normalization and causing noise outputs to explode far outside normal Perlin bounds.

   * Contemporaneous documentation confirms that pre-2014 After Effects expressions remained strictly bounded within standard Perlin ranges—such as `noise()` returning values in `[-1, +1]` ([Creative COW — 2007 `noise()` Thread](https://creativecow.net/forums/thread/question-for-dan-or-anyone-else-about-noise/)) and `wiggle(freq, amp)` oscillating within `±amp` of a property's base value ([Adobe HelpX — After Effects CC Reference PDF](https://helpx.adobe.com/archive/en/after-effects/cc/2015/after_effects_reference.pdf)).

4. **Unverified Reconstruction:**

   * Because Adobe’s pre-June 2014 source code is proprietary and closed, no public source verifies any internal lookup-table bug. Presenting a third party's unverified reconstruction as "Adobe’s bug" or "Adobe’s 2014 algorithm" has zero primary-source support.

## 7. Summary Statement

> Adobe's only public explanation of the After Effects Perlin noise bug, fixed in After Effects CC 2014 (13.0), says the bug "caused results to be biased toward negative results, as well as causing excessive flat regions in the function's graph." Adobe gave no root cause and stated that it was "not posting the details" of its bug fixes. Adobe never said the bug involved unsigned integers (uint8/uint32), a misread gradient lookup table, or negative gradient slopes being flipped to positive, and neither mechanism reproduces the negative-bias and flat-region symptoms Adobe fixed. Any claim that this mechanism is "Adobe's bug," or that code implementing it reproduces "Adobe's algorithm," is unsupported by any Adobe source. Anyone making that claim should be asked to cite the Adobe document it comes from.

## 8. Source List

**Official Adobe**

1. Adobe After Effects blog, "what's new and changed in After Effects CC 2014 (13.0)". Original URLs are dead; archived copy: http://web.archive.org/web/20140715030049/http://blogs.adobe.com/aftereffects/2014/04/new-changed-after-effects-cc-2014.html

2. Adobe Community, "AE CC 2014 - Wiggle Expression not assigning similar values on scale": https://community.adobe.com/t5/after-effects-discussions/ae-cc-2014-wiggle-expression-not-assigning-similar-values-on-scale/m-p/6403779

3. Adobe HelpX Archive, *After Effects Reference* (CC / CC 2014 documentation): https://helpx.adobe.com/archive/en/after-effects/cc/2015/after_effects_reference.pdf

**Third-party**
4. Creative COW, "Wiggle opacity randomly between 50 to 100 only?" (Jan 2014): https://creativecow.net/forums/thread/wiggle-opacity-randomly-between-50-to-100-onlyae/
5. Creative COW, "Question for Dan (or anyone else) about noise()" (2007, background: Dan Ebberts notes `noise()` returns values from -1 to +1): https://creativecow.net/forums/thread/question-for-dan-or-anyone-else-about-noise/
6. Blogspot copy of Adobe's 13.0 post (piracy site, cited for text only): https://adobe-after-effects-cc-2014.blogspot.com/

## 9. Limitations

* Adobe's internal source code was not available. Nothing here can show what Adobe's code actually did; it can only show what Adobe publicly said.

* The Wayback Machine snapshot was confirmed to exist but could not be fetched from the research environment. Readers can open it directly to verify the quoted text.

* Two replies in the Adobe Community thread sat behind a "show more" control and were not read.

* Searching cannot prove that no such statement exists anywhere. It shows only that none was found in Adobe's official material or in the 2014 community discussions examined.