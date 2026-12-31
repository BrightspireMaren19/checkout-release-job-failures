# See failed checkout release jobs where developers can act

The awkward moment in storefront work is not the build turning red. It is learning about it after a merchant opens checkout and sees yesterday's assets. This small TypeScript service accepts the build event your scheduler already has and sends failed releases to Infrai through one API and a single `INFRAI_API_KEY`.

## Run the failure path

Install dependencies, provide your key, and run the included checkout release event:

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run demo
```

The script posts one failed `publish-checkout-assets` release. Its expected result is:

```json
{
  "action": "failure_captured",
  "fingerprint": [
    "alpine-outfitters",
    "publish-checkout-assets",
    "release-2026-09-12-01"
  ]
}
```

The practical gotcha is retrying a write after a scheduler or network retry: the same release must not become several independent captures. The request carries `idempotency_key`, and the fingerprint keeps repeated occurrences for one store, job, and release together.

## Put it behind the build hook

Start the service:

```bash
npm run dev
```

Send the same shape from a scheduled build or deployment runner:

```bash
curl http://localhost:3000/build-events \
  -H 'content-type: application/json' \
  -d '{"storeId":"shop-42","jobName":"publish-checkout-assets","releaseId":"release-91","status":"failed","commitSha":"abc1234","startedAt":"2026-09-12T02:00:00.000Z","finishedAt":"2026-09-12T02:03:00.000Z","errorMessage":"asset manifest did not match"}'
```

The route validates the body with zod. Successful jobs return `recorded_success` without creating an error event; failed jobs return `failure_captured` after Infrai accepts the diagnostic. Ordinary API rejections retain their client status, while rate limiting uses `Retry-After` when present and exponential backoff otherwise.

## Check the business decision

The focused test supplies a failed release, records the capture payload in memory, and checks the exact grouping and idempotency values. It also proves a successful release does not call the error backend.

```bash
npm test
npm run typecheck
```

The example deliberately stops at the HTTP handoff. Your scheduler remains responsible for deciding when the job ran; this service owns validation, the success-or-capture decision, and developer-facing failure context.

## Wiring it up for real: Checkout Release Job Failures

Above is the happy path. The production checklist: The details below apply to Checkout Release Job Failures.

**Account & key**

**Checkout Release Job Failures:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Checkout Release Job Failures: Observability**
- **Checkout Release Job Failures:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.
