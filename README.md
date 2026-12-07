# Claude Anki Skill: lecture → Anki flashcards

A [Claude skill](https://support.claude.com) that turns **lecture slides (.pptx / PDF)** and a **lecture transcript or captions** (.vtt, .srt, .txt, .docx, .pdf) into a complete, import-ready **Anki deck**.

It doesn't just skim the slides. Claude:

1. Pulls out every slide's text, tables, speaker notes and figure labels, and looks at each diagram
2. Reads the whole transcript and fixes words the auto-captions misheard
3. Builds an inventory of every examinable point (slide text, figures, and things only said out loud)
4. Writes cards in one consistent, proven style: question fronts, short bulleted backs, sparing bold
5. Audits coverage against the inventory, then checks the cards and builds an Anki CSV

You get one `.csv` per lecture that Anki imports in one step, with the deck name, note type and fields already set.

## Install (Claude.ai / Claude app)

1. Download **`anki-lecture-cards.zip`** from this repo (click the file, then the download button).
2. In Claude's **Settings**, find the **Skills** section and upload the zip.
3. Start a new chat, attach a lecture's slides and transcript, and ask: *"Make Anki cards for this lecture."*

**Claude Code:** copy the `anki-lecture-cards` folder into `~/.claude/skills/`.

## Use

Attach the slides and/or transcript and say which module and lecture number it is, e.g.

> Make Anki cards for Molecular Genetics lecture 6

Claude replies with the `.csv` plus a short summary (card count, coverage, caption fixes, exam hints the lecturer dropped).

**Import into Anki:** File → Import → choose the `.csv`. Done.

## Before you use it: it's tuned to its author

This skill was written for one student's deck, so a few defaults are personal. Edit `SKILL.md` to suit you:

- **Note type:** cards use the note type `Basic+++++`. If you don't have that note type, either just tell Claude *"use the Basic note type"*, or change `Basic+++++` to `Basic` in `SKILL.md` and in `scripts/make_anki.py`.
- **Who the student is:** the opening paragraph describes a Year 2 Biological Sciences student at Imperial. Swap in your own course and year.
- **Spelling:** British spelling is the default (colour, fertilisation). Change the *Voice* section if you want American spelling.
- **Deck naming:** `Module name::CODE.NN`, e.g. `Evolution and Diversity::ED.14`.

The card-style rules and examples (from a 641-card Evolution and Diversity deck) work well for any science-heavy module.

## What's in here

```
anki-lecture-cards/
├── SKILL.md                  ← the skill itself (Claude reads this; scripts are embedded in it)
└── scripts/                  ← the same three scripts as standalone files, if you want to run them yourself
    ├── extract_slides.py     slides (.pptx) → numbered markdown + list of slides to view
    ├── clean_transcript.py   captions/transcript → clean text with [mm:ss] markers
    └── make_anki.py          cards.json → checked Anki import .csv
anki-lecture-cards.zip        ← ready-to-upload copy of the folder above
```

`SKILL.md` is the source of truth. If you edit a script, update it in `SKILL.md` too.

Running the scripts yourself needs Python 3 with `pip install python-pptx python-docx`, and `poppler` (for `pdftotext` / `pdftoppm`).

## Licence

MIT. Use it, change it, share it.
