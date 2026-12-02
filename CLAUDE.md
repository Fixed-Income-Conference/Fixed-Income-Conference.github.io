# CLAUDE.md

Instructions for Claude Code (claude.ai/code) when working on this repository.

Website of the Conference on Fixed Income Markets (Bank of Canada, FRB Chicago, FRB San Francisco): https://fixed-income-conference.org. Built by Jean-Sébastien Fontaine (Bank of Canada); keep his structure and class names. `README.md` is the maintainer guide (files, new-cycle checklist); keep it current.

## Workflow

- GitHub Pages builds from `main`. **A push to `main` is live within minutes.** Michael Bauer reviews the local preview (`python3 -m http.server 8000`, desktop and ~375px) before anything is committed or pushed.
- A few milestone commits with descriptive messages. No `Co-Authored-By` lines.
- Every committed file is public on GitHub. Files are also published on the website unless `_config.yml` excludes them (it excludes `CLAUDE.md` and `README.md`). Working notes and the original logo files stay local (`.git/info/exclude`).
- The HTML files use CRLF line endings; preserve them.
- Before pushing structural changes (new files, `_config.yml`, anything Jekyll might touch), run `jekyll build --destination <temp dir>` (Jekyll 3.10, as on GitHub Pages) and check that tracked files come out unchanged. Build outside the repo so no `_site/` appears.

## Structure

- Four hand-written content pages plus `404.html` (whose local links start with `/`). Jekyll copies them unchanged because they have no front matter.
- Header, nav and footer are copied into every page; change all five together. Exception: the home page shows the logo row under the overview, not in the footer.
- `style.css`: original rules first, then labeled override blocks at the end (visual refresh, design review fixes). Put new changes in such a block. No JavaScript, analytics or external resources.
- Don't rename the PDFs in `conferences/`; they are linked externally.
- The contact address in every footer is `contact@fixed-income-conference.org`. It forwards (Dynadot) to the current host's inbox (FRB Chicago for 2027); when the host rotates, repoint the forward. The "Submit a paper" text in the call for papers gives the host's own address; update it there.

## Writing rules

- Plain, factual, short. No commentary on significance, dramatic openers or asides.
- No em dashes in body text. US spelling, except historical titles as published. Dates as `29–30 April 2027`.
- Official name: "Conference on Fixed Income Markets".
- The site text is authoritative, not the call for papers PDF (which has errors). Keep CEPR affiliations and accents.

## Open items (delete each when done)

- **www certificate (December 2026):** the custom domain was re-added on 1 December so GitHub would issue a certificate that also covers `www`. Check that `https://www.fixed-income-conference.org` loads and that `http://fixed-income-conference.org` redirects to `https`. If not, see the troubleshooting note in `README.md`.
- **16 December 2026:** submissions close. In the home page panel, replace the submission deadline with "Submissions are closed. The program will be posted here in February 2027."
- **Proposed for January 2027, agree with JS first:** use Jekyll templates: one layout for header, nav and footer, site-wide values such as the contact address in `_config.yml`, and optionally a data file for the past-conferences list. Keep all URLs.
