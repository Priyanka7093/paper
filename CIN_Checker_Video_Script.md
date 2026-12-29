# CIN Checker Pro: video walkthrough script (about 7 minutes)

Replace anything in [brackets] with your own details. Speak slowly and naturally. Read each section once before recording so it sounds like you, not like reading.

Before you record:
- Open https://cin-checker-hi23.onrender.com/api/health one minute earlier so the free backend is awake.
- Open your live website, GitHub repo, and VS Code (with the project folder) in separate tabs/windows.
- Have `sample_cins.txt` ready on your Desktop or in the project folder.
- Close notifications. Use a quiet room.

---

## 1. Introduction (0:00 to 0:25)

SHOW: the Home page of your live site.

SAY:
"Hi, I'm [Your Name]. This is CIN Checker Pro, a full-stack web app I built for the FileSure take-home assignment. It validates Indian company identification numbers, called CINs, and LLP numbers, called LLPINs, in bulk. In the next few minutes I'll show you how it works, how it's built, and how I deployed it."

---

## 2. The problem (0:25 to 1:10)

SHOW: scroll the Home page to the "Read a CIN in 10 seconds" section, hover over the parts of the example CIN.

SAY:
"A CIN is a 21-character number that every registered company in India gets. It isn't random. Each part means something: the first letter says whether the company is listed or unlisted, the next five digits are the industry code, then a two-letter state code, the four-digit year of incorporation, a three-letter company class like PTC for private limited, and a six-digit registration number.
People like CAs, lawyers and company-formation teams check many of these at a time, and a typo is easy to make. So the goal was: paste a list, and instantly see which are valid, which aren't, and why."

---

## 3. Live demo: the Checker (1:10 to 2:40)

SHOW: go to the Checker page.

SAY AND DO:
1. "I'll click Try sample, which loads six entries." (Click Try sample.)
2. "You can see a live counter, and a limit of 500 entries per check. I'll press Check Now, or Ctrl plus Enter." (Click Check Now.)
3. "The result shows a summary: how many are valid and how many need attention. Each row shows the status, the state, the year, and details. For the invalid ones, it doesn't just say invalid. It gives the reason, for example wrong length, or an incorrect year." (Point at an invalid row.)
4. "I can filter to just the invalid entries." (Click the Invalid tab.)
5. "I can copy the results straight into Excel, or download them as a CSV." (Click Copy, then CSV.)
6. "I can also upload a text or CSV file." (Click Upload file, choose `sample_cins.txt`, click Check Now.)
7. "Here, real company names appear. I want to be clear about this: the company-name lookup uses a small sample list, because getting real company data needs an MCA data source or a paid API. The format validation itself is real and works for any CIN. In production, only that lookup step would change."

---

## 4. History (2:40 to 3:20)

SHOW: go to the History page.

SAY AND DO:
"Every check is saved to a database, and the History page shows them. I can search, for example by a state or part of a CIN." (Type in the search box.)
"I can filter valid or invalid, delete a single entry, or download everything as a CSV, and the CSV respects the current filters." (Click Valid, then Download CSV.)
"Times are stored in UTC and shown in the viewer's local time."

---

## 5. Architecture (3:20 to 4:20)

SHOW: open `PROJECT_DETAILS.md` on GitHub and scroll to the architecture diagram, or draw it quickly on screen.

SAY:
"The project is split into two separate services. The frontend is a React app. The backend is a Python Flask REST API. They only talk through JSON over HTTP, so either one could be replaced or scaled on its own.
The backend stores history in SQLite. I chose SQLite because it needs no setup and is enough for this scale. The frontend uses React Router for the pages, and Axios to call the API."

---

## 6. The validation logic (4:20 to 5:20)

SHOW: open VS Code, file `backend/app/validators/cin_validator.py`.

SAY:
"This is the core logic. First, every entry is normalised: uppercased, with all spaces and invisible characters removed, so pasted data from Excel or a PDF still works.
Then the checks run in a fixed order and stop at the first failure: length must be exactly 21, the pattern must match, the first letter must be L or U, the state code must be known, the year must be between 1850 and the current year, and the company class must be a known one.
One detail I'm proud of is that the current year is read from the system clock, not hard-coded, so it never goes out of date. Each failure returns a clear, readable message instead of a generic error. LLPINs follow their own simpler pattern, three letters, a hyphen, four digits."

---

## 7. Backend and database (5:20 to 6:00)

SHOW: `backend/app/routes/validation.py`, then `database.py`.

SAY:
"The validate endpoint accepts a list of entries. It cleans them, removes duplicates and reports how many were removed, rejects more than 500, validates each one, and saves everything in a single database transaction. If saving fails, the user still gets their results. All errors come back as structured JSON.
All database queries are parameterised, so user input can't inject SQL. I also wrote automated tests, ten of them, covering the validator and the API."

(If you want, run the tests on screen: `python -m unittest discover -s tests -v`.)

---

## 8. Deployment (6:00 to 6:40)

SHOW: the Render dashboard with the two services.

SAY:
"I deployed it for free on Render. The backend runs as a web service with gunicorn. The frontend is a static site built with the React build command. The frontend knows the API address through an environment variable, and the backend allows only my frontend's address through a CORS setting. One thing to know: on the free plan the backend sleeps when idle, so the first request can take up to a minute, and history resets on redeploy. For production I'd move to PostgreSQL."

---

## 9. Challenges and what I learned (6:40 to 7:20)

SAY (choose the ones that are true for you):
"A few things I ran into and fixed: LLPINs were being rejected because of a wrong state-code check; the year limit was hard-coded; the deployed frontend couldn't reach the backend until I configured CORS and the API URL correctly. I also learned how to structure a project as separate services, how to write a clear API with proper error handling, and how to deploy end to end.
I built this with AI assistance for parts of the code and debugging, and I tested, deployed and understand every part of it."

---

## 10. Closing (7:20 to 7:40)

SHOW: the Home page again, then the GitHub repo.

SAY:
"That's CIN Checker Pro. The live app and the code are linked below. Thanks for watching, and I'd be happy to talk through any part of it."

---

## Recording and uploading

Recording on Windows:
- Press Win + G for the Xbox Game Bar, then click Record. It captures the window you are in. Or use OBS Studio (free) to record the full screen plus your microphone.
- Do a 30-second test first and check that the audio is clear.
- It's fine to make mistakes. Pause, repeat the sentence, and trim later (the Windows Photos app, Clipchamp or CapCut can trim).

Uploading for recruiters:
- YouTube: upload, set visibility to "Unlisted", and put the live link and GitHub link in the description. Anyone with the link can watch it, and it won't appear in search.
- Or Google Drive: upload, then Share, then "Anyone with the link can view".
- Add the video link to your README and your resume or LinkedIn.

Description to paste:
"CIN Checker Pro: a full-stack app (React, Flask, SQLite) that validates Indian CIN and LLPIN numbers in bulk. Live demo: [your website link]. Code: https://github.com/Priyanka7093/CIN-Checker-Pro"

Keep it under 10 minutes. Recruiters rarely watch longer than 5 to 7.
