---
name: "anki-lecture-cards"
description: "Use when the user shares lecture slides (.pptx/PDF) and/or a lecture transcript or captions and wants Anki flashcards or a deck — builds a complete, import-ready deck in their own card style, covering everything examinable from slides, figures and speech."
---

# Lecture → Anki cards in the student's own style

The student is a Year 2 Biological Sciences undergraduate at Imperial College London, revising from Anki and protecting a Dean's List average. For every lecture they want a deck that **covers everything examinable** and **looks exactly like the cards they already have**. Both halves matter: a point that never becomes a card is a mark they can lose, and cards in a foreign format or voice make the deck slower to review.

The style rules below were distilled from the student's own deck (641 cards, 22 lectures of *Evolution and Diversity*). Use them for every module.

**Deliverable:** one Anki import file per lecture as a **.csv** (comma-separated, with Anki's header lines) plus a short summary in chat. Always deliver CSV, never tab-separated .txt.

## Inputs, deck name, note type

- Usual inputs: the lecture's `.pptx` (sometimes a slide PDF) and a transcript or captions file (Panopto/Echo360 `.txt`, `.vtt`, `.srt`, a Teams/Stream `.docx`, or `.pdf`). If only one source arrives, work from it. If the slides are missing, say in the summary that figures could not be checked. If the transcript is missing, say that spoken-only content is not covered.
- **Deck:** `<Module name>::<CODE>.<NN>`, for example `Evolution and Diversity::ED.14`.
  - CODE is the module's initials (Evolution and Diversity → ED). NN is the two-digit lecture number. A double lecture is `ED.09.10`.
  - Take the module name and lecture number from the user's message, the file names or the title slide.
  - For a new module, build the code the same way (Molecular Genetics lecture 6 → `Molecular Genetics::MG.06`) and say so in the summary.
- **Note type:** `Basic+++++`. This is the note type the student's existing cards use, so new cards look identical to the old ones. If the user names another note type, use that.

## Workflow

### 1. Get everything the lecture contains

Lecturers put the skeleton on the slides and say the rest, and figures carry labels that exist nowhere else. You need all three sources.

- **Slide text.** Write `extract_slides.py` from the Scripts section and run `python3 extract_slides.py deck.pptx > slides.md`. It prints each slide's title, bullets (indented by level), tables, speaker notes and picture alt text, and ends with a list of slides to view.
- **Slide images.** Render the deck, then **open every slide on that list** with the Read tool, plus any other slide whose text points at a figure. Write down what each diagram, plot, cycle or labelled structure shows. Those labels and values are examinable and are often in neither the text layer nor the speech.
  ```bash
  mkdir -p render && cd render
  # The pptx skill's LibreOffice wrapper stops soffice hanging in sandboxes
  SOFF=$(find /mnt/skills /root/.claude/skills ~/.claude/skills /opt -path "*pptx/scripts/office/soffice.py" 2>/dev/null | head -1)
  if [ -n "$SOFF" ]; then python3 "$SOFF" --headless --convert-to pdf "/abs/path/deck.pptx"
  else timeout 300 soffice --headless -env:UserInstallation=file:///tmp/lo_profile --convert-to pdf "/abs/path/deck.pptx"; fi
  pdftoppm -jpeg -r 100 *.pdf slide && ls "$PWD"/slide-*.jpg
  ```
  For slides delivered as a PDF, use `pdftotext -layout` for the text and `pdftoppm` for the images.
- **Transcript.** Write and run `clean_transcript.py`: `python3 clean_transcript.py <file> > transcript_clean.txt`. It handles .vtt, .srt, .txt, .docx and .pdf, drops caption numbers and timestamps, and keeps a `[mm:ss]` marker about once a minute. Then **read all of it**, in chunks if it is long. Don't skim or sample. A quarter to a third of a lecture's examinable content is only ever spoken: the explanations, the "why", extra examples and numbers, and answers to students' questions.

### 2. Fix what the captioning misheard

Auto-captions mangle technical words ("asco my seats", "Warren in bodies", "zero derma pigmentosum"). Correct them using the slide vocabulary and your subject knowledge, and keep a list of the fixes for your summary. If a term can't be resolved, use the most plausible reading and flag it rather than writing a confident card on a guess.

### 3. Build the knowledge inventory before writing cards

Walk through the lecture in order, slide by slide, matching each stretch of transcript to its slide. "Next slide", changes of topic and the `[mm:ss]` markers help with this.

Save `inventory.txt`. For each slide or section, write one short line per atomic point. Cover:
- definitions, features, steps of a process and mechanisms
- causes and "why" explanations
- examples and species
- numbers, dates and units
- comparisons, evidence and experiments
- people and history, and exceptions
- figure labels and take-home messages

Tag each line with its source: `[S]` slide text, `[I]` slide image, `[T]` transcript only. Mark lecturer emphasis ("classic exam question", "make sure you know…") with ★.

This list *is* "everything": the cards are written from it and checked against it. A learning-objectives slide is not carded itself; use it as a checklist, since every objective should be answerable from the cards.

Leave out:
- housekeeping: sound checks, deadlines, office hours, room changes
- jokes and tangents with no science in them
- repeated restatements

Assessment hints ("this comes up every year", "quiz next week") go in your chat summary, not on cards. Content the lecturer calls not examinable or "just for interest" still gets cards, tagged `non-examinable`, so the student can suspend them with one click.

### 4. Write the cards

Write `cards.json`: a JSON list of `{"front": "...", "back": "...", "tags": ""}` objects, each field one line of HTML. Use single quotes inside HTML attributes so the JSON stays simple.

- Work in lecture order, section by section from the inventory, following **Card style** below.
- Every inventory point must land on a card. ★ points usually earn a second card from another angle, e.g. "What is X?" and "Why is X important?".

The lecture sets the scope:
- A short gloss in brackets for a term the lecturer used but didn't define is welcome.
- New facts from outside the lecture are not. They dilute revision and can contradict how the lecturer framed things.
- Where the slides and speech disagree, use the version the lecturer settles on. A spoken correction beats the slide; otherwise trust the slide for numbers.

### 5. Audit coverage: the step that makes the deck complete

Do this as a separate pass, not from memory of writing the cards:
1. Go down `inventory.txt` and find the card(s) holding each line. For any line with no card, add it to a fitting card (if that card stays within the size guide) or write a new card.
2. Read the transcript once more, start to finish, asking only one question: is there a fact, number, example, reason or Q&A answer here that no card holds?
3. Check that every slide and every figure you viewed is represented.
4. Check the count. A 50-minute lecture usually gives roughly 40–60 cards, and more for survey lectures with many organisms or cases. Far fewer usually means points were merged away or skipped.

### 6. Build, check and deliver the import file

Write `make_anki.py` and run `python3 make_anki.py cards.json "<deck>" "<CODE>.<NN>_anki.csv"`. It refuses to write the file while there are unbalanced tags, empty fields or duplicate fronts. It also prints style statistics to compare with the student's deck:
- about 90% of fronts ending in "?"
- about 70–85% of backs with a list
- bold in about half or more of the backs
- median back length around 20–35 words

Fix and rerun until it writes the file.

Share the .csv with the user (attach or present it), then reply briefly with:
- the deck name and card count, and how coverage was checked (e.g. "all 26 slides, 5 figures, and 19 cards from spoken-only content")
- the misheard terms you corrected, and anything you couldn't resolve
- how many cards are tagged `non-examinable`, and any assessment hints the lecturer gave
- how to import: Anki → File → Import → choose the file. The deck, note type and fields are read from the file. If Anki reports an unknown note type, rebuild with `Basic` as the fourth argument.

If the user supplies their existing export for the lecture and wants it topped up, read it first and only write cards for inventory points it doesn't already cover, using its deck name and note type.

## Card style

### Fronts

- **A plain-text question ending in "?"**, about 5–12 words long (median about 7). Use `<em>` only for genus and species names. Topic-label fronts ("Excavata Subgroups", "Closed CS") are the weakest cards in the student's deck, because they don't say what to recall.
- **Openings:** roughly What 50%, How 15–20%, Why 10–15%, and the rest Which / When / Who / Describe / Outline. The student uses these patterns:
  - "What is X?" / "What is meant by X?" / "What defines X?"
  - "What is X and why is it important?" / "What is X and what is its function?". Compound fronts are for tight pairs only: at most two asks, on about 10% of cards.
  - "What are the three types of X?". Put the count in whenever the list is closed.
  - "How does X form / work?" / "How do <group> cope with X?" / "How does X differ from Y?" / "What is the key distinction between X and Y?"
  - "Why does X…?" / "Why is X important for Y?"
  - "Are X true Y? Why or why not?" / "Which of A, B and C is a true X?" These are for misconceptions.
  - "What would happen if X were missing?" / "What happens if b &gt; 1?" These are for mutants, perturbations and parameter regimes.
  - "What happened during the X period (dates)?" / "Who was X and why is he important?" / "What are the limitations of X?" / "When is X most useful?"
  - Ordinal series: "What is the first major tenet of X?". Step series: "(ABBR n) …" (see Splitting).
- **Make every front stand alone**, because cards are reviewed shuffled:
  - Name the group, organism or process ("…in Ascomycota?", "…of echinoderms?").
  - Expand abbreviations at first use ("shoot apical meristem (SAM)").
  - Put dates, synonyms and acronyms in brackets ("(4.0–2.5 Ga)", "(Vendian)", "(OTU)").
  - Quote the lecturer's catchphrases (“superb but biased”).
- **Answer every part of the front on the back.** If the lecture doesn't cover part of a question, cut that part from the front.
- **Never mention "the notes", "the slides" or "the lecture"** in a card ("as stated in the notes…"). That tests the source, not the biology.

### Backs: pick the shape that fits the content

**Size.** Usually 15–45 words, with a median around 25–30. Split anything over about 60 words unless it is a single mechanism or evidence story, and keep even those under about 90.

**Default form.** A `<ul>` of 2–5 bullets (median 3–4). Each bullet is a capitalised fragment of about 4–12 words with no full stop; use full sentences only for explanations. The first bullet answers the question directly. For a definition, restate the term: "A clade consists of…".

| Content | Shape |
|---|---|
| Definition | 1–2 bullets: "X is / consists of **defining phrase**", plus one of "Also referred to as…", "Useful for… / Not useful for…: reason", "Example: …" or "Thus…" |
| A single fact or single cause | One sentence, no list. Restate the subject and bold the answer ("Phloem conducts **sucrose and organic solutes**."). For Why, start "Because…"; for How, start "By…" or "Through…". About 15–25% of cards |
| Features, functions or reasons sharing one subject | A lead-in `<div>` that the bullets complete, each bullet agreeing with it: `<div>Because fungi:</div>` then "Are highly derived", "Possess chitinous walls…"; or "X are **…**, such as:" |
| Types, parts→function, A vs B, mutants or cases, timeline items | Label bullets: `<li><strong>Calyx (sepals):</strong> protect the bud</li>`. Exactly N bullets for "the N types of…" |
| Fates, derivations, transformations, condition→outcome | Arrow bullets: "Ectoderm → nervous system, epidermis"; "Trait evolved **once** → homologous" |
| Ordered steps or a short life cycle (up to about 6 steps) | `<ol>` in the present tense, using → and ploidy "(n)", "(2n)", "(n+n)", with products in bold ("→ **zygote (2n)**") |
| A taxon or organism group | "What are the defining features of X?": 6–10 fragments in body-plan order (habitat → ~species count → symmetry → germ layers → body cavity → gut → nervous system → circulation → segmentation → special structures). State absences ("No segmentation") |
| How a group copes with something | "How do <group> <verb>…?": 3–5 verb-first bullets with glosses |
| Experiment, evidence or a named gene | A chain: context (who, when, what was studied) → finding → what the gene or protein is (glossed) → manipulation and result → **bold conclusion** |
| A category with members, or a list of evidence | A header bullet ending in ":" with one nested level: `<li>Tadpole larvae have:<ul><li>Notochord</li>…</ul></li>` |
| Equation | The equation as its own bullet using `<sup>`/`<sub>` (`Y = aX<sup>b</sup>`), then a "Where:" bullet with nested "symbol = meaning" lines. Each regime (b = 1, b &lt; 1, b &gt; 1) gets its own "What happens if…?" card |
| Yes/no or misconception | Verdict first: `<div><strong>No.</strong> They lack:</div>` then the reasons |
| A person or piece of history | "Name (century or year)", then the idea, evidence, influence, and limitation ("However…") |

**Add-ons.**
- A closing `<div>Thus …</div>` take-home after the list, on about 15–20% of cards and on most "why" cards. Never put it inside the last `<li>`.
- A final "However…" bullet for caveats.
- An "Example: …" bullet with the lecture's own example.

### Bold, glosses, symbols, numbers

- **Bold (`<strong>`)** goes in about half to two-thirds of cards: 1–3 short spans of 1–4 words each. Bold any of these:
  - the defining phrase (not the whole sentence)
  - a key term at first mention
  - a number that is the answer
  - the label in a label bullet
  - the product of a step
  - contrast pairs (**once** vs **multiple times**)
  - a take-home conclusion

  Don't bold examples, glosses, lead-ins or whole answers. Bold works as a review cue only while it is rare.
- **Glosses in brackets** right after the term, in about 40–50% of cards: "plasmogamy (cytoplasmic fusion)", "TMAO (trimethylamine oxide)", "Porifera (sponges)". Keep brackets balanced and never nested.
- **The student's symbols:**
  - → leads to / becomes / produces
  - = equivalence or etymology (“angio” = closed)
  - \+ for "and" in short lists, / for alternatives, "vs"
  - ~ for approximations; also ≥, ≠, and × for crosses
  - chemistry in Unicode (O₂, CO₂, Na⁺, C₆H₁₂O₆)
  - algebraic exponents with `<sup>`/`<sub>`
  - `&lt;` and `&gt;` for < and >
- **Numbers.** Keep every number with its unit.
  - Put a space before units ("1 mm", "~2 m").
  - Use en-dash ranges ("30–33 phyla") and comma separators from 10,000.
  - Write deep time as "~541 Ma" / "~3.5 Ga", or "~130 million years ago (Early Cretaceous)".
  - The same quantity must be identical on every card that mentions it.
- **Italics** for genus and species (`<em>Saccharomyces cerevisiae</em>`), never for higher taxa.

### Splitting a lecture into cards

- **One examinable idea per card**, from one angle: what, features, how, why, compare, evidence or significance.
- **Chain a topic:** definition → types or list (with the count) → one card per type or case → mechanism → evidence or example → significance and limitations. After a family of related terms (e.g. mono-, para-, polyphyly), add a recap card of short parallel bullets.
- **Deliberate redundancy is good.** Core facts should appear on 2–3 cards from different angles, but never copy one card's bullets wholesale into another.
- **Long linear processes** (more than about 6 steps, or anything that would run past about 60 words) become a labelled series:
  - Prefix each front with `(ABBR n)`, where ABBR is the process's acronym, e.g. "(DF 1)" for double fertilisation.
  - Give one stage per card, with 3–6 bullets. The first bullet bridges from the previous stage.
  - Keep every front self-contained.
  - Add one overview card listing the stages in order.
  - A structure introduced mid-process (e.g. a crozier) gets its own unlabelled "What is X and what is its function?" card.
- **Life cycles:** one stage per card, each giving ploidy, division type (meiosis or mitosis, with or without cytokinesis) and counts (nuclei, cells, spores). Add a "Which generation dominates?" card.
- **Survey lectures** covering many taxa or organisms: for each group, write cards on defining features, subgroups (no more than 3 per card), examples, and special facets (photosynthetic status, economic or ecological importance). Add an overview card and a summary card across groups. All fronts are still questions.
- **A model organism or case study** gets a small cluster: what it is and why it's a good model, specific why-cards, and its life cycle.
- **A summary or take-home slide** becomes "What are the key take-home points about <topic>?".

### Voice

- **British spelling:** -ise/-isation, colour, behaviour, haemoglobin, fertilisation, moulting, centre, defence.
- **A concise revision-note register.** Fragments are fine. No first person, no slang, no chatty asides beyond what the lecturer said.
- **The student's connectors:**
  - a colon attaching an explanation ("Radial nerve net: no brain"), at most one per bullet
  - "Thus", "Therefore", "However"
  - "Key feature:", "Example:", "Also referred to as…", "Useful for…"
- **Keep the lecturer's material:** hedges ("may", "likely", "thought to"), named examples, everyday analogies ("(like strawberries)"), anecdotes and mnemonics.
- **No typos.** Spell taxa exactly as the slides do.

### What weak cards look like (don't write these)

- a topic-label front, or a back that is only an image
- a back that doesn't answer its front, or drifts into another card's question
- an overloaded card (more than about 7 bullets, several ideas, 90+ words): split it
- chained colons ("X: Y: thus Z") and unexpanded abbreviations ("CS")
- numbers that conflict between cards
- editor junk: ` `, `style=`, empty `<li>` or `<div><br></div>`, trailing `<br>`, `<u>`, `<li><div>` wrappers, a list nested beside an `<li>` instead of inside it

The editor junk is invisible when rendered; it just makes the cards harder to edit.

### Images

Turn diagrams into text cards. That is how the student cards figures, and text is what can be actively recalled. Attach an image only when the picture itself must be learned, such as a tree topology or a labelled structure, and only in addition to a text answer:
1. Save the slide render as `<CODE><NN>_slideNN.jpg`.
2. Reference it on the back with `<img src='ED14_slide07.jpg'>`.
3. Zip the images.
4. Tell the student to unzip them into Anki's `collection.media` folder (Windows `%APPDATA%\Anki2\<profile>\collection.media`; macOS `~/Library/Application Support/Anki2/<profile>/collection.media`).

### Examples from the student's own deck (lightly cleaned of editor artefacts and typos)

```text
Q: What is a clade?
A: <ul><li>A clade consists of a <strong>single ancestor and all of its descendants</strong>.</li><li>Also referred to as a monophyletic group</li></ul>

Q: What are trace fossils?
A: <div>Trace fossils are <strong>evidence of behaviour rather than the organism itself</strong>, such as:</div><ul><li>Footprints</li><li>Burrows</li><li>Feeding marks</li></ul>

Q: Why are fungi not considered the closest sister group to animals despite molecular similarities?
A: <div>Because fungi:</div><ul><li>Are highly derived</li><li>Possess chitinous cell walls that animals lack</li><li>Have lost flagella (except chytrids) and cilia</li><li>Have very different body organisation</li></ul><div>Thus fungi are not the sister group from which animals evolved.</div>

Q: What are the four main floral organ groups and what does each do?
A: <ul><li><strong>Calyx (sepals):</strong> protect the bud</li><li><strong>Corolla (petals):</strong> attract pollinators</li><li><strong>Androecium:</strong> stamens (anther + filament)</li><li><strong>Gynoecium:</strong> carpel (stigma, style, ovary)</li></ul>

Q: What are the defining features of echinoderms?
A: <ul><li>Marine, free-living</li><li>~7,000 species</li><li>Adults have <strong>pentaradial symmetry</strong></li><li>Larvae are <strong>bilateral</strong></li><li>Water vascular system that runs the tube feet</li><li>Radial nerve net: no brain</li><li>Radial haemal system: no heart</li><li>No segmentation</li></ul>

Q: What is the <em>Ulva</em> life cycle?
A: <div>Isomorphic alternation of generations:</div><ol><li><strong>Spore (n)</strong> germinates → <strong>haploid thallus</strong> (sheet)</li><li>Haploid thallus produces <strong>gametes (n)</strong> of two mating types (+/−)</li><li>Gametes swim towards light (eyespot, no pheromones), collide and <strong>stick via flagellar proteins</strong> → fuse → <strong>zygote (2n)</strong></li><li>Zygote grows into a <strong>diploid thallus</strong> that looks the same</li><li>Diploid thallus undergoes <strong>meiosis</strong> → <strong>spores (n)</strong> released</li></ol><div>Both generations are free-living and look alike.</div>

Q: What is Pax-6, and why was it a breakthrough discovery?
A: <ul><li>1990s: scientists studying <strong>aniridia</strong> (children born without irises) traced it to a mutated transcription-factor gene</li><li><strong>Pax-6</strong> is that transcription factor (a protein that switches target genes on or off): mutation causes aniridia in humans and eyelessness in <em>Drosophila</em></li><li>Overexpression in flies produces eyes in abnormal places</li><li>Despite ~600–700 million years of divergence, the <strong>same gene specifies eyes</strong> in flies and humans: a homologous feature</li></ul>

Q: How can homology be distinguished from homoplasy?
A: <ul><li>Traits must be <strong>mapped onto a phylogenetic tree</strong></li><li>Trait evolved <strong>once</strong> (in a common ancestor) → homologous</li><li>Trait gained or lost <strong>multiple times</strong> in separate taxa → homoplastic</li></ul><div>Homology <strong>cannot be determined without phylogeny and character mapping</strong>.</div>

Q: Are rhizoids true roots? Why or why not?
A: <div><strong>No.</strong> They lack:</div><ul><li>Lignified xylem</li><li>A root cap</li><li>Complex radial organisation</li><li>Lateral root branching</li></ul><div>They are simple gametophyte filaments.</div>

Q: How do impermeable skins still allow regulated exchange?
A: Through <strong>selectively permeable pores and canals</strong>, often containing regulated channels, e.g. aquaporins (protein channels that let water in or out).
```

## Scripts

Write each script to the working directory before using it.

### extract_slides.py

```python
"""Print every slide of a .pptx as numbered markdown (title, bullets indented by
level, tables, charts, picture alt text, speaker notes) and list the slides
that must be looked at as images because their content is in pictures.
Usage: python3 extract_slides.py deck.pptx > slides.md"""
import sys
from pptx import Presentation
from pptx.enum.shapes import MSO_SHAPE_TYPE


def in_reading_order(shapes):
    for sh in sorted(shapes, key=lambda s: (s.top or 0, s.left or 0)):
        if sh.shape_type == MSO_SHAPE_TYPE.GROUP:
            yield from in_reading_order(sh.shapes)
        else:
            yield sh


prs = Presentation(sys.argv[1])
to_view = []
for n, slide in enumerate(prs.slides, 1):
    title_shape = slide.shapes.title
    title = title_shape.text_frame.text.strip() if title_shape is not None else ""
    lines, words, visuals = [], 0, 0
    for sh in in_reading_order(slide.shapes):
        if title_shape is not None and sh.shape_id == title_shape.shape_id:
            continue
        if sh.has_text_frame:
            for p in sh.text_frame.paragraphs:
                t = " ".join(p.text.split())
                if t:
                    lines.append("  " * p.level + "- " + t)
                    words += len(t.split())
        if getattr(sh, "has_table", False) and sh.has_table:
            for row in sh.table.rows:
                cells = [" ".join(c.text.split()) for c in row.cells]
                lines.append("| " + " | ".join(cells) + " |")
                words += sum(len(c.split()) for c in cells)
        elif getattr(sh, "has_chart", False) and sh.has_chart:
            visuals += 1
            lines.append("[CHART: read it from the slide image]")
        elif sh._element.tag.endswith("}graphicFrame"):  # SmartArt, embedded objects
            visuals += 1
            lines.append("[DIAGRAM/OBJECT: read it from the slide image]")
        if hasattr(sh, "image"):  # pictures, including picture placeholders
            visuals += 1
            alt = " ".join(sh._element.xpath(".//p:cNvPr")[0].get("descr", "").split())
            lines.append(f"[PICTURE{': alt text = ' + repr(alt) if alt else ''}]")
    notes = ""
    if slide.has_notes_slide:
        notes = " ".join(slide.notes_slide.notes_text_frame.text.split())
    print(f"\n## Slide {n}: {title or '(no title)'}")
    print("\n".join(lines) if lines else "(no body text)")
    if notes:
        print(f"> Speaker notes: {notes}")
    if visuals or words < 8:
        to_view.append(n)

print("\n# Slides to VIEW as images (pictures/charts or little text): "
      + (", ".join(map(str, to_view)) or "none"))
```

### clean_transcript.py

```python
"""Turn a lecture transcript (.vtt / .srt / .txt / .docx / .pdf) into clean paragraphs.
Caption timestamps become a [mm:ss] marker about once a minute so speech can be
lined up with slides; cue numbers, tags and repeated rolling-caption lines are dropped.
Usage: python3 clean_transcript.py transcript.vtt > transcript_clean.txt"""
import re
import subprocess
import sys
from pathlib import Path

path = Path(sys.argv[1])
ext = path.suffix.lower()
if ext == ".docx":
    import docx
    raw = [p.text for p in docx.Document(str(path)).paragraphs]
elif ext == ".pdf":
    raw = subprocess.run(["pdftotext", "-layout", str(path), "-"],
                         capture_output=True, text=True).stdout.splitlines()
else:
    raw = path.read_text(encoding="utf-8-sig", errors="replace").splitlines()

CUE = re.compile(r"^\s*((?:\d+:)?\d{1,2}:\d{2})(?:[.,]\d+)?\s*-->")
TURN = re.compile(r"^(.{0,60}?)\s+((?:\d+:)?\d{1,2}:\d{2})\s*$")  # "Dr X   12:34" (Teams/Stream)


def seconds(ts):
    s = 0
    for part in ts.split(":"):
        s = s * 60 + int(part)
    return s


def mmss(sec):
    return f"[{sec // 60:02d}:{sec % 60:02d}]"


out, buf, last_mark, prev = [], [], -999, None
for line in raw:
    s = line.strip()
    if not s or s == "WEBVTT" or s.isdigit() or s.startswith(("NOTE", "Kind:", "Language:")):
        continue
    m = CUE.match(s)
    if m:
        t = seconds(m.group(1))
        if t - last_mark >= 60:
            buf.append(mmss(t))
            last_mark = t
        continue
    m = TURN.match(s)
    if m and len(s.split()) <= 8:
        if buf:
            out.append(" ".join(buf))
        buf = [f"{mmss(seconds(m.group(2)))} {m.group(1).strip()}:"]
        continue
    s = re.sub(r"<[^>]+>", "", s)  # VTT voice/colour tags
    if s == prev:  # rolling captions repeat lines
        continue
    prev = s
    buf.append(s)
    n_words = len(" ".join(buf).split())
    if (n_words > 120 and s.endswith((".", "?", "!"))) or n_words > 220:
        out.append(" ".join(buf))
        buf = []
if buf:
    out.append(" ".join(buf))

text = "\n\n".join(out)
print(text)
print(f"\n[{len(text.split())} words]", file=sys.stderr)
```

### make_anki.py

```python
"""Write cards.json ([{"front": html, "back": html, "tags": ""}, ...]) as an Anki
plain-text import file in the student's export format, after checking it.
Usage: python3 make_anki.py cards.json "Evolution and Diversity::ED.14" ED.14_anki.csv [notetype]"""
import csv
import hashlib
import html
import json
import re
import statistics
import sys
from html.parser import HTMLParser
from pathlib import Path

cards = json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))
deck, out = sys.argv[2], Path(sys.argv[3])
notetype = sys.argv[4] if len(sys.argv) > 4 else "Basic+++++"
B62 = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"


def guid(text):  # stable: re-importing the same card updates it instead of duplicating it
    n, g = int(hashlib.sha1(text.encode()).hexdigest(), 16), ""
    for _ in range(10):
        n, r = divmod(n, 62)
        g += B62[r]
    return g


class TagCheck(HTMLParser):
    VOID = {"br", "img", "hr", "wbr"}

    def __init__(self):
        super().__init__()
        self.stack, self.errors = [], []

    def handle_starttag(self, tag, attrs):
        if tag not in self.VOID:
            self.stack.append(tag)

    def handle_endtag(self, tag):
        if tag in self.VOID:
            return
        if self.stack and self.stack[-1] == tag:
            self.stack.pop()
        else:
            self.errors.append(f"</{tag}> does not match <{self.stack[-1] if self.stack else '-'}>")


def plain(h):
    return " ".join(html.unescape(re.sub(r"<[^>]+>", " ", h)).split())


problems, rows, seen = [], [], {}
for i, c in enumerate(cards, 1):
    front = " ".join(c["front"].split())  # one line per field; HTML ignores the whitespace
    back = " ".join(c["back"].split())
    for name, value in (("front", front), ("back", back)):
        if not plain(value) and "<img" not in value:
            problems.append(f"card {i}: empty {name}")
        chk = TagCheck()
        chk.feed(value)
        chk.close()
        if chk.errors or chk.stack:
            problems.append(f"card {i} {name}: unbalanced HTML {chk.errors or chk.stack}")
    key = re.sub(r"\W+", "", plain(front).lower())
    if key in seen:
        problems.append(f"card {i}: same front as card {seen[key]} ({plain(front)[:60]})")
    seen[key] = i
    rows.append([guid(deck + "|" + plain(front)), notetype, deck, front, back, c.get("tags", "")])

fronts = [plain(r[3]) for r in rows]
backs = [r[4] for r in rows]
bw = [len(plain(b).split()) for b in backs]
print(f"{len(rows)} cards  (deck '{deck}', notetype '{notetype}')")
print(f"fronts ending '?': {100 * sum(f.endswith('?') for f in fronts) // len(rows)}%   "
      f"backs with a list: {100 * sum('<li' in b for b in backs) // len(rows)}%   "
      f"backs with bold: {100 * sum('<b>' in b or '<strong>' in b for b in backs) // len(rows)}%")
print(f"back length (words): median {statistics.median(bw)}, max {max(bw)}; "
      f"backs over 80 words: {sum(w > 80 for w in bw)}")
if problems:
    print("\nNOTHING WRITTEN. Fix these in cards.json, then run again:\n" + "\n".join(problems))
    sys.exit(1)
with out.open("w", encoding="utf-8", newline="") as fh:
    fh.write("#separator:comma\n#html:true\n#guid column:1\n#notetype column:2\n"
             "#deck column:3\n#tags column:6\n")
    csv.writer(fh, delimiter=",", lineterminator="\n").writerows(rows)
print(f"wrote {out}")
```