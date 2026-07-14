# Writing fresh by format: tone, structure, self-check

When the job is to *write* (not just clean existing text), this calibrates voice
and structure to the format, then checks the draft. Adapted from PR/PM/dev
marketing practice. The core principle: write like you are explaining something
to a colleague over coffee, not presenting to a boardroom. Specific, opinionated,
conversational beats generic, safe, and identical to every other tech blog.

## Openings: lead with information, not enthusiasm

Bad: "We're thrilled to announce...", "Today we're excited to share...", "In this
post we'll explore...". Good: "We built X because Y kept breaking.", "Codemods
automate 70% of migrations. This gets you to 95%.", "Stripe's migration guide is
12,000 words. This gets it to 200 lines of code."

## Tone by format

**Technical post.** Voice: knowledgeable peer, not teacher. Assume the reader
knows the basics and wants specifics. Evidence: code, real numbers, real package
names. Length: complete but tight. Show the actual command and its real output,
including the edge case it warns about.

**Vision / opinion post.** Voice: opinionated builder with receipts. Assume a
skeptical reader who needs convincing. Evidence: real examples, before/after,
objections addressed head-on. Make the case, stay focused.

**Tutorial.** Voice: an experienced guide who has made the mistakes. Assume the
reader wants to follow along and copy-paste. Evidence: runnable steps, expected
output, common pitfalls. No missing steps.

**Product / marketing copy.** Replace superlatives with comparisons, "revolutionary"
with "different because", empty claims with a number, a named user, or a concrete
benefit. Cut the first paragraph if it is fluff (it usually is).

## Make it concrete

- **Specific details over vague claims.** "Query time dropped from 847ms to 12ms
  after adding the index" beats "performance is significantly improved." "Tested
  on Next.js, Remix, SvelteKit, and Astro" beats "works with popular frameworks."
- **Direct, confident language.** "This cuts migration time in half" beats "this
  may help you potentially improve your workflow."
- **Honest limitations.** "Won't catch dynamic imports; fix those manually" beats
  "handles all use cases." Stating the 5% it misses builds more trust than
  claiming 100%.
- **Conversational asides earn their place.** "You could write a 400-line script
  for this. We did. It broke on Unicode."

## Structure

- **Start with the punchline**, not a roadmap of the article.
- **Subheadings are scannable statements**, not labels. "Why codemods aren't
  enough" beats "Background."
- **Show, don't just tell.** A real command with real output beats "the process
  is simple and efficient."
- **Break up walls of text:** a subheading every 2-3 paragraphs, code blocks to
  rest the eye, lists for 3+ related items, blockquotes for real callouts.
- **End with an action, not a summary.** "Try it: `prpm install ...`" beats "In
  conclusion, we discussed..."

## Self-check before delivering

1. Would a human say this out loud? If not, rewrite.
2. Is every claim backed by evidence? If not, add specifics or cut the claim.
3. Could this sentence appear in any other company's blog? If yes, make it
   specific.
4. Does it assume the reader is dumb? If yes, trust them more.
5. Am I hedging because I'm uncertain? If yes, verify or own the uncertainty.
6. Is this a transition I can delete? Delete it.
7. Does it open with enthusiasm instead of information? Lead with the info.

## Quick fixes

- **Too formal:** "utilize" → "use", "in order to" → "to", "at this point in
  time" → "now", "for the purpose of" → "to". Cut "very", "really", "quite",
  "actually", and every other empty intensifier (the full adverb rule is
  pattern 34 in `patterns.md`; keep adverbs that carry information).
- **Too generic:** add a number, name a real project, include a code example,
  mention a concrete edge case, quote real feedback.
- **Too salesy:** superlatives → comparisons, "revolutionary" → "different
  because", "amazing" → the specific benefit, remove exclamation points, cut the
  first paragraph.

Good writing is revision. First draft: get ideas down. Second: cut 30%. Third:
add specifics. Fourth: read it aloud. If you wouldn't say it in a GitHub issue
comment, don't put it in the piece.
