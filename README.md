# Invoice Generator

A full-stack invoice generator project with a Node/Express backend and a React frontend.

## Project structure

- `backend/` — Express API and authentication logic
- `frontend/my-app/` — Create React App frontend

## Run locally

1. Start the backend:
   ```powershell
   cd d:\invoice-generator\backend
   npm install
   node server.js
   ```

2. Start the frontend:
   ```powershell
   cd d:\invoice-generator\frontend\my-app
   npm install
   npm start
   ```

## Recommended Git setup

1. Create or update `.gitignore` to ignore dependencies.
2. Add, commit, and push:
   ```powershell
   cd d:\invoice-generator
   git add .
   git commit -m "Add README and project setup"
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git branch -M main
   git push -u origin main
   ```

> Replace `https://github.com/<your-username>/<your-repo>.git` with your own repository URL.

## Notes

- If `node_modules/` was accidentally tracked, remove it before pushing:
  ```powershell
  git rm -r --cached node_modules
  git rm -r --cached frontend/my-app/node_modules
  git add .gitignore
  git commit -m "Ignore node_modules"
  git push
  ```
