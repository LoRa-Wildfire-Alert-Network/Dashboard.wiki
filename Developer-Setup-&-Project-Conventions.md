_Owner: Derek Knowlton | Last updated: 2026-01-29 | Status: Alpha Release_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Install Prerequisites
2. Clone the repo
```bash
git clone https://github.com/LoRa-Wildfire-Alert-Network/Dashboard.git
```
3. Navigate to Dashboard/
```bash
cd Dashboard
```
4. Run Docker
```bash
docker compose up
```
5. Open web browser and navigate to http://localhost:8001

## Prerequisites
**All installations are handled via Docker**
- Runtime(s): Node JS and Python 3.(x) (Fill in later)
- Package manager(s): npm, npx
- Database(s): PostgreSQL, Postgis
- Tooling: Docker

## Run locally
**Mac (Homebrew)**
```bash
brew install --cask docker

##########################
# Navigate to the directory you wish to clone the repository into
##########################

git clone https://github.com/LoRa-Wildfire-Alert-Network/Dashboard.git
cd Dashboard
docker compose up
```

**Debian-based Linux**
```bash
# Follow the Docker setup instructions for the `apt` package manager at
# https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

##########################
# Navigate to the directory you wish to clone the repository into
##########################

git clone https://github.com/LoRa-Wildfire-Alert-Network/Dashboard.git
cd Dashboard
docker compose up
```

## Repo layout (conventions)
- `/src`: TBD
- `/docs`: TBD
- `/scripts`: TBD
- `/infra`: TBD

## Wiki editing workflow (optional but recommended)
- Decide whether edits happen in GitHub UI or via a local git workflow.
- If using git locally, clone the wiki repo and push changes to the default branch to publish.

