# Treatise I: The Four Laws & The Ontological Boundary of Art

> **Navigation:** [Main README](../../README.md) · **Treatise I: The Laws** · [Treatise II: The Casebook](casebook.md) · [Treatise III: Music & Archaeology](../music/ai-music.md) · [Treatise IV: Brain vs. GPU](../science/human-brain-and-machine-hollowness.md) · [Treatise V: The Gallery](../gallery/comparison.md) · [Master Bibliography](../REFERENCES.md)

---

## The Four Inviolable Laws

```text
LAW I.   IT IS NOT MUSIC UNLESS A HUMAN WROTE OR PERFORMED IT.
LAW II.  AI IS ONLY A TOOL, NOT ART.
LAW III. ANYONE GENERATING "ART" VIA AI IS NOT AN ARTIST.
LAW IV.  NO GPU CAN EVER REPLACE A HUMAN MIND.
```

These are not stylistic preferences, generational complaints, or aesthetic opinions open to polite compromise. They are **ontological, philosophical, cognitive, and legal axioms**. A category mistake does not become truth merely because a trillion-dollar industry buys ad space to repeat it. Calling statistical sampling "art" is like calling a mirror a painter, calling an echo a singer, or calling a photocopy machine an author.

---

## Table of Contents

1. [Formal Axiomatic Definitions](#1-formal-axiomatic-definitions)
2. [Why a Tool Cannot Be an Artist: The Agency Boundary](#2-why-a-tool-cannot-be-an-artist-the-agency-boundary)
3. [The Philosophy of Mind Against Machine Art](#3-the-philosophy-of-mind-against-machine-art)
4. [The Blasphemy of the Prompt: Why Prompting Is the Exact Opposite of Art](#4-the-blasphemy-of-the-prompt-why-prompting-is-the-exact-opposite-of-art)
5. [The Statutory & Jurisprudence Basis Against "Prompt-Art"](#5-the-statutory--jurisprudence-basis-against-prompt-art)
6. [The Tool Boundary Matrix: Where AI Belongs and Where Art Dies](#6-the-tool-boundary-matrix-where-ai-belongs-and-where-art-dies)

---

## 1. Formal Axiomatic Definitions

To eliminate every rhetorical sleight-of-hand used by generative AI apologists, we establish strict definitions at the outset:

| Term | Strict Definition | Boundary Test |
| :--- | :--- | :--- |
| **Art** | The deliberate externalization of lived human consciousness, feeling, perception, and moral or aesthetic risk into a sensible form fixed by human agency. | Remove the human mind and body from the act of fixation, and what remains is an **artifact** or **signal**, never art. |
| **Music** | Organized sound conceived, composed, improvised, or physically performed by one or more human beings to transmit felt experience in time. | If no human wrote the notes or performed the sound, it is **synthetic audio**—not music. |
| **Tool** | An inert physical or computational instrument whose expressive output is wholly determined by continuous human control, intention, and physical or intellectual execution. | A violin, chisel, camera, synthesizer, or DAW produces *nothing* expressive until a human determines pitch, timing, framing, or placement. |
| **Prompt** | A natural-language specification or parameter request delivered to an autonomous stochastic system instructing it to synthesize an output on the requester's behalf. | Legally and ontologically identical to **commissioning** a contractor—except the contractor is a probabilistic averaging engine. |
| **Statistical Facsimile** | A composite output sampled from the compressed probability distribution of prior human works ingested during training. | A high-dimensional photocopy of a collage is still a photocopy. |
| **Artist** | A human being who bears the direct cognitive, emotional, and physical burden of executing expressive choices in a medium. | Typing a request and picking one of four outputs makes you a **client** or **curator**, never an artist. |

---

## 2. Why a Tool Cannot Be an Artist: The Agency Boundary

The single most dishonest maneuver of the generative AI industry is the **"just another tool" equivocation**—comparing a text-to-audio or text-to-image model to a paintbrush, a camera, a drum machine, or a Digital Audio Workstation (DAW).

That analogy collapses under basic causal analysis.

```mermaid
flowchart LR
    subgraph HUMAN_TOOL["TRUE ARTISTIC TOOL (Agency Preserved)"]
        H1["Human Mind & Body<br/>(Lived Experience, Emotion, Risk)"] -->|"Direct, continuous<br/>expressive control"| T1["Instrument / Medium<br/>(Brush, Piano, Camera, DAW)"]
        T1 -->|"Every note, cut, & stroke<br/>accountable to a person"| W1["HUMAN ART<br/>(Original Authorship)"]
    end

    subgraph GEN_AI["GENERATIVE AI PIPELINE (Agency Abdicated)"]
        H2["User / Client<br/>(Text Prompt / Specification)"] -->|"Delegation of<br/>expressive execution"| M1["Stochastic Model<br/>(Trained on Millions of<br/>Scraped Human Works)"]
        M1 -->|"Probabilistic sampling<br/>& latent interpolation"| W2["SYNTHETIC FACSIMILE<br/>(Zero Human Authorship)"]
    end
```

### The Causality Test: Direct Fixation vs. Black-Box Delegation

1. **The Paintbrush & Chisel:** Every millimeter of pigment weight, angle, pressure, and hesitation is transferred directly from the painter's nervous system through muscle and bristle onto canvas. Drop the brush and nothing moves.
2. **The Camera (Photography):** As the U.S. Supreme Court established in *Burrow-Giles Lithographic Co. v. Sarony*, 111 U.S. 53 (1884), a photograph is art *only* because the human photographer stands in physical space and time—selecting the exact subject, framing, focal length, aperture, shutter speed, lighting, and decisive instant of capture. The camera does not invent a face that never existed from scraped portraits of strangers.
3. **The Synthesizer & DAW:** A synthesizer does not compose a melody, choose a chord voicing, or decide when to rush a snare hit by 14 milliseconds. A DAW is a digital tape deck and mixing console; every musical decision remains authored by a human ear and hand.
4. **The Generative Prompt Box:** The user supplies an *idea* (which copyright law has excluded from protection for centuries under the **idea-expression dichotomy**, 17 U.S.C. § 102(b)). Inside the black box, billions of matrix multiplications—fitted to millions of scraped human works—autonomously decide the harmony, timbre, melody, brushwork, lighting, and composition. The human did not execute the expression; the human **outsourced** the expression.

A tool that does the expressive work *for* you ceases to be your medium. It is a substitute for the artist—and a counterfeit one at that.

---

## 3. The Philosophy of Mind Against Machine Art

Even before we enter a courtroom, five pillars of 20th- and 21st-century philosophy of mind and aesthetics prove that **no GPU can ever produce art**:

### 3.1 Syntax Without Semantics: John Searle's Chinese Room (1980)
In *Minds, Brains, and Programs* (*Behavioral and Brain Sciences*, Vol. 3, pp. 417–457, 1980), philosopher John Searle demonstrated that purely formal symbol manipulation (**syntax**) can never, by itself, produce understanding or meaning (**semantics**). A person locked in a room following an English rulebook to manipulate Chinese characters may produce responses indistinguishable to an outsider from a fluent speaker—yet the person inside understands *zero Chinese*.

Every Large Language Model, diffusion model, and audio transformer is a silicon Chinese Room operating at petascale. It manipulates floating-point vectors (`token IDs`, latent patches, RVQ audio codes) according to learned conditional probabilities $P(x_t \mid x_{<t})$. It has **zero semantic comprehension** of heartbreak, grief, protest, death, or joy. A machine outputting a minor-key ballad about losing a child has no concept of a child, no concept of loss, and no experience of sorrow. It is shuffling dead syntax.

### 3.2 Stevan Harnad's Symbol Grounding Problem (1990)
Cognitive scientist Stevan Harnad (*Physica D*, Vol. 42, pp. 335–346, 1990) formalized why disembodied symbol systems are fundamentally hollow: symbols defined solely in terms of other symbols (like looking up a word in a dictionary written in a language you do not speak) are an infinite circular merry-go-round. Human meaning is **grounded** in sensorimotor interaction with the physical world—heat, cold, pain, hunger, heartbeat, gravity, and mortality. A generative model has no body, no nerve endings, no breath, and no death. Its tokens float in an ungrounded mathematical void.

### 3.3 Intentionality and "Aboutness": Franz Brentano & Arthur Danto
* **Franz Brentano** (*Psychology from an Empirical Standpoint*, 1874) identified **intentionality**—the capacity of mental states to be *directed toward* or *about* something—as the defining mark of the mental.
* **Arthur Danto** (*The Transfiguration of the Commonplace*, 1981) built the foundational analytical theory of art on this exact property: an artwork is distinguished from a mere physical object by its **aboutness**—it embodies an artist's intentional stance, historical context, and expressive commitment. Two visually identical objects can differ totally in artistic status if one was forged by human intentionality and the other occurred by mindless accident (or stochastic sampling). A GPU has no intentional states; its outputs are *about* nothing.

### 3.4 Embodied Phenomenology: Maurice Merleau-Ponty (1945, 1961)
In *Phenomenology of Perception* (1945) and *Eye and Mind* (*L'Œil et l'Esprit*, 1961), Maurice Merleau-Ponty wrote: *"The painter takes his body with him... Indeed we cannot imagine how a mind could paint. It is by lending his body to the world that the artist changes the world into paintings."* Art is not an abstract data-compression problem solved by a disembodied brain-in-a-vat. Singing requires a diaphragm and vocal cords straining against air; playing cello requires calloused fingers pressing gut against ebony; painting requires a shoulder, wrist, and eye negotiating physical gravity and wet oil. A GPU sitting in a liquid-cooled datacenter rack has no body to lend to the world.

### 3.5 Psychological Essentialism: Denis Dutton (2009) & Paul Bloom (2010)
* **Denis Dutton** (*The Art Instinct*, 2009) and Yale psychologist **Paul Bloom** (*How Pleasure Works*, 2010) demonstrated empirically that human aesthetic value is **essentialist, not merely sensory**. If you discover that a painting you admired as a Vermeer is actually a Han van Meegeren forgery—even if every molecule of paint looks visually identical—your aesthetic experience collapses instantly. Why? Because humans do not experience art as mere retinal or cochlear wallpaper. We experience art as **a direct encounter with another human mind across space and time**. When the human mind is absent, the encounter is a fraud.

---

## 4. The Blasphemy of the Prompt: Why Prompting Is the Exact Opposite of Art

To claim that typing a prompt into a generative model constitutes "creating art" is not a minor semantic stretch. It is **the exact inversion of art**—an act of cultural and intellectual blasphemy against 73,000 years of human labor.

Consider the structural antithesis between the **Act of Art** and the **Act of Prompting**:

| Dimension | The Act of Human Art | The Act of Prompting a Machine |
| :--- | :--- | :--- |
| **Core Mechanism** | Confronting resistance—stone, ink, strings, breath, silence—and wrestling form out of inner chaos. | Eliminating resistance—outsourcing the struggle to an optimization engine. |
| **Relationship to Uncertainty** | Discovery through making (Collingwood): the artist learns *what they feel* in the physical act of drawing or playing. | Specification before execution: the user writes a shopping list of tags and adjectives (`"cinematic, melancholic, 8k, trending"`). |
| **Relationship to Imperfection** | Imperfection is the fingerprint of mortality—a cracked voice, a trembling stroke, an irregular bar. | Imperfection is treated as noise to be minimized, rerolled, or regenerated until shiny. |
| **Cognitive Cost** | High-intensity neural integration: rewires motor cortex, corpus callosum, and Default Mode Network. | Zero sensorimotor execution; passive slot-machine consumption of regenerated outputs. |
| **Moral Stake** | Vulnerability. The artist stands naked behind every line and note they made. | Plausible deniability. If the output fails, hit "regenerate." Nothing of the self was ever risked. |
| **Historical Lineage** | Unbroken human chain from Blombos Cave, Sulawesi, and Hohle Fels to Bach, Beethoven, Bacon, and every kid learning three chords in a bedroom. | Industrialized parasitism feeding off that chain while attempting to sever and replace it. |

When someone types *"write a heartbreaking acoustic folk song about losing my father in the style of Elliott Smith"* and hits **Generate**, they did not grieve through music. They asked a statistical corpse-grinder to strip-mine the recorded grief of a dead human being and hand them a plastic souvenir.

Calling yourself an "AI artist" after doing that is like ordering a steak at a restaurant, telling the waiter *"medium rare, garlic butter, rosemary"*, and then walking into the kitchen to demand a Michelin star because you wrote a really detailed prompt.

---

## 5. The Statutory & Jurisprudence Basis Against "Prompt-Art"

The rejection of prompting as art is not merely philosophical—it is **black-letter law** across the world's major legal systems.

### 5.1 The Idea-Expression Dichotomy (17 U.S.C. § 102(b))
Federal statute states explicitly: *"In no case does copyright protection for an original work of authorship extend to any idea, procedure, process, system, method of operation, concept, principle, or discovery."* A prompt is, by definition, an **unprotectable idea or specification**. Telling a machine *"paint a screaming pope in violet and crimson trapped in a golden cage"* expresses a concept; it does not fix the expressive brushwork, spatial geometry, or chromatic tension.

### 5.2 The Constitutional & Statutory Human Authorship Mandate
1. ***Burrow-Giles Lithographic Co. v. Sarony*, 111 U.S. 53, 58 (1884):** The U.S. Supreme Court defined an "author" under Article I, Section 8, Clause 8 of the U.S. Constitution as *"he to whom anything owes its origin; originator; maker,"* requiring *"original intellectual conceptions"* fixed by human control.
2. ***Thaler v. Perlmutter*, 687 F. Supp. 3d 140 (D.D.C. 2023), *aff'd*, 130 F.4th 185 (D.C. Cir. Mar. 18, 2025), *cert. denied* (U.S. Mar. 2026):** Both the District Court and a unanimous D.C. Circuit held that **human authorship is a mandatory statutory bedrock of the Copyright Act of 1976**—and the U.S. Supreme Court's denial of certiorari in March 2026 permanently cemented that ruling nationwide.
3. **U.S. Copyright Office, *Copyright and Artificial Intelligence, Part 2: Copyrightability* (Jan. 29, 2025):** Following *Zarya of the Dawn* (2023) and *Théâtre D'opéra Spatial* (*Allen v. Perlmutter*, where over 600 prompts failed to confer authorship), the USCO issued its definitive doctrinal rule: **prompts—no matter how detailed, iterative, or creatively worded—do not confer human authorship over AI-generated outputs.** Because the model, not the user, determines how the expressive elements are executed, prompting is legally indistinguishable from issuing instructions to a commissioned third party.

### 5.3 European & International Law (*Droit d'Auteur* & Personality)
* **Berne Convention, Article 6bis:** Protects the author's moral rights of **paternity (attribution)** and **integrity**, grounding authorship in the living honor and reputation of a natural person. Passing off machine synthesis as one's own artistic creation constitutes **false attribution** and desecrates the moral link between human life and human work.
* **CJEU *Infopaq* (C-5/08) & *Painer* (C-145/10):** Across the European Union, a work exists only when it is the **"author's own intellectual creation"** reflecting the author's *personal touch* through free and creative choices during execution.
* **German Copyright Act (*Urheberrechtsgesetz*, UrhG § 2 Abs. 2):** Explicitly limits protected works to **"personal intellectual creations"** (*persönliche geistige Schöpfungen*). A GPU has no *Person* and no *Geist*.

### 5.4 Misrepresentation, Fraud, and Passing Off
Presenting machine-generated audio or images to audiences, galleries, competitions, or streaming platforms as human-authored art is a **material misrepresentation of origin**. Under unfair competition law (e.g., Lanham Act § 43(a), 15 U.S.C. § 1125(a) — false designation of origin / reverse passing off principles) and common-law passing off, trading on the cultural, emotional, and economic goodwill of human artistic labor while concealing machine generation is deceptive commercial conduct.

*(For the full statutory text, case-by-case litigation docket, and four-factor Fair Use prosecution, proceed to [Treatise II: The Casebook](casebook.md).)*

---

## 6. The Tool Boundary Matrix: Where AI Belongs and Where Art Dies

We are not anti-technology. Computers, DAWs, synthesizers, cameras, and even narrow machine-learning utilities have legitimate roles—**strictly as non-expressive tools**. The boundary line is razor-sharp: **who executes the expressive decisions?**

| Use Case | Category | Verdict |
| :--- | :--- | :--- |
| Removing 60Hz electrical hum or room hiss from a live human vocal recording | **Utility Tool** | **Permissible.** The human sang the performance; the tool cleans technical signal noise. |
| Stem separation to transcribe a classic bassline so a human can learn to play it by hand | **Educational Tool** | **Permissible.** Enhances human ears and hands; replaces nothing. |
| Spell-checking, grammar indexing, metadata tagging, or organizing session files | **Administrative Tool** | **Permissible.** Zero expressive authorship delegated. |
| Generating chord progressions, melodies, lyrics, vocals, or instrument tracks from a prompt | **Expressive Substitution** | **NOT MUSIC. NOT ART.** Authorship is abdicated to a statistical engine. |
| Generating illustrations, paintings, album covers, or photography from a prompt | **Expressive Substitution** | **NOT ART.** Statistical facsimile of scraped human labor. |
| Using AI output as "inspiration" then publishing lightly edited AI stems/pixels as "your work" | **Laundered Forgery** | **NOT ART.** Putting a coat of varnish on a photocopy does not make you the painter. |

---

> **Next in the Codex:** [Treatise II — The Litigation Casebook: *Humanity v. The Generative Industry* →](casebook.md)
