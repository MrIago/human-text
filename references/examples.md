# Worked examples: the full draft → audit → final loop

Read these when the rules are clear but the move isn't. The big example shows the
whole loop; the short ones isolate single fixes.

## Full example (draft → audit → final)

**Before (AI-sounding):**
> Great question! Here is an essay on this topic. I hope this helps!
>
> AI-assisted coding serves as an enduring testament to the transformative
> potential of large language models, marking a pivotal moment in the evolution
> of software development. In today's rapidly evolving technological landscape,
> these groundbreaking tools, nestled at the intersection of research and
> practice, are reshaping how engineers ideate, iterate, and deliver,
> underscoring their vital role in modern workflows.
>
> At its core, the value proposition is clear: streamlining processes, enhancing
> collaboration, and fostering alignment. It's not just about autocomplete; it's
> about unlocking creativity at scale. The tool serves as a catalyst. The
> assistant functions as a partner. The system stands as a foundation for
> innovation.
>
> In conclusion, the future looks bright. Exciting times lie ahead as we continue
> this journey toward excellence. Let me know if you'd like me to expand!

**Draft rewrite:**
> AI coding assistants speed up some tasks. In a 2024 Google study, developers
> using Codex finished simple functions 55% faster than a control group, but
> showed no improvement on debugging or architecture.
>
> The tools are good at boilerplate: config files, test scaffolding, repetitive
> refactors. They are bad at knowing when they are wrong. I have accepted
> suggestions that compiled, passed lint, and still did the wrong thing because I
> stopped paying attention.
>
> None of this makes them useless. It makes them tools. They do not replace
> judgment, and without tests you cannot tell whether a suggestion is right.

**What's still AI about it?**
- The rhythm is a touch too tidy (clean contrasts, evenly paced paragraphs).
- The closer leans slogan-y rather than sounding like a person talking.

**Final rewrite:**
> AI coding assistants can make you faster at the boring parts. Not everything.
> Definitely not architecture.
>
> They're great at boilerplate: config files, test scaffolding, repetitive
> refactors. They're also great at sounding right while being wrong. I've
> accepted suggestions that compiled, passed lint, and still missed the point
> because I stopped paying attention.
>
> The productivity metrics are slippery. GitHub can say users "accept 30% of
> suggestions", but acceptance isn't correctness, and correctness isn't value. If
> you don't have tests, you're basically guessing.

**Changes:** stripped chatbot framing, significance inflation, promotional and
-ing padding, rule-of-three and synonym cycling ("catalyst/partner/foundation"),
copula avoidance, the generic upbeat conclusion, then rebuilt the voice with
varied rhythm and concrete detail.

## Short fixes

**Throat-clearing + binary contrast.** "Here's the thing: building products is
hard. Not because the technology is complex. Because people are complex." →
"Building products is hard. Technology is manageable. People aren't."

**Promotional + significance.** "Nestled within the breathtaking region of
Gonder, Alamata Raya Kobo stands as a vibrant town with a rich cultural
heritage." → "Alamata Raya Kobo is a town in the Gonder region of Ethiopia,
known for its weekly market and 18th-century church."

**Copula avoidance + false agency.** "Gallery 825 serves as the space where
contemporary art finds its home." → "Gallery 825 is LAAA's contemporary art
gallery. It has four rooms."

**Em dash, in three forms.** "The policy, announced without warning, affects
thousands." (was an em-dash aside) · "The term is promoted by institutions, not
the people." (was an em-dash contrast) · "Two plans exist. Only one is honest."
(was an em-dash splice).

**UI microcopy: apology + passive.** "Oops! Something went wrong and your changes
couldn't be saved." → "We couldn't save your changes. Check your connection and
try again."

**Jargon stack + emphasis crutch.** "In today's fast-paced landscape, we need to
lean into discomfort and navigate uncertainty with clarity. This matters because
your competition isn't waiting." → "Move faster. Your competition is."

**Adverbs + lazy extreme.** "This is genuinely one of the hardest problems, and
literally everyone gets it wrong at first." → "Most teams get this wrong at
first. Ours did, twice."

**Vague declarative + hedge-reassurance.** "The implications are significant.
Not always. Not perfectly. But often enough to matter." → "Teams that skipped
the review shipped 3x more hotfixes last quarter."

**Rhetorical setup + self-answered question.** "What if I told you the best
teams don't optimize for productivity? Here's what I mean: they optimize for
learning. Think about it." → "The best teams optimize for learning, not
productivity."

**Meta-narration.** "You already know this, but let me walk you through it. The
rest of this post explains the three reasons migrations fail." → "Migrations
fail for three reasons." (then the reasons, no tour guide.)

## Writing in a person's voice (real corrections, pt-BR)

Before/after pairs from generating first-person casual pt-BR in someone's voice.
The "before" is the clean, AI-shaped draft; the "after" is what a person changed
it to by hand. Write the "after" from the start; don't hand over the "before" to
be fixed. Each pair isolates one move.

**1. First line already screamed AI ("not X, it's Y").** The single most
recognized tell; catch it in the opening.
> Before: "IA hoje é meu ambiente primário de trabalho, não um autocomplete."
> After: "Eu trabalho o dia todo dentro do meu editor."
State the plain fact. Drop the contrast and the slogan-shaped "ambiente primário."

**2. Reach for the exact specific, not the rounded paraphrase.** The real
technical detail is the fingerprint that proves a person wrote it.
> Before: "pedindo pra gravar uma linha por chamada no banco."
> After: "pedindo pra parsear cada chamada e gravar uma linha por chamada, com um
> id comum entre elas pra agregar os grupos e calcular o custo total e individual."
Also "o parser" beats "a leitura do retorno." AI smooths specifics into
interchangeable phrasing; the specific is what can't be faked.

**3. Keep the real reaction, don't launder it.** Where the author actually feels
something, let it show.
> Before: "leu errado o retorno."
> After: "leu com preguiça o retorno, mesmo eu tendo explicado detalhadamente pra
> não fazer isso."
The mild annoyance and the "even after I spelled it out" are what make it sound
lived-in. Not fake emotion (that's hype voice, pattern 42), the real one.

**4. Show the fact, cut the thesis sentence.** Announcing the lesson is an AI
tell; let the action carry it.
> Before: "Como percebi e o que fiz: eu não confio no 'está funcionando' quando é
> dinheiro. Fui conferir direto no banco."
> After: "Fui conferir direto no banco, comparei o que estava salvo com o valor
> real, e o buraco apareceu na hora."
Cut the pull-quote that states the principle. The reader draws it from what you
did. Keep at most one plain reflective line, at the very end.

**5. Don't attack third parties (context judgment, not a tell).** Even clean prose
can carry a self-inflicted wound, e.g. an application answer that trashes the
current employer or coworkers to look good by contrast.
> Fix: cut it entirely. Prove the trait ("I prioritize quality") with evidence (a
> rebuilt project, a concrete result), never by putting others down.
