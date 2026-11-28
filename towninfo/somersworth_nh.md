# Somersworth, NH — Planning Board Web Access

Investigated: 2026-09-14

Somersworth is a small city (not a town) in Strafford County, on the
Maine border near Dover. Platform: node-based CivicPlus (see
PATTERNS.md), same family as Derry/Nottingham. No bot protection.

## Platform notes

- Main site: `https://www.somersworthnh.gov`. Planning Board hub:
  `/planning-board`. Agendas index: `/node/673/agenda`,
  `/node/673/agenda/2026` for current year.
- ⚠️ Agenda entries titled generically **"Public Notice & Agenda"** with
  URL slugs like `/planning-board/agenda/public-notice-agenda-107` — the
  slug number doesn't map to date, must scrape the year-listing page for
  actual dates.
- Static PDF path: `sites/g/files/vyhlif1226/f/agendas/{MM-DD-YYYY}_pb_
  agenda_.pdf`. Meetings: 3rd Wednesday monthly, 6pm.

- Minutes: `/node/673/minutes/2026`; entries `/planning-board/minutes/minutes-NNN`
  redirect straight to the PDF (`.../f/minutes/MM-DD-YY_pb_minutes.pdf`).
  FetchUrl works (no bot block). Agenda PDF names vary (e.g.
  `10-26-2026_planning_board_workshop_agenda.pdf`); get href from the agenda page.

- 2026-11 note: `FetchUrl` on the `/planning-board/minutes/minutes-NNN` redirect
  page now returns 403. Workaround: `playwright-cli goto` that page (browser
  lands on the final PDF URL, shown as Page URL), then `FetchUrl` the static
  `sites/g/files/vyhlif1226/f/minutes/...pdf` URL (works). Agenda PDFs may be
  named like `agendas/pn_pb_2026-11-18_revised.pdf`. Listing pages show dates
  in each entry's list item text.

## Document content

- **Agenda PDF** (Sept 16, 2026, 173KB): real content — `PdfKeywordScan`
  found 2 hits: a Conditional Use Permit public hearing for Patrick
  Babel, seeking a residential addition within the 150' setback to a
  Riparian and Wetland Buffer.

## Sample files downloaded

- `working/somersworth_nh/09-16-2026_pb_agenda_.pdf`
