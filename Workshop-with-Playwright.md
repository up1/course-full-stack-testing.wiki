# Workshop with [Playwright](https://playwright.dev/)
* Playwright test
* Playwright MCP
* Playwright CLI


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