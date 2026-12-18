# Uncertainty and Invalidity: Layering Algorithms with Questionable Data

September 26, 2026

By Alex Yalen

Late last week, the [**MIT Technology Review**](<https://www.linkedin.com/company/mit-technology-review/>) published a story about an AI/ML-boosted polygraph. [**The Pentagon is spending ~$30M to develop new deception-detectors**](<https://www.technologyreview.com/2026/09/25/1145144/pentagon-ai-lie-detector/>), in the hopes of cracking down on leaks (and, one presumes, other security discrepancies.)

Because it’s a niche use-case, the story didn’t get a lot of traction. I think that’s a mistake.

The story speaks to the problem of compounding “uncertainty and invalidity” – to quote from the article directly. This is something that now affects anyone who interacts with AI, putting information in, extracting meaning out.

I am not involved in insider-threat detection. But if I were, I would raise the following points, all of them rooted directly in the National Research Council’s landmark 2003 [**“Polygraph and Lie Detection” report.**](<https://www.nationalacademies.org/read/10420>)

The Department of War’s investment rests on three assumptions:

1. That the polygraph is interpretable,

2. That an AI/ML solution is capable of augmenting or sharpening that interpretation,

3. That human examiners can reliably interpret the entire stack.

There is a critical, non-technical fourth point:

An “AI/ML Lie Detector” sounds incredibly menacing. It *is* menacing. And this might be its real value – to coerce and enforce discipline through fear of the tool. The MIT article raises this point, too. This is a policy preference, not science. Can it work? Possibly.

Let me test my own premises.

**1. Can the poly be interpreted?**

The NRC report notes the polygraph performs well above random chance in specific-incident investigations (“did you take a pen from the office?”) but reliability degrades as questions get broader (“are you working for a foreign intelligence service?”)

Dozens of factors weigh on any specific poly result. Everything from pre-existing health conditions to examiner demeanor to the structure of interview questions can make a difference. Directly linking one question to a deceptive answer is extremely difficult, and multiple experienced examiners can still draw different conclusions from the same charts.

The interpretability question can only be answered as, “it depends.” It depends on the objectives of the people running the poly; it depends on the examiner; it depends on the subject themselves.

One of the FBI/CIA's most famous and complex Soviet defector cases ([**the Nosenko case**](<https://vault.fbi.gov/yuri-nosenko/yuri-nosenko-part-01-final/view>)) involved four polygraph tests, all of which the Agency invalidated.

**2. Can AI/ML augment or sharpen deception detection?**

The obvious goal of combining AI/ML and the poly is to increase the sensitivity and accuracy of the test by finding patterns that human observers miss. This is similar to how AI/ML is applied in biomedical fields.

The fundamental problem is whether a polygraph produces meaningful information in the first place. The NRC goes into some depth about how poorly deception is understood from a physiological perspective.

One has to wonder: just because AI/ML can pick up subtle and specific medical patterns, what value does that information actually have?

Finding patterns in a data set is not the same as intelligence analysis.

**3. The human factor is uncertain, too.**

I’ll start with some good news: [**Researchers at UC-Irvine have begun demonstrating that humans plus AI/ML can reduce error rates**](<https://www.pnas.org/doi/full/10.1073/pnas.2111547119>) in a statistically meaningful way when deployed together, essentially backstopping each other’s cognitive blind spots. This has obvious positive implications for counterintelligence/insider-threat work.

Now the more troubling news, specifically pertaining to the polygraph: the NRC found that human examiners – even experienced ones -- could tilt the result of a polygraph at all phases of the exam (pre-, during-, interpretation.)

Furthermore, a literature review of American espionage cases from 1947-2007 does not show the poly as decisive in any single instance. Most typically, the insider threat was undone by their own psychological instability, intimate partners or good old-fashioned tradecraft (surveillance, recruiting adversary sources, etc.)

**4. The governance nightmare.**

What happens, for example, if three human examiners disagree with the AI/ML results? If humans suspect the machines are mis-calibrated or wrong for some other reason, they would have to troubleshoot the entire polygraph and AI/ML stack, together and independently, also independently of the subject, who would then have to be re-tested.

This is just one example of how “uncertain and invalid” shows up in practice.

**5. Mystique is power.**

The NRC was clear that the poly and its operators form a “mystique,” with researchers even describing the complex as a “priesthood.” The machine’s ability to induce or compel fear-based compliance can work – but it only works as long as people are afraid of the machine.

Aldrich Ames is probably the most devastating “mole” in CIA history. His Soviet handlers advised him to treat the polygraph and the operator like a friend.

He passed.
