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
- Runtime(s): Node JS and Python 3.12
- Package manager(s): npm, npx
- Database(s): PostgreSQL, Postgis, (SQLite for development only)
- Tooling: Docker, Docker Compose

## Run locally
**Mac (Homebrew)**
```bash
# Follow the Docker setup instructions for MacOS at
# https://docs.docker.com/desktop/setup/install/mac-install/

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

## Wiki editing workflow
- Wiki updates will happen in the github UI

