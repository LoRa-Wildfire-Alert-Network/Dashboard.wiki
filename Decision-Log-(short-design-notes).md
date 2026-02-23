_Owner: Derek Knowlton | Last updated: 2026-01-11 | Status: Draft_

# Decision Log (short design notes)

> Small entries with: the question, options, the choice, and why (date + owner). Prevents re-hashing old debates and shows your reasoning to graders.

## Decision entries
Use short entries so decisions are easy to audit and do not require re-hashing.

### Template
- **Date:** YYYY-MM-DD
    - **Owner:** @name
    - **Question:** TBD
    - **Options considered:** A) TBD, B) TBD, C) TBD
    - **Decision:** TBD
    - **Why:** TBD
    - **Consequences:** TBD

### Entries
- **Date:** 2026-02-09
    - **Owner:** Derek Greene
    - **Question:** How will we keep code correctly formatted per the language's style guide?
    - **Options considered:** A) Plugins and Packages, B) Manual code review, C) CI Rules
    - **Decision:** A combination of A and C
    - **Why:** Users will lint using plugins and packages, linting will be enforced by CI rules
    - **Consequences:** Differences in what the plugins and packages expect could be different than what the CI rules expect
    - **Pull Request:** https://github.com/LoRa-Wildfire-Alert-Network/Dashboard/pull/27

- **Date:** 2026-01-11
    - **Owner:** Derek Knowlton
    - **Question:** How will we keep code correctly formatted per the language's style guide?
    - **Options considered:** A) Plugins and packages for the language, B) Manual code review, C) CI rules
    - **Decision:** Plugins and packages for the language
    - **Why:** Simplest balance between setup complexity and hands-on work
    - **Consequences:** Slight variations between individuals' installations are possible

- **Date:** 2026-01-11
    - **Owner:** Derek Knowlton
    - **Question:** How will we structure docs (wiki vs repo docs)?
    - **Options considered:** A) Wiki only, B) Repo `/docs` only, C) Hybrid
    - **Decision:** Wiki only
    - **Why:** Keep everything centralized and separate from development repo to minimize congestion of commits.
    - **Consequences:** Less accessible to developers than option B or C

