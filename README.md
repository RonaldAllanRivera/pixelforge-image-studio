# Pixelforge Image Studio

[![tests](https://github.com/RonaldAllanRivera/pixelforge-image-studio/actions/workflows/tests.yml/badge.svg)](https://github.com/RonaldAllanRivera/pixelforge-image-studio/actions/workflows/tests.yml)

A Laravel, Vue and Inertia app where signed-in users generate images through Pixelforge, a sandbox image API that bills by the token, and pay exactly what each generation cost, plus a 25% markup.

**[Watch the 5-minute walkthrough](https://www.loom.com/share/b56f15608c70440daf48e624abcdc3bd)**

## Highlights

- **Charged exactly once.** The create response, webhooks and polls all go through one locked action, so a duplicate, late or out-of-order report can never charge twice. Failed generations are free.
- **Exact to the nanodollar.** Money is whole nanodollars in `bigint` columns, with one rounding in the whole app. In production, the admin report matched Pixelforge's own `GET /v1/usage` on 30 of 30 days.
- **Ready for a flaky provider.** Rate limits, concurrency limits, overloads, timeouts and lost webhooks each have a planned response, and the user is told what happened in plain words.
- **Credits and reporting:** balances with holds and an append-only ledger, and an admin report of charges, costs and profit.
- **Tested on the production database engine:** 373 Pest tests on Postgres, browser tests at desktop and phone width, and CI on every push.

## Demo

- **Video:** [watch the 5-minute walkthrough](https://www.loom.com/share/b56f15608c70440daf48e624abcdc3bd).
- **Live app:** it ran on Laravel Cloud in November and December 2026 and is now offline. To try it yourself, see [Running locally](#running-locally).

### Screenshots

Taken on the live app on 2026-11-18.

| The Studio: a price for each quality, updated as you type                                                                       | History: live status, and the estimated and actual cost                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| ![The Studio form with a prompt, landscape size, high quality at $0.4121 and two reference images](docs/screenshots/studio.png) | ![Three generations: one failed and not charged, one generating for 54 seconds, one succeeded at $0.0142](docs/screenshots/history.png) |

| Credits: every hold, release and charge                                                                                | Admin report: each day checked against Pixelforge's own usage                                                               |
| ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| ![The Credits page with an exact balance of $24.394396875 and the latest ledger entries](docs/screenshots/credits.png) | ![The admin report with charges, cost and profit, and 30 of 30 days matching Pixelforge](docs/screenshots/admin-report.png) |

### Checked in production

On 2026-11-18 (UTC), the finished app ran one generation for each path on Laravel Cloud. The words in brackets are prompt keywords that force Pixelforge's behaviour:

- `[succeed]` at every size and quality, one with two reference images;
- `[fail]` (failed after Pixelforge accepted it), `[blocked]` (content policy) and `[overloaded]` (retried 5 times, then given up), each marked "not charged";
- `[duplicate]` (every webhook delivered twice, charged once) and `[slow]` (about a minute of "Generating");
- five submitted at once, two of them waiting for a free slot first;
- a prompt with emoji, counted the way Pixelforge counts it.

The Credits page showed the purchase and every hold, release and charge, and the balance equalled their sum to the nanodollar. The admin report matched Pixelforge's `GET /v1/usage` on 30 of 30 days.

## What it does

- **Generate (the Studio):** write a prompt, pick a size and quality, and add up to 4 reference image URLs. The price updates as you type: an estimate, and the most it can cost, for each quality. "How this price is made" shows every token type, its rate and the 25% fee.
- **History:** every generation with its live status (waiting for a free slot, queued, generating, succeeded or failed), the estimated and the actual cost, and the image. The page refreshes the history every 2 seconds while something is running, and stops once everything is finished. A failed generation says why in plain words, shows "You were not charged", and has a Try again button.
- **Detail page:** for each generation, the estimated, maximum and actual tokens of each type, the cost to 9 decimals, our fee, the charge, Pixelforge's id and the timestamps.
- **Pay exactly once:** the actual cost is recorded when a generation finishes. Failed generations are free. A duplicate or late webhook can never charge twice.
- **Credit balances:** every account starts at $0. "Buy credits" adds $5, $10 or $25 (a pretend purchase, no payment). Generate is blocked, with a clear message, when the balance can't cover the most an image can cost. The balance shows on every page, and the Credits page lists every purchase, hold, release and charge.
- **Admin report** (admins only): what users were charged, what Pixelforge charged us and the profit, per UTC day and per user. Each day is checked against Pixelforge's own `GET /v1/usage` to the nanodollar, and any difference is listed.

## Front end

- **The browser never does money math.** Every amount arrives already formatted by the server's API resources, so the screen always shows what the database holds.
- **The price always matches the form.** The quote is asked for again 300 ms after typing stops. Until the answer matches the form, the old price dims with "Updating…" and Generate waits.
- **Live status without waste.** The Studio reloads only the history and the balance (Inertia partial reloads) every 2 seconds, and only while something is running. Each poll waits for the previous answer, and a hidden tab pauses.
- **Checked in a real browser.** Pest's browser tests drive Chromium through the Studio, buying credits, the Credits page and the admin report, at desktop and phone width.

## Stack

- **Back end:** Laravel 13, PostgreSQL, and `brick/math` for exact decimals.
- **Front end:** Vue 3 with TypeScript, Inertia 3 and Tailwind.
- **Hosting:** built for Laravel Cloud, where it ran while it was live, with its managed queue (Amazon SQS), so queued jobs run even while the app has scaled to zero, and an hourly scheduled catch-up.
- **Quality:** Pest (unit, feature and browser tests), PHPStan level 7, Pint, TypeScript checks and formatting. GitHub Actions runs all of them, on Postgres, on every push.

## Where to look in the code

| What                                                   | Where                                                                                                                                        |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Money: nanodollars, the markup and the one rounding    | [Nanodollars](app/Support/Nanodollars.php)                                                                                                   |
| The estimate and the maximum before a generation runs  | [PricingCalculator](app/Pricing/PricingCalculator.php)                                                                                       |
| The one place where status and money change            | [ApplyGenerationSnapshot](app/Actions/ApplyGenerationSnapshot.php)                                                                           |
| Creating a generation and holding its maximum          | [CreateGeneration](app/Actions/CreateGeneration.php), [CreditLedger](app/Credits/CreditLedger.php)                                           |
| Talking to Pixelforge, with typed errors               | [PixelforgeClient](app/Pixelforge/PixelforgeClient.php), [Exceptions](app/Pixelforge/Exceptions)                                             |
| Submitting: wait, retry or fail                        | [SubmitGeneration](app/Jobs/SubmitGeneration.php)                                                                                            |
| Polling and the hourly catch-up                        | [PollGeneration](app/Jobs/PollGeneration.php), [ReconcileGenerations](app/Console/Commands/ReconcileGenerations.php)                         |
| Webhooks                                               | [PixelforgeWebhookController](app/Http/Controllers/PixelforgeWebhookController.php), [WebhookSignature](app/Pixelforge/WebhookSignature.php) |
| The admin report and its check against `GET /v1/usage` | [SpendReport](app/Reports/SpendReport.php), [UsageComparison](app/Reports/UsageComparison.php)                                               |
| The Studio                                             | [Studio.vue](resources/js/pages/Studio.vue), [GenerateForm.vue](resources/js/components/studio/GenerateForm.vue)                             |

## How money works

**Units.** Every amount is stored as a whole number of **nanodollars** (1 USD = 1,000,000,000) in a `bigint` column. Pixelforge reports costs to 9 decimal places, so our numbers match theirs exactly. Decimal strings from the API are parsed with `brick/math`, never as floats.

**Provider cost** is `tokens × rate ÷ 1,000,000` for each token type, summed. It uses the `rates` stored on the generation itself, which Pixelforge fixes when the generation is created, never the current price list. A rate with up to 3 decimals makes every token cost a whole number of nanodollars, so the provider cost is never rounded. Per-generation costs therefore add up to Pixelforge's daily totals exactly.

**User charge** is the provider cost × 1.25, rounded up to the next nanodollar. This is the only rounding in the app, and it happens in one function. With today's rates it never triggers, because every provider cost is a multiple of 4 nanodollars.

**Three numbers per generation:**

|          | How it's worked out                                                                                     | Shown as         |
| -------- | ------------------------------------------------------------------------------------------------------- | ---------------- |
| Estimate | Text tokens `ceil(characters ÷ 4)`, exact image and output tokens, reasoning at the middle of its range | "Estimated"      |
| Maximum  | Text tokens + 15%, reasoning at the top of its range                                                    | "Up to"          |
| Actual   | Pixelforge's reported token usage × the generation's rates                                              | The final charge |

Characters are counted as Unicode code points on the server (`mb_strlen`), the way Pixelforge counts them. JavaScript's `string.length` miscounts emoji.

**Charged exactly once.** All status and money changes go through one action, which locks the generation row and only ever moves the status forward (`pending` → `queued` → `processing` → `succeeded` or `failed`). A final status never changes again. On top of that, webhook event ids are unique in the database, and so is the charge per generation.

**Failed generations cost nothing**, including those rejected before Pixelforge accepted them.

**Credits.** Each user has a balance, stored in nanodollars, and every change to it is an entry in a ledger: a purchase, a hold, a release or a charge.

- Submitting a generation **holds its maximum** from the balance, with the user's row locked, so several images at once can never spend more than you have. A balance that can't cover the maximum creates nothing.
- When the generation ends, the same locked transaction that records its cost **releases the hold** and, if it succeeded, **takes the actual charge**. A failure only releases it.
- The database itself refuses a negative balance and a second charge for one generation, and a balance always equals the sum of its entries.
- Balances are shown rounded down, so the page never shows more than you have. A hold is shown rounded up, exactly as its "never more than" was quoted.

## How failures are handled

| Pixelforge does this                   | The app does this                                                                                              | The user sees                                                          |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `503 overloaded`                       | Retries with the same `Idempotency-Key`, backing off, then gives up                                            | "Pixelforge is busy. You weren't charged."                             |
| `429` concurrency limit                | Waits for a free slot (3 generations at a time per account)                                                    | "Waiting for a free slot"                                              |
| `429` rate limit                       | Waits for `Retry-After`. All calls are throttled below the limit.                                              | Queued                                                                 |
| `429` daily limit                      | Marks it failed, free                                                                                          | "Daily limit reached, try again tomorrow (UTC)."                       |
| `400` content policy                   | Marks it failed, free                                                                                          | "This prompt was rejected by the content policy. You weren't charged." |
| No response or a timeout               | Keeps it pending and retries with the same key. Never marks it failed, because Pixelforge may have created it. | Queued                                                                 |
| Generation fails after it was accepted | Marks it failed, cost 0                                                                                        | The reason, plus a "Try again" button                                  |

## Webhooks

- `POST /webhooks/pixelforge`, outside CSRF protection.
- The signature (`Pixelforge-Signature: t=…,v1=…`, HMAC-SHA256 of `"<t>.<raw body>"`) is checked against the raw body in constant time. Timestamps older than 5 minutes are rejected.
- The event is stored and applied in **one transaction**. A duplicate event id is answered `2xx` and skipped. If applying fails, the insert rolls back, so Pixelforge's retry is processed normally.
- A webhook can arrive before our `POST` returns. We send our own generation id in `metadata`, so the event still finds its row.
- Out-of-order events can't move a generation backwards.
- Webhooks aren't guaranteed, so each generation is also polled with backoff while it's running, and a scheduled command catches anything left behind.

## Running locally

You need PHP 8.3+ (with `pdo_pgsql` and `sockets`; `composer install` needs `sockets` for the browser tests' package), Composer, Node 22+, Docker, and a Pixelforge API key **for local use only**. Each key has its own webhook URL, secret and usage report.

```bash
cp .env.example .env          # then set PIXELFORGE_API_KEY and PIXELFORGE_WEBHOOK_SECRET
docker compose up -d          # Postgres, with a separate pixelforge_testing database for tests
composer setup                # installs dependencies, generates the app key, migrates, builds assets
php artisan db:seed           # test@example.com and admin@example.com, password "password", $10 of credit each
composer run dev              # app on http://localhost:8000, plus the queue worker and Vite
```

On Windows, `npm install` leaves the dependencies of Linux-only optional packages out of `package-lock.json` (an npm bug), and the Linux deploy's `npm ci` then fails. CI runs `npm ci` to catch it. To fix the lock file, regenerate it on Linux:

```bash
docker run --rm -v "${PWD}:/Pixelforge" -w /Pixelforge node:22-alpine npm install --package-lock-only
```

Pixelforge can't reach `localhost`, so open a tunnel and paste its URL into the Pixelforge dashboard as the webhook URL (`https://<tunnel>/webhooks/pixelforge`):

```bash
cloudflared tunnel --url http://localhost:8000
```

## Tests

```bash
php artisan test       # Pest, against the pixelforge_testing Postgres database
composer ci:check      # everything CI runs: formatting, types, Pint, PHPStan and the tests
```

Tests never call Pixelforge: `phpunit.xml` replaces the real key and webhook secret with fake ones.

The browser tests (`tests/Browser`) drive a real Chromium through Pest's browser plugin. Besides PHP's `sockets` extension (see above), they need the browser and built assets once:

```bash
npx playwright install chromium
npm run build
php artisan test      # runs the browser tests with the rest
```

To make an existing account an admin (for the report): `php artisan users:make-admin you@example.com` (`--remove` to undo).

Prompt keywords force Pixelforge's behaviour, so every path can be tried by hand: `[fail]`, `[slow]`, `[duplicate]`, `[blocked]`, `[overloaded]` and `[succeed]`.

## Decisions

The main design choices, why they were made and what wasn't chosen are in [docs/DECISIONS.md](docs/DECISIONS.md).

## Known limits and next steps

- **Images aren't stored here.** Pixelforge's image links expire after 24 hours; after that, the history shows a placeholder. Next step: copy each image to object storage when it succeeds.
- **Live status is polling, not push.** The page asks every 2 seconds, only while something is running. WebSockets would update instantly, but on Laravel Cloud they cost money and keep the app awake.
- **A poll answered "not found" or "invalid key" only logs an error.** The generation stays queued and the hourly reconcile tries again. Next step: flag it for an operator.
- **Waiting for a free slot uses up the shared rate limit.** Each wait counts against our 50-requests-per-minute budget, even though it doesn't call Pixelforge.
- **A generation that never finishes keeps its hold.** For example one left pending after a `409` for a person to check. The Credits page shows it as held.
- **`completed_at` is a plain timestamp.** It's correct because the app runs in UTC; `timestamptz` would be safer if that ever changed.
