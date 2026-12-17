Landing Webpage for Kramenka Industries

# Cloud Computing Assignment — Manual CI/CD with GitHub Actions & Vercel

This project is a static landing page (`index.html`, `style.css`, `script.js`) deployed to **Vercel** using a **manually written Continuous Integration & Deployment (CI/CD) pipeline** powered by **GitHub Actions**—without relying on AI-generated workflows or paid Vercel team seats.

---

## How Our CI/CD Works (In Plain English)

1. **Normally (without CI):** Every time someone updates the website, someone has to manually upload or redeploy the files and hope nothing was broken.
2. **With our manual CI/CD pipeline:**
   * When anyone pushes code or opens a Pull Request on GitHub, an automated runner (**GitHub Actions**) wakes up.
   * **Step 1 — Check (CI):** It verifies that our core website files exist (`index.html`, `style.css`, `script.js`) and checks the code for basic syntax errors. If anything is broken, the pipeline stops so bad code never goes live.
   * **Step 2 — Deploy (CD):** Once changes are merged/pushed to `main` and pass all checks, GitHub Actions uses the **Vercel CLI** and saved repository secrets to publish the updated website to Vercel automatically.

---

## Project Structure

```text
Cloud-computing-assignment/
├── .github/
│   └── workflows/
│       └── deploy.yml      # Manual GitHub Actions CI/CD workflow
├── index.html              # Main landing page structure
├── style.css               # Page styling
├── script.js               # Interactive JavaScript behavior
├── run.bat                 # Local Windows quick-launch helper
├── vercel.json             # Optional Vercel config (disables duplicate auto-deploys)
└── README.md               # Project & team CI/CD documentation
```

---

## Team Division (8 Members) & Step-by-Step Guide

> **Note for shared laptops:** If two or more members share one computer, switch Git author details before committing your part so each member's contribution appears clearly in the commit history:
> ```bash
> git config user.name "Your Name"
> git config user.email "your-email@example.com"
> ```

---

### Member 1 — Vercel Project Linking & IDs Setup
* **Goal:** Connect the local project folder to the team lead's personal Vercel account via CLI so we can deploy without paid team seats.
* **How to do it:**
  1. Open a terminal inside the `Cloud-computing-assignment` folder.
  2. Run `npx vercel` and log in to the Vercel account hosting the project.
  3. Follow the terminal prompts to create/link the project. This generates `.vercel/project.json`.
  4. Open `.vercel/project.json` and copy `orgId` and `projectId`.
  5. Add `.vercel` to `.gitignore` so local CLI metadata is not pushed to GitHub.
* **How to explain your part:** *"I linked our project folder to Vercel from the command line and retrieved the project and organization IDs needed for automated deployment."*

---

### Member 2 — Security Token & GitHub Secrets Configuration
* **Goal:** Store sensitive Vercel credentials securely in GitHub so the CI runner can deploy without exposing passwords or tokens in our code.
* **How to do it:**
  1. Generate a Vercel token in the terminal using `npx vercel tokens add github-ci` (or from Vercel Account Settings > Tokens).
  2. In the GitHub repository, go to **Settings > Secrets and variables > Actions**.
  3. Click **New repository secret** and add three secrets:
     * `VERCEL_TOKEN` (the generated token)
     * `VERCEL_ORG_ID` (from `.vercel/project.json`)
     * `VERCEL_PROJECT_ID` (from `.vercel/project.json`)
* **How to explain your part:** *"I configured the secret keys in GitHub Actions so our automated workflow can authenticate with Vercel safely without hardcoding tokens in the repository."*

---

### Member 3 — Workflow Triggers & Deployment Control (`deploy.yml` & `vercel.json`)
* **Goal:** Define *when* the CI pipeline runs and prevent duplicate unverified deployments.
* **How to do it:**
  1. Create `.github/workflows/deploy.yml` and configure the `on:` triggers for `pull_request` (to `main`) and `push` (to `main`).
  2. Create `vercel.json` at the root of the repo to disable Vercel's built-in Git auto-deploy so only our CI workflow controls deployments:
     ```json
     {
       "$schema": "https://openapi.vercel.sh/vercel.json",
       "git": {
         "deploymentEnabled": false
       }
     }
     ```
* **How to explain your part:** *"I set up the workflow triggers so pull requests are checked automatically while only approved changes on `main` trigger a live deployment."*

---

### Member 4 — Automated Quality Check Job (`check` step)
* **Goal:** Act as a safety gate that catches missing files or syntax mistakes before anything goes live.
* **How to do it:**
  1. In `.github/workflows/deploy.yml`, write the `check` job to:
     * Check out the repo (`actions/checkout@v4`).
     * Verify `index.html`, `style.css`, and `script.js` exist (`test -f ...`).
     * Run syntax validation (`npx --yes html-validate index.html` and `node --check script.js`).
  2. Test the check step by intentionally making a small syntax error on a test branch and confirming GitHub Actions blocks it.
* **How to explain your part:** *"I wrote the validation step that verifies required files exist and checks HTML and JavaScript syntax so broken code cannot be deployed."*

---

### Member 5 — Automated Vercel Deployment Job (`deploy` step)
* **Goal:** Configure the workflow job that deploys the static site to Vercel after checks pass.
* **How to do it:**
  1. In `.github/workflows/deploy.yml`, write the `deploy` job with `needs: check` so it only runs after validation succeeds.
  2. Restrict it to `main` pushes (`if: github.event_name == 'push' && github.ref == 'refs/heads/main'`).
  3. Add steps to install the Vercel CLI (`npm install --global vercel@latest`) and deploy (`vercel deploy --prod --token=${{ secrets.VERCEL_TOKEN }}`).
* **How to explain your part:** *"I configured the deployment job that installs the Vercel CLI and publishes our validated files to production automatically."*

---

### Member 6 — Website Content & Styling (`index.html` & `style.css`)
* **Goal:** Maintain the landing page markup and visual design and push real updates through the CI pipeline.
* **How to do it:**
  1. Create a feature branch (`git checkout -b feat/landing-ui`).
  2. Update or refine the landing page sections in `index.html` and layout/colors in `style.css`.
  3. Commit and push the branch, open a Pull Request into `main`, and verify the `check` job turns green.
* **How to explain your part:** *"I built and updated the landing page structure and styling and pushed changes through Pull Requests to test the CI workflow."*

---

### Member 7 — Interactive Scripts, Testing & CI Logs Debugging (`script.js`)
* **Goal:** Maintain client-side JavaScript functionality, run test pushes, and inspect GitHub Actions logs to fix errors.
* **How to do it:**
  1. Update interactive features in `script.js` on a branch (`git checkout -b feat/scripts`).
  2. Open the **Actions** tab on GitHub whenever a workflow runs, inspect step-by-step build/check logs, and help troubleshoot any failed runs.
* **How to explain your part:** *"I worked on `script.js` and monitored the GitHub Actions execution logs to test our pipeline and debug any errors during runs."*

---

### Member 8 — Documentation & Live Demo Coordination (`README.md` & `run.bat`)
* **Goal:** Keep project documentation clear for both teammates and the lecturer, and coordinate the live demonstration.
* **How to do it:**
  1. Maintain `README.md` with clear setup steps, file structure, and role responsibilities.
  2. Verify `run.bat` works locally for quick offline previews.
  3. Prepare the live demo flow for the lecturer (showing a code edit -> Pull Request check -> merge to `main` -> automatic Vercel live update).
* **How to explain your part:** *"I documented the entire manual CI/CD architecture and setup in `README.md` and organized our end-to-end live demonstration."*

---

## Complete Workflow File (`.github/workflows/deploy.yml`)

```yaml
name: Static Site CI / CD

on:
  pull_request:
    branches:
      - main
  push:
    branches:
      - main

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Verify required files exist
        run: |
          test -f index.html
          test -f style.css
          test -f script.js

      - name: Validate HTML and JavaScript syntax
        run: |
          npx --yes html-validate index.html
          node --check script.js

  deploy:
    needs: check
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    env:
      VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
      VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Install Vercel CLI
        run: npm install --global vercel@latest

      - name: Deploy to Vercel
        run: vercel deploy --prod --token=${{ secrets.VERCEL_TOKEN }}
```
