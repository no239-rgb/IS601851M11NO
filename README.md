# Project Setup

## I. Run or Test Locally
Requires:
* Python 3.12
* Docker Desktop 

### 1. Create & Activate Environment  

```bash
python3.12 -m venv venv    # Pin to v3.12
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate.bat  # Windows
```

### 2. Install Dependencies & Playwright Browsers
```bash
pip install -r requirements.txt
playwright install
```

### 3. Calculation-Only Tests (No Database Required)
```bash
pytest tests/unit/test_calculator.py 
```

### 4. PostgreSQL Test Setup & Running Full Test Suite Locally
Start the PostgreSQL container (`User: postgres` / `Password: postgres` / `Database: fastapi_db` on `localhost:5432`, matching `docker-compose.yml`):
```bash
docker compose up -d db  # Run PostgreSQL container in detached mode
docker compose ps        # List all running containers in current project
```

Run the PostgreSQL integration and end-to-end tests:
```bash
pytest tests/integration/
pytest tests/e2e/
```
Run all tests (Requires Database):
```bash
pytest 
```

### 5. Container Order
Start and initialize the db container before running the full stack to ensure correct initialization:
```bash
docker compose up -d db
docker compose stop db
docker compose up --build
```
Run the final command in a split terminal without `-d` if live log auditing is needed.


### 6. Run Application Locally 
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
``` 

## II. DockerHub & CI/CD 
* DockerHub URL: https://hub.docker.com/repository/docker/nosaomoregie/601_m11no
* Matching Docker Image Tag: `nosaomoregie/601_m11no:latest` and `nosaomoregie/601_m11no:<commit-sha>` where 40 character `<commit-sha>` can be found in latest `deploy` under `Actions` in `Run actions/checkout@v4` as the last line.
* Matching Workflow: `CI/CD` (`.github/workflows/test.yml` on branch `main`)

Example docker pull:
```bash
docker pull nosaomoregie/601_m11no:latest
```

