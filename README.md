# Here are your Instructions

# Run instructions

Prerequisites:

- Use Node.js 18.x (recommended). If you have nvm or nvm-windows:
  - nvm install 18
  - nvm use 18

Frontend (React / CRA + craco):

- cd frontend
- Remove old modules and lockfile:
  - rm -rf node_modules
  - rm yarn.lock || true
- Install deps (yarn is recommended here because packageManager points to yarn v1):
  - yarn install
- Start dev server:
  - yarn start
- Build:
  - yarn build

If you see errors about missing ajv or ajv-keywords during build, ensure you used Node 18 and run `yarn install` again.

Backend (FastAPI):

- Create a Python venv (Python 3.10+)
  - python -m venv .venv
  - .venv\Scripts\activate (Windows) or source .venv/bin/activate (mac/linux)
- Install requirements:
  - pip install -r backend/requirements.txt
- Start server:
  - uvicorn backend.server:app --reload --port 8000

Notes:

- Frontend expects BACKEND URL in frontend/.env (REACT_APP_BACKEND_URL). Default in repo points to preview URL.
- If you need to reproduce the original build error, use Node 22; to avoid it use Node 18.
