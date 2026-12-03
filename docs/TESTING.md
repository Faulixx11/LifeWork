# Testing

Run npm test for core and extension rule tests. Install Playwright and its Chromium runtime for tests/browser.mjs. Run a static server on port 8080 first. CI runs both checks and packages the extension. Pages deployment runs unit tests and deploys a static allowlist of files. CI results must be inspected; this document does not assert that any remote workflow has passed.