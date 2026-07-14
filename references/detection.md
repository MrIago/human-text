# Detection: what NOT to flag, and what to preserve

The patterns in `patterns.md` cut both ways. A clean human writer can hit several
of them with no AI involvement. Read this before rewriting so you sharpen prose
instead of gutting it. The rule: look for **clusters**, not isolated hits.

## What is NOT a reliable tell on its own

- **Perfect grammar and consistent style.** Many writers are professionals or
  have been edited. Polish is not AI.
- **Mixed casual and formal registers.** Often a person in a technical field, a
  young writer, or neurodivergent prose habits, not a chatbot.
- **"Bland" or "robotic" prose.** AI has *specific* tells. Generic dryness
  without them is just dry writing.
- **Formal or academic vocabulary.** AI overuses *specific* fancy words (see
  pattern 7), not all of them. Don't flatten "ostensibly" or "constituent" for
  sounding brainy.
- **Letter-style opening or closing.** Salutations and sign-offs predate
  ChatGPT.
- **Common transition words in isolation.** "Additionally", "moreover",
  "consequently" are AI-coded only when piled up. One "however" is nothing.
- **Curly quotes alone.** macOS, Word, Docs, and most CMSes auto-curl by default.
  They count only when stacked with other tells.
- **Em dashes alone.** Many editors and journalists use them. Evidence only when
  paired with formulaic sales-y rhythm. (For the *output* of this skill they are
  still a hard cut, but for *detecting* whether a source was AI-written, one em
  dash proves nothing.)
- **One short emphatic sentence.** Humans land points with clipped sentences.
  Flag staccato drama only when several appear in a row and inflate the tone.
- **"Honestly" or "look" mid-sentence.** Ordinary in casual writing. The tell is
  the standalone theatrical opener, not the word.
- **Unsourced claims.** Most of the web is unsourced. It proves nothing.
- **Correct, complex formatting.** Visual editors and templates produce clean
  output with no AI.
- **Information-bearing adverbs.** The adverb ban (pattern 34) targets empty
  intensifiers. "The cron runs daily", "she replied curtly", "it fails
  intermittently" carry real information; leave them.
- **True absolutes.** "Never commit secrets", "always run the migration first"
  in a spec, rule, or safety doc are correct as written. Lazy extremes (pattern
  35) are the *vague* sweep ("everyone knows"), not the genuine rule.
- **A question in a tutorial.** Didactic writing asks and answers questions on
  purpose. The tell is the essay that leans on self-answered questions as its
  engine, not one "So what changed?" in a walkthrough.

When in doubt: a single em dash means nothing; em dashes plus rule-of-three plus
"vibrant tapestry" plus a "Conclusion" section is a confession.

## Scoring rubric (for the "rate how AI it sounds" route)

Rate 1-10 per dimension, report the total out of 50 with the cluster evidence:

| Dimension | Question |
|---|---|
| Directness | Statements, or announcements and setups? |
| Rhythm | Varied sentence lengths, or metronomic cadence? |
| Trust | Respects the reader, or hand-holds and hedges? |
| Authenticity | Specific and voiced, or interchangeable with any blog? |
| Density | Everything earns its place, or padding and ceremony? |

Below 35/50, the text needs a rewrite pass. Score the *clusters*: one tell in an
otherwise sharp text should barely move a dimension.

## Signs of human writing (preserve these)

When you see these, lean toward leaving the prose alone. Over-editing destroys
what makes it sound human:

- **Specific, hard-to-fabricate detail.** A real address, a weird quote, "the
  lawyer who used to work upstairs from my dentist." LLMs round specifics off;
  humans hoard them.
- **Mixed feelings and unresolved tension.** "Mostly good, but it bothers me and
  I can't fully explain why." LLMs default to clean takes.
- **Dated, era-bound references.** Slang, memes, in-jokes tied to a year and
  subculture. Models lag by a year or more.
- **First-person editorial choices the writer can defend.** If they can explain
  *why* they cut a word, that's a strong human signal.
- **Variety in sentence length.** Real writing alternates short and long. AI
  drifts toward an even mid-length cadence.
- **Genuine asides and self-corrections.** "(I keep wanting to say 'almost' here,
  but it really was certain.)" Models rarely interrupt themselves.
