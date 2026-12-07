# Career Agent Implementation Checklist

The full user specification is preserved in [CAREER_AGENT_SPEC.md](CAREER_AGENT_SPEC.md). This checklist maps it to Career-Ops' existing modules so the specification stays a development reference and is not injected as one giant runtime prompt.

## Existing modules to reuse

| Capability | Existing implementation |
|---|---|
| Candidate targeting and personal preferences | `config/profile.yml`, `modes/_profile.md`, `modes/_custom.md` |
| Source-backed career fact profile | `career-profile.mjs`, `data/career-profile.yml`; imports from `cv.md` with review before saving |
| Job discovery | `scan.mjs`, `scan-ats-full.mjs`, `providers/`, `modes/scan.md` |
| Company-to-board discovery | `discover-ats.mjs`, `discover-new-companies.mjs`, `modes/discover.md` |
| Company research | `company-funded.mjs`, `company-history.mjs`, `modes/deep.md` |
| Eligibility and fit analysis | `modes/oferta.md`, `modes/_shared.md`, `prescore.mjs`, `role-matcher.mjs` |
| Liveness, duplicate, and posting checks | `check-liveness.mjs`, `precheck-duplicate.mjs`, `detect-reposts.mjs`, `posting-guard.mjs` |
| Application prep and document generation | `prepare-application.mjs`, `application-artifacts.mjs`, `generate-pdf.mjs`, `generate-cover-letter.mjs` |
| Contacts and networking drafts | `contact-lookup.mjs`, `contact-extract.mjs`, `modes/contacto.md`, `modes/email.md` |
| Application state and outcomes | `data/applications.md` via tracker scripts, `outcome.mjs`, funnel analytics |
| Dashboard and recurring scans | `dashboard/`, `web/`, `docs/AUTOMATION.md` |
| Backup and privacy controls | `backup.mjs`, `privacy-status.mjs`, `DATA_CONTRACT.md` |

## Work completed in this setup

- Added the requested top-priority role families (AI/AWS AI, data/business analysis, AWS cloud, and entry-level SDE), U.S. authorization, current Louisville base, preferred regions and ordering, relocation openness, and location-specific salary rule to the ignored personal `config/profile.yml`.
- Added early-career fit and truthful-evidence rules to the personal profile context.
- Added a reusable focused-search workflow that routes work into existing, separate modules and avoids preparing applications for every discovered listing.
- Added a private `portals.yml` with broad role/location filters, public ATS search queries, and full-time/internship/contract coverage for fresh discovery.
- Preserved the full specification as a development document and mapped it to the existing architecture above.

## Remaining before reliable personalized matching

- [ ] Add the current resume as `cv.md` (and optional proof-point notes as `article-digest.md`). Neither file exists in this checkout. Until then, no user-specific resume match or tailored application can be verified.
- [ ] Confirm name/contact links and the education, internship, project, certification, and training details against the resume before putting them in application materials.
- [ ] Add preferred employers to `portals.yml` if you want company-specific scans in addition to the configured broad ATS search.
- [ ] Review the discovered shortlist and explicitly choose which roles merit prepared application packages.
- [ ] Install a local scan schedule if you want recurring discovery without manually starting a scan; supported schedulers are documented in `docs/AUTOMATION.md`.

## Larger capabilities not added in this setup

- A standalone company-master database and a nine-sheet Excel workbook are not present as unified outputs. Current job and outcome records belong in Career-Ops' canonical tracker and reports; exports should be checked against the existing `tracker.mjs` capabilities before adding a second store.
- The existing dashboard and scheduler do not remove the need to review candidate fit or approve external actions. Application submission and outreach remain manual, approval-based actions.
- Historical performance analysis exists, but useful probability estimates require the candidate to record real application outcomes and an adequate sample size.
