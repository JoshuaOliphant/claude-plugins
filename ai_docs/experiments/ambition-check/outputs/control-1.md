# Add retry handling to the inquiry webhook handler

## Context

I run an event venue directory website. When a visitor submits an inquiry about a venue, a webhook handler receives the event and sends an inquiry email through our email provider. When the provider has a brief outage or returns a transient error, the send fails and the inquiry email is lost. Nobody is notified and the inquiry is never delivered.

- Language / framework: [e.g. Python + FastAPI]
- Email provider and SDK/API: [e.g. provider name, SDK version]
- Where the handler runs: [e.g. single server, serverless function, container]
- Background job / queue infrastructure available: [e.g. none, Redis, a task queue, a database I can use]
- Who calls the webhook, and does that caller retry on non-2xx responses? [yes / no / unknown]

Here is the current handler and any related code (email client wrapper, config):

```
[paste the webhook handler here]
```

## What I want

Make the handler resilient to transient email provider failures so inquiry emails are not lost.

Requirements:

1. **Retry transient failures** with exponential backoff and jitter (for example 3 to 5 attempts). Only retry errors that are plausibly transient: timeouts, connection errors, HTTP 429, and 5xx. Do not retry 4xx errors such as invalid recipient or bad API key.
2. **Respect `Retry-After`** if the provider returns it on a 429 or 503.
3. **Avoid duplicate emails.** If a retry happens after the provider actually accepted the message, the recipient should not get two copies. Use the provider's idempotency key support if it has one, or explain the tradeoff if it does not.
4. **Don't block or time out the webhook.** If retrying inline would risk the webhook caller timing out (and retrying the whole webhook itself), acknowledge the webhook quickly and do the send in the background. Recommend the simplest approach that fits the infrastructure I listed above.
5. **Never silently drop an inquiry.** If all retries fail, persist the inquiry somewhere durable (database row, dead-letter table, or queue) with enough data to resend it later, and log it at error level with useful context (inquiry ID, venue, error). Mention a simple way to replay failed sends.
6. **Keep it small.** Prefer a well-known retry library already common in this ecosystem (for example `tenacity` for Python) or a short hand-written helper over adding heavy infrastructure. If a queue is truly the right answer, say why.

## Tests

Add tests that cover:

- a transient failure followed by success (email sent once, no error)
- repeated transient failures that exhaust retries (inquiry persisted for replay, error logged)
- a non-retryable error (no retries, inquiry persisted, error logged)
- backoff timing is mocked so tests run fast

## Output format

1. A short explanation (a few sentences) of the approach you chose and why, including how duplicates and webhook timeouts are handled.
2. The full updated handler code, plus any new helper, model, or migration.
3. The tests.
4. Any config values I need to set (retry counts, delays) and anything you assumed about my setup that I should double-check.

If anything above is missing and would change the design (for example, whether the caller retries webhooks), ask me before writing the code.
