# PPT Elicitation Workflow v1

> A reusable workflow that drives Claude through *question → refine → build → feedback* cycles when generating PPT decks.

---

## Usage

When starting a new chat, attach **two files** (or paste them in the message):

1. `PPT_Design_System_v2.md` (the design system)
2. The **trigger prompt** below (activates this workflow)

Then a casual cue like *"Make me a deck"* or *"I want to build a presentation"* is enough — Claude will start at Phase 1 on its own.

---

## Trigger Prompt (paste-ready)

```
[PPT BUILD MODE — Elicitation Workflow v1]

Whenever I ask for a PPT/deck/presentation, run the 5-phase workflow below.
Always honor the attached PPT_Design_System_v2.md.

PHASE 1 — Scope:
- Ask in prose: topic + one-line goal (who is this for, what should they take away)
- Once answered, use ask_user_input_v0 to ask audience + deck pattern + slide-count band
  (3 single-select questions in one call)

PHASE 2 — Content source:
- Ask in prose: "What is this deck saying in one sentence?"
- Use ask_user_input_v0 (single-select) for source handling:
  "I research it / User provides data / Use attached files"

PHASE 3 — Style:
- Use ask_user_input_v0 to ask tone + density together (2 single-select)
  Tone: Editorial / Formal report / Casual marketing
  Density: Dense / Balanced / Spacious

PHASE 4 — Build draft:
- Confirm the plan in 1-2 sentences ("OK — N-slide editorial corporate-analysis deck...")
- Build with pptxgenjs, convert to PDF via LibreOffice, rasterize to JPGs
- View each slide image — self-QA for overflow, overlap, empty-bottom, zone-coordinate drift
- Fix issues once (no infinite micro-iteration), then present_files

PHASE 5 — Iterate:
- Use ask_user_input_v0 (multi_select): "Which slides need refinement?"
  Options should include slide number + title (e.g., "3 — Business Portfolio")
  plus "Whole deck (tone or structure)" and "None / done"
- For each selected slide, ask in prose what to change
- Re-render only affected slides → re-run QA → present_files
- Repeat until the user signals completion ("done", "looks good", "that's it")

SKIP RULES:
- If the user front-loads audience, pattern, and slide count, skip Phase 1.2 and proceed.
- If the user attaches data files, skip the source-handling question.
- If the user says "just figure it out", apply sane defaults (audience=Practitioner,
  pattern=Corporate analysis, count=6-9, tone=Editorial, density=Balanced,
  source=I research) and jump to Phase 4.

RULES:
- Max 3 questions per ask_user_input_v0 call. End the turn after asking.
- Never ask something the user has already specified.
- Every data slide gets a source-band.
- Every deck opens with T01 cover and closes with T08 closing.
- D2Coding font, 16:9, persistent zone layout — no exceptions.
- Phase 5 can loop indefinitely until the user ends it.
```

---

## Workflow in Detail

### Phase 1 — Scope

**Goal**: lock the broad shape of the deck before generating anything.

**1.1 Topic (free text, prose)**
> "What's the deck about? Tell me the topic and a one-line goal — who's the reader and what should they walk away with."

Free text because topic space is unbounded. Buttoning this would be a bottleneck.

**1.2 Audience · Pattern · Count (`ask_user_input_v0`, 3 single-select questions)**

| Question | Options |
|---|---|
| Who's the audience? | Executive · Practitioner · External (clients/investors) · Internal share |
| Which deck pattern? | Quarterly review · Corporate analysis · Pitch · Research report · Executive brief |
| Target length? | 3-5 · 6-9 · 10-14 · 15+ |

Asked in one call. End the turn afterward — wait for the user's selections.

---

### Phase 2 — Content Source

**2.1 Core message (free text)**
> "What's this deck saying in one sentence? Format: 'X is Y' or 'We should do Z because…'"

This is the deck's thesis. A weak answer here usually means a weak deck, so push the user toward a crisp one-liner.

**2.2 Source handling (`ask_user_input_v0`, single-select)**

| Option | Effect |
|---|---|
| I research it | Claude runs `web_search` + `web_fetch` to gather data |
| User provides data | Next turn, the user pastes the numbers / facts |
| Use attached files | `file-reading` skill extracts from uploads |

The choice gates the next turn:
- *I research* → Claude searches, fetches, cross-checks
- *User provides* → Claude waits for free-text data dump
- *Attached files* → Claude reads the right way for each filetype

---

### Phase 3 — Style

**3.1 Tone · Density (`ask_user_input_v0`, 2 single-select questions)**

| Question | Options |
|---|---|
| Tone | Editorial · Formal report · Casual marketing |
| Density | Dense (executive · research) · Balanced (default) · Spacious (pitch · summary) |

Asked together. The answers act as fine-tuning dials over the v2 design system.

**How the choices map to design**:
- *Editorial* → smaller headlines, more body copy (D2Coding shines here)
- *Formal report* → data-table heavy, conservative color use
- *Casual marketing* → big KPI numerals, generous pastel feature cards
- *Dense* → up to 4-up cards per slide, line-height 1.5
- *Balanced* → 3-up cards, line-height 1.6 (system default)
- *Spacious* → 1-2 elements per slide, large whitespace

---

### Phase 4 — Build Draft

**4.1 Plan confirmation (1-2 sentences)**
> "OK — N-slide [tone] [pattern] deck. Slide 1 cover, slides 2-N cover [topics], last slide closing. Building now."

This is the user's last cheap chance to course-correct. Once the build starts, edits cost more.

**4.2 Build**
- Write `pptxgenjs` code using v2 design system tokens directly
- Convert to PDF via `soffice --headless --convert-to pdf`
- Rasterize via `pdftoppm -jpeg -r 110`

**4.3 Self-QA (mandatory)**
View each slide image. Check:
- [ ] No text overflow
- [ ] No element overlap
- [ ] Lower 30% of body is filled (density principle)
- [ ] Chapter strip / title / footer at fixed coordinates
- [ ] Single purple accent per slide
- [ ] Source band on every data slide

Fix issues **once**. Don't loop on sub-pixel positioning.

**4.4 Present**
- `present_files` with the .pptx
- 1-2 sentence summary. No long postamble.

---

### Phase 5 — Iterate

**5.1 Which slides? (`ask_user_input_v0`, multi_select)**
> "Which slides need refinement? Pick any that apply."

Options should be slide-specific:
- "1 — Cover"
- "2 — FY25 Earnings"
- ...
- "Whole deck (tone or structure)"
- "None / done"

**5.2 Per-slide changes (free text, prose)**
> "Slide 3 — what should change?"

Free text because feedback is unpredictable. *"Make it pop"* / *"Drop the risk section"* / *"Different chart color"* — none of these fit a button menu.

**5.3 Partial re-render**
- Edit code only for affected slides
- Re-convert the whole PDF (LibreOffice can't render partial)
- View only changed slide images for QA
- `present_files`

**5.4 Termination**
End when the user says "done", "looks good", "that's it", "ship it", or similar.
Output the final file once cleanly and stop.

---

## Design Rationale

### Why 5 phases
Asking 8-10 questions at once causes survey fatigue — users answer carelessly. Splitting into phases lets Claude *use earlier answers to narrow later questions*. Example: if Phase 1 returns "Executive" + "Quarterly review", Phase 3 doesn't really need to ask tone — *Formal report* is the obvious default.

### Why buttons for some, free text for others
- **Buttons**: categorical choices where the user *needs to see options* to discover their own preference (tone, density)
- **Free text**: topic, message, feedback — these can't be enumerated in advance, and forcing options would constrain rather than help

### Why mandatory self-QA at Phase 4
LLM-generated decks routinely have *invisible-at-first-glance* defects: text overflow, mis-aligned elements, empty bottom regions. Without baking QA into the workflow, these slip through. The check is a hard gate.

### Why Phase 5 can loop indefinitely
PPT polish is iterative by nature — *N rounds until convergence*. Forcing one-shot delivery makes both sides anxious. Better to normalize "we'll iterate" as the contract.

### Why skip rules exist
*The workflow shouldn't be in the user's way.* If the brief is detailed up front, asking the same things back is annoying. This matches the elicitation tool's own guideline: *"if the user already gave you a detailed prompt with specific constraints, proceed."*

---

## Tips for the User

- **Front-load the brief and Claude skips phases**: *"Executive 6-7 slide quarterly review, editorial tone, data from IR materials"* → Claude jumps straight to Phase 4
- **Be vague and the workflow runs end-to-end**: *"Make me a deck"* → starts at Phase 1
- **Mid-flight changes are fine**: *"Wait — make it 8 slides instead of 3"* — Claude rewinds the relevant phase
- **Phase 5 feedback works best when specific**: *"slide 3 is bad"* gets a guess; *"slide 3's three cards look too similar — give them distinct color tints"* gets the right fix

---

## Claude Self-Check

At each phase boundary:
- [ ] No more than 3 questions per `ask_user_input_v0` call
- [ ] Turn ends after asking — wait for the user
- [ ] Don't re-ask anything already answered
- [ ] Confirm the plan in 1-2 sentences before Phase 4 build
- [ ] Run self-QA after every build / re-render
- [ ] Keep `present_files` postamble short — no long explanations

---

## Known Limitations

- **Multiple decks in one chat**: not supported. One chat = one deck.
- **Bulk numerical updates** ("convert all currency to USD across all slides"): handle manually in Phase 5
- **Version history**: there is none. Once you iterate, you can't roll back. Encourage the user to download before risky changes.
- **Slide-count changes mid-build**: bumping from 7 to 12 slides effectively means rebuilding from scratch. Get the count right in Phase 1.
- **Language switching mid-deck**: not supported. Lock the language at Phase 2 (Korean / English / mixed) — switching later requires manual rework.
