# Automation

Daily job search for level 1 IT support roles in Dublin and Louth.

Every weekday morning a scheduled Claude task:

1. searches Indeed for IT support jobs in Dublin and Louth, and reads the LinkedIn and IrishJobs job alert emails in your Gmail
2. drops jobs that are too senior, outside the area, already sent before, or already applied for (using the confirmation emails from LinkedIn and IrishJobs)
3. writes a fit note, a tailored CV profile paragraph and a cover letter for each good match
4. puts everything in one Gmail draft called `Job matches <date>`

Nothing is applied for or sent. You read the draft, then apply through the Indeed links yourself.

LinkedIn and IrishJobs only show up if their job alerts reach your Gmail. Keep those alerts on. Jobs that appear only in an alert email have no full description, so their cover letters are written from the job title and marked as such.

## Files

- `daily-run.md`: the steps and search settings the task follows. Edit the settings section to change search terms, locations or fit rules.
- `cv.md`: the CV the drafts are written from, without phone and email. Update it when your CV changes.

## Applying from a draft

1. Open the job link in the draft.
2. Paste the profile paragraph into the Profile section of your CV and export a PDF.
3. Upload the CV and paste the cover letter.
4. Fill in any answers marked "Your answer needed".
