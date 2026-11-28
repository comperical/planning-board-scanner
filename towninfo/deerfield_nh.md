# Deerfield, NH — Planning Board Web Access

Investigated: 2026-09-14

Rockingham County town, western border of the county. Platform: standard
CivicPlus Agenda Center (see PATTERNS.md) — no bot protection.

## Platform notes

- Main site: `https://www.deerfieldnh.gov`. Planning Board hub:
  `/284/Planning-Board`.
- ⚠️ Search also surfaced a legacy domain `townofdeerfieldnh.com` with its
  own node-based agenda/minutes URLs — not cross-checked for parity;
  `.gov` confirmed live and current.
- Agenda Center section loads **collapsed**, needs a click to expand
  (same as Newfields/Fremont).
- Meetings: 2nd & 4th Wednesday, 7pm, George B. White Building, 8 Raymond
  Road.

## Download notes (2026-11-05)

- `FetchUrl` still works (no Cloudflare). Listing: `/AgendaCenter`, scrape
  `tr` rows under the "Planning Board" h2. Minutes via FetchUrl save with
  no extension (`_MMDDYYYY-id`); ingest accepts that name as-is.

## Access update (2026-11-27)

- The `deerfieldnh.gov` TLS certificate expired on 2026-11-17. Both browser
  navigation and `FetchUrl` reject it by default. In a headed `planscan`
  browser, open Advanced on the certificate warning and proceed to the
  public archive; then download ViewFile links with browser `<a download>`
  clicks and `ClaimDownload`. Avoid entering credentials while the
  certificate is expired. The listing itself and PDF downloads worked.
- Latest posted Planning Board entries on 11/27: 11/11 agenda and minutes,
  11/25 agenda, 12/9 public hearing notice (Map 204 Lot 7), and 12/15
  regional comprehensive plan notice. `FetchUrl` fails certificate
  verification until the town renews the certificate.

## Document content

- First sample (Sept 9, 2026, 74KB): 0 keyword hits — likely
  administrative-only.
- **Second sample (Aug 26, 2026, 77KB)**: real content —
  `PdfKeywordScan` found 2 hits: a continued Site Plan Application public
  hearing and a related Lot Line Adjustment hearing, both for Catherine
  and Anthony Brock, 95 Middle Road, Tax Map 419, Lots 76-1 and 76-2.
  Confirms content varies meeting-to-meeting — sample more than one
  before concluding a town is sparse.

## Sample files downloaded

- `working/deerfield_nh/09092026_a7p.pdf` (0 hits)
- `working/deerfield_nh/08262026_a7p.pdf` (2 hits — the useful sample)
