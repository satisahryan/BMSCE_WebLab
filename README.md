# Beyond the Fibre Lab

Browser-based, graded hands-on lab for the workshop **Beyond the Fibre: When Light Goes Wireless**, ELSOC, Department of ECE, BMSCE, 11 December 2026. Resource persons: Dr. Sathisha R N and Dr. Naveen Kumar M.

## How it works for students

1. **Sign in once** with full name, USN and email. The first email given for a USN is locked to it.
2. **Experiments unlock one by one** (P0–P6, then P7–P11; P9 and P11 are optional). Each ends with:
   - a **task**: set the simulator as instructed and type the value it shows,
   - 2–4 **check questions**,
   - a short **"What did you learn?"** answer.
3. The **final quiz** (15 questions, one attempt) opens once all 10 core experiments are done.
4. On **My score and certificate**, the student presses **Email my certificate**. Your Google Sheet re-checks the work, makes a PDF certificate and emails it to the registered address. **One certificate per USN.**

## Scoring

| Part | Points |
|---|---|
| Each core experiment (P0–P8, P10) | 10 = 6 for check questions right first time + 4 for the task right first time |
| Optional P9 and P11 | half of the above, as bonus |
| Experiments total | capped at 100 |
| Overall | 70% experiments + 30% final quiz |
| Grade | A from 85%, B from 70%, otherwise C |

Only first attempts count. Your sheet re-grades every task answer and the quiz against the keys in `Code.gs`, so the certificate uses the sheet's numbers.

## 1. Publish on GitHub Pages (about 3 minutes)

1. Create a **public** GitHub repository named exactly `BMSCE_WebLab` (the QR codes on the slides point to `https://satisahryan.github.io/BMSCE_WebLab/`).
2. Upload `index.html` and this README to the repository root.
3. **Settings → Pages** → *Deploy from a branch*, branch `main`, folder `/ (root)` → Save.

Links: Lab 1 `…/BMSCE_WebLab/#lab1` · Lab 2 `…/#lab2` · final quiz `…/#final` · your demo view with everything unlocked and no sign-in `…/#instructor`.

## 2. Connect the grading sheet (about 10 minutes)

1. Create a Google Sheet, for example "BMSCE Web Lab · 11 Dec 2026". Open **Extensions → Apps Script**.
2. Delete the sample code, paste all of `apps-script/Code.gs` and save. Check the `CONFIG` block at the top (event name, date, signatories, `REPLY_TO`).
3. Choose the function **setup** in the toolbar and press **Run**. Allow the permissions it asks for: Sheets, Drive, Slides (to draw the certificate) and sending email as you.
4. **Deploy → New deployment → Web app**. *Execute as*: **Me**. *Who has access*: **Anyone**. Deploy and copy the **Web app URL** (ends in `/exec`).
5. In `index.html`, paste it into the line near the top of the script and commit:

   ```js
   const CONFIG={SUBMIT_URL:'https://script.google.com/macros/s/XXXX/exec'};
   ```

6. **Test before the day.** Open the lab with a test USN and your own email, finish everything (use `#instructor` in a second tab to read the task values quickly) and press **Email my certificate**. Then delete your test rows from the sheet, including the Certificates row.

If you change `Code.gs` later, use **Deploy → Manage deployments → Edit → New version**, so the URL stays the same.

## What the sheet holds

- **Summary**: one row per student with core experiments done, experiment points, quiz, overall %, grade and certificate number. It refreshes on every submission.
- **Students**: name, USN and the locked email.
- **Reflections**: every finished experiment, with the server-graded task, points and what the student learnt.
- **Quiz**: every quiz submission; only the first per USN is counted.
- **Certificates**: number, date, score, grade and a link to the PDF, which is saved in the Drive folder "Beyond the Fibre Lab certificates".

Anyone can verify a certificate at `<web app URL>?verify=BTF26-0001`. The address is printed on each certificate.

## Good to know

- **Email limit:** a free Gmail account can send to about 100 recipients a day from Apps Script; a Google Workspace account about 1,500. If the limit is reached, students see a message and can try the next day.
- **Pausing certificates:** set `ISSUE_CERTIFICATES: false` in `Code.gs` (and deploy a new version) to stop certificates, for example until the session ends.
- **Re-issuing:** to let a student request again (for a name correction), delete their row in the Certificates tab and fix their name in Students.
- **Signatures:** the certificate prints the three names with lines above them. To add scanned signatures, ask for an update to `Code.gs`.
- **Fair play:** answer keys are in the page source and in `Code.gs`, so a determined student could look them up. This is a learning lab, not an exam.
- Progress (which experiments are unlocked) is kept in each student's browser, so students should use one device and one browser for the whole lab.

---
Dr. Sathisha R N · Siddaganga Institute of Technology, Tumakuru
