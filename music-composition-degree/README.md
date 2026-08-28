# Self-Paced Music Composition Curriculum

Free, Ivy-League-sourced path from music fundamentals → harmony/counterpoint →
composition → orchestration, built around understanding Bach, Tchaikovsky,
and (as reference points) Joe Hisaishi and Bruce Faulconer.

This is course **material**, not a credentialed degree — no institution
grants a free one. Treat it as a real self-study curriculum built from
actual university syllabi.

---

## STEP-BY-STEP: what to click, what to download

Do these in order. Each step lists the link and exactly what to grab.

### Step 1 — MIT OCW: Fundamentals of Music
- Go to: https://ocw.mit.edu/courses/21m-051-fundamentals-of-music-spring-2007/
- Click **"Download course"** (left sidebar) → saves a .zip with syllabus,
  assignments, exam solutions.
- Unzip it into `materials/01-mit-fundamentals-of-music/`

### Step 2 — MIT OCW: Harmony and Counterpoint I
- Go to: https://ocw.mit.edu/courses/21m-301-harmony-and-counterpoint-i-spring-2005/
- Click **"Download course"** → unzip into `materials/02-mit-harmony-counterpoint-1/`

### Step 3 — MIT OCW: Harmony and Counterpoint II
- Go to: https://ocw.mit.edu/courses/21m-302-harmony-and-counterpoint-ii-spring-2005/
- Click **"Download course"** → unzip into `materials/03-mit-harmony-counterpoint-2/`

### Step 4 — Yale: Listening to Music (Craig Wright, 23 lectures)
- Watch here (works everywhere, no bot-block issues): https://www.youtube.com/playlist?list=PLh9mgdi4rNezhx8YiGIV8I22ICSuzslja
- Optional audio-only download (legit CC license, direct files): https://archive.org/details/OYC.Listening.to.Music
- Take your own notes into `materials/04-yale-listening-to-music/notes.md`
  (the full lecture list is already seeded in `data/courses.json`)

### Step 5 — Yale on Coursera: Introduction to Classical Music
- Go to: https://www.coursera.org/learn/introclassicalmusic
- Click **"Enroll for free"** → choose **"Audit"** (not the paid track) when prompted
- Materials stay on Coursera's site; log notes into `materials/05-yale-intro-classical-music/notes.md`

### Step 6 — HarvardX: First Nights (5 modules, edX)
- Go to: https://www.edx.org/learn/music-arts/harvard-university-first-nights-beethoven-s-9th-symphony-and-the-19th-century-orchestra
- Click **"Enroll"** → **"Audit this course"**
- From that course page, the other 4 modules are linked (Monteverdi, Handel,
  Berlioz, Stravinsky) — audit each the same way
- Log notes into `materials/06-harvardx-first-nights/notes.md`

### Step 7 — MIT OCW: Writing in Tonal Forms I
- Go to: https://ocw.mit.edu/courses/21m-303-writing-in-tonal-forms-i-spring-2009/
- Click **"Download course"** → unzip into `materials/07-mit-writing-tonal-forms-1/`
- This is where you start actually composing, modeled on Bach chorale preludes

### Step 8 — MIT OCW: Writing in Tonal Forms II
- Go to: https://ocw.mit.edu/courses/21m-304-writing-in-tonal-forms-ii-spring-2009/
- Click **"Download course"** → unzip into `materials/08-mit-writing-tonal-forms-2/`

### Step 9 — MIT OCW: Introduction to Musical Composition (no prereqs, optional/parallel)
- Go to: https://ocw.mit.edu/courses/21m-065-introduction-to-musical-composition-spring-2014/
- Click **"Download course"** → unzip into `materials/09-mit-intro-musical-composition/`

### Step 10 — Bonus: Berklee's free orchestration course
- Go to: https://welcome.online.berklee.edu/Orchestration-Techniques-Course.html
- Sign up (free, email required) → notes into `materials/10-berklee-orchestration-bonus/notes.md`

### Step 11 — Buy/borrow the books
See `data/books.json` and the table below. Only Aldwell & Schachter costs real
money new — buy it used (3rd edition, ~$15–25) to match the MIT syllabus exactly.

### Step 12 — Set up the tracker app
1. Push this whole `music-composition-degree` folder to a new GitHub repo
   (drag-and-drop upload on github.com works fine — no command line needed)
2. In Lovable, choose **"Import from GitHub"** and connect that repo
3. Paste the contents of `LOVABLE_PROMPT.md` into Lovable's chat
4. Lovable will read `data/*.json` as your seed data and scaffold the app around it

---

## Why you couldn't load oyc.yale.edu directly
Yale's old 2007-era course site (oyc.yale.edu) has bot-detection that blocked
even a routine automated fetch — likely the same thing tripped by a VPN, ad
blocker, or privacy extension in your browser. The YouTube playlist above is
the same 23 lectures, same professor, no wall.

## A note on downloading video
MIT OCW's own "Download course" zips are explicitly offered for offline use —
fair game. Downloading the YouTube videos themselves is against YouTube's
Terms of Service regardless of the underlying content's license — watch there
and take notes instead of ripping the files.

## Should you have gotten a piano?
Yes — a 61-key semi-weighted MIDI keyboard is enough. Every course above
(MIT's labs especially) assumes you can find notes/voice chords at a keyboard.
Pair it with MuseScore (free notation software) to hear back what you write.
