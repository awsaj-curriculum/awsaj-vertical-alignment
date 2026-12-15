# Awsaj K-12 Vertical Alignment

A website for Awsaj Academy (Qatar Foundation, Doha) where teacher teams record how each standard is taught in
their grade (Part 1), and where curriculum plans are compared with those ratings (Part 2). Owner: Tim Mills,
Elementary Curriculum Coordinator. Users: the K-12 Vertical Alignment Committee and grade/subject teams.
Committee meetings: Nov 3, Dec 15, Jan 19, Mar 23, Apr 20/27. **Part 1 must be live for all four subjects by Nov 3.**

Read `docs/HANDOFF.md` first (current status and next steps), then `docs/spec.md` (every decision so far).

## Hard rules
- The school Google Drive (account 2sk234@awsaj.qfschools.qa) is **read-only**. Never create, edit, move or delete
  anything there. One exception, granted by Tim on 16 Nov 2026: the shared folder "Awsaj Learning Maps"
  (id 12KSBVoFVzgLNi4aZB8B0lQNFlOtwrP2U) and what is inside it may be created and edited for the Learning Map documents.
- **No student names or student data** anywhere: not in data files, the database, the site, or commits.
- Teacher names should not appear on the public site (plan file titles often contain them; strip them).
- This repo is **public** (GitHub Pages). Never commit downloaded school files (`data/source/` is git-ignored),
  the extended workbooks (`outputs/`), passwords, the admin passcode, or any service key. The Supabase
  *publishable* key in `site/config.js` is meant to be public.
- Writing style for anything people read: plain English for teachers, **no em dashes or en dashes** (use commas,
  colons, parentheses or separate sentences).
- Draft "I can" descriptors are labelled `draft`; school descriptors are never rewritten, only flagged
  (`descriptor_flag` + `descriptors_suggested`).
- Every part of the site needs a "?" explanation (`site/help.js`). Add one whenever you add a control or section.

## Layout
- `site/` static site, no build step: `index.html`, `styles.css`, `app.js`, `help.js`, `config.js`, `data/*.json`.
  Run locally: `cd site && python3 -m http.server 8765`.
- `data/standards/` one JSON per subject plus `all_standards.json` (2,547 rows since the Nov 2026 cleanup, schema in
  `docs/standards_team_brief.md`). `data/teams.json` team list.
- `scripts/` parsers and builders. `standards_codes.py` reads standard codes in any style from plan text;
  `ela_crosswalk.py` builds `data/standards/ela_crosswalk_2010_2020.json` from DPI's official 2010/2020 ELA comparison;
  `audit/plan_marks.py` builds `data/standards/plan_marks.json` (in plans / priority per grade) from the school's
  documents in `data/source/ma3loomat/` (6-12) and `data/source/hub/` (K-5); `audit/audit_secondary.py` writes the
  secondary audit to `outputs/`. Rebuild order: (subject builds, build_all_standards, build_ee_rows), ela_crosswalk, plan_marks, build_site_data, build_progressions,
  build_prereqs, build_sources, then `scripts/check_progressions.py` (must report 0 problems: every progression step, link and
  prerequisite uses only the sets the school uses, AERO K-5 / NGSS 6-12 Science, AERO K-5 / Wisconsin 6-12 Social Studies,
  Wisconsin (CCSS) Math and ELA; every in-use standard is in a progression; rechecked Oct 26, 2026, ESS2.E Biogeology fixed). `build_sources.py` writes `site/data/sources.json` for the site's "Data sources" panel
  (Tim wants data sources transparent): standard sets and their documents, every curriculum document read (course
  names only, never file titles), Hub power lists with codes not found, prerequisite links by source. Tim: state only what has been read, never list what has not. `data/standards/math_ccss_crosswalk.json` lists the Wisconsin 2021 Math rows whose Common Core code
  differs (renumbered K.CC, 3.OA, HS G-C/GMD/MG; split parts); it feeds the `cw` field, plan-code reading and the
  prerequisite map. `M.`-prefixed codes in documents are read as Wisconsin codes. Multiply and divide within 100 (checked
  against official Common Core and Wisconsin 2021): Common Core 3.OA.C.7 (Grade 3) = Wisconsin M.3.OA.C.6 ("multiplicative
  thinking"); Wisconsin M.4.OA.D.6 ("Flexibly and efficiently ...", Grade 4) is new in 2021 with no Common Core code; the
  Hub's Grade 3 power standard "M.3.OA.C.7" (no such Wisconsin code) is read as Common Core 3.OA.C.7, so M.3.OA.C.6.
  M.4.NF.B.3.a ("Understand addition and subtraction of fractions as joining and separating parts referring to the same
  whole") was missing from the school sheet the Math data came from; added Nov 17, 2026 (Tim) by `cleanup_rules.py` (`MISSING_MATH`)
  and in the live `standards` table (Grade 4 has not rated it yet). M.5.NF.B.7 and M.4.MD.C.5 hold their stem and parts a (and b)
  in one row. The Math Coherence Map source is not in the repo: never run build_prereqs.py / build_sources.py without it (they
  drop the 807 Coherence Map links); keep the committed prereqs.json and sources.json.
  Math: `parse_wi_math.py`, `parse_wi_ee_math.py`, `build_math_master.py`,
  `build_math_json.py`, `build_math_xlsx.py`. Other subjects: `scripts/ela|science|social_studies/`.
  `build_site_data.py` regenerates `site/data/` from `data/standards/`. `load_supabase.py` loads standards and
  teams. `part2/match_plans.py` (written, not yet run) finds standard codes in plan text.
- `supabase/` schema migrations and notes. `.github/workflows/` Pages publish + keep-alive ping.

## Database (Supabase)
Project `awsaj-vertical-alignment` (ref `mmcblwddwgwhtlhrqmfi`, region ap-south-1, Free plan) in Tim's
"mycurricula.app" organisation. No sign-in: tables are read-only to the public key through RLS; all writes go
through `set_rating`, `add_comment`, `undo_change`, `hide_comment` and `undo_my_rating`. There is **no passcode**:
Tim asked for undo and hide to be open to everyone (migration 003). `undo_change` only undoes the newest change to a
standard; every change and undo stays in `rating_events`. (The old `admin_*` functions and the passcode hash in
`app_settings` are unused.) Ratings are keyed by (framework, code, grade) so any
grade can claim a band standard suggested for another grade. `load_rows()` (bulk loader) exists but its EXECUTE is
revoked; re-grant temporarily with a fresh token when reloading standards, then revoke again.
Free projects pause after 7 days idle; `keepalive.yml` pings every 3 days.
Saved copies (migration 006, Team progress dialog): `save_copy` (named copy of every rating; Tim may do this twice a
year, so names, not years), `load_copy` (replaces every rating with a saved whole copy), `clear_part` (grade and/or
subject = a team, grade, subject or course), `undo_copy` (reverses a Clear, Load or Undo, all of it or one grade/subject;
separate from Load), `delete_copy`. Each needs the clear PIN, checked only in the database against the bcrypt hash in
`app_settings` key `clear_pin_hash` (Tim knows the PIN; never write it in the repo or the site). Clear, Load and Undo keep
what they replace as a copy (`rating_archives` / `rating_archive_rows`, kinds clear / load / undo) and log each change in
`rating_events`. Undoing a single rating stays open to everyone with no PIN (Tim). The 215 test ratings were cleared on
Oct 25, 2026 (copy "Cleared" kept).
Cleanup (Tim, Nov 2026; `supabase/cleanup/2026-11_remove_and_fix.sql`, migration 007, `scripts/cleanup_rules.py`): removed
with their ratings, history and comments (285 standards, 156 ratings): Wisconsin Essential Elements for Social Studies in K-5
and for Science in Grade 5 (6-12 kept; teams' sets updated), ten AERO Social Studies placements that came only from the
school report-card sheet (AERO K-5 is now exactly AERO's 97: K 10, 1 14, 2 19, 3 19, 4 15, 5 20), and Essential Element
placeholders ("(Begins in grade 3)", "Not applicable", "N/A"). Every Essential Element link that held no real standard was
cleared (link, text, "at target" level). Fixed: two AERO texts, six Grade 2 ELA texts that began "I can", 14 ELA texts (and
10 linked texts) that lost their first letter in the school-sheet parser, M.2.NBT.A.1 full text (Curriculum Hub G2 list), and
five EE codes (EE..W.3.7 -> EE.W.3.7, EE.4.OA.5 -> M.EE.4.OA.5, M.EE5.MD.5.a -> M.EE.5.MD.5.a, M.EE.1.NBT.1a/b ->
M.EE.1.NBT.1.a/b; ratings moved). The 161 ratings deleted or moved are kept as the copy "Before cleanup Nov 2026" (kind clear,
`only_rows`: undoing it only touches those standards). `removed_standards` lists every removed set + code + grade;
`rating_key_ok()` keeps them off for good: `set_rating` refuses them (and any code not placed in that grade's division), and
Load / Undo (`put_back`) skip them. `cleanup_rules.py` is applied by every subject build, `build_all_standards.py` (subject
files -> all_standards.json), `build_ee_rows.py` (no K-5 Social Studies or Science EEs), `build_site_data.py` and
`load_supabase.py` (loads all_standards + essential_elements). A full backup was taken first (Excel, kept outside the repo).
Excel export (Tim, Nov 2026; Saved copies box, `exportExcel()` in app.js, migration 008): the live ratings or any saved copy,
every grade and subject or one grade and/or subject (the same parts as Clear). Sheets as the database backup: About (instance,
kind, scope, date saved, date exported, part, row counts), Ratings (readable) (subject, set, grade, code, standard text, level
in words, team, updated_at), then standards, ratings, rating_events, comments, team_sets, teams, rating_archives,
rating_archive_rows. For a saved copy the ratings are its `rating_archive_rows` joined to the standards. Built in the
browser from public reads with SheetJS 0.18.5 from cdnjs (pinned with an integrity hash, loaded only when someone exports).
Needs the PIN (Tim): `check_pin` checks it in the database first. Never reads `app_settings`. File name
`Vertical_Alignment_<copy name or Live>_<YYYY-MM-DD>.xlsx`.

## Landing page
Tim, Nov 2026 (rating done): a plain visit to the site (no ?query, no #hash) opens a landing page in index.html (`#landing`, Part 2 look: four-colour wash, navy, frosted cards) with "Part 1: The Data" (`./?open=view%3Dheatmap`, the full site as the committee) and "Part 2: Our Standards" (`journey.html`; was "Our Findings", Tim Nov 2026), plus a small link to the team rating page (`./?rate=1`). Every link with an address (team links, ?grade=, ?open=, #view=) skips it. `html.on-landing` hides the rest of the page; help key `landing`. Part 2's back button is "Home" (`./`).

## Part 3: Connecting the Dots (connecting.html)
Tim, 15 Dec 2026 meeting: `site/connecting.html`, a standalone 7-slide presentation in the landing / Part 2 look (title, welcome and purpose with the 5/30/10 agenda, the task in three steps with the four "check for" points, the ELA grammar and punctuation example K-2 to 9-12, work time with a 30-minute timer and links to the worksheet and learningmaps.html (Tim removed the staff document link, 15 Dec 2026), sharing and next steps (alignment handed to teachers in January), the closing question). Keys, clicker, click to advance, full screen (own tab inside the Google Site), `#s=N` keeps the slide. Printable A4 worksheet: `site/connecting-worksheet.html`. Landing card "Part 3", committee tab link, help keys `part3` and `connect*` in help.js. Presenters named on the title slide at Tim's request.

## Part 2: data walkthrough (journey.html)
NEW DIRECTION (Tim, 16 Nov 2026; replaces the grade-to-grade review below): no comparison between grades. End products: (1) each
grade picks focus standards, at least 1/4 of its library (every lettered part counted, rounded up) with no upper goal: "you can choose more" (Tim; some lists are short, e.g. Grade 12 Social Studies has 5 standards); (2) those
standards organised by strand (the library's strand field) on screen and for print (Codes only by default; short or full text as
options) with Copy codes per strand and Copy all codes per subject ("Strand: codes" one line each); (3) teachers fill in the learning
profile document (Google Doc template: Prerequisite skills; a table of Selected focus standards | Strand or topic | Knowledge | Skills |
Vocabulary | Evidence of learning). `site/learningmaps.html` (renamed from priorities.html, Tim 17 Nov 2026; `site/priorities.html` now only forwards old links with their ?query and #hash) was rewritten for this: home has two doors, Elementary (K-5: grade,
then four subject tabs; `#g=3`, `#g=3&s=Math&v=choose`, `#g=3&v=focus` = all four subjects by strand) and Grades 6 to 12 (subject, then
grade or course; `#s=Math`, `#s=Math&g=7&v=choose`, `&v=focus`); "We selected our focus standards" checks the minimum (Tim, 17 Nov 2026: no minimum on screen, no bars, "min" marks or "at least N"; the quarter is only a gate: pressing the button with fewer shows "Please pick more", `GATE` in learningmaps.html) (stored
as pd_status "ready"; shown as Selected only while the list holds the minimum; going below sets it back to draft); kept: Part 1
rating and Priority / Power hints, Print this list (paper), Excel; the right side is a numbered list of the chosen standards in
library order with a cross to take one off (Tim: no Recent changes box; notes are no longer edited on screen); removed: review views, threads,
Line up, flags, connections, Stands alone, learner profile, PIN agreeing, practice version (only `?practice=1`, nothing saved, is
left for testing). Picks still save to `pd_picks` through `pd_set_pick`. The old tool is kept as `site/priorities-v1.html` (not
linked). The landing page's Part 2 card and the committee tab now open learningmaps.html. The facilitator guide PDF and pd-tour.html
describe the old tool. When a list is Selected, a green box says "You are ready to move on to the Vertical Alignment Learning Map" with Copy all
codes and links to the template (`site/files/Awsaj-Learning-Map-*.docx`; `PROFILE_DOC` in learningmaps.html, to be swapped for the
Google Doc copy links) and the filled Grade 12 Pre-Calculus example. Copy format matches the template (Tim): one code per line; Copy all
= each strand name, then its codes, a blank line between strands. Learning Map wording: "Evidence of learning" (no "(Do)", Tim). Vocabulary column (Tim, 17 Nov 2026): "Key words students need to know to access the standard or topic: words from the standard, plus academic and subject terms" (broader than the words in the standard; ELA adds ", including grammar terms"), in all 52 Drive docs, both templates, the example, the site downloads and the slides.
Second Grade 12 Social Studies course (Tim, 18 Nov 2026; Part 2 picker only, not Part 1): "Global Challenges and Interconnected Societies", a possible course, its own list stored as grade `12G` (`GC`, `GC_CODES`: the 48 Wisconsin Social Studies high school standards the course team listed; `pg()` gives its grade, `vars()` / `listsOf()` give Grade 12 five lists; migration 010 lets `pd_ok` accept `12G` for Social Studies only). Its hints show Grade 12's Part 1 ratings; it has no Drive document yet (its Learning Map link gives the template). Full name (Tim, 17 Nov 2026; was "Awsaj SAT Pathway Learning Map"): "Vertical Alignment Learning Map" (short form "Learning Map" after first mention; the Drive folder
keeps its name "Awsaj Learning Maps"). Every document, template and slide carries the draft note "This is our first draft: we will
keep working on it and polish it in the future." The minimum is worded as "Pick all the standards that need to be taught in depth to
succeed in this subject (at least a quarter)", never "reach the minimum". Slide 12 is "Your link takes you there" (grade link, subject
tab, We selected our focus standards, Open our Learning Map; the folder is a one-line backup). Grade first everywhere (Tim, 16 Nov 2026): the picker home has Elementary (K-5) and Secondary (6-12) grade buttons; every grade page
(`#g=7`) has four subject tabs (high school shows the course), `#g=7&s=Math&v=choose`, `#g=7&v=focus`; `#s=Math` (subject list)
still works by address. Drive (Tim allowed an exception to the read-only rule for this one folder only): shared folder "Awsaj Learning
Maps" (`DRIVE_ROOT` in learningmaps.html) holds Templates and example, Elementary (K-5) > Kindergarten ... Grade 5, Secondary (6-12) >
Grade 6 ... Grade 12, one Google Doc per grade and subject ("Grade 10 Science (Physics): Vertical Alignment Learning Map"); `DRIVE` maps each grade
to [folder, Math, ELA, Science, Social Studies] doc ids; each subject page links to its document and grade folder. Access follows the
shared folder's sharing (school domain, Editor or Contributor for staff). Progress and messages (`#v=progress`, `progressV()`,
`buildMsg()`): every grade x subject status with links, and a message maker (all grades or one; Choose / Reminder / Next step:
Learning Map) to copy or open in email; the site sends nothing itself and cannot see inside the Drive documents. Slides: "Where to
find your Learning Map" (folder diagram) before the steps; the last slide has Secondary grade buttons. Name (Tim, 16 Nov 2026): the document is the "Vertical Alignment Learning Map" (was "learning profile"): "A unified Vertical Alignment Learning Map for each
grade and subject, in one place." The goal slide adds: it sits alongside our curriculum maps (the curriculum map says when we teach
it); the Learning Map is a whole-school overview of what students learn, to serve our vertical alignment, not a detailed plan.
Files: `site/files/Awsaj-Learning-Map-*.docx`. Choose page right panel (Tim, 17 Nov 2026): the chosen standards grouped by strand with Show Codes / Short text / Full text
(`FMODE`, localStorage `pd_fmode`, shared with the print page), Copy codes per strand, Copy all codes, a cross on each; "Print our
focus standards" opens the print page (`v=focus`). Naming (Tim, 17 Nov 2026): Part 2 is "Vertical Alignment Learning Maps" with two parts, 1. Select Focus Standards and 2. Complete
Learning Map (picker title and home, landing card, committee tab "Part 2: Learning Maps", Part 2 start page). The landing card and
tab open journey.html again; on its start page the green "Part 2: Vertical Alignment Learning Maps" label is the link to learningmaps.html (the Elementary / Secondary tiles were removed, Tim, 17 Nov 2026) (the Part 2 start page with "Part 1: Start the all-staff session" and the Elementary / Secondary tiles).
One-page step-by-step help PDFs (Tim): `site/pdf/help-focus-standards-K-5.pdf` and `-6-12.pdf` (screenshots in practice mode), linked
from each door on the picker home, in the header of every picker page (home: Help K-5 / Help 6-12), on the landing page under the cards and on the Part 2 start page. All-staff slides (Tim, 16 Nov 2026; `scripts/journey/pd.js`, 13 slides, also as PowerPoint, built privately with python-pptx): "Where we are headed today" previews the three parts, then The data (thank you, why /
road, capacity, three facts), The goal (the goal: a unified Vertical Alignment Learning Map for each grade and subject, in one place, bringing together focus standards, organized by strand, and what students learn; the Learning Map with
template pictures in `site/img/pd/`), How we get there (what is a standard, breaking down RI.11-12.10 = the same four parts as the
profile, the filled Pre-Calculus example, the steps with QR, go to your groups: K-5 grade buttons, 6-12 subjects). The ponder,
explore and staircase slides are gone; the start page's Part 2 box opens learningmaps.html; practice and walk-through links removed.
Part 1 all-staff session, reorganized (Tim, 17 Nov 2026; `scripts/journey/pd.js`, 19 slides with three full-width section slides, "So what did we learn?" (after Why), "So where are we headed?" (before Our goal) and "So how do we get there?" (before the walkthrough), which replace the old bridges there; Step 1 of the walkthrough starts on the site's front page (Open Part 2), then the Part 2 start page (Part 2: Vertical Alignment Learning Maps), then the Learning Maps home; about 25 minutes, three parts of
about the same length): 1. Introduction and data (today with minutes per part, thanks, why, pattern, facts), 2. Our goal: a unified
Vertical Alignment Learning Map (goal; the Learning Map shown with the filled Pre-Calculus example, "From our focus standards, we
build a comprehensive vision..."; what is a standard; Breaking down a standard = a mock Learning Map row for RI.11-12.10, `pdFill()`,
`FILL`, `fillShow()`, `data-steps="5"`: code and strand first, then one column per click, Knowledge, Skills, Vocabulary, Evidence of
learning; the note says rows work either way: one standard per row, several standards in one row, or one standard over several rows),
3. How we get there: five click-by-click walkthrough slides (`WALKS`, `pdWalk()`, `walkShow()`; each click moves an amber ring,
zooms on small things, and shows the step in a black popup with white text beside the ring; `slides()` in the template gives a
walk slide one step per click): open your grade and subject, pick your focus standards, select then copy by strand (copy ONE
strand at a time with Copy codes and paste it into that strand's row; Tim), complete your Learning Map, where to find help; then
Thank you / go to your groups. Pictures in `site/img/pd/walk/` (practice-mode screenshots with the Practice pill hidden, and the
Learning Map docs laid on the same 2100 x 1290 canvas); ring boxes in `scripts/journey/walk.json` (`WALKBOX`), both from a
private builder (Playwright + LibreOffice). Retake them after picker layout changes. The PowerPoint copy is no longer kept up to
date (Tim: "don't worry about the powerpoint"). The "ready" box's main button is Open our Learning Map (Copy all codes stays in
the right panel). Full screen (Tim, 17 Nov 2026): the Part 1 start link opens the session in full screen, the bottom bar has a Full screen / Exit full screen button (`#pFull`, hidden where full screen is not allowed), F toggles it, Esc leaves; the site menu hides while full screen (`body.isfull`). Inside a frame (the Google Site), the start link, the Full screen button and F open the session in its own tab on the same slide (`?fs=1&step=N`, `openFullTab()`, `startStep()`); a "Click to start full screen" cover (`#fsGo`) gives the click full screen needs; leaving full screen (Esc or Exit full screen) closes that tab, back to the Google Site. While presenting, a mouse click on the slide also moves forward (not on links or buttons); keys: Right, Down, Page Down, Space, Enter, N forward, Left, Up, Page Up, P back. Speaker notes (Tim, 17 Nov 2026): `site/pdf/speaker-notes-part1.pdf` (a picture of each slide, then the notes; private builder), linked quietly under the Part 1 start button; rebuild after slide changes. Wording (Tim): "success in the subject", never "in the course"; "at least a quarter" only in the gate message.
PD (Tim, Nov 2026; "From Standards to Student Success", PD on Tue 17 Nov): journey.html is now the PD site. Part 1 = the all-staff session (`#staff`, 11 full-screen slides in `scripts/journey/pd.js` (Tim, Nov 2026: "track" is now "pathway" everywhere; the Part 1 ratings are called "the vertical alignment survey" on the slides; slide 4 says each grade band (Elementary, Middle and High); slide 5 "Three facts from our data" with a short real gap example (Math measurement, time and units, no grade named); slide 6 shows the three questions only, as yes / no questions (Do we know what an Awsaj graduate on the SAT / US Diploma pathway must know and be able to do...? Do we know which standards matter most to teach in depth, from Grade 12 down? Does each grade effectively prepare students for the grade above?), its bridge "Today we are going to work to make sure the answer to each of these questions is yes." (Tim, Nov 2026); slide 10 review our standards and identify focus standards, with the definition): thank you, why (the road to "An Awsaj Graduate in the SAT / US Diploma pathway"), our data (capacity by band, 3 facts, 3 to ponder, QR code to this site; Tim removed the 3 patterns slide), what is a standard (2 slides, RI.11-12.10 unpacked), today's work (staircase from Grade 12 down), go to your subject groups; about 20 minutes; the Part 2 start page and top menu no longer show Whole school, K-5, 6-8, 9-12 or Moving forward (Tim, Nov 2026; `NAV_HIDE` in the template; the pages stay reachable by address), the route is a picture only (no clicks), and the row under it keeps About the data and the walk-through; every slide shows all its content at once, one click per slide (Tim, Nov 2026; elements with class `frag` no longer wait for clicks)). Part 2 = the subject sessions: the focus standards tool (Tim, Nov 2026: "focus standards" = the standards required for success toward graduation and success in the subject; renamed from "depth standards"; not "priority standards", because the school already has Priority (6-12) and Power (K-5) standards, which show as star hints; lists start empty; the subject data parts, 3/3/3, stay reachable from the menu), `site/learningmaps.html` (file name kept so links work; the go-to-groups slide and the start page's subject tiles open it): a subject, then its grades from Grade 12 down (high school shows the course: Math Algebra 1 / Geometry / Algebra 2 / Pre-Calculus, ELA English 9-12, Science Earth Environmental Science / Physics / Biology / Chemistry, Social Studies Geography / World History 10 / Economics / World History 12); any grade at any time. Each grade or course page starts with a "What to expect" note (`expectNote()`, per subject and grade, e.g. Geometry starts new strands; ELA 11-12 and 9-10 share one band; SS 6-8 share 64 standards; HS Science and SS are by course; K-5 Science and SS use AERO). Library: the grade-level standards it rated in Part 1 in the set the school uses (no Essential Elements; full text from the detail files), search, strand filter, chips (All / Chosen / school priority or power), hints (Part 1 rating, school Priority / Power star), Text switch Short (default, two lines) / One line / Full, remembered per laptop (`pd_text`); "Show all" or a click on the words opens the whole standard in a popup with Add / Remove (`openStd()`; read only from review and progression cards). "Our focus standards": count only (no target), optional notes, Mark ready for the group, Print this list (paper copy of the whole library with tick boxes, A4), Recent changes (from `pd_events`, stress-test and setup lines hidden) with Undo on the newest change to each standard, open to everyone (reverses through `pd_set_pick`). Review (Tim, Nov 2026): one page, three views as labelled tabs: Side by side (Grade 12 with the learner profile on top, the grade above, the grade being reviewed; grade boxes at the top, middle can be None), Whole progression (Tim: keep this view; every grade, Grade 12 down, full width, compact cards, dashed while not agreed, reviewed grade highlighted; the old `v=progression` address opens it) and By strand (`strandGrid()`: grade x strand cells like the coverage map, chosen of available, bar of the chosen by Part 1 rating, hatched = no standards in that strand, "Gap?" = none chosen while a grade before and after chose some, arrows = chosen with no link to the choices above / below; K-12 / K-5 / 6-8 / 9-12 buttons, opens on the grade's own school when a subject has more than 12 strands; a click lists the cell's standards and their links up and down). Connections (`linkOf()`, `connModel()`, from prereqs.json): Official by default = Math Coherence Map, ELA anchor standards, and the same standard in two grades; "Official and suggested" adds AI / wording links (dashed numbers, "check"); Off; remembered per laptop (`pd_links`). Science and Social Studies have no official links (a note says so). Choose and review pages are wider (up to 1800 px, `body.wide`). Thread numbers and colours (Tim, Nov 2026: the same in all three views; `threadModel()`, `nbadge()`, palette `GCOL` with no rating colours or orange): one numbering per subject, from Grade 12 down each chosen standard joins its closest connection in the nearest grade above, up to two grades up (same standard, then official, then suggested when shown; smaller thread on a tie); shown on cards in Side by side and Whole progression and as chips in By strand cells and the cell list; click a card to trace (`trace()`: partners light up with a line saying how, the rest fade; Escape clears); "No link above / below" tags (Math and ELA, or with suggested links on). Summary line: how many of the grade above's standards connect to something chosen here. Side panel "Have you thought about...?" (`sideHTML()`; in Whole progression and By strand a full-width strip above the view, closed by default, "Show the flags"): FLAGS for the group, never instructions (Tim: "we are flagging, not saying they should be chosen"; later, Tim Nov 2026: each suggested standard in a foundation or strand flag has an "Add to Grade X" button that adds it to the grade being reviewed (not once agreed), "Added" when it is on the list; undo from Recent changes): a foundation the grade above builds on, no link above, a strand left out, school priority / power not chosen, chosen but rated Not taught (new teaching); "Not for us" sets one aside on this laptop only (`pd_dismiss`; saving decisions for everyone is for after the PD). The popup shows "Connections to the grades above and below" (`connBox()`). Line up (Tim, Nov 2026; `lineRows()`, `openLine()`, dialog `#lineDlg`): a "Line up" button on every review card and in the standard popup puts the standard and what connects to it in every grade in one place, Grade 12 down (each grade a step from the line so far; chosen ones carry it on; a grade that chose none shows its connecting standards as a Gap with "Add to Grade X"; up to two grades with nothing connecting are stepped over), with a summary of where the line runs and where nothing is chosen. Click on a card still lights up in place (Tim: keep both). "Stands alone" (`standsAlone()`, Tim Nov 2026): a standard no standard in any other grade connects to (official links, ELA anchor parts matched by wording, shared placement; suggested too when shown; only where tagsOn), on review cards, library hints, the popup and Line up. "Shared standard" wording replaced "same standard" (Tim found it confusing). Three questions for the group; "Agreed as a group" button (status "Agreed by the group"; database value stays `approved`) with the leader PIN (`pd_approve`, checked in the database like Clear); agreed lists are locked, Reopen with the PIN. Exports: Print our focus standards (subject list with profile and notes), Show on screen (one grade at a time, large, arrow keys / clicker, full screen), Excel (SheetJS, no PIN: About, Focus standards, Status of each list, Learner profile; one subject or all). Grade 12 learner profile (knowledge, skills, application and independence; opens once Grade 12 has picks). Collaborative (Tim): anyone can open any grade and change it; only agreeing needs the PIN. Inside the Google Site frame, learningmaps.html and pd-tour.html show "Open full page". Database: migration 009 (`pd_picks`, `pd_status`, `pd_profile`, `pd_events`; writes only through `pd_set_pick`, `pd_set_status`, `pd_approve`, `pd_set_profile`), applied by Tim on Nov 13, 2026; the PIN is set. Stress test (Nov 13, 150 simulated laptops for a minute, reads and writes): no errors, writes about 0.3 s; test picks removed (it also removed and then restored one real pick, Math 12 M.G.SRT.C.8; next time write test picks only to grades with no real picks). `?practice=1` keeps everything on screen only; `&sample=1` adds a small made-up Math example (the walk-through); `&sample=math` is the Test / Practice version (Tim, Nov 2026; `seedFull()`: Math filled in for every grade, 10 to 15 standards each, chosen by Part 1 rating, school priority / power and links to the grade above; Grades 12-10 agreed, 9-7 ready, 6-K draft; learner profile, notes, history; practice changes kept on that laptop only in localStorage `pd_practice_math`, never in the real lists; "Start the practice again" resets; buttons on the Part 2 start page under the subject tiles and on the tool's home page, help key `practice`); threads replaced the old matching numbers, which merged into a few huge groups with full lists; `&tour=1` hides Open full page. `site/pd-tour.html` is the guided walk-through of the whole PD (25 steps: the all-staff slides, then the tool in practice mode with the example; dark panel on the right, clicker keys), linked from the start page. The 5-item version is kept as `site/journey-v1.html` (not linked). The Part 1 facilitator guide is a private PDF for Tim, not on the site. The Part 2 facilitator guide (Tim, Nov 2026; 9 pages: process, choosing, the three review views, numbers and colours, Line up, flags, agreeing, print / show / Excel, troubleshooting, the Test / Practice version; no PIN, no names) is public at `site/pdf/facilitator-guide-part2.pdf`, linked next to the Test / Practice version buttons (start page, tool home, practice banner); rebuild it after tool changes (private builder in Tim's scratch: screenshots with Playwright, HTML to PDF).
Tim, Nov 2026: Part 2 of the site is now the analytical walkthrough of the Part 1 ratings, "Part 2: What our ratings tell us"
(`site/journey.html`, a link in the committee's tab bar with a "?" (`part2` in help.js); the old Vertical Alignment Audit tab is
hidden until the curriculum audit runs). Whole school, K-5, 6-8, 9-12 and the four subjects, each: charts, then three sections, "Facts", "Patterns" and
"Moving forward", each THREE items on one page (Tim, Nov 2026: the three most important, combined, short; a little scrolling is fine; Moving forward items are a question, its data and a "First step" (`step`), the old Our part in the story options folded in; the summary stop is one page, one question and first step from every part). Each item carries a category chip (`cat`, `CATS` per section in wt.js: Facts = Bright spots, Gaps, Broad coverage (was Breadth without depth; Tim: sounded negative), Anomalies, Other notable; Patterns = Trends across the grades, Handoffs, Language and literacy, Essential Elements, How we rated, Choices and capacity, Toward the SAT, Other notable, Who we teach (survey, private only, a sixth item); Moving forward = Improving the curriculum, Working across grade levels, Knowing the bands above and below, How we rate and plan, all four used). No repetition (Tim): Facts never restate the opening charts; each part opens with "At a glance: our curricular capacity" (the old At a glance chart, table and capacity-by-subject slides merged; whole school: by grade band), Grade by grade, then (whole school) capacity by subject or (bands) capacity by grade. Keep all text short, no framing sentences ("needless explanation", Tim). each opening with a small section map (`secMap()` in wt.js, Tim), "Our curricular capacity" slides after Grade by grade in every part (Tim, Nov 2026; `capPart()` / `capOf()` in wt.js: per average grade, the share and number of grade-level standards (not Essential Elements) taken to depth, introduced and not taught; bands show each subject then each grade, then the band average and last the school average K-12; subjects show each band, the subject average, then the school average; the whole school shows the bands, then the subjects, each ending with the school average; rounded half up), and every part ends with a closing card of three choices (`endCard()`: download this part's PDF, open its data on this site, back to the journey map; not printed), with "What you are seeing / What it adds to our story" on every slide, footnote links
to the figure on the page, links to this site's views, step by step only (arrows, Page Up/Down, Enter, scroll; Tim removed
"show all on one page"), print to PDF. PDFs (survey-free) in `site/pdf/part2/`: the whole walkthrough, K-5, 6-8, 9-12 and each subject K-12 (About the data, with definitions and the method, is at the BACK of each PDF; Tim). The PDFs print in the Part 2 look: wash on each part's opening, tinted cards, navy table headers, theme labels (themed print block in the template). Hover highlight `--neon` = the start-button green at 50% (#DAEF80); findings and questions alternate a light shading on screen and in print; the start page (Tim) has three matching green buttons (Pick a grade band under the title; the whole-school button and Pick a subject above the 2 x 2 subjects on the right), the route centred, and What this is / subjects spread to full width; every part has a Download PDF menu (`pdfMenu()`) listing all eight; the Reflection questions buttons were removed (Tim). Subjects sit as a 2 x 2 grid beside "What this is" under the route; K-5, 6-8, 9-12 and the subjects highlight in the CTA green (`--neon` = `--cta`). About the data (Tim) only explains where the data comes from and how to read it: no Reflection questions, PDF list or site links there. Rebuild them after any content change (print each part of journey.html, add a cover and contents, merge). Built by `python3 scripts/journey/build.py` from `scripts/journey/` (template, content.json, data.json, js). The
public copy has NO teacher-survey content or numbers (Tim): the survey notes stay only in his private copy, PDF and doc.
Tone rules: what teachers reported as taught, not what students know; speak softly about grades that rated nothing in depth.

## Rating scale and colours
Awsaj brand (from awsaj.qa logo and stylesheet): dark green #024638 (frame, headings, buttons), greys #56595A / #75787B,
and the four symbol ribbons: orange #ED8B00, blue #0092BC, magenta #D00070, lime #78BE21. Font: Barlow (free, DIN-like;
the school uses DIN Next and QF, which are licensed). Ratings: 0 Not taught (magenta #D00070), 1 Introduced / exposed
(blue #0092BC), 2 Taught in depth (lime #78BE21), unrated white. Orange is only for highlights (selection, focus,
celebrations): never make orange and lime two rating levels, colour-blind readers cannot tell them apart. Dark green
outline = suggested grade; dot = taught in a grade other than the suggested one; bar under a square = in that grade's plans;
orange corner = priority / power in that grade (★ on a coverage map tile = one of them rated below in depth). Not rated
is white everywhere. EE rows marked "★ Priority (linked)" take the mark from their linked standard and are counted apart. Part 2 uses the same scale: 1-2 weeks in
plans = Introduced, 3+ weeks = Taught in depth.

Teachers use the "flow" view: all standards for a subject on one page by default (Small / Medium / Large, with Find,
filter chips and a Finish button that lists anything unanswered), or One at a time (button toggle, remembered per device).
The question is "How is this generally taught in Grade X?"; "What do these mean?" opens the three answer definitions.
Answers (Tim, Nov 2026, one K-12 definition, `DEFS`): ALL or NOTHING. Taught in depth = ALL classes in the grade level
consistently teach, reteach, review and assess the standard; Introduced / exposed = anything in between (3 of 5 classes =
Introduced); Not taught = no class teaches it. `DEFS.note` / `DEFS.short` sit beside them everywhere: an accurate picture across
all the grade's classrooms, not one class; about the teaching, not student learning; for information only, no right answer.
Walk-Through Example (team page, top): `SAMPLE_TEAM` (8 real Grade 3 Math standards) in practice mode (`S.practice`,
`RM()`: answers never saved, no `set_team_sets`), with a welcome card and a simple 9-step tour (welcome, pick your grade and subject (the team page with Grade 3 picked out; clicking a team moves on), your standards, the whole school, then the 5 "How to rate" steps; details are left to the "?" help; one button on the last step, "Done: back to teams", returns to the team page, `walkFinish()`; no End tour button; works with a presentation clicker: Page Down, Right, Down, Space, Enter, N = next, Page Up, Left, Up, P = back, F5, Escape, B ignored, held keys do not race) (explanations in their own black panel, right strip on laptops, bottom on phones, page shrinks beside it: `body.touring`, `--tour-w`; nothing is covered) (`TOUR`, `tourShow()`): the three Before you begin
pages, then the rating page, each feature zoomed in (CSS zoom on the popup card or #view-flow) with a ring and a black card.
Leader Directions: dialog (`directionsDialog()`, prints on its own) and `site/directions.pdf` (two sides of A4, built from the
leader's working guide). Load (about 300 laptops at once, stress-tested Nov 2026): first screen loads only ratings and team
sets; history and comments follow after a random 1-7 s; the update check runs every 30 s from a random start, full reload every
20th check. The Before you begin popup sits above the header (the header covered its top on laptops).
Google Site embed (https://sites.google.com/edi.qfschools.qa/ma3loomat/k-12-vertical-alignment, public): a Google Sites "whole
page embed" (nested frames, sandbox allows scripts, popups, same-origin, downloads, storage access); the frame fills the window
below Google's 120 px banner and menu, which stay on screen. Tested there Nov 2026 (walk-through, popups, storage, PDF link): all
work. When framed (`FRAMED`), an "Open full page" link (header and Before you begin popup) opens the same link in a new tab for
presenting. Load is the same as the direct site (GitHub Pages + Supabase); Google serves its own page. Open full page (header, rating screen,
walk-through bar, Before you begin popup) waits for saves in flight (`S.inflight`), then opens `resumeUrl()`: team, subject,
view, size, Before you begin pages seen, answers still waiting to save, and in the walk-through the practice answers and step;
the new tab picks these up after the first load and tidies the address.
Continuous saving (Tim, Nov 2026): a save that fails for a network reason (no status, 5xx, 408, 429) keeps the answer on screen
and in a queue on the laptop (`S.pq`, localStorage `va_pending`), retried every 5 s, on reconnect and after reload, in order; a
newer answer to a queued standard replaces it; reloads re-apply waiting answers (`pqApply()`); closing the tab with answers
waiting asks first; the rating screen shows how many are waiting. Only a refusal by the database is undone.
When a subject is complete the teacher sees a results page for it; confetti only when every subject on the link is done.
The committee and "Explore" get the full tabs.
Locked links: `?team=<name>` (optionally `&subject=`) for one team, `?grade=<K-12>` for every subject in a grade (each subject
is rated as that subject's own team). The committee's Team progress dialog lists both, by grade or by team.

## Standard sets
Each set is a framework: CC (WI-CC-MATH "Wisconsin Math (CCSS)", WI-CC-ELA "Wisconsin ELA (CCSS)"; every visible (CCSS) has a "Common Core State Standards" popup via `fwHTML()`; Wisconsin Science and Social Studies are not Common Core and get no (CCSS)), EE (WI-EE-MATH, WI-EE-ELA, WI-EE-SCI, WI-EE-SS: Essential Elements
as their own rows, built by `scripts/build_ee_rows.py` into `data/standards/essential_elements.json`, `crosswalk`/`lk` =
linked standards), NGSS, AERO (AERO-SCI, AERO-SS) and WI (WI-SCI, WI-SS). Each team chooses its sets per subject
(`team_sets`, written by `set_team_sets`, migration 004); until it chooses, it gets the default (CC for Math/ELA, AERO-SCI K-5 /
NGSS 6-12 for Science (the client hides NGSS in K-5 and WI-SCI in every grade; the data is kept), AERO-SS K-5 (WI-SS hidden in K-5; its suggested matches show in italics under each AERO code from the `wi` index field) / WI-SS 6-12 for Social Studies; other sets stay selectable). The default also ticks the subject's Essential Elements set when the grade has any. Teachers rate chosen sets one at a time (CC first, EE last). Every set
has a badge with its own line style and bright colour (CCSS solid dark green #024638, EE dashed violet #7C4DFF, NGSS solid teal #00A39A,
AERO dotted gold #F2A900, WI double line navy #1F3A93; `--set-*` in styles.css); sets never use the rating colours.
Why Wisconsin (Tim, stated in the CCSS and EE popups): Awsaj uses Wisconsin's version of the Common Core because it goes with
the Essential Elements, which Wisconsin also uses, and Wisconsin has published some of the most detailed work on them.
Wisconsin Science and Social Studies are labelled (WI), with a popup that CCSS has no science or social studies standards.
Prerequisite map: `scripts/build_prereqs.py` writes `site/data/prereqs.json` ({to: [[from, type, source, reason]]}).
Math = Coherence Map arrows (Student Achievement Partners; `data/source/coherence_map/data.js`, git-ignored, only codes
used); ELA = same anchor standard one grade earlier (official when the grade before has one standard for the anchor or
the part reads the same; otherwise source `anchorp`, "part matched by wording", not official; parts are compared on
their own words in the full text, `own_text()` in build_progressions.py); ELA, Science and Social Studies also get AI-suggested
prerequisites in `data/standards/prereqs_ai/*.json` (types same / concept / procedure / prereq, one-line reason), always
shown as "Suggested, check". The site shows "N prerequisites" chips (hover lists them with ratings), a popup "Needs first
/ Leads to" box, the Audit's Before and after table, and uses it for prerequisite-gap checks (official = Coherence Map or
anchor; otherwise "Possible prerequisite gap").
Codes: every standard everywhere (cards, lists, tables, popup, tips, CSV) shows the main code in bold with one small italic
line underneath (`codeHTML()` / `codeParts()` in app.js; never print `e.c` on its own), with its set badge on the code line (`.cd-main`; Tim: mark every standard). Math and ELA (Tim, Oct 2026): Wisconsin code FIRST in bold (the site shows Wisconsin wording), then "CCSS <code>" underneath
(EE rows: "DLM <code>"; rows new in Wisconsin: "New in Wisconsin 2020/2021 (no CCSS code)"). CCSS mapping still comes from
the crosswalk (M.5.MD.A.1 -> 5.MD.A.1, M.A.APR.A.1 -> HSA-APR.A.1, SP -> S; ELA uses `cw`, the
Common Core 2010 code(s) from DPI's comparison: R.6.1 -> RL.6.1 · RI.6.1, W.6.2.a -> W.6.1, L.6.5.a -> L.6.1; Wisconsin
renumbered W/L/SL in 2020, they are NOT the same codes). Rows new in Wisconsin 2020 show their Wisconsin code with "new
in 2020". EE rows follow their linked standard (M.EE.6.NS.5 -> EE.6.NS.5, EE.W.6.2.a -> EE.W.6.1). NGSS, AERO Science and
AERO Social Studies show their Wisconsin matches underneath (`wi` field) or "No Wisconsin match"; Wisconsin Social
Studies 6-12 shows its set name.

## Plans and priority standards
`plan_marks.json` -> index fields `pn` (grades whose curriculum documents cite the standard), `pr` (grades that name it a
Priority standard, 6-12, from Ma3loomat curriculum maps and scope & sequence; or a Power standard, K-5, from the K-5 ELA
Power Standards PDF and the Curriculum Hub grade Standards lists) and `pa` (grades added to the placement because their
plans cite it: high school Math and middle school Science rate cited standards plus their current placement, as Tim
decided). Marks: "★ Priority" (Grades 6-12 only) / "★ Power" (K-5 only; `prName()`, K-12 views name both with their grades) pill (orange, a highlight) and "✓ In curriculum docs" pill (hidden on the site since Oct 2026 by `SHOW_PLANS = false` in app.js at Tim's request, "plans keep out for now"; the data is kept and the switch brings back the pill, filter, sort and checks; renamed from "In plans": only course maps, pacing, overviews and K weekly plans are read until Part 2; dark green outline); on the
K-12 grid an orange top-left corner and a bar under the square. Committee filters: Standards (all / priority / in plans / not in
plans) and Order (curriculum order / priority first / in plans first, within each strand). Teachers get Priority and In
plans tabs in their library. Gaps, Dashboard and the Audit page have priority / in-plans sections.

## Analysis pages and progressions
Every analysis page starts with findings computed live from the ratings (they fill in as teams rate), labels automatic
checks, and never counts "not rated" as a gap. Rules every page follows (from the independent reviews, `docs/reviews/`):
- A gap is **confirmed** only when every grade that could teach it has rated it not taught (`unknownFor()`: owners =
  suggested grades + priority grades that can rate it, still to rate = "waiting"; other grades of the band for `sg`
  standards = "not asked"; grades whose plans cite it = "plans cite it"); when every grade asked to rate it (its placed
  grades) says not taught and only never-asked grades are open (band, priority grades it is not placed in, plans) it is
  **not taught where asked**; when a placed grade is still to rate it, a **possible gap**.
- Counts use rated standards and show the unknown share; priority standards placed in another grade are listed apart
  (that grade does not rate them); "taught but not in the plans" is only shown when the grade's documents cite something
  ("No plan data yet" otherwise), excludes Essential Elements, and is hedged until Part 2.
- Essential Elements are counted apart from the main set (dashboard, overview cards, coverage map findings, Gaps
  cards and sections) and get their own map rows. Their inherited "in plans" marks are not counted anywhere.
  EE rows whose text is "Not applicable" are dropped at load. Shared Common Core codes get "(part n of m)"; Wisconsin
  2020 ELA rows with no Common Core code show "WI W.7.1".
- Printing (PDF button or browser print) is A4 portrait (`@page` in styles.css) with every finding: `S.printAll` opens
  every section and lifts every list cut-off while printing; with a popup open, only the popup prints.
- `checksFor(e)` lists every check for one standard (popup "Why this standard is flagged", CSV Findings column).
Coverage map: "By strand" tiles or "Matched across grades" (chains of matched standards per progression, one square per
grade; the strongest link continues a row, other links start branch rows; band views keep the band's standards; "see the links" opens each step with its link type, source, reason and shared wording), with K-12 / K-5 / 6-8 /
9-12 buttons. Tiles: rows by strand (same-named Science strands share a row; each K-5 AERO Social Studies strand sits above
the Wisconsin domain its matches fall in, `S.ssDomain`; EE rows last), thinnest = tiles with 3+ rated where at least half are below in depth, ranked by
that count then share (EE ranked apart). Gaps: confirmed /
possible / priority / progression problems / duplication (again later) / taught early / plans / only introduced /
reinforcement / unknown; a grade filter narrows to what that grade works with. Audit: findings first, then the chosen
grade's standards before and after it (`beforeAfter()`, K-12 grid folded below), Part 2 collapsed until it runs. Dashboard: whole grade + cross-subject review list,
then the subject. Progressions: `scripts/build_progressions.py` writes `site/data/progressions.json` (lanes: ELA
anchors, NGSS DCI components via WI-SCI codes, WI-SS standards with AERO K-5 via suggested matches = official; Math =
Common Core topics by cluster = inferred, with `next` topics; links = up to 3 closest standards in the step before,
`[a, b, similarity, same Wisconsin wording]`). Steps include grades added from plans (`pa`). The client hides links
below `MIN_SIM` (0.12). Checks only use fully rated standards: break (whole middle step not taught and taught nowhere),
moved (taught in another grade instead), prereq (in depth while every standard it links to is not taught anywhere;
official on ELA anchor links, otherwise "Possible prerequisite gap" and only with similarity >= `PRE_SIM` 0.25; a
gap a break explains is dropped; shown on both grades' dashboards), repeat (possible duplication) vs reinforce (in
depth in 2+ of its own grades: placed grades plus the rest of its band, `ownGrades()`), same wording. Row status is factual, by link source (Tim: present the facts; "Breaks down" is the only evaluative label allowed, never
weak/strong link or strongest/weakest): "Breaks down" (a settled break, last steps not taught, an official prerequisite not taught wherever it sits, or a row holding
one; a split standard's parts share a `grp` in prereqs.json and count as one) vs "Not taught on a suggested link"
(AI or wording links only); "Taught at
every step" = 2+ grades, every standard rated and at least introduced. Run it after build_site_data.py.
Report (Tim, Nov 2026; Report tab, `renderReport()` and the `rp*` functions in app.js): one printable report from the live
ratings, A4, about 30 pages (Tim: under 30; 40-50 would be acceptable if ever needed). Part 1 K-12 overview (subject rings,
key findings, the three schools side by side, every grade x subject cell, where progressions break by grade, progression status,
priority / power), then Parts 2-4 for K-5, 6-8 and 9-12 (findings, grade x subject, progressions, then each subject: strands by
grade with the two thinnest marked, confirmed gaps, not taught where asked, progressions that break down, priority / power below
in depth, introduced never in depth, possible duplication, each standard with its K-12 strip), Part 5 how to read it. Findings
are sentences computed from the same checks as the other pages (`analyse`, `laneInfo`, `progFlags`): rated share, highest and
lowest subject, whole-grade patterns (most subjects 10+ points below their own share), subject-specific dips (20+), change of
school (5 to 6, 8 to 9, 15+ points), progression findings and where they gather, prerequisite gaps that cross schools, gaps,
introduced never in depth, priority vs all, duplication, Essential Elements apart. Lists are cut to their first items ("and N
more (page) on the site"). Each part starts a new page; subjects flow. Every section has a "?" (`report`, `rp_*`).
Reports tab (Tim, Nov 2026; `renderReport()`, `rpDoc(kind, band)`): a table of every report x grades (K-12, K-5, 6-8, 9-12):
Overall (above), Coverage map, Gaps and repetition, Grade dashboards, Progressions, Priority and power standards (Audit), plus the
Excel downloads (`expRow()`, same PIN export as Saved copies). Each analysis page's exports bar has "PDF report" (`pageReport()`:
choose the grades, it opens that page's report on the Reports tab and prints). The address keeps `report` and `band`. Findings
are tagged by topic (`rpFindings(..., only)`) so each report keeps its own. Subject (Tim, Nov 2026): the Reports tab's Subject box and the PDF report dialog (starts on the page's subject) give any report for one subject (`S.rp.subject`, address `rsubject`; `rpDoc` keeps only that subject in `D.subs`). Every report is 30 A4 pages or fewer with Nov 2026
data (Overall K-12 30, Priority and power K-12 29, Gaps K-12 22, the rest 4-18).
All subjects (Tim, Oct 2026): the Subject box on Coverage map, Gaps, Dashboard, Progressions and Audit also offers "All subjects"
(`ALL`, `ALL_VIEWS`): `renderAllSubjects()` draws each subject in turn under a dark green band (`withSubject()`), puts what
belongs to every subject (Back, grade arrows, the grade summary, the map's band buttons) above the sections, and clicks inside a
section act as that subject. Standard set and Strand need one subject; the CSV holds every subject; Rate needs one subject.
The committee's page and filters are kept in the address (`#view=gaps&subject=Math&grade=3`), so Back works and links
can be shared; the popup has its own Back for standards opened from a list.

## Testing
Use Playwright (Chromium) against the local server, and check every view (Rate, Heatmap, Gaps, Dashboard,
Progressions, Activity, Vertical Alignment Audit) plus a standard popup. Do not leave test ratings in the live database:
if you write one, undo it.
