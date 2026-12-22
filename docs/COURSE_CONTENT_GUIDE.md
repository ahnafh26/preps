# Course content standard (version 1)

Preps teaches university course material and provides practice exams. This is
the shared organization contract for Claude, GPT, and human contributors.

## Existing directory names are authoritative

The university/campus folders were expanded from `chatgpt-batches.zip` without
renaming them. Their existing numbered `.txt` files are research batch inputs;
preserve their paths and contents. The ZIP remains the original snapshot.
Future research results belong in course folders, not inside the ZIP.

Use this hierarchy:

**Existing university/campus folder -> courses -> official course code -> material type -> topic or exam.**

For U of T, use the existing separate folders:

- `University-of-Toronto-St-George/`
- `University-of-Toronto-Mississauga/`
- `University-of-Toronto-Scarborough/`

Do not add another university layer above these, merge campuses, or create a
second spelling of an existing university directory.

```text
University-of-Toronto-St-George/
  University-of-Toronto-St-George-01.txt  # existing research input
  courses/
    README.md                          # directory instructions
    mat135h1/                          # illustrative course, not seeded data
      course.json
      README.md
      sources.json
      coverage.md
      learn/
        01-limits/
          unit.json
          01-introduction.md
          assets/
      practice/
        questions.json
        exams/
          practice-midterm-01.json
      references/
        lectures.json
        assignments.json
        past-exams.json
```

Create topic folders and content files when material exists. Do not add empty
lessons, fabricated course records, or placeholder exam questions to the catalog.

## Course identity and sorting

Verify the official university, campus, code, and title before creating a course.
Use the complete official code: lowercase it and remove whitespace for the
directory (`MAT 135H1` -> `mat135h1`). Retain suffixes and meaningful punctuation.
Preserve the official display code and title in `course.json`. Course titles do
not form directory names. Record aliases only when their equivalence is verified.

The globally unique course ID is `<existing-university-folder>/<course-folder>`.
The same code at a different institution or campus is a different course.
If a legacy folder exists, update it rather than creating a duplicate; document
any required migration before changing paths used by the app.

Order topics using a verified syllabus or course outline, not discovery order.
Use two-digit prefixes in topic/lesson paths. Give units stable IDs independent
of ordering so reordering does not change references. Preserve existing paths
unless a deliberate migration is necessary. Within topics, order lessons from
prerequisites to explanation to application. List exams newest year first, then
term (`winter`, `spring`, `summer`, `fall`); put unknown dates last.

## Required course files

Use UTF-8, JSON with two-space indentation, lowercase kebab-case filenames, and
ISO dates (`YYYY-MM-DD`). Required unknown scalar values are `null`; unknown
lists are `[]`. Never guess missing metadata. All JSON documents have
`schema_version: 1`. These are documented conventions, not an automated validator.

`course.json` contains:

```json
{
  "schema_version": 1,
  "id": "University-of-Toronto-St-George/mat135h1",
  "university": "University of Toronto",
  "campus": "St. George",
  "code": "MAT135H1",
  "title": "<verified official title>",
  "aliases": [],
  "description": null,
  "prerequisites": [],
  "status": "draft",
  "updated_at": "<YYYY-MM-DD>",
  "source_ids": [],
  "units": []
}
```

The example is a template, not verified catalog data. `units` entries contain
`id`, `title`, `order`, and `path` relative to the course folder. `source_ids`
support the official identity and description. A course without verified
identity sources must not be published.

`README.md` has sections: Overview, Learning units, Practice exams, Sources,
and Known gaps. Link to actual files; do not manually duplicate source records.

`coverage.md` contains the syllabus source and term, plus a table:
`Topic ID | Syllabus topic | Lesson paths | Question IDs | Exam IDs | Status | Gaps`.
State whether the syllabus is complete or unavailable. Distinguish missing,
draft, reviewed, and published coverage; never infer completeness from file count.
Record term/instructor differences rather than presenting one outline as universal.

## Sources and incoming material

`sources.json` is an object with `schema_version` and a `sources` array. Each
source record has these fields:

- `id`: stable course-local ID such as `src-001`; never recycle it.
- `type`: `syllabus`, `lecture`, `textbook`, `assignment`, `past-midterm`,
  `past-final`, `practice-exam`, `exam-review`, or `solutions`.
- `title`, `url`, `publisher`, `posted_by` (`professor`, `department`, `student`,
  or `unknown`), `year`, `term`, and `instructor`.
- `verified_at`: date the linked material was actually opened and checked.
- `access`: `public`, `login-required`, `paywalled`, or `unavailable`.
- `reuse_permission`: `unknown`, `link-only`, `open-license`, `permission-granted`,
  or `public-domain`; record evidence in `permission_evidence`.
- `license`, `permission_evidence`, and `notes`; use `null` when unknown.

Preserve the full source URL. Prefer an official landing page and record document
URLs in notes when useful. Check existing URLs and material identity before
adding a source; merge duplicates and retain stable IDs. Remove tracking
parameters only when verified unnecessary; do not strip meaningful query data.

Open and confirm the exact course and institution. A search snippet alone is
not verification. Public access does not establish permission to republish.
Link by default; copy material only with documented reuse permission. Preserve
attribution and license requirements. Do not bypass access restrictions.
Only currently public sources count as usable discovery results. Retain an
existing source that becomes unavailable, update its access status, and record
the failed check in notes without advancing `verified_at` as if it succeeded.

Route findings consistently:

| Finding | Destination |
| --- | --- |
| Official identity or syllabus | `course.json`, `sources.json`, `coverage.md` |
| Lecture, textbook, or explanation source | `sources.json`, `references/lectures.json` |
| Assignment or problem sheet | `sources.json`, `references/assignments.json` |
| Actual past exam or its solutions | `sources.json`, `references/past-exams.json` |
| Authored lesson | Matching topic in `learn/`, citing source IDs |
| Authored practice question | `practice/questions.json` |
| Assembled original practice exam | `practice/exams/` |

Each reference file is `{ "schema_version": 1, "source_ids": [] }`.
Reference canonical sources instead of duplicating their metadata.
Uncertain course matches stay in research notes, not the course's verified sources.
Do not create a course folder when research finds no usable material; record
the attempt in the research log instead.

## Learning material

Each `unit.json` contains `schema_version`, `id`, `title`, `order`,
`prerequisite_unit_ids`, `source_ids`, and ordered `lessons` entries
(`id`, `title`, `path`). Lesson paths are relative to the unit folder.

Every lesson starts with YAML front matter: `schema_version`, `id`, `title`,
`unit_id`, `status`, `source_ids`, and `updated_at`. Use this exact section order:

1. Learning objectives
2. Prerequisites
3. Explanation
4. Worked examples
5. Common mistakes
6. Quick checks
7. Answers and explanations
8. Summary
9. Sources

Use original explanations, accessible diagrams, LaTeX math when needed, and
relative links to assets. Include source IDs plus page/section locators where
available. Quick checks include worked answers and topic IDs. If reused by an
exam, store the question canonically in the question bank and refer to its ID.

## Practice questions and exams

`practice/questions.json` has `schema_version` and a `questions` array.
Each question has `id`, `topic_ids`, `type` (`multiple-choice`, `numeric`, or
`free-response`), `difficulty` (`easy`, `medium`, `hard`), `prompt`, `options`,
`answer`, `explanation`, `marks`, `origin`, `source_ids`, `source_locator`,
`status`, and `updated_at`. Use stable IDs such as `q-001`. Options use stable
`id` and `text` fields; multiple-choice answers reference an option ID.
For numeric answers, record `value`, `tolerance`, and `units` in `answer`.
For free responses, record `model_answer` and `rubric` in `answer`. Use `[]`
for options on other types. Marks must be positive and match the rubric.

`origin` is `original`, `adapted`, or `past-exam`. Authored practice is never
labelled an actual past exam. Verify calculations, answer keys, distractors,
and explanations. An AI-generated answer is not evidence of review.

Each exam JSON has `schema_version`, `id`, `title`, `kind` (`practice-midterm`
or `practice-final`), `origin`, `duration_minutes`, `instructions`,
`question_ids`, `total_marks`, `source_ids`, `status`, and `updated_at`.
Duration must be positive. Resolve every question ID in the same course and
ensure the total equals the sum of question marks. Do not duplicate questions
inside exams. Actual past exams remain identified in the source registry;
transcribe them only with documented permission and preserve their provenance.

## Updates, review, and commits

Before writing, fetch the latest repository state and inspect the existing
university folder, course folder, sources, IDs, and applicable instructions.
Add material to that course instead of making a new folder for each research run.
Scope updates to the intended course and preserve unrelated work.

Content statuses are `draft`, `reviewed`, and `published`. New authored content
starts as draft. Reviewed means an identified reviewer checked correctness,
course alignment, and provenance; record reviewer/date/evidence in the course
README. Published requires explicit maintainer authorization and completed
coverage checks. Never silently promote content or invent review evidence.

Before every course commit:

- Confirm exact university/campus/code and official identity sources.
- Parse changed JSON and check required fields and allowed values.
- Check that IDs are unique and all paths and source/topic/question references resolve.
- Check syllabus order, mathematical answers, explanations, and exam marks.
- Check source access, attribution, and permission for copied material.
- Update coverage, known gaps, statuses, and affected dates honestly.
- Remove duplicate sources and accidental files; preserve existing stable IDs.
- Review the diff and ensure no secrets or personal student information are included.

Use commit subjects such as `content(uoft-st-george/mat135h1): add limits lessons`.
Report what was added, checks performed, and unresolved gaps. Commit organization
is mandatory; completeness is not implied by committing a course.

## Research batches

The archived `PROMPT.txt` describes the original exam-discovery task. It remains
historical input; this guide governs committed course organization. To avoid
repeating unsuccessful searches, each university may maintain `research-log.md`
with `Batch | Course code | Checked date | Result | Last course checked | Notes`.
Record `no-public-material`, `found`, or `needs-review` without inventing a course
folder. Do not modify the original batch lists to store results.
