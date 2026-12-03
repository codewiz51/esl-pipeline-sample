# The editable parts

Four things are meant to be changed: the **storyboard** (every week), the
**cast and register dictionaries** (when you make the project your
own), the **Python code**, and the **output formatting**. Everything
else should stay as it is.

Rule of thumb: when the same mistake appears run after run, fix it where
it comes from (a storyboard fact, a dictionary entry, a template rule, a
code check), not in each week's output.

## 1. The storyboard

One file per week in `source_docs/WeeklyTemplates/`, named
`WeekNNStoryBoard.md`. Copy last week's and edit it. `Week01StoryBoard.md`
is a complete working example.

```
WEEK 01 - STORY BOARD

WEEKLY VERB FOCUS:
Make - English example - Spanish example (hacer / preparar)
...

# === WEEK NOTES ===            (optional: facts that hold all week)
# === END WEEK NOTES ===

# MONDAY STORYBOARD
Introduce "make" - "hacer / preparar"      <- the day's focus line
Examples:
English sentence. - Spanish sentence.

# === VOCAB MONDAY ===
word or idiom - palabra o modismo
# === END VOCAB MONDAY ===

1 - First story bullet.
2 - Second story bullet.

# TUESDAY STORYBOARD
...  (through SUNDAY)
```

The parser is `sourcecode/storyboard_utils.py`. Keep the headers exactly
as shown: `# DAY STORYBOARD` and the `VOCAB` / `END VOCAB` markers.

Habits that keep the output good:

- **Long days** (Monday, Thursday, Friday, Saturday): one main event.
  Cut everything else to a sentence or drop it.
- **Short days** (Tuesday, Wednesday, Sunday): at most one scripted
  exchange of three or four lines.
- Every vocabulary item must appear in that day's bullets. List the items
  the story uses first (the Five-Minute lesson keeps the first four).
- Give no two days the same emotional register.
- Put limits that apply to the whole week (hours, who appears on which
  day, what a character may and may not do) in **WEEK NOTES**, as plain
  facts. The model copies bullets into the story, so rules written as
  bullets end up in the story.
- Write WEEK NOTES and STUDY NOTES as facts, not as instructions. The
  model treats their contents as source material. STUDY NOTES (per day)
  hold exact material, such as practice questions with answers; only the
  Examples and Student Questions passes see them.
- Check the Spanish glosses for your target region before running.

## 2. The cast and the register

The cast is the one thing you must replace to make this your own. The
sample's cast (Nora and the Corner Bean Cafe) is invented. It lives in
more than one place, and they must agree:

| Where | What to change |
|---|---|
| `MainLessonTemplate.txt`, `#BEGIN DICTIONARY: CHARACTERS` | the full cast: name, role, relationships, tone notes |
| `FiveMinuteTemplate.txt`, `#BEGIN RULES: CHARACTER_DICTIONARY` | the same cast (kept in sync by hand) |
| `MainLessonTemplate.txt`, `NARRATIVE_REWRITE`, `STORY_QUALITY` and `SECTION_CONTENT` | names used as examples, and the list of the protagonist's family |
| `sourcecode/qa_utils.py`, `PERSONAL_CAST` and the `like Nora` check | the protagonist's family and friends, so the checker can tell when a question treats them as the student's |
| `sourcecode/passes.py` | the protagonist's name inside the prompt examples (search for `Nora`) |
| `Week01StoryBoard.md`, WEEK NOTES | setting and who appears when |
| `sourcecode/tests/`, `tools/mock_ollama.py` | test data that uses the sample names |

After a cast change, search the whole folder for the old names:
`grep -rn "OldName" sourcecode source_docs`.

`REGIONAL_REGISTER` (in the Main template) lists the Spanish words your
students' region prefers and the ones to avoid. `BASE_CORRECTIONS` in
`sourcecode/commonFunctions.py` turns the most common wrong forms into
the right ones after generation. A storyboard can also carry weekly
corrections. The sample's entries reflect one Spanish-speaking
audience; replace them with your own.

## 3. The Python code

All of it is in `sourcecode/`; run commands from that folder.

| To change... | Edit | Then |
|---|---|---|
| a pass's instructions, or its order | `passes.py` (the prompt text is in the pass functions) | run the unit tests and one real week |
| what the model is told for a rule | the template block, via `rule_utils.py` | `--check` catches a missing block |
| recurring Spanish fixes | `BASE_CORRECTIONS` in `commonFunctions.py` | tests in `test_corrections.py` |
| warning-only checks (hint length, the student's life, translation direction, story length) | `qa_utils.py` | `test_qa.py` |
| model name, timeouts, context size, machines | `config.py` | `--check` |
| how a storyboard is parsed | `storyboard_utils.py` | `test_storyboard.py` |
| how a run is stored or resumed | `runs.py`, `runlog.py` | `test_runs.py` |

Habits:

- Run `python3 -m unittest discover -s tests -t .` after every change.
  It takes seconds and needs no model.
- Run the mock server (`tools/mock_ollama.py`) after a structural change.
  It exercises passes, checkpoints and resume.
- To see which prompts a change touches, capture the prompts with fake
  answers before and after, and compare them.
- Put checks that can be done in code in `qa_utils.py` or
  `validate_markdown()`, not in the prompt. Prompt-only rules are the
  ones that slip.

## 4. The output formatting

Output is plain Markdown, never HTML. Letting the model write the
formatting made headings and styles drift from day to day, so the
formatting is fixed by rules and checked by code.

| Part | Where |
|---|---|
| Main layout rules (day heading, section headings, story structure, numbered lists, only two bold labels, no tables or fences) | `MainLessonTemplate.txt`, `#BEGIN RULES: MARKDOWN_LAYOUT` |
| Five-Minute layout rules | `FiveMinuteTemplate.txt`, `#BEGIN RULES: FIVEMINUTE_FORMAT` |
| Section names and order | `SECTION_ORDER` in `state.py`, `MAIN_REQUIRED_SECTIONS` and `SUPPORT_REQUIRED_SECTIONS` in `commonFunctions.py` |
| Structural validation (exit code 3) | `validate_markdown()` in `commonFunctions.py` |
| Word output (styles, fonts, columns) | `reference.docx`, applied by `toDocx.py` through pandoc |

To rename, add or reorder a section, change **all** of these together:
the layout rule in the template, `SECTION_ORDER`, the required-sections
list, the pass that writes the section, and the tests. Missing one gives
exit code 3 or a lesson with an empty section.

To restyle the Word output, open `reference.docx` in Word or LibreOffice,
change the styles (Heading 1, Heading 2, Normal, list styles), and save
it with the same style names. Pandoc maps Markdown headings to those
styles. The templates require a blank line between a plain-text label
and the numbered list that follows it; without it, pandoc merges them and
the numbering is lost.

Both pipelines write Markdown only. Correct the Markdown by hand, then
run `toDocx.py` on the corrected files, so a .docx is never made from
uncorrected text.
