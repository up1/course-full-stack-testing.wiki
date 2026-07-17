# Workshop with [Playwright](https://playwright.dev/)
* Playwright test
* Playwright MCP
* Playwright CLI

## Good test
* FIRST + U

## Initial project
```
$npm init playwright@latest
```

## Testing
```
// With headless mode
$npx playwright test 

// With headed mode
$npx playwright test --headed

// With UI or Dashboard
$npx playwright test --ui
```

## Configurations
* Browser
* Parallel
* Worker

## Readtable test cases
* https://playwright.dev/docs/api/class-test#test-step
```
import { test, expect } from '@playwright/test';

test('test', async ({ page }) => {
  await test.step('Log in', async () => {
    // ...
  });

  await test.step('Outer step', async () => {
    // ...
    // You can nest steps inside each other.
    await test.step('Inner step', async () => {
      // ...
    });
  });
});
```



## Report
* https://playwright.dev/docs/test-reporters
* https://allurereport.org/
* https://allurereport.org/docs/playwright/
* https://github.com/mxschmitt/awesome-playwright?tab=readme-ov-file#reporters

Config in file `playwright.config.ts`
```
reporter: [
    ['html', { open: 'never' }],
    ['list'],
    ['junit', { outputFile: 'test-results/results.xml' }],
    ['./extent-reporter.ts'],
    ["allure-playwright"]
  ],
```

### Allure report
```
$npm install --save-dev @playwright/test allure-playwright
$npx playwright test

$allure generate
$allure open
```