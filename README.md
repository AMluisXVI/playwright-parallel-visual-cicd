<div align="center">

<img src=".github/readme/header.svg" width="100%" alt="Playwright Parallel Execution, Visual Checks &amp; CI/CD"/>

[![Playwright Tests](https://github.com/AMluisXVI/playwright-parallel-visual-cicd/actions/workflows/playwright.yml/badge.svg)](https://github.com/AMluisXVI/playwright-parallel-visual-cicd/actions/workflows/playwright.yml) ![Playwright](https://img.shields.io/badge/Playwright-000000?style=flat-square&logo=playwright&logoColor=2EAD33) ![TypeScript](https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript&logoColor=3178C6) ![Visual regression](https://img.shields.io/badge/Visual_regression-toHaveScreenshot-bd93f9?style=flat-square&labelColor=000000) ![Workers](https://img.shields.io/badge/Parallel-4_workers-ffb86c?style=flat-square&labelColor=000000)

</div>

Playwright test suite that demonstrates three labs from the Coursera **"Automated Software Testing"** track:

1. **Authentication flows** — a small static app (login + welcome) built as a deterministic test target.
2. **Parallel execution & visual regression** — `workers: 4` + `toHaveScreenshot()` baselines.
3. **CI/CD with GitHub Actions** — every push to `main` and every pull request runs the full suite and uploads the HTML report as a build artifact.

<a id="test-cases"></a>
<img src=".github/readme/s01.svg" width="100%" alt="Test cases"/>


| Spec | Test | What it checks |
|---|---|---|
| `login.spec.ts` | valid credentials | Shows the success message and matches the login visual baseline |
| `login.spec.ts` | wrong password | Shows the "invalid credentials" error |
| `login.spec.ts` | empty fields | Asks the user to fill in both fields |
| `welcome.spec.ts` | page after login | Welcome page loads and matches its visual baseline |
| `welcome.spec.ts` | signed-in user | Shows the username that logged in |
| `welcome.spec.ts` | logout | Returns to the login page |

Locators use user-facing roles and labels (`getByRole`, `getByLabel`, `getByText`), so the tests read like the steps a person would follow.

### Visual baselines

| Login | Welcome |
|---|---|
| ![Login baseline](tests/login.spec.ts-snapshots/login-baseline-linux.png) | ![Welcome baseline](tests/welcome.spec.ts-snapshots/welcome-baseline-linux.png) |

<a id="project-structure"></a>
<img src=".github/readme/s02.svg" width="100%" alt="Project structure"/>


```
├── app/
│   ├── login.html          # Login page (user: admin, password: 1234)
│   └── welcome.html        # Welcome page shown after login
├── tests/
│   ├── helpers.ts          # Shared login helper
│   ├── login.spec.ts       # 3 tests (valid, wrong password, empty fields)
│   ├── welcome.spec.ts     # 3 tests (loads, username, logout)
│   └── *-snapshots/        # Visual baselines (Linux/CI)
├── server.js               # Local static server (Node built-in http, no deps)
├── playwright.config.ts    # workers: 4, fullyParallel, webServer auto-start
└── .github/workflows/playwright.yml
```

<a id="run-locally"></a>
<img src=".github/readme/s03.svg" width="100%" alt="Run locally"/>


```bash
npm ci
npx playwright test          # full suite (starts the app automatically)
npx playwright show-report   # open the latest HTML report
```

<a id="cicd"></a>
<img src=".github/readme/s04.svg" width="100%" alt="CI/CD"/>


The workflow `.github/workflows/playwright.yml` runs on:

- `push` to `main`
- `pull_request` targeting `main`

It runs on `ubuntu-latest` with Node 22, installs dependencies and browsers (`--with-deps` for system fonts), executes the suite, and uploads `playwright-report/` as an artifact so the HTML report is always available from the Actions run page.

> **Note on visual baselines:** screenshots are platform-specific. Baselines are generated and committed from the Ubuntu CI runner so the suite is deterministic in CI. Running the visual tests on a different OS (e.g. Fedora) can produce small pixel diffs from font rendering; the Docker image from the course lab solves that by giving every environment the same OS — a future exercise.

<br>

<div align="center">

<a href="https://github.com/AMluisXVI"><img src="https://img.shields.io/badge/MORE_PROJECTS-000000?style=flat-square&logo=github&logoColor=e6edf3"/></a>
<a href="https://amluisxvi.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=flat-square&logo=googlechrome&logoColor=ffb86c"/></a>
<a href="https://www.linkedin.com/in/amluis16/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=flat-square&logo=linkedin&logoColor=58a6ff"/></a>

<br><br>
<img src=".github/readme/footer.svg" width="100%"/>

</div>
