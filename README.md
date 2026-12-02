# fixed-income-conference.org

Website of the Conference on Fixed Income Markets, organized jointly by the Bank of Canada, the Federal Reserve Bank of Chicago and the Federal Reserve Bank of San Francisco.

## How the site works

- Plain HTML and one stylesheet. No JavaScript, no external resources.
- GitHub Pages publishes the `main` branch at https://fixed-income-conference.org (custom domain in `CNAME` and in Settings → Pages). **A push to `main` is live within a few minutes.**
- GitHub Pages runs Jekyll, but the HTML pages have no Jekyll front matter, so they are published unchanged. `_config.yml` lists repository files that are not published (this README and `CLAUDE.md`).
- To preview locally, run `python3 -m http.server 8000` in this folder and open http://localhost:8000. Check desktop and phone widths before pushing.

## Files

| File | Contents |
|---|---|
| `index.html` | Home page: overview, logos, next-conference panel |
| `call-for-papers.html` | Call for papers for the next conference |
| `past-conferences.html` | History of the series and one entry per conference |
| `publications.html` | Publication record of the papers presented, with two charts |
| `404.html` | "Page not found" page. Its links start with `/` so it works at any address |
| `style.css` | Stylesheet: original rules first, then labeled override blocks at the end |
| `conferences/` | Programs, calls for papers and the series synopsis (PDF). Don't rename these files; they are linked from elsewhere |
| `logos/` | Web-sized logos of the three institutions |
| `fonts/` | Self-hosted Inter and Source Serif 4 |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Site icon |
| `sitemap.xml`, `robots.txt` | For search engines |
| `CNAME` | GitHub Pages custom domain |
| `_config.yml` | Files that stay in the repository but are not published |
| `CLAUDE.md` | Instructions for Claude Code |

The header, menu and footer are copied into every page. Change them in all five HTML files together. (The home page shows the logos under the overview instead of in the footer.)

## Updating the site for a new conference

1. **Call for papers:** add the PDF to `conferences/` (for example `2029-11th-call-for-papers.pdf`) and update `call-for-papers.html`: title, theme, dates, venue, topics, deadline, keynote speakers, program committee and PDF link.
2. **Home page:** update the next-conference panel in `index.html`: heading, theme, dates, venue, deadline and keynote speakers.
3. **Contact address:** the site uses `contact@fixed-income-conference.org`, which forwards to the current host's inbox (FRB Chicago for 2027). The forward is set at Dynadot, where the domain is registered. When the host rotates, point it to the new host's inbox and send a test email. Also update the host's own address in the "Submit a paper" section of the call for papers.
4. **When submissions close:** in the home page panel, replace the deadline with "Submissions are closed. The program will be posted here in [month year]."
5. **After the conference:** add the program PDF to `conferences/` and a new entry at the top of the list in `past-conferences.html`. Copy an existing entry: year, title, date and venue, theme, summary and links. Update "The series" if the organizers change.
6. **Publications:** when the publication record is refreshed, update the figures, the "Data as of" date and the charts in `publications.html`. The charts are hand-written SVG, so each bar's height, position and label are set by hand.
7. **Sitemap:** update the `<lastmod>` dates in `sitemap.xml`.

## Writing style

- Plain, factual, short. Say what happened: topics, speakers, dates.
- No em dashes in body text. En dashes in date ranges: `29–30 April 2027`.
- US spelling ("program"), except historical titles as originally published.
- Official name: "Conference on Fixed Income Markets". Paper titles in quotation marks.
- Keynotes: "Keynote: Name (Affiliation)."

## Technical notes

- The HTML files use Windows line endings (CRLF). Keep them when editing.
- Content pages use relative links; `404.html` uses links that start with `/`.
- If `https://www.fixed-income-conference.org` shows a certificate warning, an organization owner can fix it in Settings → Pages: remove the custom domain, add `fixed-income-conference.org` again, wait until GitHub has issued the certificate (up to an hour or more), then make sure "Enforce HTTPS" is ticked.
