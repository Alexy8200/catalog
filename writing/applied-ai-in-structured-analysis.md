# Applied AI In Structured Analysis

By Alex Yalen

## 1. Statement of the Problem.

Richards Heuer’s “Psychology of Intelligence Analysis” identifies dozens of cognitive traps that detectives and analysts can fall into. Heuer’s solution is a process called the Analysis of Competing Hypotheses. The ACH is a framework for analysts to use to test their own thinking, and these tests can’t happen without a large but focused core of theses to consider.

The generation of alternative theses alone seems unusually difficult. His work details why, but the central issue is that generation of ideas and evaluation of ideas must be taken as separate steps. Curiously, this is an excellent replication of the creative process.

I felt that Large Language Models like Anthropic’s Claude would be fantastic thesis generators. But I wanted more than that: I wanted a tool that would be an intentional intervention, like a mechanical “brake” that would force me to entertain situations or options I would be resistant to -- or simply hadn’t thought about at all.

## 2. The Tool: Concept and Design.

It is my experience that creativity is not an “on-off” proposition, but a continuous wave of inputs that trigger new questions, which lead to new insights. Creativity emerges from the tension between “divergent” and “convergent” thinking.

I define *divergent* as, “this doesn’t seem to have anything to do with X, but what if…”

I define *convergent* as, “this clearly has something to do with X, and…”

I specifically tasked Claude/Claude Code with modelling this process. I wanted a user to be able to explore ideas freely while also being able to return to their initial premise as cleanly as possible. I also wanted to be able to visualize connections between seemingly unrelated or distantly related thoughts, so I asked Claude to include tree-like branches to the diagram.

## 3. User Manual.

**Step 1.** User inputs premise. A premise can be anything: a research question, a sticky problem, a scenario, etc.

**Step 2.** User clicks the \<GENERATE\> button on the DIVERGENT side. Claude generates a half-dozen initial options stemming from the original premise. In this mode, Claude generates ideas pushing the envelope of “reasonable.” Some returns may seem silly or worthless, but even the worst idea has the potential to chain into other more relevant thoughts. The purpose of this step is simply to ignite a discussion.

If the user clicks \<GENERATE\> again, the AI will continue producing material. The user can add their own ideas as well.

**Step 3.** User exercises their judgment or curiosity and selects a thesis of interest. That thesis can be decomposed into follow-up steps, rationales, actions or situations.

**Step 4.** User, now satisfied with the options, is ready to move to the CONVERGE side. The objective of CONVERGE is to whittle back the expansive “what-if” mode into more direct or focused links to the original premise.

**Step 5.** When ready, User will click \<CONVERGE\>, which can be found on the bottom of the CONVERGE side.

**Step 6.** The \<CONVERGE\> function asks Claude to filter all the theories out and produce two conclusions: a “best fitting” version of events or explanations, and an alternative.

**Step 7.** Claude’s reasoning is spelled out in appendix-like fields.

**Critical notes.** These findings obviously do not constitute “proof,” or a “diagnosis” or anything beyond exploratory exercises. I simply wanted a vehicle to loosen up thinking – to intentionally thwart cognitive rut-like situations. More advanced versions might incorporate file attachments for additional context, or it might incorporate data visualizations as well as text.

## 4. Appendix

Note: these screenshots illustrate my use of the tool’s architecture to address a strategic problem I faced in my MBA coursework. While this specific demo focuses on commercial strategy, the app’s mechanism is agnostic; it would translate directly to forensic or regulatory work.

1. Initial Premise. What is the problem, scenario, or general question that an analyst is struggling with?

![Figure 1](assets/applied-ai-in-structured-analysis/figure-1.png)

2. Branches stem from the initial “divergent” generation process.

![Figure 2](assets/applied-ai-in-structured-analysis/figure-2.png)

These trees can go on indefinitely (within token limits.)

3. Once the user is satisfied with the raw volume of thinking, and wants to refocus the discussion on most-likely or better-fitting paths, they can simply tap \<CONVERGE\> and the output changes into map.

![Figure 3](assets/applied-ai-in-structured-analysis/figure-3.png)

Red shows AI’s favored logic; Blue shows its preferred alternative.

4. Appendices at the bottom attempt to explain AI’s reasoning by giving high-level views of how it made connections.

![Figure 4](assets/applied-ai-in-structured-analysis/figure-4.png)

Ultimately, the user receives the AI’s key conclusions. Red indicates the AI’s favorite option, and blue indicates its best alternative.

![Figure 5](assets/applied-ai-in-structured-analysis/figure-5.png)
