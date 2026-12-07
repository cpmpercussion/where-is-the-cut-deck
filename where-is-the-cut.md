---
title: "Where Is the Cut?"
subtitle: "Material Agency in Intelligent Musical Instruments"
author: Charles Patrick Martin, The Australian National University
date: "ACMC 2026"
# Loaded here (not via pandoc --include-in-header) because a command-line
# header-includes overrides this metadata field, which would silently drop the
# beamer-background.lua filter's preamble. The Makefile adds the deck dir to
# TEXINPUTS so lualatex finds this file from pandoc's temp build dir.
header-includes: |
  \input{beamer-sanzo288.tex}
title-slide-attributes:
  data-background-image: img/recording-p3-5.jpg
  data-background-size: cover
  data-background-opacity: "0.5"
---

## What is the boundary between performer and instrument? {background-video="video/9-coconstructing.mp4" background-video-loop="true" background-video-muted="true" background-size="cover" background-opacity=0.4}

<!--
SPIKE v0 (6 Dec 2026). Tue 8 Dec, 11:00am, Papers 4, Seminar Room 460 (Bldg 51).
20 minutes of talking: questions are a separate block at the end of the session.
Next paper starts 11:25.
Timing targets are in each section's first :::notes block.

  0  Cold open + question            1:30
  1  Intelligent instruments / IMPSY 4:30   (from the Opening the Design Space deck)
  2  The dual feedback duet          6:00   (from Navigating Relational Agency)
  3  Andromeda is Coming / Hyphae    4:00   (new documentation: TODO Charles)
  4  Where is the cut?               4:00
     Thanks (questions come after the session's last paper)

Slide text here is placeholder dot points lifted from the two source decks and
the paper: Charles to rewrite. TODO markers show where media is still needed.
-->

<!-- ## A gap opens in the texture {background-video="video/9-coconstructing.mp4" background-video-loop="true" background-video-muted="true" background-size="cover" background-opacity=0.4}

Two musicians, two intelligent instruments, one duet.

- One of us heard **tight control**
- The other heard **control relinquished**

Same sound. Two stories.

:::notes
[0:00–1:00] Cold open, no instrument explanation yet. This is recording P4 from the dual feedback duet with Yichen Wang (Dec 2025).

TODO: decide whether to play the P4 sparse passage here (unmuted clip) or hold it for the "one texture, two readings" slide. Current background is the muted 9-coconstructing clip from the NIME deck.
::: -->

Most AI music tools **fix the boundary in the interface**: a prompt box, a generate button, a footswitch [e.g., @livinglooper:shepardson2025]

Narratives of AI agency borrow from **human–human** playing (band-mate) or **human–instrument** playing (tool)

Our AI instruments seem closer to **feedback instruments** [@feedback:magnusson2022; @kiefer2025feedbackmusicianship]

The claim of this paper: the boundary _moves_!

<!-- problem here is making a claim without setting up the gap, who is out there saying that an agential cut is FIXED? -->

<!-- I would like to be more candid at this point. This talk works through the main points and artistic practice of two recent papers (opening teh desing space and navigating agency, elaborates on the experience in another duo practice with Alexander Hunter that we will show today, and makes basically one extra point so far (it's a work in progress). The goal is to set up a richer (more interesting?) narrative of agency with AI musical instruments than only reflecting on existing human-human and human-instrument practice. 

The overall argument is to examine my intelligent instrument practices through a material agency lens where the new practices seem to deliver something extra.
What are the other touchpoints? I probably set up a practice a bit outside of current thrust of AI tools by not being prompt-based or engaging in collaboration in particular. The practice reflects more on feedback instruments than traditional human/human collaboration.
The argument is that, like feedback instruments, the interactive scheme is something quite new which demands a different musicality.
-->

:::notes
DISTILLED 6 Dec (placeholder dot points, Charles to rewrite). The gap is not that anyone says the cut is fixed. It is (a) that interfaces fix it materially, and (b) that the reference points for AI agency are borrowed from band-mates and tools. Feedback instruments are the third reference point.

[1:00–1:30] The question and the ending, up front (as in the abstract). Roadmap in one breath: the instruments, the duet with Yichen, the duo with Alexander, then what it means.
:::

## Finding a musicality of intelligent instruments

First-person artistic research drawing on recent work:

- *Opening the Design Space* ([NIME 2026](https://nime.org/proceedings/2026/nime2026_16.html))
- *Navigating Relational Agency* ([ArXiv:2611.13555](https://arxiv.org/html/2611.13555v1) _under review_)
- Andromeda is Coming duo _Hyphae_ with Alexander Hunter (playing today, 2:15pm)

this way of playing **demands a different musicality**, and that might be a skill for working with AI beyond prompting

:::notes
The candid slide, from Charles's comment on the previous slide. Goal: a richer narrative of agency with AI instruments than reflecting only on human–human and human–instrument practice. The practice sits outside the current thrust of AI tools: not prompt-based, not framed as collaboration with a partner.

Could replace the roadmap sentence on the previous slide; costs ~30 s if kept as its own slide.
:::

## Intelligent musical instruments {background-image="img/soundout2026-7.jpg" background-opacity=0.4}

instruments where an AI system **generates actions independently** of the musician's actions

:::notes
[1:30] Section 1, 4.5 minutes total. Everything here is compressed from the NIME 2026 "Opening the Design Space" talk.
:::

## IMPSY: a platform for intelligent musical instruments

:::::::::::::: {.columns}
::: {.column width="45%"}

- **IMPSY**: generative AI squeezed into a MIDI plug [@martin-opening-design-space:2026]
- **No sound**: listens to and speaks MIDI (and OSC and Serial)
- Small recurrent network (MDRNN) [@Martin2019], trained on my own playing in under 30 minutes
- **Small data** [@Vigliensoni:2022]: artists collect, curate, train, deploy

(try it - [charlesmartin.au/impsy](https://charlesmartin.au/impsy))

:::
::: {.column width="55%"}

![](img/gen-ai-system-diagram-light-on-dark.png)

:::
::::::::::::::

:::notes
[1:30–2:30] Definition + platform on one slide. Includes Continuator and Voyager; excludes mapping-only systems like Wekinator. Raspberry Pi, 15 USD on a Zero 2 W. Since June 2026 also an AUv3 app and a browser version, same model file.
:::

## Two years, five instruments, 15 performances {background-video="video/5-intelligent-setup.mp4" background-video-loop="true" background-size="cover"}

:::notes
[2:30–3:45] Play ~50 s WITH SOUND. This is the Intelligent Setup (S-1 + QuNeo + IMPSY on a Pi) which becomes "Agentier" in the duet.

Say over it: Volca → MicroFreak → S-1 → DAW → Setup; solo, duo and group free improvisation, 2024–2026; autobiographical design, tested at gigs.

Alternative clip: video/2-intelligent-microfreak.mp4 (also copied into this repo).
:::

## Fast interleaving as a new interaction technique 

:::::::::::::: {.columns}
::: {.column width="55%"}

Traditional call-and-response: the AI plays when I stop, listens when I play with a switchover of 2s.

Key idea from Opening the Design Space:

- Switch-over at **0.1 s**: interleaving, not turn-taking
- Not a separate "agent"; a **free-running process** I can guide but not fully control
- Any ordinary playing gesture takes over

:::
::: {.column width="45%"}
![](img/impsy-s-1-square.jpg)
:::
::::::::::::::

:::notes
[3:45–4:45] The key interaction detail for the whole talk. Usual call-and-response hand-over is seconds; at 0.1 s the AI changes timbre between phrases and between notes. "Like a free-running oscillator, feedback system, or sequencer."
:::

## The instrument grew around the model

:::::::::::::: {.columns}
::: {.column width="50%"}

- **One trained model**, through multiple instruments and two years
- Re-mapping replaced retraining
- Like a *trusted effects pedal* you get to know

**So the developing agency is not in the weights.** 

It is in the configuration and the relationship.

:::
::: {.column width="50%"}
![](img/s-1-midi-mapping-toml.jpg)
:::
::::::::::::::

:::notes
[4:45–6:00] The bridge from the design-space paper to the argument. In the NIME paper "didn't update the model" was a limitation; here it is the finding. The same file now runs on a Pi, an iPad and in a browser tab, so it can't be where the situated agency lives.
:::

## Make it an app! {background-video="video/7-impsy-ableton.mp4" background-video-loop="true" background-video-muted="true" background-size="cover" background-opacity=1}

:::notes
Brought in from the end of the Opening the Design Space deck. IMPSY on macOS next to Ableton Live. Spare still: img/impsy-app-ableton.png.
:::

## IMPSY AUv3 {background-video="video/6-impsy-auv3.mp4" background-video-loop="true" background-size="cover"}

:::notes
Also from the Opening deck. iOS and macOS, on the App Store since June 2026.
:::

## IMPSY in Chrome

:::::::::::::: {.columns}
::: {.column width="62%"}

![](img/impsy-web-chrome.png)

:::
::: {.column width="38%"}

![](img/impsy-web-train.png)

<https://charlesmartin.au/impsy-web/>

:::
::::::::::::::

:::notes
LIVE DEMO in Chrome: run a model, then train a new one in the browser.
Charles: not doing a demo here today, but happy to show people after.

Screenshots are IMPSY Web v0.2.0, captured 6 Dec 2026 with the demo model running: a fallback if the demo fails. These three slides are extra to the 4:30 budgeted for this section.
:::

## A tale of two AIs: 溯 (Sù) and Agentier {background-image="img/recording-p3-5.jpg" background-opacity=0.4}

**溯** (Yichen Wang): RAVE audio model with audio and latent feedback

**Agentier** (me): S-1 + QuNeo + IMPSY, gestural feedback at 0.1 s

Five performances, Nov–Dec 2025: two concerts, three recordings, 87 minutes [@wang-relational-agency:2026; @wang-huisu-dual-feedback:2026]

Method: diffractive discussion to find where we *differed* [@meeting:barad2007; @morrison2024entangle]

:::notes
[6:00] Section 2, 6 minutes total. From "Navigating relational agency in AI feedback musicianship: a diffractive dialogue" (Wang and Martin, under review) and the NIME 2026 music paper 回溯.

NB: we can cite this paper as arXiv:2611.13555

[6:00–7:00] Heterogeneous pair: audio AI on one side, gestural AI on the other. Feedback at three layers: inside each AI, between performer and instrument, between the two performers. Also performed at NIME 2026, London (26 June).

Spare images in img/: su-system-diagram.png, su-system.jpg, agentier-system.jpg, smcclablive-p1.jpg, deathless-wonder.jpg.
:::

<!-- ## Method: diffractive dialogue

- Each of us wrote **reflections** on the recordings
- Five recorded **dialogues**, reading each other's reflections through one another
- Where we *differed* was the data [@meeting:barad2007; @morrison2024entangle]

:::notes
[7:00–7:30] Keep to 30 s. First-person, practice-based. 23,206 words, more than two hours of discussion, all on Zenodo.
::: -->

## Control is relational

- "Control" meant **stability** to one of us and **divergence** to the other
- Over five performances our positions **swapped**
- The instruments did not change their behaviour

:::notes
[7:30–8:30] Results §1 of the paper.
:::

## Multiple readings of one texture {background-video="video/p4-sparse.mp4" background-size="cover" background-opacity=0.4}

One one moment of sparse texture:

- Charles: tight control over both instruments
- Yichen: offloading agency, to be regained later

"texture is the substrate through which control can be enacted" [@wang-relational-agency:2026]

:::notes
[8:30–10:15] Centre of the talk. PLAY THE P4 SPARSE PASSAGE here (~45–60 s).

Clip: P4 (19 Dec 2025, Take 2) 7:48–8:48, the "08:00" moment in Charles's reflection (RC L175) and D4 ~3:06–6:54. Loudest-to-quietest dip runs 7:50–8:45 (bottom at 8:10–8:40). Plays once WITH SOUND, 2 s fade out. Source: ~/Documents/ANU Research/2026 coconstructive apparatus media/20251219-coconstructed-take-2.mp4.
:::

## Cultivating a co-agent means navigating agency

- **Injection** (Yichen): a tap of noise to wake the RAVE feedback loop
- **Funnelling** (me): constant input filling the RNN's state to keep it steady
- Different approaches to a similar task.
- No presets: each performance is worked out from scratch

**Navigating agency** is a learnable skill

:::notes
[10:15–12:00] Results §3–5 folded into one slide. We came in expecting leading vs responding and threw it out: agency is a spectrum from stable to deviating, and moving along it, on your own instrument and across the ensemble, grew over the five performances. "Not a property you can design in; worked for through practice."

Open question to say out loud: is the instrument a co-agent here, or not another thing at all? The paper's wording is "maintaining instrumental agency". It sometimes feels like another party and sometimes does not, and that is not settled. This sets up the tool/teammate slide.
:::

<!-- new discussion AiC -->

## Andromeda is Coming {background-image="img/hyphae-0603-1.jpg" background-size="cover" background-opacity=0.6}

:::notes
[12:00] Section 3, 4 minutes total. New material since both papers.

Background: overhead still from SMCClablive #2 (3 June 2026). Alternatives: img/hyphae-0603-2.jpg (gold sun), img/hyphae-0603-3.jpg (purple), or the old img/ipad-perf-2.jpg.
:::

## Hyphae: two musicians with IMPSY instruments

:::::::::::::: {.columns}
::: {.column width="55%"}

- Duo with Alexander Hunter (since 2015); album *Hyphae* (Collected Resonances, June 2026)
- Me: iPad rig (IMPSY AUv3) (and sometimes Agentier). 
- Alexander: IMPSY on macOS driving Ableton Live

<!-- Same kind of model on both sides, where the duet with Yichen had different kinds of AI. -->

Model is the same on both sides, but embedded in different setups (AUM vs Ableton) and an existing creative practice.

Instruments support long form improvisation and recording.

:::
::: {.column width="45%"}
![](img/hyphae-1119-1-tall.jpg)
:::
::::::::::::::

:::notes
[12:00–13:00] SMCClablive #2 (3 June 2026) was the first public performance with the AUv3 app.

TODO Charles: add the further performances with dates and venues.
Photo: practice session, 19 Nov 2026 (both setups visible).
:::

## Hyphae Excerpt {background-video="video/10-hyphae-0603-excerpt-3.mp4" background-size="cover" background-color="#000"}

:::notes
[13:00–14:30] Plays WITH SOUND, not looped: SMCClablive #2, 3 June 2026, 72 s excerpt (overhead, projected sun).

Other clips in video/ (720p H.264, compressed from ~/Desktop/hyphae):
- 10-hyphae-0603-excerpt-1.mp4 (30 s, purple sun), -2.mp4 (38 s, gold sun)
- 10-hyphae-1119-excerpt-1.mp4 (31 s, practice 19 Nov, overhead), -2.mp4 (39 s, practice 19 Nov, wide)
A second clip from 19 Nov would show the later playing.
:::

<!-- ## More cuts in play {background-video="video/10-hyphae-1119-excerpt-2.mp4" background-video-loop="true" background-video-muted="true" background-size="cover" background-opacity=0.25}

- Three AI hand-offs running at once, in two bodies' worth of control
- I navigate **two** cuts of my own, plus the duo's
- Musician-to-musician interaction, mediated by two AIs
- TODO: one observation from the later performances

:::notes
[14:30–16:00] What the Andromeda work adds to the argument beyond the Wang–Martin duet. No diffractive dialogue has been done on this material, so present it as documentation and observation, not analysed findings.
::: -->

## Where is the cut? {background-image="img/intelligent-daw-aum-dhg.jpg" background-opacity=0.4}

Which is doing the playing and which is being played? How is that boundary drawn?

- Karen Barad's agential realism speaks of an **agential cut** at the boundary between "subject" and "object" within a phenomenon [@meeting:barad2007]
- In these instruments the cut is **mobile**, sliding continuously within one phenomenon
- (I argue) that the cut is audible, contestable and worked for in intelligent musical instrument performances

The music relies on that contest to be interesting!

:::notes
[16:00] Section 4, 4 minutes total.
[16:00–17:30] Be precise about the seam: "agential cut" is Barad's term, via entanglement HCI [@entanglement:frauenberger2019]. "The cut slides continuously, in real time, audibly, within one phenomenon" is the extension offered here: a revision of what an apparatus is.
Pretty sure an agential cut is the boundary between subject and object, am I wrong?
:::

## Other potential frames for AI in instruments

There's no shortage of frameworks for human-AI collaboration (in HCI), but I don't like them!

- **Teammate** [@seeber2020teammates]: the AI is another party you address
- **Supertool** [@shneiderman2020hcai]: not another party, and reliable, controllable, clean

**These instruments**: not (stably) another party, and *not* clean. Guided, never fully controlled.

:::notes
[17:30–18:30] The foil, now three-way. Keep it short for a computer music audience, who mostly already distrust both frames. (Charles says: "how do you know?")

- Shneiderman would agree with half of this: the AI does not have to be another thing. He argues against the teammate metaphor himself. Where we part: his supertools are meant to be predictable, and ours are not as "nice".
- Older version of the same argument: direct manipulation vs interface agents, Shneiderman vs Maes, 1997 [check citation, not in references.bib]. These instruments are a third answer: direct manipulation of something with its own momentum.
- Prompting puts the cut at the Enter key. Inline code completion is closer (no prompt) but still parks the cut at the Tab key: code persists, so a suggestion can wait and be reviewed. Music just exists and then moves on, so there is nowhere to put a gate.
- "Material agency" is the name for a non-other that pushes back: Pickering's dance of agency [check citation, not in references.bib].
:::

## A different musicality: a skill for post-prompting AI?

- Not specifying, not evaluating: **working inside the process** with an AI in there too
- Working into a state, cultivating it, sensing the cut, steering it
- I never stop playing: the AI is only heard through my playing

### Design for navigability, not transparency

- Build systems whose cut can be **felt and steered**
- Stateful, worked into, no preset

First-person musical practice is a way of knowing about human–AI collaboration that controlled studies cannot reach

:::notes
The one extra point (work in progress). Prompt-based AI asks for two skills, specifying and evaluating, and that is where the "anti-human" argument bites: the person stops making. Here the person never stops, and the model is trained on my own playing. Feedback instruments are the precedent for a scheme that demands a new musicality.

Scope it honestly: music has no correctness criterion, so unpredictability is a value. The claim is about exploratory, creative work, not all work with AI.

Timing: this is a new slide in a 4:00 section. Fold the next slide into its last 30 s if short.
:::

<!-- ## Design for navigability, not transparency

- Build systems whose cut can be **felt and steered**
- Stateful, worked into, no preset

First-person musical practice is a way of knowing about human–AI collaboration that controlled studies cannot reach

:::notes
[18:30–20:00] Design stance + research stance, then back to the opening: two people, the same sound, two stories. Not a failure of communication; it is the phenomenon.
::: -->

## Thanks! {background-video="video/9-coconstructing.mp4" background-video-loop="true" background-video-muted="true" background-size="cover" background-opacity=0.4}

:::::::::::::: {.columns}
::: {.column width="65%"}

::: {.questions}
**Questions?**

- IMPSY: <https://charlesmartin.au/impsy>
- Try it in a browser: <https://charlesmartin.au/impsy-web/>
- *Hyphae*: <https://collectedresonances.bandcamp.com/album/hyphae>
- Duet data: <https://doi.org/10.5281/zenodo.19395011>

With Yichen Wang and Alexander Hunter.

**Performance:** today at 2:15pm, Concert 2, Nickson Room: *Hyphae*, with Alexander Hunter.

:::

:::
::: {.column width="35%"}

![](img/qr-impsy.png){width="75%" style="display: block; margin: 0 auto;"}

:::
::::::::::::::

## References
