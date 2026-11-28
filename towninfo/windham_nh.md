# Windham, NH — Planning Board Web Access

Investigated: 2026-09-14

Windham is a larger, actively-developing Rockingham town. Platform:
standard CivicPlus Agenda Center (see PATTERNS.md) — no bot protection.

## Platform notes

- Main site: `https://www.windhamnh.gov`. Planning Board hub:
  `/327/Planning-Board` — description notes the board "deals primarily
  with Site Plan and Subdivision reviews." Direct per-board Agenda
  Center: `/AgendaCenter/Planning-Board-15`.
- Meetings held at the "Community Development Meeting Room," 3 N Lowell
  Road, 7pm, roughly biweekly.
- The Planning Board section also carries subcommittee rows (Growth
  Management, CIP) - skip them. Site-walk rows can point at the same file
  twice (9/2/2026: `-3028` and `-3029` were byte-identical).
- Minutes posted through 9/23/2026 (checked 2026-10-25); 8/5, 8/19, 9/9,
  9/16, 9/23 ingested. Not yet posted: 10/7. Minutes before 8/5 exist back
  to 1/7/2026 but are not ingested in DB.
- Checked 2026-11-05: newest PB agenda 11/4 (id 3072); 10/7 and 10/21
  minutes still not posted. Growth Mgmt rows (10/6, 11/17) skipped.
- Checked 2026-11-27: newest PB agenda 12/2 (id 3086), also 11/18 (3078);
  10/7 minutes now posted (ingested). 10/21 and 11/4 minutes still not
  posted. Growth Mgmt rows (11/17, 11/24) skipped.
- **CHANGE 2026-09-24:** plain `FetchUrl` now 403s (Cloudflare);
  browser `<a download>` + `ClaimDownload` works.

## Document content

- **Agenda PDF** (Jan 7, 2026, 227KB): very rich — `PdfKeywordScan` found
  8 hits across multiple substantial items: a **Preliminary Site Plan
  Application** on a Historic Cultural Resource List property (Parcels
  11-A-570/580, Village Center District & WWPD, applicant partially named
  "Jo..."); a **Conceptual Site Plan & Conceptual Subdivision** at Wall
  Street (Parcels 11-C-700/800, Professional Business District, applicant
  Karl Dubay...); and — most notably — a discussion of a **100-acre
  master plan** proposing subdivision and site plans for retail,
  commercial, services, a school, industrial, and open-space/residential/
  conservation land uses, with a limited extension of Wall Street to
  complete its cul-de-sac. One of the largest-scale single projects
  surfaced in the project so far. A rescheduled Zoning Amendments public
  hearing (to Jan 14, 2026) is also flagged.

## Sample files downloaded

- `working/windham_nh/01-07-26 PB Agenda Revised.pdf`
