# EcoSmart Project 

EcoSmartProject is a modular application composed of two main parts:
- **Backend**: FastAPI-based service for ML predictions and API endpoints.
- **EcoSmartFrontend**: Vite + React frontend served via Nginx.

Both components are managed as Git submodules for clean separation of concerns.

---

## Project Structure

```text
ecosmartproject/
│
├── Backend/              # FastAPI backend (submodule)
│   ├── app/              # Application code
│   ├── requirements.txt  # Python dependencies
│   └── Dockerfile        # Backend container definition
│
├── EcoSmartFrontend/     # React frontend (submodule)
│   ├── src/              # Frontend source code
│   ├── package.json      # Node.js dependencies
│   └── Dockerfile        # Frontend container definition
│
├── docker-compose.yml    # Orchestration for backend + frontend
└── README_Docker.md      # Docker-specific instructions
```
---

## Getting Started

### 1. Clone the repository with submodules
```bash
git clone --recursive https://github.com/ismail01-jl/EcoSmartProject 
```
```bash
git clone --recursive https://github.com/ismail01-jl/Backend.git
```
If you already cloned without --recursive, run:
```bash
git submodule update --init --recursive
```
## Build and run with Docker Compose
```bash
docker-compose up --build
```
This will:
    ->Build the Backend (FastAPI + ML pipeline).
    ->Build the Frontend (React + Nginx).
    ->Start both containers and link them together.

### Development workflow
Backend: Work inside Backend/ and commit changes to its own repo.

Frontend: Work inside EcoSmartFrontend/ and commit changes to its own repo.

Parent repo(Orchestration Repository): Tracks submodule versions and Docker orchestration.

### Useful Commands
Update submodules to latest commits:
```bash 
git submodule update --remote --merge
```