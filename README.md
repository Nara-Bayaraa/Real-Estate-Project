# Real Estate Test Automation (Cypress UI + API)

[![Real Estate Parallel Test Build](https://github.com/Nara-Bayaraa/Real-Estate-Project/actions/workflows/parallel-test-build.yml/badge.svg)](https://github.com/Nara-Bayaraa/Real-Estate-Project/actions/workflows/parallel-test-build.yml)

Cypress UI and API test suite for a real estate listings marketplace (PropTech) with buyer and realtor roles. 41 tests across 16 specs and 9 page objects, run in parallel by GitHub Actions on every push and pull request.

Application under test: `https://dev.delekhomes.com`

## At a glance

| Area | Details |
| --- | --- |
| Tests | 41, each with a unique, traceable ID such as `REG-REALTOR-002` |
| Specs | 16, split into `ui/` and `api/` folders |
| Architecture | Page Object Model with 9 page objects and 8 custom Cypress commands |
| User roles | Buyer and realtor, each with its own login command and registration tests |
| CI | GitHub Actions on every push to `main`, every pull request, and on demand, 5 parallel threads |
| Reporting | Per-spec Mochawesome JSON merged into one HTML report, uploaded as a build artifact |

## What the suite covers

| Area | Type | Spec folder | Tests |
| --- | --- | --- | --- |
| Login and logout | UI | `ui/login/` | 5 |
| Registration (buyer and realtor) | UI | `ui/register/` | 12 |
| Home page search | UI | `ui/home/` | 9 |
| Featured listings and favorites | UI | `ui/featured-listings/` | 3 (1 skipped) |
| Property details and inquiry form | UI | `ui/property-listing/` | 2 |
| Dashboard profile | UI | `ui/dashboard/` | 7 |
| Listings create, get, delete | API | `api/listings/` | 3 |
| **Total** | | **16 specs** | **41** |

## Engineering decisions

**UI tests check data they created.** `HOME-005` creates a listing through the API in a `before` hook, searches for it in the UI, then deletes it. The test does not depend on whatever listings happen to be on the shared dev site.

**Every run cleans up after itself.** `after` hooks delete the listings a spec created and remove the favorites it added, so the next run starts from the same state.

**A known app bug is documented, not hidden.** `FEATLIST-003` is skipped with the root cause written in the spec: `POST` saves the favorite with a 201, but `GET /api/estate-favorite` returns a 500, so the dashboard shows zero favorites. The test comes back when the backend is fixed.

**No credentials in the repo.** Logins come from `.env` locally and GitHub Secrets in CI. `cypress.config.js` maps them to `Cypress.env()`, and the `userLogin` and `realtorLogin` commands read them from there.

**Every test has a unique ID.** IDs follow `AREA-NNN` or `AREA-ROLE-NNN`, for example `HOME-007` or `REG-USER-004`. A failure in the report points to exactly one test.

## Tech stack

| Tool | Purpose |
| --- | --- |
| Cypress 14 | UI and API test automation |
| JavaScript (CommonJS) | Test code |
| Node.js 22 | Runtime, locally and in CI |
| cypress-plugin-api | API requests with readable output in the runner |
| Faker | Unique users for registration tests |
| dotenv | Local test credentials |
| cypress-parallel | Parallel spec execution |
| Mochawesome | HTML reporting |
| GitHub Actions | CI/CD pipeline |

## Project structure

```text
cypress/
├── e2e/
│   ├── api/
│   │   └── listings/
│   └── ui/
│       ├── dashboard/
│       ├── featured-listings/
│       ├── home/
│       ├── login/
│       ├── property-listing/
│       └── register/
├── fixtures/
│   └── images/
└── support/
    ├── helpers/
    ├── page-objects/
    ├── commands.js
    └── e2e.js
```

## How to run

**Prerequisites:** Node.js 22 or higher, npm, and test accounts for a buyer and a realtor on the dev site.

Clone and install:

```bash
git clone https://github.com/Nara-Bayaraa/Real-Estate-Project.git
cd Real-Estate-Project
npm install
```

Add credentials:

```bash
cp .env.example .env
```

Fill in `USER_EMAIL`, `USER_PASSWORD`, `REALTOR_EMAIL` and `REALTOR_PASSWORD`. The `.env` file is git-ignored.

Run the tests:

```bash
npm run cy:open       # Cypress GUI
npm run cy:run        # all tests, headless
npm run cy:parallel   # all tests, 5 parallel threads
```

## Reports

```bash
npm run test:report   # run tests, merge JSON, build HTML
npx serve reports/html
```

The merged HTML report lands in `reports/html/`. In CI it is uploaded as the `mochawesome-html` artifact, even when tests fail.

## Continuous integration

Workflow: [`.github/workflows/parallel-test-build.yml`](./.github/workflows/parallel-test-build.yml)

Runs on every push to `main`, every pull request, and manually from the Actions tab. It restores the npm cache, installs with `npm ci`, runs all specs in parallel, then merges and uploads the HTML report.

The test step needs four repository secrets: `USER_EMAIL`, `USER_PASSWORD`, `REALTOR_EMAIL`, `REALTOR_PASSWORD`.

## Known issues

- `FEATLIST-003` is skipped because of the favorites API bug described above.
- The app throws uncaught JavaScript errors on some pages. Specs that visit those pages call `cy.errorHandler()` so app-side errors don't fail the test.
- Failed tests retry up to 2 times in `cypress run` to absorb dev-site slowness. No retries in `cypress open`.

## Roadmap

- Re-enable `FEATLIST-003` once the favorites API is fixed
- API tests for listing update, using the existing `updateListing` command
- Cross-browser runs in Firefox and Edge
- Accessibility checks on the search and registration pages

## Author

Nara Bayaraa, QA Automation Engineer based in Chicago, IL

- GitHub: https://github.com/Nara-Bayaraa
- LinkedIn: https://linkedin.com/in/Nara-Bayaraa
- Email: nara.byra@gmail.com

## License

[MIT](LICENSE)
