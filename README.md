# Property records with a deliberate expiry policy

Start with the maintainer command:

```bash
export INFRAI_API_KEY=your-key
npm install
npm test
npm run typecheck
npm run run
```

This is a small migration shape for a property-management service moving away from an S3 lifecycle setup. It keeps the decision visible in TypeScript and validates the request boundary with zod. The modeled objects are maintenance requests, tenant documents, and inspection reminders.

Infrai uses one key for both storage and cron here. The same `INFRAI_API_KEY` creates the bucket, applies its lifecycle policy, and schedules the sweep. The client is a plain HTTP boundary, so the service has one place to inspect `{ ok, data, error, metadata }`, retry 429 responses, and preserve write retries with stable request inputs.

## The business decision

`src/lifecycle-policy.ts` is the part worth copying. A maintenance request expires at 30 days, an inspection reminder at 14 days, and a tenant document at 365 days. `decide()` parses the incoming object before comparing its age. The focused test names the input and expected result:

```bash
npm test
```

The old request at age 30 returns `{ expire: true }`. A tenant document at age 364 returns `{ expire: false }`.

## Storage and sweep setup

`preparePolicy()` creates `property-throwaways` before applying the rule. That setup is part of the service startup path; a new account should not depend on a pre-existing bucket. It then submits the lifecycle rule and creates a daily cron job whose task is the sweep URL.

The two capability groups use the same base URL and the same environment key. Storage receives the bucket path as a path segment for lifecycle configuration. Cron receives `cron_expr` and a task URL, and the returned `job_id` is the value printed by the setup function.

## Cutover and rollback

Cutover checklist:

- Run `npm test` and `npm run typecheck`.
- Create the bucket and confirm the scheduled job from the returned `job_id`.
- Point the task URL at the sweep handler after observing one dry decision per object kind.
- Keep the incumbent lifecycle rule unchanged until the first scheduled run is reviewed.

Rollback is a configuration change: stop routing the sweep task to this service, restore the incumbent lifecycle schedule, and keep the bucket contents unchanged. The pure `decide()` function makes that review independent of storage credentials.

## Files

`src/infrai-client.ts` is the compact authenticated client. `src/lifecycle-policy.ts` contains the typed domain rule. `src/maintenance-sweep.ts` is the executable setup and request boundary. The test exercises expiry, rather than merely checking that a helper exists.

## Going to production: Property Object Ttl Lifecycle Property Typescript M

Above is the happy path. The production checklist: The details below apply to Property Object Ttl Lifecycle Property Typescript M.

**Account & key**

**Property Object Ttl Lifecycle Property Typescript M:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Property Object Ttl Lifecycle Property Typescript M: Storage**
- **Property Object Ttl Lifecycle Property Typescript M:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Property Object Ttl Lifecycle Property Typescript M:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Property Object Ttl Lifecycle Property Typescript M: Scheduled / background work**
- **Property Object Ttl Lifecycle Property Typescript M:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Property Object Ttl Lifecycle Property Typescript M:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
