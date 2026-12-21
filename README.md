# job-agent

A job search assistant for ATS resume checks, job ranking and application preparation. This repo holds only the rules, templates and playbooks. It never holds a person's resume, profile, passwords or results.

## What it does
1. Reads the person's own profile and master resume (kept on their computer, not here).
2. Finds roles posted in the last 24 hours on approved sites (Naukri, LinkedIn) in the person's own signed-in browser.
3. Removes duplicates, filters by pay, location and work mode, and ranks product companies first, then top MNCs, then others.
4. Explains each role from its job description and gives a profile fit score and an ATS-style estimate.
5. Tailors the resume for each strong match, using only true facts, and keeps the master resume unchanged.
6. Fills each application and stops. The person approves, then the approved applications are submitted.
7. Logs what was found, applied, skipped and why.

## Files
- SKILL.md: the rules and workflow. Upload it to Gemini (Customize, Skills, Create, Upload) or paste it into any assistant.
- DAILY-RUN.md: the step-by-step daily routine for a browser session.
- profile-template.md: the blank profile each person fills in and keeps privately.
- tracker-template.csv: the blank application tracker.

## Hard rules
- Nothing is submitted or sent without the person's approval of that application.
- Never log in for the person. Never ask for or type passwords, codes or OTPs. Stop on CAPTCHAs.
- Never invent skills, experience, dates, listings, links or contact details.
- Never commit a resume, profile, tracker or results to this repo.

## Limits
- It cannot run unattended: logins, CAPTCHAs and approvals need the person.
- Job sites restrict automated use. Start with small batches and check each site's terms.
- Scores are estimates. They are not the employer's system and not a promise of shortlisting.
