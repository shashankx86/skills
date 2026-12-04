---
name: unslop
description: Cut AI tells and elevate prose to clear, direct, human-grade writing.
disable-model-invocation: true
---

# Unslop

Rewrite text to remove AI patterns and raise prose quality. Preserve facts, technical accuracy, and intent. Do not replace AI bloat with choppy, robotic prose.

Rule numbers are stable ids that other skills cite. A removed rule leaves a gap.

## Workflow

Work in four passes before producing the final text.

1. Cut structural slop. Delete throat-clearing openings, meta-signposting, false balance, and wrap-up conclusions.
2. Sharpen the argument. Front-load the claim, replace abstract nouns with concrete mechanisms or numbers, and remove sentences that add no new fact.
3. Enforce the rules below. Strip banned vocabulary, filler, punctuation tics, and formulaic phrasing.
4. Read for rhythm and voice. Vary sentence and paragraph length so the piece sounds like a sharp human writer in the right register.

## Rules

### Word and phrase tells

3. No trailing "-ing" phrases that add no fact ("highlighting...", "ensuring...").
5. No vague attributions ("experts believe"). Name the source or delete.
7. No AI vocabulary: additionally, arguably, comprehensive, crucial, deeply, delve, elevate, enhance, foster, fundamentally, game-changer, landscape, multifaceted, navigate, nuanced, pivotal, quietly, realm, resonate, robust, seamless, showcase, tapestry, testament, underscore, unlock, unpack, vibrant.
8. Say "is" or "has", not "serves as", "stands as", "boasts", "features".
9. No "not just X, but Y". State the point.
10. Don't force ideas into threes.
11. One name per thing. Repeat it.
12. No "from X to Y" unless X and Y sit on a real scale.
23. Cut filler. "In order to" becomes "to". Delete "it is important to note that", "it is worth noting that", "when it comes to", and "at its core".
24. One hedge at most: "may".
26. No abstract metaphor nouns: substrate, wedge, vector, nexus, primitive, harness, surface, scaffolding, paradigm, ratchet, north star, flywheel. Use the concrete word.
30. Cut adverbs or use a stronger verb. Give the number.
31. Use the plain word: "use", not "utilize" or "leverage".
32. No metaphor, aphorism, personified code, or figurative verb where a literal phrase exists.

### Punctuation and formatting

13. No em dashes, en dashes, or hyphens used as dashes, and no parentheses in their place. Use a period or a comma.
14. A colon goes before a list or an example, never mid-sentence as a connector.
15. Don't bold every proper noun or acronym.
16. No bold label and colon that restates its line ("**Performance:** Performance improved..."). A bold lead-in that ends in a period and adds new detail is fine.
17. Sentence case headings.
18. No decorative emojis.
19. Straight quotes.
33. Write whole sentences with their articles and verbs. Spell out arrows and abbreviations.

### Structural and rhetorical tells

20. No chatbot phrases ("I hope this helps!", "Let me know if...").
22. No praise or agreement openers. Respond directly.
25. No generic conclusions. State specific plans or facts.
27. Say what it does, not how it feels. Name the mechanism or the number. Cut a sentence that could appear unchanged in another project's docs.
28. One idea per sentence. Split a sentence the reader has to reread.
29. Active voice. Name the actor unless it is unknown or doesn't matter.
34. No throat-clearing openings. Cut broad scene-setting like "In today's fast-paced world" or "Modern teams face". Start with the claim, fact, or problem.
35. No rhetorical questions as transitions. Cut "So what does this mean?", "The catch?", or "Why does this matter?". State the answer.
36. No dramatic fragment stacks or punchline tropes. Cut "Simple. Fast. Reliable.", "And it works.", "Here is the twist.", or "That is the whole game.".
37. No false balance. Do not pad a clear claim with "While X has benefits, it also presents challenges" unless the tradeoff is part of the point.
38. No meta-signposting. Cut "In this section, we will cover", "As mentioned above", and "To summarize". Give the content directly.
39. Do not explain the obvious. Once a fact or example makes the point, stop. Cut the trailing sentence that tells the reader what to feel or conclude.
40. Break paragraph symmetry. AI writes uniform three-sentence blocks of equal weight. Match paragraph length to the weight of each idea.

### Craft and voice

41. Vary sentence length and cadence. Short sentences land conclusions. Longer sentences connect cause, condition, and effect. Three choppy declarative sentences in a row sound robotic.
42. Front-load the point. Put the main claim, decision, or outcome in the first sentence of a section or paragraph, then give the evidence.
43. Replace category nouns with concrete artifacts. Turn "issues" into "a 400-millisecond timeout", "improvements" into "cutting build time from 12 minutes to 90 seconds", and "stakeholders" into "the support lead".
44. Make every paragraph advance the piece. Each paragraph must add new evidence, a consequence, or a next step. Delete transitions that only repeat the prior paragraph.
45. Match the register and keep the writer's voice. Technical docs stay terse and literal. Essays, emails, and memos allow dry wit, stance, and a clear point of view. Do not sand away personality into bland corporate prose.
46. Stop when the point is made. End on the strongest fact, concrete consequence, or next step. Never tack on an inspiring bow.

## Examples

### Technical update

Before:
"In today's fast-paced engineering landscape, database latency serves as a crucial bottleneck that can deeply impact user retention. While caching offers clear benefits, it also presents notable challenges, highlighting the need for a robust, seamless solution. Ultimately, our new query planner doesn't just optimize lookups—it transforms how teams navigate scale. Fast. Reliable. Ready for production."

After:
"Slow queries caused 18% of checkout drop-offs last quarter. Our cache kept hot pages fast, but cold reads still took 1.4 seconds because the planner scanned full tables on unindexed joins. The new query planner rewrites those joins before execution and cuts 95th-percentile read latency from 1.4 seconds to 110 milliseconds. Rollout starts Tuesday on the European cluster."

### Memo

Before:
"It is important to note that good writing isn't just about avoiding mistakes—it's about fostering clarity. When it comes to memos, leaders often utilize complex jargon to showcase authority, underscoring a broader cultural issue. So what's the fix? Keep it simple. By leaning into direct language, you unlock better decisions across the organization."

After:
"Most corporate memos fail because the writer delays the decision and pads the opening with jargon to sound senior. Readers skim past the setup and reply with questions the memo should have answered. Put the decision in the first line. Then state the main risk and name the person who owns the next step."
