# Changes

Changes to the Insomniac VibeLabs website, newest first. Entries before
2026-10-09 are in the commit history only.

## 2027-01-01

- Project pages: on a desktop screen they use the homepage's three columns.
  Text sits beside its picture, lists become cards, questions run in three
  columns, and the roadmap runs left to right. On a phone only the top of the
  page changes, as below. Two words changed in the roadmap captions: "before" and "after" the glowing
  dot, not "above" and "below".
- MASW page: the full name is on its own line under "MASW", and the skull sits
  above the name instead of below the download box, at every width.
- Project pages: the company logo is small and next to the link back to the
  homepage, so it doesn't look like the project's own icon.
- two-key and enerchain pages: each has its own icon above its name. two-key's is
  the shield from the banner in its repository.
- Project pages: the quick-start boxes read the version when the page opens, so
  a new release needs no edit there. MASW also shows the SHA-256 of both
  downloads from its newest GitHub release, and two-key shows the SHA-256 of its
  files on PyPI. If that fails, they link to the release or PyPI instead.
  Enerchain has no packaged download, so it has a version but no SHA-256. These
  scripts are the site's first JavaScript.
- Pull requests are checked for leaked passwords and keys, in every commit behind
  them. The site itself doesn't change.
- Homepage: the project names are plain text, since each card has a GitHub link,
  and the status badges sit on their own line.
- All pages: the link to `style.css` has a version that changes with the file,
  so returning visitors don't see a new page with old styles. The pull request
  check fails if `style.css` changes and the links don't, and says what to use.
- Homepage: each project card has a status badge, links to GitHub and the
  download, and six topic tags. The full tag lists are now on the project
  pages, under "Topics".
- Project pages: a quick-start box under the title with the links, install
  command, version, license and the main install caveats.
- MASW page: brought up to date with 0.9.0, which reads Office documents, PDFs
  and emails. That was described as not released yet.
- Two-Key page: the "little windows" are now called desktop apps.
- Enerchain page: a different roadmap intro, and one quick question removed
  because the section on the grid operator already answers it.
- All pages: the footer says the site content is copyrighted and the code is
  under each repo's license, in place of "All rights reserved".
- Homepage: on a wide screen the projects sit three across, and the intro,
  disclaimer and footer use the full width. Phones still get one column. The
  new styles in `style.css` only apply to `body.home`.
- Homepage: shorter project summaries, with "More about" above the topic tags.
  All the tags stay.
- Project pages: added the few details that were only on the homepage. Two-Key
  names its license and the capability token, MASW names its license and says
  what the rules are for, and enerchain says the meters count both ways.
- Every pull request is now checked for broken links and invalid HTML
  (`.github/workflows/check.yml`).
- Homepage: removed the "energy trading" topic link. GitHub's page for it gives
  a 404.
- Homepage: the topic lists have `role="group"`, so their "Topics" label is
  valid HTML. Nothing looks different.
- All pages: the name is now written "Insomniac VibeLabs", without the hyphen,
  in the text, titles, share text and `og-home.png`. Web addresses keep it.
- Homepage: "Who we are" now says that "we" is one person plus AI agents
  (Claude, Gemini and Grok so far).
- All pages: the last footer line says the same, so "we" and "us" make sense
  on a page opened directly.
- Homepage: removed the "Still awake?" section. It repeated the "More about"
  links on the project cards, which stay. The unused `.pages` styles are gone
  from `style.css`.

## 2026-12-31

- All pages: a "Contact us" section in the footer with the
  insomniacvibelabs@gmail.com address. New `footer h2` style in `style.css`.
- MASW page and homepage card: the header spells out the name, "MASW (Malware
  Analyzer and Signature Writer)". New `.full` style in `style.css`.
- MASW page and homepage card: checked against the MASW repo and brought up to
  date with 0.8.0 (it was 0.5.0). Covers installers, the background deep
  analysis, combining indicators, what goes online and when, and the sandbox
  override. The map adds 0.6.0 to 0.8.0, and documents, emails, investigations
  and own YARA rules as in the repo but not released. New screenshots from the
  README, with `masw-document.png` added.
- Two-Key page and homepage card: checked against the Two-Key repo and brought
  up to date with 0.9.1 (it was 0.8.0). Adds the tool check, the agent roster,
  the paired signatures and the set-up window (`two-key-setup-window.png`), a
  newer constitution editor screenshot, and a roadmap with 1.0.0 as next. Says
  what the judge history holds, and that the judges skip a call that can't be
  read.
- Homepage: fixed the "AI safety" topic link, which was misspelled.
- Enerchain page: checked against the enerchain repo. The tamper record is
  signed after the key wipe, not before. The signing chip has three commands,
  not two. Swapping a wiped meter still needs certifier approval. A revocation
  names the last record that counts, and a bigger quorum can skip the 30 days.

## 2026-12-26

Added MASW (Malware Analyzer and Signature Writer), as of its 0.5.0 release.

- New page `masw.html`, with the MASW logo (`masw-logo.svg`) and the four
  screenshots from its README, a share image (`og-masw.png`), and an entry in
  `sitemap.xml`. New `.emblem` style in `style.css` for the logo.
- Homepage: a MASW card and page link before enerchain, and MASW in the
  intro and page data. `og-home.png` has a third idea bubble.
- Homepage: removed two stray backslashes from the `two-key` card.

## 2026-10-28

Brought the pages up to date with Two-Key 0.8.0.

- Two-Key page: roadmap now shows 0.7.0 and 0.7.3 as shipped, 0.8.0 as today, 0.9.0 as next, then 1.0.0 as the first stable release. New "Judges remember" bullet and a new "Two little windows" section with screenshots of `two-key ledger-view` and `two-key constitution-editor` (`two-key-ledger-view.png`, `two-key-constitution-editor.png`). PyPI version is 0.8.0.
- Homepage: the `two-key` card mentions the judge history and the two windows.

## 2026-10-21

Brought the pages up to date with the `working` branch of `two-key`.

- Two-Key page: the roadmap diagram now shows 0.4.0 to 0.6.0 as shipped
  (filled dots), 0.7.0 as today, the unreleased set-up work (`two-key
  setup`, `config set` and `undo`, a passphrase-encrypted principal key) as
  next, then 1.0.0 and the after-1.0 items. New `.done` dot style in
  `style.css`.
- Two-Key page: the MCP proxy and caller-supplied facts are no longer "in
  testing". Added the scanner hooks (0.6.0), the SIEM export (0.7.0), and
  the start-up check on the agent's account. The package is on PyPI, so the
  "install from git" line is gone, and Python is 3.10 to 3.14. It now says
  agents on another machine still need more live testing.
- Homepage: the `two-key` card matches (MCP proxy, scanner hooks, SIEM,
  on PyPI).

## 2026-10-15

- Homepage and Two-Key page: the `two-key-concept` section now covers the
  new `two-key` repo (link, description, GitHub topics, roadmap). It is
  described as a beta, not a prototype. The roadmap shows 0.4.0 as today,
  key backup as done, and the MCP adapter as next.
- Two-Key page: the roadmap diagram follows the `mcp-proxy` branch's roadmap
  (0.5.0 MCP adapter, 0.6.0 scanner hooks, 0.7.0 ledger export, 1.0.0
  review and release, then the after-1.0 items). The steps had been out of
  version order.
- Two-Key page: checked against the `mcp-proxy` branch docs. It now mentions
  the MCP proxy and caller-supplied facts (0.5.0, in testing), says exactly
  when a judge is refused, notes the gateway shares the process, lists
  custom fields and the supported agents, and says it isn't on PyPI.
  Homepage card mentions the MCP proxy.
- Removed the "Last updated" lines, the `dateModified` and
  `article:modified_time` values, and the sitemap `lastmod` dates from every
  page, and the unused `.updated` style from `style.css`.

## 2026-10-09

Made on branch `working` and merged into `main` the same day.

- Two-Key page title is now "Two-Key: two independent checks before an AI
  agent can act".
- Two-Key page: the judge bullet now says a judge is refused when it could
  be the agent, which is what the package checks. One quick-question answer
  had a broken sentence and now says judges vote on whether the action fits
  what the owner wrote.
- Homepage: the browser-tab icon is a link to `apple-touch-icon.png`, not an
  embedded copy.
- Removed `og-image.png`. No page used it.
- Added this file.
- Two-Key page tagline no longer says the agent holds a key.
- Homepage and Two-Key page: each has its own 16:9 share image
  (`og-home.png`, `og-two-key.png`), a "Last updated" line, and dates in the
  page data. The Two-Key page shows its diagram under "The short version".
- Enerchain page: new sections "How a kilowatt-hour becomes a token" and
  "What's in the repo today", two new quick questions, its own share image
  (`og-enerchain.png`), a new page title, and a "Last updated" line. The
  heading "Two meters, one minimum" is now "Two meters, the lower count
  wins".
- Homepage: the enerchain hook says the coin is a record of the electricity
  delivered.
- Enerchain page: says the counting chip and the signing chip are separate
  parts, and that both meters must sign before anything is credited.
- Homepage: two new enerchain paragraphs on the counting chip, the signing
  chip, and the two-meter rule. "The longer versions" is now "Still awake?".
- `style.css`: styles for the in-page diagrams and the "Last updated" line.
