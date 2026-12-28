# Sauce Demo Login Automation (Playwright)

Automated login tests for [Sauce Demo](https://www.saucedemo.com/), built with Playwright Test for **Shramii QA Assignment — Task 6 (Optional)**.

## Test Cases Covered

| # | Test Case | Expected Result |
|---|-----------|-----------------|
| 1 | `standard_user` logs in with `secret_sauce` | Redirects to `/inventory.html`, shows the **Products** page title, and displays the 6 product cards. |
| 2 | `locked_out_user` tries to log in with `secret_sauce` | Stays on the login page and shows the exact error: `Epic sadface: Sorry, this user has been locked out.` |
| 3 | `standard_user` tries to log in with `wrong_password` | Stays on the login page and shows the exact error: `Epic sadface: Username and password do not match any user in this service` |

## Prerequisites

- **Node.js** v18 or higher (`node -v`)
- **npm** v9 or higher (`npm -v`)
- Internet access to reach `https://www.saucedemo.com`

## Setup

```bash
git clone https://github.com/Sachinshekhar82/saucedemo-login-tests.git
cd saucedemo-login-tests
npm install
npx playwright install chromium
```

## How to Run

Run all 3 tests headless (default, using Playwright's bundled Chromium):

```bash
npm test
```

If Google Chrome is already installed and you prefer to run with it instead of downloading Chromium:

```powershell
# PowerShell
$env:PW_CHANNEL="chrome"; npm test
```

```bash
# macOS / Linux
PW_CHANNEL=chrome npm test
```

Run with a visible browser window:

```bash
npm run test:headed
```

Open the HTML test report after a run:

```bash
npm run report
```

## Project Structure

```text
saucedemo-login-tests/
├── tests/
│   └── login.spec.js        # 3 login test cases
├── playwright.config.js     # Playwright configuration (baseURL, Chromium, retries, reports)
├── package.json             # Dependencies and npm scripts
├── .gitignore               # Ignores node_modules and test artifacts
└── README.md                # Setup and run instructions
```

## Notes

- Uses Sauce Demo's built-in public test credentials shown on its login page.
- Each test starts from a fresh browser context on `/` so results are repeatable and independent.
- Assertions use `data-test` selectors (`username`, `password`, `login-button`, `error`, `title`) to stay stable and readable.
