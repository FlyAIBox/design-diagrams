# ASD-STE100 Rules for Diagram Copy

Apply ASD-STE100 (Simplified Technical English) discipline to every piece of English text in a diagram: node labels, arrow verbs, legend entries, notes, and captions. STE is a controlled language built for aerospace maintenance documentation, where a misread instruction can kill. A diagram reader is in the same position as an STE reader: no back-channel, no author to ask "did you mean X or Y?"

Scope note: this file paraphrases STE rule categories. It does not reproduce the standard's text or its ~900-word approved dictionary, which ASD does not permit redistributing. For certified STE compliance, obtain the standard at [asd-ste100.org](https://www.asd-ste100.org/). A useful agent-oriented adaptation is [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill).

## Why STE for diagrams

- Diagram copy has no surrounding prose to disambiguate it. Every word must carry exactly one meaning.
- Karpathy's observation (x.com/karpathy/status/2105819303471976479): LLMs are well-versed in STE and output in it is markedly more readable; for descriptive text "80% of the way to ASD-STE100" is a workable softening because the full spec is stringent.
- These rules reinforce the existing glossary rule: one object, one name, everywhere in the Diagram Set.

## Strict rules (apply to all diagram text)

**Word choice**
- One word, one meaning, one part of speech across the entire Diagram Set. Never rotate synonyms for variety — synonym rotation reads as a semantic distinction.
- Prefer the plainer, shorter, more common word over a formal or rare synonym.
- Use a verb for an action, not a noun derived from the verb ("validate the SVG", not "perform validation of the SVG").
- Avoid phrasal verbs (set up, spin up, kick off, roll out). Their meaning is not predictable from the parts and translation systems mishandle them.

**Arrow verbs and relation labels**
- Active voice, simple present, one verb per arrow: `writes`, `reads`, `triggers`, `returns`.
- The arrow's source is the grammatical subject. If you cannot name the actor, the relation is not understood yet — go back to the semantic brief.

**Notes, captions, and legend text**
- Active voice. Passive only when the actor is genuinely unknown or irrelevant.
- Simple tenses only (simple present, simple past, simple future). No present perfect, no compound auxiliary constructions.
- One statement per sentence. Maximum ~20 words for instructions, ~25 for descriptive text.
- No semicolons. Write separate sentences.
- Do not drop verbs, subjects, or articles from sentences to save space — ellipsis creates ambiguity, not clarity. Shrink the idea, not the grammar.
- No hedge stacks ("may potentially"), no marketing adjectives ("powerful", "seamless").
- Keep modality. "may have failed" must not become "failed" — precision about uncertainty outranks tense simplification.
- Put sequences and conditions in numbered lists or ordered flows, never buried mid-sentence.

**Noun clusters**
- Cap noun clusters at 3 words. "agent session state store" → "store for agent session state", or split the node.

## Relaxed rules (labels only)

Node labels and legend keys are naming, not sentences. They may be noun phrases without verbs or articles (`Config Loader`, `Retry Queue`). The one-meaning-per-word and 3-noun-cluster caps still apply.

## Interaction with existing skill rules

- Canonical English terms preserved under the "precise domain language" outcome are exempt from the plain-word preference — a domain term is never replaced by a plainer non-term.
- Chinese copy follows the same spirit (one term one meaning, short sentences, active voice, one statement per sentence) but STE's grammar rules are English-specific. The verb-over-nominalization rule transfers directly: 「压缩上下文」, not 「执行上下文压缩操作」.
- For agent-facing text (tool descriptions, error messages) apply these rules strictly; for human-facing prose the vocabulary rules are directional only.
- When shorter STE phrasing would lose a required condition or scope qualifier, keep the longer phrasing. Never silently simplify away a fact.
