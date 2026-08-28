Paste everything below this line into Lovable, after connecting this GitHub repo.

---

Build me a personal music-education tracker app called "Composer's Path."

CONTEXT: I'm a self-taught rock/metal/country musician working through a
self-paced curriculum of free university-level music courses (MIT, Yale,
Harvard) to learn music theory, counterpoint, and composition — aiming to
understand Bach, Tchaikovsky, and orchestration well enough to compose in
that tradition, with Joe Hisaishi and Bruce Faulconer as personal influences.

SEED DATA: Read `data/courses.json`, `data/books.json`, and
`data/composers-reference.json` from this repo and use them as the initial
database content — don't make me re-enter any of it.

CORE PAGES / FEATURES:

1. **Dashboard (home page)**
   - Overall progress bar (% of all course modules marked complete)
   - "Continue where I left off" — shows the next incomplete module in the
     lowest-`order` course that isn't finished
   - Quick stats: courses completed, modules completed, books owned/read

2. **Courses page**
   - List all courses from `courses.json`, sorted by their `order` field
   - Each course is a card showing: institution, title, code, description,
     a link button to `url`, a link button to `download_url` (if present),
     and a progress ring (modules completed / total)
   - Clicking a course expands its module checklist — each module is a
     checkbox (bound to that module's `completed` field) plus a free-text
     notes field that saves per module
   - Let me add new courses and new modules manually too (I'll be adding
     content to this over time, not all at once)

3. **Books page**
   - Table from `books.json`: title, author, edition, ISBN, which course it's
     used for, and whether it's required
   - Two checkboxes per book: "Owned" and "Read"
   - A link button per book using its `purchase_search_url`

4. **Listening Library page**
   - One section per composer from `composers-reference.json` (Bach,
     Tchaikovsky, Hisaishi, Faulconer)
   - List their `study_pieces` as a checklist ("listened & analyzed" toggle
     per piece) with a free-text notes field per piece for my own analysis
   - A general notes field per composer (`notes_field`)
   - Let me add more composers/pieces later (I'll expand this list myself)

5. **My Compositions page**
   - A simple log: title, date, which course/unit it was written for,
     free-text notes, and a file upload slot for a PDF/audio file of the
     piece (store the file, don't try to play/render notation)
   - List view sorted newest first

6. **Settings/About page**
   - Static page showing my study sequence rationale and a reminder of the
     piano/MIDI-keyboard recommendation and MuseScore for notation

DATA & STORAGE:
- Use Supabase (or your default backend) for persistence — I want this to
  save permanently across sessions, not just live in browser memory
- Structure tables to mirror the JSON seed files: courses → modules
  (one-to-many), books, composers → study_pieces (one-to-many), compositions
- On first run, import the three JSON files as seed data

DESIGN:
- Clean, warm, a little "study desk" in feel — not corporate SaaS
- Dark mode by default (I'll be using this at night), with a light mode toggle
- Progress bars/rings should feel satisfying to fill in — this is a personal
  motivation tool as much as a tracker
- Mobile-friendly — I want to check things off from my phone between practice
  sessions

WHAT NOT TO BUILD:
- No login/auth system needed — this is single-user, just for me
- No social/sharing features
- No AI tutoring features — I have Claude for that; this app is purely the
  tracker/organizer

After the initial build, I'll periodically add more folders/files to the
`materials/` directory in this repo (lecture notes, scanned assignments,
scores) — the app doesn't need to read those directly, they're just my
personal archive alongside the tracker.
