# ConstructEd 2026 Submission Draft

## Project name
**WhyGraph — Learn the Reason, Not Just the Answer**

## Tagline
A misconception-diagnosing tutor that maps *why* a learner is stuck, then repairs the exact prerequisite gap with Socratic hints instead of giving away the answer.

## Track
Machine Learning / AI Workflow + App/Software Development
Themes: Understand and Diagnose; Explain and Explore; Support and Empower

---

## Inspiration / The educational problem

Grades can stay high while real understanding quietly falls. A student can memorize that "multiply the fractions" or "the mitochondria is the powerhouse" and still be unable to use the idea one week later, in a new context, or when the question is phrased differently. Most learning tools reinforce this trap: they mark an answer right or wrong, show the correct answer, and move on. The learner copies the answer, feels done, and the underlying misconception survives untouched.

The real problem is rarely the final step. It is a missing or wrong link earlier in the chain: a learner who thinks heavier objects fall faster, who treats a fraction as two separate whole numbers, or who believes correlation proves causation will keep producing confident, wrong reasoning no matter how many correct answers they are shown. Teachers know this, but diagnosing each student's exact broken link, one by one, does not scale in a classroom of thirty.

WhyGraph starts from a simple claim: **before we explain, we should diagnose.** Understanding is a graph of connected ideas; learning fails at specific edges. Find the broken edge, repair only that, and the rest of the graph starts working again.

## What it does

WhyGraph is an AI tutor built around a misconception graph rather than an answer key.

1. **Diagnose, don't grade.** The learner answers a short question *and explains their reasoning in one sentence*. WhyGraph reads the reasoning, not just the final answer, and matches it against a library of known misconceptions for that topic.
2. **Show the broken link.** The learner sees a small concept map: the ideas they have right in green, the one misconception highlighted, and the prerequisite idea it depends on. The problem becomes visible and specific instead of "I'm bad at math."
3. **Repair with Socratic hints.** Instead of revealing the answer, WhyGraph asks a sequence of small questions that create a productive contradiction with the misconception, then offers a concrete counterexample or mini-simulation. The learner has to rebuild the link themselves.
4. **Verify transfer, not memory.** After the repair, the learner gets a *different* question that needs the same repaired idea in a new surface form. Passing that — not repeating the original — is what marks the concept as understood.
5. **Teacher view.** Educators see an aggregated misconception map for the class: which broken links are most common, so the next lesson targets the actual gap instead of re-teaching everything.

## How we built it

- A misconception library structured as a graph: each node is a concept, each edge is a prerequisite, and each misconception is attached to the edge it breaks, with diagnostic prompts and counterexamples.
- An AI workflow that classifies the learner's written reasoning against the misconception library, selects the smallest repair sequence, and generates Socratic hints constrained to never state the final answer.
- A transfer-check generator that produces isomorphic questions — same underlying idea, different story, numbers, and phrasing — so memorization cannot pass.
- A lightweight web prototype demonstrating the full loop on a sample topic: diagnose → map → hint → counterexample → transfer check.

AI assistants and coding agents were used during development, as permitted by the hackathon; AI use is disclosed here and in the repository.

## Challenges we ran into

- **Not giving away the answer.** AI tutors naturally want to explain. Constraining the hint generator to ask questions and offer counterexamples — while still being helpful — required explicit guardrails and testing against "just tell me" prompts.
- **Diagnosis from one sentence.** A single line of reasoning is ambiguous. We combined the answer, the explanation, and a follow-up probe question before committing to a misconception, and we show the learner the diagnosis so they can correct it.
- **Transfer vs. repetition.** Generating questions that are genuinely different on the surface but identical underneath is harder than generating more of the same; we template the underlying structure and vary context deliberately.

## Accomplishments we're proud of

- A complete diagnose → repair → verify loop that treats the learner's reasoning as the primary signal, not their score.
- A concept-map view that turns "wrong" into a specific, fixable, named gap — which changes how learners talk about their own mistakes.
- A teacher aggregation view that makes misconception data actionable at classroom scale.

## What we learned

Learners do not resist being wrong; they resist not knowing *where* they are wrong. Naming the exact broken link — and proving the repair with a transfer question — turned frustration into curiosity in our testing. We also learned that the most valuable AI behavior in tutoring is often restraint: the best hint is the smallest one that lets the learner take the next step alone.

## Evaluation plan

- **Learning gain:** pre/post tests with transfer items (new surface, same concept), compared against an answer-revealing tutor baseline.
- **Diagnosis accuracy:** learner reasoning labeled by teachers vs. WhyGraph's misconception classification.
- **Persistence:** hint usage, retry rate after a wrong answer, and completion of the transfer check.
- **Teacher utility:** whether the class misconception map changes what teachers choose to re-teach.

## What's next

- Expand the misconception library beyond the prototype topic, starting with fractions, basic physics, and scientific reasoning.
- Classroom pilot with a teacher dashboard and printable misconception reports.
- Spaced re-checks: revisit repaired edges days later with fresh transfer questions to confirm the understanding lasted.
- Multilingual reasoning input so learners can explain in the language they think in.

## Built with
AI coding agents (disclosed), LLM-based reasoning classification and hint generation, concept-graph data model, web prototype.

## Links to add before submitting
- GitHub repository: [ADD]
- Prototype link: [ADD]
- Demo video (optional, recommended): [ADD]
