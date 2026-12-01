# Daily job run

Claude follows these steps on every scheduled run. To change what it looks for, edit the settings section below. Nothing in this run applies for a job or sends an email. The output is one Gmail draft for Dylan to read.

## Settings

Search terms (run each one for each location):
- IT support
- service desk
- helpdesk
- 1st line support
- desktop support
- graduate IT
- technical support analyst
- junior IT

Locations: `Dublin` and `Louth`, country code `IE`.

Keep a job only if all of these hold:
- It is in County Dublin or County Louth. Indeed returns Meath, Monaghan and Cavan jobs for the Louth search. Drop them.
- It is an IT support role: helpdesk, service desk, desktop support, field IT support, junior sysadmin. Drop sales, customer service, non-IT "technical support" and software engineering roles.
- It was posted in the last 30 days.
- It is not senior, lead or manager level.

Sort each kept job into one group:
- Good fit: asks for 1 year of experience or less, or says graduate, junior or level 1.
- Stretch: asks for 2 to 3 years, or a certification Dylan does not hold yet. List these without drafts.
- Drop anything asking for more than 3 years.

## Sources

- Indeed, through the Indeed connector.
- LinkedIn and IrishJobs, through the alert emails they send to Dylan's Gmail. Their job pages cannot be fetched from here, so the emails are the source. Senders: `jobalerts-noreply@linkedin.com`, `jobs-noreply@linkedin.com` and `info@jobs.irishjobs.ie`. Each job in an email has a title, company, location and sometimes salary. LinkedIn saved-job reminders ("apply now to ...") count too: Dylan saved those jobs, so keep them even if they are older than 30 days.

## Steps

1. Read `cv.md`. It is the only source of facts about Dylan.
2. Find earlier digests: `mcp__Gmail__list_drafts` with query `subject:"Job matches"` and `view: DRAFT_VIEW_FULL`, plus `mcp__Gmail__search_threads` with the same subject query. Collect every company and job title already listed. Indeed job IDs and links change between sessions, so match on company plus title, not ID.
3. Find jobs Dylan already applied for: `mcp__Gmail__search_threads` with query `(subject:"application was sent" OR subject:"your application to" OR subject:"your application for") newer_than:60d`. Subjects name the company and sometimes the title. Drop a job if the company and title match. If only the company matches (LinkedIn's "your application was sent to X"), keep the job but add "You applied to X on <date>. Check this is a different job."
4. Run `mcp__Indeed__search_jobs` for every search term and location.
5. Read alert emails that arrived since the last digest (or `newer_than:3d` if there is none) with `mcp__Gmail__search_threads` and `mcp__Gmail__get_thread`, using the senders above and skipping subjects that contain "application". Pull out each job's title, company, location and salary. Ignore the tracking links.
6. Merge everything. Drop duplicates (the same job often shows up on several boards), jobs already listed in an earlier digest, jobs already applied for, and jobs that fail the rules above.
7. Get the full description for each remaining job:
   - Indeed jobs: `mcp__Indeed__get_job_details`.
   - Alert jobs: search Indeed for the title plus company. If the same job is there, use its details. If the email itself has the full description (IrishJobs "Our recommendation" emails do), use that.
   - Otherwise the job is "title only".
   Sort each job with a description into good fit or stretch.
8. For each good-fit job, write:
   - Fit: two or three lines on what the job asks for and which parts of the CV match. Name any gap plainly.
   - Profile paragraph: a replacement for the Profile section of the CV, 60 to 80 words, aimed at this job. It names the job title.
   - Cover letter: 150 to 220 words. Opens with the job title and company. Gives two concrete examples from the CV that match the job's duties. Ends with availability (immediate) and the sign-off "Dylan Mugo".
   - Application questions: any questions the job lists, with a suggested answer if the CV answers it, or "Your answer needed" if not.
   For each title-only job that looks like level 1 IT support, write a shorter cover letter (100 to 150 words) from the title and the CV, marked "Written from the job title only. Read the job before you use it."
9. Create one Gmail draft with `mcp__Gmail__create_draft`:
   - to: Dylan's own Gmail address (the account the connector is signed in to)
   - subject: `Job matches YYYY-MM-DD (N good fit, M title only, K stretch)`
   - htmlBody: good-fit jobs first, then title-only jobs, then a short stretch list with one line each on the gap. Each job shows title, company, location, salary if given, date posted if known, and the source (Indeed, LinkedIn or IrishJobs).
   - Links: for Indeed, the job URL from the details result, unchanged. For LinkedIn, `https://www.linkedin.com/jobs/view/<id>` with the numeric ID from the email link and no tracking parameters. For IrishJobs, link to the alert email itself (its Gmail `viewUrl`), because the job links in those emails are personal tracking links.
   If nothing new turned up, still create the draft with subject `Job matches YYYY-MM-DD (none new)` so Dylan knows the run happened.
10. Do not apply, do not send anything, and do not commit or push anything.

## Writing rules for everything in the draft

- Only use facts from `cv.md`. Never invent experience, tools, certifications or a work permit status. Certifications in progress are described as "studying for".
- Do not claim formal IT job experience. The real experience is first-line fault handling and escalation at Emerald Park, working with the on-site IT team, the home server and the degree projects.
- Plain, direct sentences. No filler openings like "I am writing to express my interest".
- Never use these words: additionally (to start a sentence), align with, boasts, bolstered, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight (as a verb), interplay, intricate, key (as a filler adjective), landscape, meticulous, pivotal, showcase, tapestry, testament, underscore (as a verb), valuable, vibrant, nested, groundbreaking, renowned, diverse array, rich heritage, commitment to.
- Never write "serves as", "stands as", "not just X, but Y", or end a sentence with an "-ing" phrase that comments on the sentence before it.
