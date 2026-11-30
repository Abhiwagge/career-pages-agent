# Local Job Agent - Career Pages

The automation tool I use to apply to company career pages. It signs in,
completes my candidate profile from the Master Resume, reads the openings,
scores each one against my skills, and applies with a resume tailored to
that single job.

**Dashboard:** the agent runs entirely on this machine - a real Chrome
window per site, a local SQLite database and a local dashboard on
`http://127.0.0.1:8765/`. Nothing is sent to a third-party service.

## Business Problem

The job portals push generic postings at every fresher, and the recruiters
who answer are the ones sending bulk interview calls. A company career page
behaves differently: the profile you fill in decides what you are shown, and
a tailored resume for that exact role is what gets past the screen. Doing
that by hand across four career sites is hours of form-filling every week -
and doing it badly is worse than not doing it.

## Dataset

The agent reads three things:

- the Master Resume (the single source of truth for the profile);
- the live job descriptions on the career pages (for the match score);
- the market keywords the dashboards keep in sync (for the tailored resume).

## Method

`agent/careers.py` is one engine with a small description per site: where to
search, what a job link looks like, where the sign-in form is and which
question types the apply form uses. It signs in, creates the account when
the site needs one, scores every opening with the same ATS matcher the
portal mode uses, and only applies where the score is 60 or above.

Two rules it never breaks: the profile is filled from the Master Resume
only, and anything the agent cannot read - a CAPTCHA, an unknown screening
question - is reported instead of being guessed at.

## Key Insights

- The score threshold matters more than the volume of applications.
- The career pages need an account before they need a resume.
- A tailored resume per job is what makes the application worth sending.

## How to Run

```bash
pip install -r requirements.txt
python agent.py careers list
python agent.py careers login
python agent.py careers discover
python agent.py careers apply --threshold 60 --max 10
```

## Requirements

- Python 3.9+
- Playwright (drives a real Chrome window)
- A local Chrome profile per site, so the sign-in survives between runs

## Screenshots

The agent has a local dashboard - the Career Pages section shows the sign-in
state of every site, the openings it found and the applications it sent.

## License

MIT - see `LICENSE`.
