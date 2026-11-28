# Goffstown, NH — Planning Board Web Access

Investigated: 2026-09-14

Hillsborough County town adjacent to Manchester. Platform: standard
CivicPlus Agenda Center (see PATTERNS.md) — no bot protection. Planning
Board section loads collapsed, needs a click to expand.

## Platform notes

- Main site: `https://goffstownnh.gov` (also `www.`). Agenda Center:
  `/AgendaCenter`.
- As of 2026-11-27 plain `FetchUrl` on ViewFile URLs still works (no
  Cloudflare). Minutes save as extensionless `_{MMDDYYYY}-{id}` (real PDF).
- Meetings: roughly biweekly, Mildred Stark Meeting Room, 16 Main Street.

## Document content

- **Agenda PDF** (Sept 10, 2026, 24KB): real content despite small size —
  `PdfKeywordScan` found 4 hits: a Site Plan Waiver Request review
  hearing for a proposed dog daycare business (with long-term/overnight
  boarding as a commercial kennel), 553 Mast Road (Goffstown Plaza), Map
  18 Lot 58B; and a Completeness Review/Subdivision Review for a two-lot
  subdivision creating one additional residential lot, 165 St. Anselm
  Drive (Map 14, Lot 5), owned by Falcon Heights....

## Sample files downloaded

- `working/goffstown_nh/09-10-26 Planning Board Agenda (1).pdf`
