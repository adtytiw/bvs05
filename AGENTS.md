# AGENTS.md

Exam-prep notes for **BVS05** (semester exam, Winter). One folder per subject, one `.md` per unit. Notes are read in **Obsidian on desktop and phone**, so formatting rules matter.

## Repo layout

```
bvs05/
  Basic Python Programming (02 Dec)/       7 units, notes written
  DOTNET Programming Using C# (04 Dec)/    6 units, checklist + PYQs only
  Entrepreneurship Development (07 Dec)/   6 units, checklist + PYQs only
  Statistical Programming Using R (09 Dec)/ 7 units, checklist + PYQs only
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
- **Never start inline code with an equals sign** (`` `=` ``, `` `==` ``): Dataview treats it as a query. Write `a == b`, `x = 5` instead.
- Inside normal text, avoid `{{`, `<%` and `[!` sequences.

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
for f in sorted(glob.glob("*/[0-9]*.md")):
    L = open(f).read().split("\n"); inc = False; bad = []
    for i, l in enumerate(L):
        if l.startswith("```"): inc = not inc; continue
        if inc: continue
        if re.search(r"(^|[^A-Za-z0-9_`])`=", l): bad.append((i+1, "inline code starts with ="))
        if l.startswith("|") and i and not L[i-1].startswith("|") and L[i-1].strip(): bad.append((i+1, "table needs blank line above"))
        if l.strip() == "---" and i and L[i-1].strip(): bad.append((i+1, "--- needs blank line above"))
        if l.startswith("|"):
            j = i
            while L[j].startswith("|"): j -= 1
            h = L[j+1].count("|") - 1
            if h > 4: bad.append((i+1, f"{h} columns"))
            if l.count("|") - 1 != h: bad.append((i+1, "cell count mismatch (pipe in a cell?)"))
        if re.search(r"dataview|\[!|\{\{|<%", l, re.I): bad.append((i+1, "plugin syntax"))
    if inc: bad.append(("EOF", "unclosed code fence"))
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
| DOTNET Programming Using C# | 6 | checklist and PYQs only |
| Entrepreneurship Development | 6 | checklist and PYQs only |
| Statistical Programming Using R | 7 | checklist and PYQs only |

Update this table when a subject is finished.
