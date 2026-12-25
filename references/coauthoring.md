# Coauthoring and reader tests

Adapted for technical work from [Anthropic doc-coauthoring](https://github.com/anthropics/skills/blob/719bc4d770751e89b8937629f83a2f87bcdef070/skills/doc-coauthoring/SKILL.md). Follow the requested pace. A complete-draft request can run through all stages without intermediate approvals.

## 1. Gather context

Infer the document type, primary reader, prior knowledge, action or decision, scope, constraints and required template. Use supplied notes in any order. Read authorized sources, including existing docs and screenshots. Check whether a critical step is shown only in an image. Add a text equivalent from visible evidence when appropriate, or mark the gap outside the copy.

For complex work, keep a small working table of claim, source location, build/date, confidence and open question. Separate facts, proposals, decisions and exclusions. Identify dependencies, alternatives already considered, deadlines and reader objections. Do not expose internal negotiations in client copy.

Ask only high-impact questions left open after reading. In guided mode accept shorthand or links. Prefer “Does the 200 ms limit apply to every request or to p95?” over “Any other constraints?” Move forward when the remaining uncertainty can be isolated without changing the decision or procedure.

## 2. Develop the document

Use the existing outline or propose sections around reader questions. Start with the uncertain decision, behavioral contract or results. Write the summary last and put it where readers need it. Keep draft placeholders private.

For each major section:
1. Define the reader question and gather candidate facts, options, exceptions and evidence. Include credible objections when they affect the choice.
2. In interactive mode present distinct options with short labels. Let the user keep, combine, drop or add items in any wording. Otherwise curate them directly by relevance and evidence. Keep excluded facts that constrain claims visible as limitations.
3. Check what the chosen points leave unanswered. Draft just that section. Preserve approved content and terminology when applying feedback. Learn from direct user edits without transferring their facts to other sections.
4. Stop iterating when changes no longer improve understanding or accuracy. If edits circle, identify the unresolved choice or trim redundancy. Do not wait for section approval unless requested.

Read the assembled draft end to end. Reconcile summary, table totals, dates, terminology, scope, references and conclusions. Remove scaffolding and duplicated introductions. Retain warnings that readers need at separate points of use.

## 3. Test without the author's background

For a substantial standalone document or explicit reader test, select realistic questions including an edge case and one possible overinterpretation. Use about 5–10 for long documents. Derive expected answers and evidence from sources privately.

When independent testing is authorized and available, use a fresh reader subagent without prior conversation context. Give it only the intended audience, deliverable and neutral questions. No source notes, expected answers or hidden assumptions. Request an answer and passage for each, plus ambiguities, contradictions and assumed knowledge. Use read-only review, no external sharing. Otherwise perform a document-only self-check and identify it accurately if reporting the method.

| Reader | Example questions |
|---|---|
| Installer | Where do I start? What has to be true first? What happens at the exact limit? How do I know it worked? |
| Tester | Which build, sample and criterion apply? What was actually measured? Could I reproduce the verdict? |
| Customer | What is affected? What remains untested? What is scheduled, and what is guaranteed? |
| Approver | What decision is needed? Which alternative was ruled out and why? What is still open? |

Compare each answer to the source, including the cited passage. Classify gaps as missing evidence, missing text, contradiction or misleading inference. “Unknown” is correct for an intentionally unresolved issue. Fix only affected sections using supported material, then retest missed questions and dependent summaries. Stop when the text supports the intended answers or progress needs new evidence. For requested test reports give question, observed reading, evidence, correction and retest status. Never imply a product test was run.
