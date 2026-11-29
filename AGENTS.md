# AGENTS.md

Exam-prep notes for **BVS05** (semester exam, Winter). One folder per subject, one `.md` per unit. Notes are read in **Obsidian on desktop and phone**, so formatting rules matter.

## Repo layout

```
bvs05/
  Basic Python Programming (02 Dec)/       7 units, notes written
  DOTNET Programming Using C# (04 Dec)/    6 units, notes written
    code/                                   PYQ answers and programs, one file per unit
  Entrepreneurship Development (07 Dec)/   6 units, notes written
  Statistical Programming Using R (09 Dec)/ 7 units, notes written
    solving/                                worked problems, one file per unit
```

Folder name = subject + exam date. `.obsidian/`, `.trash/` and the timetable file are git-ignored; do not commit them.

## What a unit file starts as

Each unit file begins as:

```
- [ ] Topic one
- [ ] Topic two
...

---

## PYQs

- Question text *(Summer 2025)*
```

The checkbox list is the **syllabus**. The PYQs are previous-year questions: they *may* repeat but are not the syllabus.

## Rules for writing a unit

### Scope (most important)
1. **One numbered section per checkbox, in checklist order.** Nothing else gets its own section.
2. Cover every checkbox fully, but add **nothing outside the syllabus** (no version-history trivia, no bonus modules, no "while we're here" topics).
3. If a PYQ needs something outside the syllabus (a helper class, a library function, a longer program), put it **only inside the `## PYQs` section** under that question. Never as a main section.
4. If a checkbox is ambiguous or odd (eg "Interlude in Python"), pick a sensible meaning, state it in one italic line under the heading, and move on.
5. If two checkboxes overlap (eg "Generators" and "Generators and yield"), give each its own section and split the content sensibly.
6. If the subject is not about programming (eg Entrepreneurship), the same rules apply: definitions, points, tables, short examples, no padding.

### Depth and style
- **Telegraphic**: drop filler words, short bullets, tables, code blocks. Easy to read, easy to expand on in the exam.
- **Moderately long**: not a PDF, but never cut corners. Under-explaining was a repeated complaint.
- Where a topic has many sub-items (methods, exceptions, operators, schemes, agencies, distributions), use a **table with one example or note per item**, not a bare list of names.
- Programming subjects: every concept gets a small runnable code example with output in a comment.
- Keep the original checkbox list at the top and `## PYQs` at the bottom.
- End the file with `## PYQs`: for each question, a short **answer outline** (what to write, which section to use) and, for programs, the **full code with sample output** (this is where out-of-syllabus helpers are allowed).

### Obsidian / phone formatting (plain markdown only)
- Use only headings, lists, tables, code blocks. **No Dataview, no plugins, no callouts** (`> [!tip]`), no wikilinks needed.
- **Tables: max 4 columns** (phone width).
- **Blank line before every table** and before every `---` rule. (A `---` directly under text turns that text into a heading; a table directly under text will not render.)
- **Never put a pipe character inside a table cell**, even inside backticks. Write "pipe (OR)" in words.
- **Never start inline code with an equals sign** (a lone one, or a double one): Dataview treats it as a query. Write `a == b` or `x = 5` instead, and never put just the operator alone in backticks.
- Inside normal text, avoid `{{`, `<%` and `[!` sequences.
- **Avoid a double colon** in text or tables (Dataview reads "key, double colon, value" as an inline field). Write `read_excel()` instead of a package name joined to a function with double colons. Inside code blocks it is fine.
- Dataview also runs inline code that starts with a dollar sign followed by an equals sign (inline JavaScript); never write that either.

## Maths subjects and the `solving/` folder

Used for numerical subjects (done for Statistical Programming Using R; reuse for any other maths-heavy subject).

**Programming subjects with long PYQ lists** (DOTNET) use a `code/` folder the same way: `code/N. Topic PYQ Solutions.md` holds every PYQ with its answer or full program, and the chapter note's `## PYQs` section is a single link to it.

- **Maths in LaTeX** using Obsidian's built-in math: inline `$...$`, display `$$...$$`. This is core Obsidian, not a plugin.
  - Write "given" as `\mid` (never a pipe character) so tables do not break
  - Avoid `{{`; keep `$` signs balanced
  - Keep display equations short for phone width
- **Beginner-friendly**: assume the user has not studied the subject. Define every symbol and term the first time it appears, in plain words, then give the formula. Add a tiny example where it helps.
- **`solving/` folder** inside the subject folder, one file per unit that has numerical or programming problems: `N. Topic Solved Problems.md`.
  - The chapter note links to it at the top and from the relevant PYQ answer; the solving file links back with `../`
  - Use relative markdown links with `%20` for spaces. **No heading anchors** (`#...`): Obsidian and GitHub differ
  - Order: the PYQ problems first (Problem 1, 2, ...), then likely exam-type practice
  - Each problem: question, idea in one or two lines, numbered steps with the formula and numbers, a bold final answer, then the R code if the subject uses R
- For theory-only PYQs, the PYQ answer outline sits in the chapter note and the worked numbers sit in `solving/`.
- **Verify every number** before writing it (no R installed here, so check with plain Python `math`). For random output, say the exact numbers depend on the seed. State assumptions such as "no replacement".
- Tables of values (critical values, distributions) go **vertical** (2 to 3 columns), not wide.

## Workflow when picking up a new subject or unit

1. Read the unit file (checklist + PYQs). Check which units of that subject are already written so style stays consistent.
2. Draft one section per checkbox. Keep PYQ-only material in the PYQs section.
3. Re-read the finished file once for scope creep (anything not on the checklist and not needed by a PYQ gets cut).
4. Run the lint below on every changed file; fix every hit.
5. Tell the user what was assumed (ambiguous checkboxes) and what was left out.

## Lint (run from repo root)

Checks the formatting rules above. Prints nothing wrong when the list is empty.

```bash
python3 -I - <<'EOF'
import re, glob
for f in sorted(glob.glob("*/[0-9]*.md") + glob.glob("*/solving/*.md") + glob.glob("*/code/*.md")):
    L = open(f).read().split("\n"); inc = False; bad = []; blk = False
    for i, l in enumerate(L):
        if re.match(r"```\s*dataview", l, re.I): bad.append((i+1, "dataview code block"))
        if l.startswith("```"): inc = not inc; continue
        if inc: continue
        n2 = l.count("$$")
        if n2 % 2: blk = not blk
        if not blk and n2 == 0 and l.replace("$$", "").count("$") % 2 and "`$`" not in l: bad.append((i+1, "odd number of $"))
        for m in re.finditer(r"(`+)(.+?)\1", l):
            c = m.group(2).strip()
            if c.startswith("=") or c.startswith("$="): bad.append((i+1, "inline code starts with = (Dataview)"))
        if "::" in l: bad.append((i+1, "double colon (Dataview inline field)"))
        if l.startswith("|") and i and not L[i-1].startswith("|") and L[i-1].strip(): bad.append((i+1, "table needs blank line above"))
        if l.strip() == "---" and i and L[i-1].strip(): bad.append((i+1, "--- needs blank line above"))
        if l.startswith("|"):
            j = i
            while L[j].startswith("|"): j -= 1
            h = L[j+1].count("|") - 1
            if h > 4: bad.append((i+1, f"{h} columns"))
            if l.count("|") - 1 != h: bad.append((i+1, "cell count mismatch (pipe in a cell?)"))
        if re.search(r"\bdataview\b|\[!|\{\{|<%", l): bad.append((i+1, "plugin syntax"))
    if inc: bad.append(("EOF", "unclosed code fence"))
    if blk: bad.append(("EOF", "unclosed $$ block"))
    print(f, bad or "ok")
EOF
```

## Git

- Remote: `https://github.com/adtytiw/bvs05` (public). Branch `main`.
- Do not commit or push unless the user asks.
- Keep commit messages short and descriptive (`Add Entrepreneurship unit 1-3 notes`).

## Status

| Subject | Units | State |
|---|---|---|
| Basic Python Programming | 7 | all written |
| DOTNET Programming Using C# | 6 | all written, with `code/` (6 files) |
| Entrepreneurship Development | 6 | all written (theory subject, no `solving/`) |
| Statistical Programming Using R | 7 | all written, with `solving/` (7 files) |

Update this table when a subject is finished.
