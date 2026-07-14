# The pattern catalogue: every AI writing tell, and the fix

The exhaustive list behind `SKILL.md`. Pull this in for a real editing pass.
Each entry is a default the model reaches for. The fix is almost always: state
the point directly, name the actor, cut the ceremony. A single hit means little;
a cluster is a confession (see `detection.md` before gutting clean prose).

Based on Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup) merged with
the stop-slop structural tells. Patterns apply across languages: the English
words are examples, the moves are universal (a Portuguese travessão used for a
dramatic aside is the same tell as an em-dash).

---

## Content patterns

### 1. Significance / legacy / broader-trend inflation
**Watch:** stands/serves as, is a testament/reminder, a vital/significant/crucial/
pivotal/key role/moment, underscores/highlights its importance, reflects broader,
symbolizing its ongoing/enduring/lasting, contributing to the, setting the stage
for, marking/shaping the, represents a shift, key turning point, evolving
landscape, focal point, indelible mark, deeply rooted.
**Fix:** state the plain fact. "Established in 1989 to publish regional
statistics" beats "marking a pivotal moment in the evolution of regional
statistics."

### 2. Notability / media-coverage name-dropping
**Watch:** cited in [list of outlets], independent coverage, written by a leading
expert, active social media presence with N followers.
**Fix:** make one specific claim from one source. "In a 2024 NYT interview she
argued X" beats "her views have been cited in NYT, BBC, FT, and The Hindu."

### 3. Superficial -ing analyses
**Watch:** trailing participle phrases that fake depth: highlighting...,
underscoring..., ensuring..., reflecting/symbolizing..., contributing to...,
fostering..., showcasing....
**Fix:** cut the phrase, or replace with a real sourced fact.

### 4. Promotional / advertisement language
**Watch:** boasts a, vibrant, rich (figurative), profound, enhancing its,
showcasing, exemplifies, commitment to, natural beauty, nestled, in the heart of,
groundbreaking, renowned, breathtaking, must-visit, stunning.
**Fix:** neutral description. "A town in the Gonder region known for its weekly
market" beats "nestled within the breathtaking region... a vibrant town."

### 5. Vague attributions / weasel words
**Watch:** Industry reports, Observers have cited, Experts argue, Some critics
argue, several sources/publications (when few are named).
**Fix:** name the source, or cut the claim. "According to a 2019 survey by the
Chinese Academy of Sciences" beats "experts believe it plays a crucial role."

### 6. Formulaic "Challenges and Future Prospects" sections
**Watch:** Despite its... faces several challenges, Despite these challenges,
Challenges and Legacy, Future Outlook.
**Fix:** specific facts about the actual situation, not a generic arc.

### 24. Generic positive conclusions
**Watch:** the future looks bright, exciting times lie ahead, a journey toward
excellence, a major step in the right direction.
**Fix:** a concrete plan or fact, or no conclusion at all.

---

## Language and grammar patterns

### 7. Overused AI vocabulary
**Watch:** actually, additionally, align with, crucial, delve, emphasizing,
enduring, enhance, fostering, garner, highlight (v), interplay, intricate, key
(adj), landscape (abstract), pivotal, showcase, tapestry, testament, underscore,
valuable, vibrant. They co-occur; one is nothing, a pile is a tell.
**Fix:** plain synonyms or deletion. "Also" beats "additionally"; "use" beats
"leverage/utilize."

### 8. Copula avoidance (dodging is/are)
**Watch:** serves as / stands as / marks / represents [a], boasts / features /
offers [a].
**Fix:** use the copula. "Gallery 825 is the exhibition space" beats "serves as."

### 9. Negative parallelisms and tailing negations
**Watch:** "Not only X but Y", "It's not just about X, it's Y", "not X, it's Y",
"isn't X, it's Y", and clipped tail negations ("..., no guessing", "..., no
wasted motion").
**Fix:** state the positive claim as a real clause. Drop the negation.

### 10. Rule of three
**Watch:** ideas forced into triples to sound complete ("innovation, inspiration,
and insights"; "keynotes, panels, and networking").
**Fix:** use the natural number of items, usually two or one.

### 11. Elegant variation (synonym cycling)
**Watch:** the same referent renamed each mention (protagonist → main character →
central figure → hero).
**Fix:** repeat the clearest word; pronouns are fine.

### 12. False ranges
**Watch:** "from X to Y" where X and Y are not on one scale ("from the Big Bang to
dark matter").
**Fix:** list the topics plainly.

### 13. Passive voice and subjectless fragments
**Watch:** hidden or dropped actors ("No configuration file needed", "the results
are preserved automatically", "mistakes were made", "it is believed that").
**Fix:** name the actor and front it, when active voice is clearer. "You don't
need a config file. The system saves results automatically."

### Structural tells (from stop-slop, same family)
- **Binary contrasts:** "The answer isn't X. It's Y.", "It feels like X. It's
  actually Y.", "stops being X and starts being Y.", "Not because X. Because Y.",
  "doesn't mean X, but actually Y", "is about X but not Y", "not just X but also
  Y", "X isn't the problem. Y is." → state Y directly, drop the negation runway.
- **Negative listing:** "Not a A... not a B... a C.", "It wasn't X. It wasn't Y.
  It was Z." → state C, skip the runway.
- **Dramatic fragmentation:** "Noun. That's it. That's the thing.", "This unlocks
  something. [Word]." → complete sentences.
- **Rhetorical setups:** "What if [reframe]?", "Here's what I mean:", "Think about
  it:", "And that's okay." → make the point.
- **Questions answered immediately:** a rhetorical question followed by its own
  answer in the next sentence ("Why does this work? Because..."). → state the
  claim; keep a question only when it genuinely hangs.
- **False agency:** inanimate things with human verbs ("the complaint becomes a
  fix", "the decision emerges", "the data tells us", "the market rewards", "a bet
  lives or dies", "the culture shifts", "the conversation moves toward"). →
  name the human or use "you."
- **Narrator-from-a-distance:** "Nobody designed this", "People tend to", "This
  is why...", "This happens because..." → put the reader in the room.
- **Wh- sentence starters as a crutch:** "What makes this hard is..." → name the
  specific thing. "The constraint is..." Same family: paragraphs opening with
  "So," and sentences opening with "Look,".
- **Formulaic narrative templates:** "By the time X, I was Y.", "X that isn't Y"
  (indirect for "X is broken"). → say the plain version.
- **Business jargon:** navigate, unpack, lean into, landscape, game-changer,
  double down, deep dive, take a step back, circle back, on the same page,
  moving forward. → plain verbs.

---

## Style patterns

### 14. Em dashes and en dashes (hard cut)
The em dash (—) and en dash (–), and the travessão in Portuguese, are the single
most reliable AI tell. The final text contains zero of them. This is a hard
constraint, not "use sparingly." Replace each, in order of preference: a period
(new sentence), a comma (tight aside), a colon (introducing an explanation),
parentheses (true aside), or restructure. Also catch spaced em dashes (` — `) and
double hyphens (` -- `). Scan the final output for `—` and `–`; any hit means it
is not done.

### 15. Boldface overuse
**Watch:** mechanical bolding of terms mid-sentence ("**OKRs**, **KPIs**,
**BMC**"). **Fix:** drop the bold; let the words carry themselves.

### 16. Inline-header vertical lists
**Watch:** bullets that start with a bold header + colon restating the bullet
("**Performance:** Performance has been enhanced..."). **Fix:** convert to prose.

### 17. Title Case in headings
**Watch:** "Strategic Negotiations And Global Partnerships." **Fix:** sentence
case: "Strategic negotiations and global partnerships."

### 18. Emojis as decoration
**Watch:** emoji prefixes on headings/bullets (🚀 Launch, 💡 Key Insight).
**Fix:** remove them; write the line.

### 19. Curly quotation marks
**Watch:** "..." and '...' from auto-correct. **Fix:** straight quotes "..." and
'...' in output text. (On its own this is weak evidence; macOS/Word/Docs
auto-curl. See `detection.md`.)

### 26. Hyphenated word-pair overuse
**Watch:** uniform hyphenation including in predicate position ("the report is
high-quality", "the team is cross-functional"). **Fix:** keep hyphens when the
compound is attributive ("a high-quality report"); drop them after the noun ("the
report is high quality").

### 31. Manufactured punchlines and staccato drama
**Watch:** every sentence landing like a closer, then stacked short fragments for
drama ("It had no preference. No prior. No nostalgia."). One short sentence is
fine; a run is engineered. **Fix:** vary length, make the concrete claim.

### 32. Aphorism formulas
**Watch:** ordinary claims dressed as profundity ("X is the language of Y", "X
becomes a trap", "the architecture of Z"). **Fix:** the concrete claim it gestures
at.

### 33. Conversational rhetorical openers / throat-clearing
**Watch:** fake-candid hooks before a routine point ("Honestly?", "Look,", "Here's
the thing", "Let's be honest", "Real talk") used as standalone pause-and-reveal.
The full throat-clearing family: any "here's what/this/that/why" construction,
"It turns out", "The uncomfortable truth is", "The truth is,", "The real [X] is",
"Let me be clear", "I'll say it again:", "I'm going to be honest", "Can we talk
about", "Here's what I find interesting", "Here's the problem though".
**Fix:** just say the thing. The sentence after the opener is the content; keep
that one.

---

## Communication patterns

### 20. Collaborative chatbot artifacts
**Watch:** I hope this helps, Of course!, Certainly!, You're absolutely right!,
Would you like..., Want me to...?, Should I continue?, let me know, here is a....
**Fix:** delete entirely; deliver the content.

### 21. Knowledge-cutoff disclaimers and speculative gap-filling
**Watch:** as of [date], up to my last training update, while specific details are
limited/scarce, based on available information, not publicly available, maintains
a low profile, keeps personal details private, likely [grew up/studied], it is
believed that. **Fix:** say what is genuinely unknown, or cut the sentence. Never
dress a guess as fact.

### 22. Sycophantic / servile tone
**Watch:** Great question!, You're absolutely right, That's an excellent point.
**Fix:** respond directly to the substance.

---

## Filler and hedging

### 23. Filler phrases
"In order to" → "to" · "Due to the fact that" → "because" · "At this point in
time" → "now" · "In the event that" → "if" · "has the ability to" → "can" · "It
is important to note that" / "It's worth noting" → cut it · "When it comes to X,"
→ start at X · "At the end of the day" → cut it · "In a world where" / "In
today's [X]" → cut the scene-setting, state the fact · "The reality is" → cut
it, the sentence after it is the content.

### 25. Excessive hedging
**Watch:** stacked qualifiers ("could potentially possibly be argued that... might
have some effect"). **Fix:** "The policy may affect outcomes." One hedge max,
only when the uncertainty is real.

### 27. Persuasive-authority tropes
**Watch:** the real question is, at its core, in reality, what really matters,
fundamentally, the deeper issue, the heart of the matter. **Fix:** drop the
ceremony, state the ordinary point plainly.

### 28. Signposting / announcements
**Watch:** Let's dive in, let's explore, let's break this down, here's what you
need to know, now let's look at, without further ado. **Fix:** do the thing
instead of announcing it.

### 29. Fragmented headers
**Watch:** a heading followed by a one-line paragraph that restates the heading
before the real content. **Fix:** delete the warm-up line; let the heading work.

### 30. Diff-anchored writing
**Watch:** docs/comments narrating a change instead of describing the thing ("This
function was added to replace the previous approach..."). **Fix:** describe what
it does now. Exception: changelogs, release notes, migration guides are
legitimately version-scoped.

### 34. Adverb pile-up
**Watch:** emphasis adverbs and intensifiers carrying no information: really,
just, actually, literally, genuinely, honestly, simply, truly, deeply,
fundamentally, inherently, inevitably, incredibly, interestingly, importantly,
crucially, notably, and most other -ly intensifiers. AI leans on them to fake
conviction.
**Fix:** delete; the sentence almost always survives and gets stronger. Keep an
adverb only when it carries real information ("the job runs weekly", "she
answered curtly"). If the emphasis mattered, prove it with a specific instead.

### 35. Lazy extremes
**Watch:** every, always, never, everyone, everybody, nobody, all, none doing
vague work ("everyone knows", "this always fails", "nobody reads docs"). False
authority through sweep.
**Fix:** the real quantity or a named case. "Three of the five teams I asked"
beats "everyone." (A true absolute in a spec or rule, like "never commit
secrets", is fine; see `detection.md`.)

### 36. Vague declaratives
**Watch:** sentences that announce importance without naming the thing: "The
reasons are structural", "The implications are significant", "The stakes are
high", "The consequences are real", "This is the deepest problem".
**Fix:** replace with the specific reason, implication, stake, or consequence.
If you cannot name it, cut the sentence; it was decoration.

### 37. Emphasis crutches
**Watch:** "Full stop.", "Period.", "Let that sink in.", "Make no mistake",
"This matters because", "Here's why that matters", "Read that again."
**Fix:** delete. If the point needs the crutch to land, the point is weak;
strengthen the claim instead of the framing.

### 38. Meta-commentary and self-narration
**Watch:** the text announcing its own structure or winking at the reader:
"Plot twist:", "Spoiler:", "Hint:", "You already know this, but", "But that's
another post", "The rest of this essay explains...", "Let me walk you
through...", "In this section, we'll...", "As we'll see...", "I want to
explore...", "X is a feature, not a bug", "dressed up as".
**Fix:** delete the announcement, deliver the content. The essay should move,
not narrate its own movement. (Overlaps with 28; this is the essay-internal
variant.)

### 39. Performative intimacy
**Watch:** manufactured sincerity and false closeness: "I promise", "They
exist, I promise", "trust me", "creeps in" (dramatizing a mundane process).
**Fix:** cut, or replace with evidence. Trust is earned by specifics, not
requested.

### 40. Telling instead of showing
**Watch:** announcing difficulty or significance rather than demonstrating it:
"This is genuinely hard", "This is what leadership actually looks like", "This
is what X actually looks like", "actually matters".
**Fix:** show the hard part or the example and let the reader conclude. One
concrete failure story outweighs any amount of "this is hard."

### 41. Hedging disguised as reassurance
**Watch:** clipped hedge-pairs softening a claim after the fact: "Not always.
Not perfectly.", "Not every time. But often enough.", "Your mileage may vary."
**Fix:** scope the claim honestly in the sentence itself ("this works for
projects under 10k lines") or own it without the soft landing.

### 42. Manufactured enthusiasm (the hype voice)
**Watch:** the over-excited AI register, recognizable at a glance: exclamation
points on routine statements ("Perfect!", "Amazing!", "Let's go!"), stacked
superlatives ("incredible", "game-changing", "mind-blowing"), thrilled openers
("We're SO excited to announce"), celebratory emoji garnish (🚀✨🎉), and cheer
where information should be ("You're going to love this!").
**Fix:** state the fact and let the reader decide how to feel. One exclamation
point per text, if any, and only where a person would raise their voice.
Enthusiasm is shown by specifics (what it does, what changed), never by volume.
Alongside em dashes, "not X, it's Y" contrasts, and decorative emojis, this is
one of the most instantly recognized tells by ordinary readers.
