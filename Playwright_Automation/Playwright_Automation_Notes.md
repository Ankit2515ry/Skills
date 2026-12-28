# Playwright Automation — Complete Production Guide & Notes

> **Reference Project:** `SauceDemoAutomation` (JavaScript / CommonJS)  
> **Scope:** Foundation, CLI Commands, `test` & `expect`, Locators & JS Data Handling, Production Architecture, Advanced Strategies, and Claude AI Integration.

---

## 1. Setup & All Essential Playwright CLI Commands

### 1.1 Installation & Scaffolding
| Command | Description |
| :--- | :--- |
| `npm init playwright@latest` | Scaffolds a new Playwright project (`tests/`, `playwright.config.js`, `package.json`, `.gitignore`) and installs browsers. |
| `npx playwright install` | Downloads/updates Chromium, Firefox, and WebKit browser binaries. |
| `npm install dotenv` | Installs `dotenv` to load environment variables from `.env`. |
| `ls -la tests` | Lists all files (including hidden ones) inside the `tests/` directory. |

### 1.2 Running & Filtering Tests
| Command | Description |
| :--- | :--- |
| `npx playwright test` | Runs all tests in **headless** mode (background, no UI). |
| `npx playwright test --headed` | Runs tests in **headed** mode (visible browser window). |
| `npx playwright test --ui` | Opens interactive **Playwright UI Mode** (watch mode, time-travel trace viewer). |
| `npx playwright test --debug` | Opens **Playwright Inspector** to step through code line-by-line. |
| `npx playwright test tests/login.spec.js` | Runs a single specific test file. |
| `npx playwright test --project=chromium` | Runs tests only on Chromium. |
| `npx playwright test --grep "@smoke"` | Runs only tests tagged with `@smoke`. |
| `npx playwright test --grep-invert "@slow"` | Runs all tests **except** those tagged `@slow`. |
| `npx playwright test --workers=4` | Overrides parallel worker count (`--workers=1` forces serial execution). |
| `npx playwright test --retries=2` | Retries failing tests up to 2 times. |
| `npx playwright test --last-failed` | Re-runs only tests that failed in the previous run. |
| `npx playwright test --shard=1/3` | Splits test suite across CI machines (runs shard 1 of 3). |
| `npx playwright test --list` | Lists all discovered tests without running them. |

### 1.3 Reports, Traces & Codegen
| Command | Description |
| :--- | :--- |
| `npx playwright show-report` | Opens the last generated HTML report (`playwright-report/`) in your browser. |
| `npx playwright show-trace trace.zip` | Opens a saved trace file in the Trace Viewer. |
| `npx playwright codegen https://www.saucedemo.com` | Launches a browser and records your interactions as Playwright code. |

---

## 2. Deep Dive: `test` and `expect`

Every spec file imports `test` and `expect` from `@playwright/test`. Adding `// @ts-check` at line 1 enables VS Code type-checking in plain JavaScript.

```javascript
// @ts-check
const { test, expect } = require('@playwright/test');
```

### 2.1 `test` Blocks, Hooks & Modifiers
* **Basic Test with Tag:**
  ```javascript
  test('User can login with valid credentials @smoke', async ({ page }) => {
    // { page } is a built-in Playwright fixture providing an isolated browser tab
  });
  ```
* **Lifecycle Hooks:**
  * `test.beforeEach(async ({ page }) => { ... })` — Runs **before every** test in the file (ideal for initializing Page Objects and navigating to the start page).
  * `test.afterEach(async ({ page }) => { ... })` — Runs after every test (cleanup).
  * `test.beforeAll(async () => { ... })` / `test.afterAll(async () => { ... })` — Runs once per worker before/after all tests in the file.
* **Grouping & Control:**
  * `test.describe('Cart Flow', () => { ... })` — Groups related tests together.
  * `test.only(...)` — Runs *only* this test locally (blocked in CI if `forbidOnly: !!process.env.CI` is set).
  * `test.skip(...)` — Skips a test.
  * `test.fixme(...)` — Marks a known broken test to skip until fixed.

### 2.2 `expect` Assertions: Web-First (Auto-Retrying) vs. Generic (Instant)
**Web-First Assertions** automatically wait and retry until the condition is satisfied or the timeout expires. **Generic JS Assertions** evaluate immediately.

| Category | Assertion | What It Verifies |
| :--- | :--- | :--- |
| **Page (Auto-retry)** | `await expect(page).toHaveURL(/inventory\.html/)` | Current URL matches string or regex. |
| **Page (Auto-retry)** | `await expect(page).toHaveTitle('Swag Labs')` | Browser tab title. |
| **Locator (Auto-retry)** | `await expect(loc).toBeVisible()` | Element is attached to DOM and visible. |
| **Locator (Auto-retry)** | `await expect(loc).toHaveText('Products')` | Exact text match (normalizes whitespace). |
| **Locator (Auto-retry)** | `await expect(loc).toContainText('Thank you')` | Partial substring match. |
| **Locator (Auto-retry)** | `await expect(loc).toHaveCount(2)` | Exact number of matching DOM elements. |
| **Locator (Auto-retry)** | `await expect(loc).toHaveAttribute('disabled')` | HTML attribute exists or matches value. |
| **Locator (Auto-retry)** | `await expect(loc).toHaveClass(/selected/)` | CSS class match. |
| **Negation** | `await expect(loc).not.toBeVisible()` | Reverses any assertion. |
| **Generic (Instant)** | `expect(count).toBe(2)` | Strict primitive equality (`===`). |
| **Generic (Instant)** | `expect(names).toEqual(['Item A', 'Item B'])` | Deep equality for Arrays and Objects. |
| **Generic (Instant)** | `expect(total).toBeCloseTo(sub + tax, 2)` | Floating-point comparison up to 2 decimal places (avoids JS `3.19999999` bugs). |

---

## 3. Locators, Filtering & JavaScript Data Extraction

### 3.1 Locator Priority Order
Always prefer user-facing locators over CSS/XPath because they are resilient to UI refactors:

1. **`page.getByRole('button', { name: 'Login' })`** — Highest priority. Matches ARIA roles (`button`, `textbox`, `link`, `heading`, `checkbox`). Automatically detects `<input type="submit">` as a `button`.
2. **`page.getByPlaceholder('Username')`** — Matches input `placeholder` attribute.
3. **`page.getByLabel('Password')`** — Matches form controls associated with a `<label>`.
4. **`page.getByText('Products')`** — Matches visible text content.
5. **`page.getByTestId('checkout')`** — Matches `data-testid` (or custom attribute set in config).
6. **`page.locator('...')`** — Fallback for CSS selectors (`.title`, `#login-button`, `[data-test="inventory-item"]`) or XPath.

### 3.2 Handling Dynamic Cards with `.filter()` and Chaining
When multiple cards share the same class/attribute (e.g., `[data-test="inventory-item"]`) and each contains its own "Add to cart" or "Remove" button, **narrow the parent container first using `.filter()`, then chain the child locator**:

```javascript
// 1. Locate all product cards
this.inventoryItems = page.locator('[data-test="inventory-item"]');

// 2. Filter down to the specific card containing the product name
getProductCard(productName) {
  return this.inventoryItems.filter({ hasText: productName });
}

// 3. Chain inside that specific card to click its button
async addProductToCart(productName) {
  const card = this.getProductCard(productName);
  await card.getByRole('button', { name: 'Add to cart' }).click();
}
```

Other useful narrowing methods:
* `.filter({ has: page.getByRole('button', { name: 'Remove' }) })` — Filters cards containing a specific child element.
* `.first()`, `.last()`, `.nth(0)` — Selects a specific element from a list.

### 3.3 Extracting & Transforming Data in JavaScript
| Goal | Playwright + JS Code |
| :--- | :--- |
| **Get single element text** | `const text = await this.subtotal.textContent();` |
| **Get all matching texts (Array)** | `const names = await this.itemNames.allTextContents();` |
| **Zero-state safe DOM check** | `if ((await this.cartBadge.count()) === 0) return 0;` |
| **Select dropdown option** | `await this.sortDropdown.selectOption('lohi');` |
| **Parse string to integer** | `return parseInt(await this.cartBadge.textContent(), 10);` |
| **Clean currency & parse float** | `parseFloat(text.replace('Item total: $', ''))` |
| **Convert price strings (`$29.99` → `29.99`)** | `priceTexts.map(p => parseFloat(p.replace('$', '')))` |
| **Verify array is sorted ascending** | `const sorted = [...prices].sort((a, b) => a - b); expect(prices).toEqual(sorted);` |

> **Tip:** Always use the spread operator `[...prices]` before `.sort()` so you don't mutate the original `prices` array in place.

---

## 4. Production Framework Architecture

### 4.1 Folder Structure
```text
SauceDemoAutomation/
├── data/
│   ├── users.js              # User credentials (standard_user, locked_out_user)
│   └── constants.js          # URLs, expected texts, sort keys, checkout details
├── pages/
│   ├── loginPage.js          # Page Object: login locators + open(), login()
│   ├── inventoryPage.js      # Page Object: cards, sortBy(), getAllProductPrices()
│   └── cartPage.js           # Page Object: cart items, checkout, totals
├── tests/
│   ├── login.spec.js         # Clean test flows & assertions (no raw locators)
│   ├── inventory.spec.js
│   └── cart.spec.js
├── fixtures/                 # Custom Playwright fixtures (test.extend)
├── utils/                    # Reusable helper functions
├── .env                      # Secrets & BASE_URL (NEVER committed to Git)
├── .gitignore                # Ignores node_modules/, .env, reports, results
├── playwright.config.js      # Central configuration (workers, retries, artifacts)
├── package.json              # Dependencies & npm scripts
└── CLAUDE.md                 # Project memory & rules for Claude AI
```

### 4.2 Managing Secrets Safely (`.env` + `.gitignore`)
1. **`.env`** (stores environment URLs and credentials locally):
   ```env
   BASE_URL=https://www.saucedemo.com
   ```
2. **`.gitignore`** (prevents leaking secrets or committing generated artifacts):
   ```text
   node_modules/
   test-results/
   playwright-report/
   .env
   ```
3. **Load `.env`** at the top of `playwright.config.js`:
   ```javascript
   require('dotenv').config();
   ```
4. **Access anywhere** via `process.env.BASE_URL`.

### 4.3 `playwright.config.js` Production Configuration
```javascript
const { defineConfig, devices } = require('@playwright/test');
require('dotenv').config();

module.exports = defineConfig({
  testDir: './tests',
  fullyParallel: true,                         // Run tests in parallel across workers
  forbidOnly: !!process.env.CI,                // Fail CI if test.only is accidentally left in
  retries: process.env.CI ? 2 : 0,             // Fail fast locally (0), retry in CI (2)
  workers: process.env.CI ? 1 : undefined,     // undefined = auto-detect local CPU cores
  reporter: 'html',                            // Generates interactive HTML report

  use: {
    baseURL: process.env.BASE_URL,             // Enables await page.goto('/')
    trace: 'on-first-retry',                   // Records step-by-step trace on retry
    screenshot: 'only-on-failure',             // Captures PNG only when a test fails
    video: 'retain-on-failure',                // Keeps video only for failed tests
  },

  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    // Add Firefox & WebKit here for cross-browser CI runs
  ],
});
```

### 4.4 Page Object Model (POM) Pattern
* **Separation of Concerns:** `tests/*.spec.js` defines **what** is tested (steps + `expect`). `pages/*.js` defines **how** to interact with the UI (locators + methods).
* **Constructor Pattern:** Pass `page` into each Page Object (`new LoginPage(page)`) so every page class shares the same browser tab.
* **CommonJS Exports:**
  * Export: `module.exports = { LoginPage };`
  * Import: `const { LoginPage } = require('../pages/loginPage');`

---

## 5. Advanced Production Strategies

### 5.1 Custom Playwright Fixtures (`fixtures/baseFixtures.js`)
Eliminate repetitive `new LoginPage(page)` and `test.beforeEach` boilerplate by extending Playwright's `test`:

```javascript
const base = require('@playwright/test');
const { LoginPage } = require('../pages/loginPage');
const { InventoryPage } = require('../pages/inventoryPage');

exports.test = base.test.extend({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  inventoryPage: async ({ page }, use) => {
    await use(new InventoryPage(page));
  },
});
exports.expect = base.expect;
```

### 5.2 Authentication State Reuse (`storageState`)
Avoid logging in through the UI before every test by logging in once in a setup project and saving cookies/localStorage:
```javascript
// In auth.setup.js
await page.context().storageState({ path: 'playwright/.auth/user.json' });

// In playwright.config.js (inside project.use)
storageState: 'playwright/.auth/user.json',
```

### 5.3 Data-Driven Testing (DDT)
Generate multiple test cases dynamically from an array of test data:
```javascript
const invalidUsers = [
  { name: 'locked out user', user: 'locked_out_user', pass: 'secret_sauce', error: 'locked out' },
  { name: 'wrong password', user: 'standard_user', pass: 'wrong_pass', error: 'do not match' },
];

for (const data of invalidUsers) {
  test(`Login fails for ${data.name}`, async ({ page }) => {
    // Perform login with data.user and data.pass, assert data.error
  });
}
```

### 5.4 Custom `package.json` Scripts
```json
"scripts": {
  "test": "playwright test",
  "test:smoke": "playwright test --grep @smoke --project=chromium",
  "test:headed": "playwright test --headed --project=chromium",
  "report": "playwright show-report"
}
```

### 5.5 GitHub Actions CI/CD (`.github/workflows/playwright.yml`)
```yaml
name: Playwright Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npx playwright test --project=chromium
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
      - uses: actions/upload-artifact@v4
        if: ${{ !cancelled() }}
        with:
          name: playwright-report
          path: playwright-report/
```

---

## 6. Integrating Claude AI into Your Playwright Workflow

### 6.1 Connect Claude to a Live Browser
Allow Claude to inspect the live DOM instead of guessing selectors:
* **Playwright MCP Server:**
  ```bash
  claude mcp add playwright -- npx @playwright/mcp@latest
  ```
* **Playwright CLI Skills:**
  ```bash
  playwright-cli install --skills
  ```

### 6.2 `CLAUDE.md` (Project Memory in Repo Root)
Place a `CLAUDE.md` file in your repo root so Claude automatically follows your framework rules every session:

```markdown
# SauceDemoAutomation — Playwright Rules

## Stack & Commands
- Framework: Playwright (JavaScript, CommonJS `require`/`module.exports`)
- Run single spec: `npx playwright test tests/<file>.spec.js --project=chromium`
- Run smoke suite: `npx playwright test --grep "@smoke" --project=chromium`

## Architecture & Coding Rules
- Strictly follow Page Object Model: locators/actions in `pages/`, assertions/flows in `tests/`.
- Never hardcode URLs, credentials, or test strings; read from `.env`, `data/users.js`, and `data/constants.js`.
- Locator priority: `getByRole` > `getByPlaceholder` > `getByLabel` > `data-test` CSS selectors. Never use XPath.
- For dynamic product/cart cards, always narrow with `.filter({ hasText })` before chaining child locators.
- Never use `page.waitForTimeout()`. Always use web-first auto-retrying `expect()` assertions.
- Fix root causes on failure—never mask flakiness by increasing timeouts.
```

### 6.3 Custom QA Skills (`.claude/skills/`) & Best Practices
* **`write-e2e-test/SKILL.md`:** Instruct Claude to read an existing spec (`tests/cart.spec.js`), match your POM style, generate 5–8 scenarios (happy, negative, edge cases), run `npx playwright test`, and self-heal any selector issues until green.
* **`triage-failure/SKILL.md`:** Feed Claude a failed log or trace to classify the root cause (**locator**, **timing**, **test data**, or **environment**) and propose a single targeted fix.
* **Human Review Checklist:** Before committing AI-generated tests, verify: (1) no redundant assertions, (2) no shared state between tests, and (3) every test asserts a real state change.