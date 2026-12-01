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

## Steps

1. Read `cv.md`. It is the only source of facts about Dylan.
2. Find earlier digests: `mcp__Gmail__list_drafts` with query `subject:"Job matches"` and `view: DRAFT_VIEW_FULL`, plus `mcp__Gmail__search_threads` with the same subject query. Collect every company and job title already listed. Indeed job IDs and links change between sessions, so match on company plus title, not ID.
3. Run `mcp__Indeed__search_jobs` for every search term and location.
4. Drop duplicates, jobs already listed in an earlier digest, and jobs that fail the rules above.
5. Call `mcp__Indeed__get_job_details` for each remaining job and sort it into good fit or stretch. Use the job URL from the details result, unchanged.
6. For each good-fit job, write:
   - Fit: two or three lines on what the job asks for and which parts of the CV match. Name any gap plainly.
   - Profile paragraph: a replacement for the Profile section of the CV, 60 to 80 words, aimed at this job. It names the job title.
   - Cover letter: 150 to 220 words. Opens with the job title and company. Gives two concrete examples from the CV that match the job's duties. Ends with availability (immediate) and the sign-off "Dylan Mugo".
   - Application questions: any questions the job lists, with a suggested answer if the CV answers it, or "Your answer needed" if not.
7. Create one Gmail draft with `mcp__Gmail__create_draft`:
   - to: Dylan's own Gmail address (the account the connector is signed in to)
   - subject: `Job matches YYYY-MM-DD (N good fit, M stretch)`
   - htmlBody: good-fit jobs first, each with its title linked to the Indeed URL, company, location, salary if given, date posted, then the fit note, profile paragraph, cover letter and questions. Then a short stretch list with one line each on the gap.
   If nothing new turned up, still create the draft with subject `Job matches YYYY-MM-DD (none new)` so Dylan knows the run happened.
8. Do not apply, do not send anything, and do not commit or push anything.

## Writing rules for everything in the draft

- Only use facts from `cv.md`. Never invent experience, tools, certifications or a work permit status. Certifications in progress are described as "studying for".
- Do not claim formal IT job experience. The real experience is first-line fault handling and escalation at Emerald Park, working with the on-site IT team, the home server and the degree projects.
- Plain, direct sentences. No filler openings like "I am writing to express my interest".
- Never use these words: additionally (to start a sentence), align with, boasts, bolstered, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight (as a verb), interplay, intricate, key (as a filler adjective), landscape, meticulous, pivotal, showcase, tapestry, testament, underscore (as a verb), valuable, vibrant, nested, groundbreaking, renowned, diverse array, rich heritage, commitment to.
- Never write "serves as", "stands as", "not just X, but Y", or end a sentence with an "-ing" phrase that comments on the sentence before it.
