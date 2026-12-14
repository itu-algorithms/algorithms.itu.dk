---
layout: default
title: Theoretical Computer Science in the Age of AI
tagline: PhD course · Spring 2027 · IT University of Copenhagen
description: "PhD course at ITU, spring 2027: AI tools, Lean, recent AI-assisted results, and the theory of AI, for PhD students in theoretical computer science."
---

<figure class="portrait">
  <img src="hilbert.jpg" alt="Black-and-white photograph of David Hilbert in a wide white hat and pince-nez" width="437" height="592">
  <figcaption><i>Wir müssen wissen, wir werden wissen.</i> David Hilbert, photographed before 1912 (<a href="https://commons.wikimedia.org/wiki/File:Hilbert.jpg">public domain</a>).</figcaption>
</figure>

Research practices in theoretical computer science are being transformed by artificial intelligence.
Language models and agentic systems now take part in literature search, experimentation, proof discovery, and formal verification, and researchers at every career stage must adapt how they work.
At the same time, important results are being announced at a pace, and with a provenance, that the community has not yet learned to absorb:
bounds found by evolutionary search, open problems settled with the help of a chatbot, and claims that dissolve on closer inspection.
These results need to be digested by the community: read carefully, checked, placed in context, and explained.

The course has three strands.

- **Tools.** Participants get hands-on experience with current AI systems for research in theoretical computer science, including their failure modes.
  This includes the [Lean](https://lean-lang.org) proof assistant, its mathematical library [Mathlib](https://leanprover-community.github.io/mathlib4_docs/), and the computer science library [CSLib](https://www.cslib.io/), which increasingly serve as the means of checking machine-generated proofs.
  Participants learn to read and write basic Lean proofs, to find their way around Mathlib and CSLib, and to let AI agents produce formal proofs.
- **New results.** Each participant studies and reports on a recent advance in their own domain of interest that was obtained with AI assistance.
- **Theory of AI.** We develop the emerging theory of agentic machine learning, covering the expressive power of transformers, learning-theoretic models of language generation, cryptographic questions such as watermarking, and the verification of AI-generated claims.

## Practical information

- **When:** 10 Fridays, 12:30–16:00, starting with lunch:
  5, 12, 19, 26 February; 5, 12, 19 March; 2, 9, 16 April 2027
- **Where:** IT University of Copenhagen, Rued Langgaards Vej 7, 2300 København S. Room TBA.
- **Lecturers:** [Thore Husfeldt](https://thorehusfeldt.com) and Marco Carbone, IT University of Copenhagen
- **ECTS:** 5
- **Who:** PhD students in theoretical computer science and related areas, throughout the Øresund region and beyond
- **Sign-up:** <a href="https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=timivgh6hkC0THH1f3Fr2zUZc7HEW81Budy_BOabXxpUQVBHOVlTQVk0VUVZM0xVMk4wOTNWUFdQWi4u">[Register here]</a>. Deadline 15 January 2027.

## Programme

Weeks 1–2 introduce the tools: getting access, workflows, and failure modes, and a first introduction to Lean and Mathlib, which participants then practise between sessions.
From about week 3, each Friday is expected to roughly follow the same plan:

| Time        | Activity |
|-------------|----------|
| 12:30–13:00 | Lunch |
| 13:00–13:45 | Theory of AI: lecture |
| 13:45–14:00 | Break |
| 14:00–14:45 | New results: first participant presentation |
| 14:45–15:15 | Coffee break |
| 15:15–16:00 | New results: second participant presentation |

### Schedule

| Date | Programme |
|------|-----------|
| 5 February | 13:00 Marco Carbone: Introduction to Lean<br>14:00 Lean exercises<br>15:15 Thore Husfeldt: *Detecting even directed cycles in RP*, based on [Chen et al., arXiv:2609.12021](https://arxiv.org/abs/2609.12021) |
| 12 February | 13:00 Marco Carbone: More Lean<br>14:00 Thore Husfeldt: *Wir wissen!* The formalist project from Leibniz to Lean<br>15:15 TBA |
| 19 February | TBA |
| 26 February | TBA |
| 5 March | TBA |
| 12 March | TBA |
| 19 March | TBA |
| 2 April | TBA |
| 9 April | TBA |
| 16 April | TBA |

## Intended learning outcomes

After the course, the participant will be able to

- use current AI tools, such as chat models, research agents, coding agents, and proof assistants, in their own research in theoretical computer science;
- evaluate the output of such tools: check claims, proofs, and references, and recognise typical failure modes;
- reflect on and adapt their own research practice in light of these tools, including questions of credit, attribution, and responsibility;
- state and prove simple results in Lean using Mathlib, with and without AI assistance, and judge what a formal proof does and does not establish;
- read, check, and present a recent AI-assisted result, including an assessment of the AI's contribution;
- use AI tools to prepare the presentation of a recent result, such as summaries, worked examples, visualisations, or slides, and take responsibility for the correctness of what is presented;
- explain central results from the emerging theory of machine learning.

## Prerequisites

Mathematical maturity typical of a PhD student in theoretical computer science, usually from coursework in some of the following:
randomised algorithms, formal methods, discrete mathematics, graph theory, logic, data structures, and computational complexity.
No prior experience with Lean or with AI tools is required.

## Assessment

Pass/fail, based on

- attendance at all 10 sessions;
- a presentation of a recent AI-assisted result, including an assessment of the role the AI played in it;
- written peer feedback on other participants' presentations.

## Reading

Most of the reading will be chosen during the course, partly by the participants themselves, from results announced in the months before and during the course.
The following list indicates the kind of material we expect to read.

*Recent results obtained with AI assistance*

- J. Alman, V. Vassilevska Williams, [Truly subquadratic 3SUM and truly subcubic APSP via triangles in sparse lopsided graphs](https://arxiv.org/abs/2610.06783), arXiv:2610.06783, 2026. (Algorithm discovered by Claude.)
- OpenAI, [The Exponential Time Hypothesis is false](https://github.com/openai/math/tree/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026), preprint, October 2026.
- Claude (Anthropic), [A 2<sup>o(n)</sup> time algorithm for 3-SAT](https://github.com/anthropics/formal-math/tree/main/eth), preprint with Lean formalization, October 2026.
- OpenAI, [VP and VNP are different](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026), preprint, November 2026.
- Claude (Anthropic), [VP ≠ VNP over every field](https://github.com/anthropics/formal-math/tree/main/vp-vnp), preprint with Lean formalization, November 2026.
- OpenAI, [An upper bound of 9/4 for the matrix multiplication exponent](https://github.com/openai/math/tree/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026), preprint, October 2026,
  and [The matrix multiplication exponent is nine fourths](https://github.com/openai/math/tree/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026), preprint, November 2026.
- B. Romera-Paredes et al., Mathematical discoveries from program search with large language models, *Nature* 625, 2024. (FunSearch)
- A. Novikov et al., AlphaEvolve: A coding agent for scientific and algorithmic discovery, Google DeepMind, 2025.
- A. Nagda, P. Raghavendra et al., Reinforced generation of combinatorial structures: Applications to complexity theory, 2025.

*Lean, Mathlib, and CSLib*

- J. Avigad, P. Massot, [*Mathematics in Lean*](https://leanprover-community.github.io/mathematics_in_lean/), online textbook.
- The mathlib Community, The Lean mathematical library, *CPP* 2020.
- [CSLib](https://www.cslib.io/), the Lean computer science library ([GitHub](https://github.com/leanprover/cslib)).

*Theory of AI*

- W. Merrill, A. Sabharwal, The expressive power of transformers with chain of thought, *ICLR* 2024.
- J. Kleinberg, S. Mullainathan, Language generation in the limit, *NeurIPS* 2024.
- A. T. Kalai, S. S. Vempala, Calibrated language models must hallucinate, *STOC* 2024.
- M. Christ, S. Gunn, O. Zamir, Undetectable watermarks for language models, *COLT* 2024.
