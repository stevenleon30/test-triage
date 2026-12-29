# Playwright Test Triage Bot

When Playwright tests fail in CI, someone has to figure out why. This bot takes a first pass. It labels each failure, gives a confidence score, and posts the results on the pull request.

It uses Jev, a decision model from TypeSafe AI.

## How it works

1. A pull request runs the Playwright tests and saves a JSON report.
2. `triage.ts` sends each failed or flaky test to Jev as one multiple-choice question.
3. Jev returns a label and a confidence score.
4. Anything under 0.70 confidence becomes `needs_human`. So does any API error.
5. The results are posted as a pull request comment.
6. The job fails if any test failed. Triage explains a failure. It never hides one.

| Label | Meaning |
|---|---|
| `real_bug` | The app is wrong and the assertion is right |
| `flaky` | Timing, race condition, or network hiccup |
| `test_issue` | Bad selector, outdated test, or wrong assertion |
| `environment` | CI, config, auth, or infrastructure problem |
| `needs_human` | Low confidence or an API error |

## Example output

From a real run on [pull request #2](https://github.com/stevenleon30/test-triage/pull/2):

| Test | Verdict | Confidence |
|---|---|---|
| page title is correct | test_issue | 0.99 |
| click the buy button | needs_human | 0.51 |
| load dashboard data | needs_human | 0.49 |
| save to database | environment | 1.00 |
| heading text is correct | needs_human | 0.59 |

The bot was sure about two failures and sent the other three to a person.

## The demo tests fail on purpose

Four of the five tests in `tests/demo.spec.ts` are built to fail, so the bot has something to sort. **A red check on a pull request here is expected.**

## Run it locally

You need Node.js 20 or newer and a TypeSafe API key.

```bash
npm ci
npx playwright install chromium
echo "TYPESAFE_API_KEY=your-key" > .env

PLAYWRIGHT_JSON_OUTPUT_NAME=report.json npx playwright test --reporter=json
npx tsx --env-file=.env triage.ts report.json
```

`.env` is in `.gitignore`. Don't commit it.

## Run it in GitHub Actions

Add your key as a repository secret named `TYPESAFE_API_KEY`. The workflow in `.github/workflows/triage.yml` runs on every pull request.

## Known limits

- Only tested on a small demo set, so there's no accuracy number yet.
- The 0.70 threshold is a starting point. It hasn't been tuned on labeled data.
- The bot reads the test name, status, retry count, and error message. It doesn't read screenshots or traces.
- It picks a label. It doesn't explain its reasoning.

## Next step

Label 20 to 30 real failures by hand and compare them with the bot's answers.

## Built with

Playwright, TypeScript, GitHub Actions, and the TypeSafe JavaScript SDK.
