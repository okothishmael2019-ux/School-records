# Miles Solutions

A school data management app in a single HTML file. No server, build step or install is needed.

## What it does

- **Overview:** this week's class register, enrolment, today's attendance, fees collected, term average, class comparison and the largest fee balances.
- **Students:** search, filter by class, add, edit and delete students, open a full profile, and export the list as CSV.
- **Attendance:** only the class teacher marks a register (the owner and administrators can correct it); other teachers of the class see it read-only. take the register for any class and day (present, late, absent), or mark everyone present at once.
- **Per-position access:** under Staff & classes, tick what the HOI, Deputy, Senior Teacher, HOD and ordinary teachers can open. Private records (marks for every class, results, report cards, fees, staff and settings) need the page shared as an Editor; the students list, every class register and the whole-school timetable also work for Contributors, view only. For Editors, unticked areas are hidden from their screens, not locked.
- **Marks:** mark sheets by class, subject and term, graded on the Kenyan CBE scale: EE, ME, AE, BE for Lower Primary (Grades 1–3) and Upper Primary (Grades 4–6), each with its own learning areas, and EE1 to BE2 with 8 to 1 points for Junior School (Grades 7–9). Each mark sheet has its own "out of" (100 by default, any total up to 1000), and scores are converted to a percentage before grading; score bands can be changed in settings.
- **Mark history:** every score change is listed under its mark sheet with who made it and when (the latest 400 changes per sheet).
- **Backup:** "Back up everything" under Staff & classes downloads one file with every record; "Restore from backup" loads it into this app, a fresh copy, or the GitHub Pages copy. Guardian names, phone numbers and fees are kept in an administrator-only part of the database.
- **Messages:** the owner and positions ticked for it (HOI and Deputy by default, shared as Editors) message each teacher privately or all teachers at once; teachers reply. A staff notice board can be posted to by positions ticked for it (HOI, Deputy and Senior Teacher by default). New messages pop up with a sound and a red count on the Messages tab while the app is open.
- **Class reminders:** while the app is open, a teacher gets a pop-up and a sound 5 minutes before each lesson and when it starts, plus a "Now / Next" strip. Each device can turn reminders and sound off.
- **Results:** a broadsheet with class positions, subject means, grade spreads and which mark sheets are in, downloadable as CSV for Excel.
- **Report cards:** one-page PDF report cards per student with marks, grades, class position, attendance and remarks; download one, a whole class in one PDF, or separate PDFs in a ZIP.
- **Timetable:** set CBE lessons per week and the school day for Primary and Junior School, then generate a clash-free timetable from the learning areas assigned to each teacher. View and download the master timetable, class timetables and a personal timetable for each teacher (PDF); teachers see their own when they sign in.
- **School years:** terms carry their year (Term 1 2026); past terms stay available. At the end of Term 3, promote learners to their next class; each learner's past classes are kept so old results and report cards stay correct.
- **Fees:** bill each term, with unpaid balances carried forward; billed, paid and outstanding amounts, recording payments with receipt numbers, and a payments log.
- **Staff & classes:** staff positions (HOI, Deputy HOI, Senior Teacher, Head of Department); teachers, classes, rooms and school settings (name, term, currency, subjects).

## How to use it

Open `index.html` in any modern browser, or publish it with GitHub Pages (Settings → Pages → deploy from the `main` branch).

On first open it loads a sample school so you can try every screen. Your changes are saved in that browser's local storage, so they stay on that computer and browser only. Clearing the browser's site data removes them. To start fresh, clear the site data, delete the sample records, or edit them into your own.

When the page runs as a Claude artifact, each teacher signs in with their own Claude account and sees only the classes and subjects assigned to them, and records are saved to the artifact's shared database instead.
