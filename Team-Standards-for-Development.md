_Owner: Derek Knowlton | Last updated: 2026-01-11 | Status: Draft_

# Team Standards for Development

- A concise summary of the most important working rules for your team, especially as they apply to development. Should cover:
  - Team Communication Standards – Concise summary of 461 policy. Update if necessary.
  - Coding Standards – language/style guides, linting, formatting, comments, etc.
  - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
  - Branching & Release – git flow, versioning, tagging, release checklist.
  - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
  - CI/CD – policy and pipeline overview, who builds what and when, what runs where.

## Team Communication Standards (461 policy summary)
- Primary channel: Microsoft Teams
- Response expectations: 24 Hours
- Meeting cadence: Weekly, Sunday Evenings
- Decision capture: [Decision Log (short design notes)](<Decision Log (short design notes)>)

## Coding Standards
- Languages & style guides: 
    - Frontend: React with Typescript and TailwindCSS
    - Backend: Python with FastAPI
- Formatting:
    - Frontend: Prettier with ESLint
    - Backend: Flake8
- Linting:
    - Frontend: ESLint
    - Backend: Flake8
- Commenting & documentation: Code should be self-explanatory when able. Comments to explain logic decisions or help users parse unclear code.

## Testing Plan & How to Run Tests
### What we test
- Unit tests: TBD
- Integration tests: TBD
- Manual checks / smoke tests: TBD

### Test data
- Seed data strategy: TBD
- Fixtures strategy: TBD
- Sensitive data policy: TBD

### How to run tests
```bash
# unit
TBD

# integration
TBD

# full suite
TBD
```

## Branching & Release
- Branch model: Trunk-based development
- Branch naming: Task/feature name
- Versioning/tagging: TBD
- Release checklist:
  - [ ] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: Yes
- Required approvals: One
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: At discretion (none required)

## CI/CD
- Pipeline triggers: Pull Request + Every push after
- Stages: build → lint → test → package → deploy (if any)
- Environments: dev/staging/prod (if any)
- Ownership: Derek Greene

