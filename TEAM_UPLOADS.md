# Datebook: who uploads what

There are four upload folders, one per teammate. Each folder already has the same layout as the repository, so you add
its **contents** to the repo root and the files land in the right place. Upload in order (1, 2, 3, 4). The app only
runs once uploads 1 to 3 are all in, and upload 4 checks the finished repo.

Write your name next to a number before anyone starts:

| Upload | Teammate | Folder | What it is |
|---|---|---|---|
| 1 | Landon Holland | `upload_1_setup_and_database/` | Repo owner. Setup scripts, README, config, database schema and seed accounts |
| 2 | ______________ | `upload_2_sessions_and_auth/` | Session store, password checks, login lockout, all routes and access checks |
| 3 | ______________ | `upload_3_pages_and_style/` | Every HTML page and the stylesheet |
| 4 | ______________ | `upload_4_tests_and_spec/` | Security tests, the specification, the PDF, the Canvas submission and the discussion post |

## How to upload (pick one)

**On the GitHub website (no git needed):** open the repo, click **Add file > Upload files**, open your upload folder,
select everything inside it (including the folders) and drag it onto the page. Check that the file list shows paths
like `datebook/sessions.py`, not just `sessions.py`. Use the commit message given below and click **Commit changes**.

**With git:** clone the repo, copy the contents of your upload folder into the clone, then
`git add -A`, `git commit -m "<message below>"`, `git push`. Pull first if someone uploaded before you.

Hidden files: `.gitignore` in upload 1 starts with a dot. On macOS press Cmd+Shift+. in Finder to see it; on
Windows turn on View > Show > Hidden items.

## Upload 1: setup and database (repo owner)

The repo is **https://github.com/landonholl/cs456-calendar-webapp** (public).

1. Open **Settings > Collaborators** and invite the other three teammates, so they can upload too.
2. Upload the contents of `upload_1_setup_and_database/`:
   `.gitignore`, `requirements.txt`, `setup.sh`, `setup.bat`, `run.py`, `README.md`,
   `datebook/config.py`, `datebook/db.py`
   (`README.md` replaces the placeholder README that is already in the repo.)
3. Commit message: `Add project setup, README, config and database schema with seeded accounts`
4. Tell the group upload 1 is in.

## Upload 2: sessions and authentication

1. Accept the collaborator invite (check your email or github.com/notifications).
2. Upload the contents of `upload_2_sessions_and_auth/`:
   `datebook/__init__.py`, `datebook/sessions.py`, `datebook/auth.py`
3. Commit message: `Add server-side sessions, login throttling, routes and authorization checks`

## Upload 3: pages and style

1. Accept the collaborator invite.
2. Upload the contents of `upload_3_pages_and_style/`:
   `datebook/templates/` (9 HTML files) and `datebook/static/style.css`
3. Commit message: `Add calendar pages, forms, admin panel and stylesheet`
4. The app is now complete. Download the repo (**Code > Download ZIP**), unzip it and run `./setup.sh` (macOS/Linux)
   or `setup.bat` (Windows). Open http://localhost:8000 and sign in as `user1`, `user2` and `admin` (passwords are in
   README.md). Tell the group whether it worked and what OS you used.

## Upload 4: tests, specification and submission

1. Accept the collaborator invite.
2. Open `SPECIFICATIONS.md` from your folder and fill in the two placeholders at the top: team name and all four
   first and last names (the repo link is already filled in). Ask the group to read the QAS tables and requirements
   first.
3. Export it to PDF and save it as `SPECIFICATIONS.pdf`. One easy way: open it in VS Code, press Ctrl+Shift+V
   (Cmd+Shift+V on Mac) for the preview, right-click > Open in browser, then print to PDF. Pasting it into Google Docs
   or Word and exporting also works. Check that the tables look right.
4. Upload `tests/__init__.py`, `tests/test_security.py`, `SPECIFICATIONS.md` and `SPECIFICATIONS.pdf`.
   Commit message: `Add security tests, specification document and PDF`
5. Download the finished repo, run it, then run the tests:
   `.venv/bin/python -m unittest -v` (Windows: `.venv\Scripts\python -m unittest -v`). All 23 should pass.
6. Submit `SPECIFICATIONS.pdf` on Canvas (only you; nobody else submits).
7. Create the discussion post (only you): **title = the team name, body = the repo link.**

## Before anyone submits, check

- [ ] The repo is public (open the link in a private browser window).
- [ ] README.md shows on the repo's front page, with the URL and the three test accounts.
- [ ] At least one person on macOS (ideally Apple Silicon) and one on Windows ran it from a fresh download.
- [ ] `SPECIFICATIONS.pdf` is in the repo and has the team name, all four names and the repo link.
- [ ] This file (`TEAM_UPLOADS.md`) is **not** in the repo.
