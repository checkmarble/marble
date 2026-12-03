## Offloading bucket

The offloading bucket is a **required** part of a Marble deployment. It is used to store:

- the manifests of scenario batch executions (the only available implementation of batch executions)
- the rule execution details of new decisions, written as soon as the decision is created (see [below](#decision-rule-execution-details-offloading))
- the details of score computations
- the match payloads of screenings and continuous screenings (this can be turned off with `SCREENING_OFFLOADING_ENABLED=false`)

It is configured with the `OFFLOADING_BUCKET_URL` environment variable, which **must be set on both the background worker and the API server, with the same value**. The worker will refuse to start without it.

> ⚠️ The worker writes data to the bucket, and the API server reads it back. An API server without the bucket URL (or with a different one) will not fail, but it will silently miss the data stored by the worker: for example, decisions will be displayed without their rule execution details.

See the object storage section of the [`.env.example`](https://github.com/checkmarble/marble-backend/blob/main/.env.example) file for the supported providers and URL formats.

## Decision rule execution details offloading

Out of the box, Marble keeps a full audit trace of you decisions by storing not only the result of a rule execution, but also all the intermediate values computed during rule excution from ingested data, aggregates, etc. This allows you to to justify even past decisions in detail, and is also used by the AI agent to review alerts in the case manager in detail.

However, storing those details can quickly create pressure on the database disk as the data is initially stored inline.

### Basic configuration

As soon as an offloading bucket is configured, the rule execution details of new decisions are written directly to it instead of the database. In addition, it is possible to configure Marble to move the details of older decisions, still stored in the database, to this bucket. You do this by configuring the environment variables:

- on the background worker: `OFFLOADING_ENABLED` to `true` (and `OFFLOADING_BUCKET_URL`)
- on the API server: `OFFLOADING_BUCKET_URL`

The `OFFLOADING_JOB_INTERVAL`, `OFFLOADING_BEFORE`, `OFFLOADING_BATCH_SIZE`, `OFFLOADING_SAVE_POINTS` and `OFFLOADING_WRITES_PER_SEC` may further be configured on the background worker, but the default values should work in most cases. See the Marble deployment guide on Github for more details on those variables. By default, Marble will offload data on decisions older than a week.

### Storage classes

The objects thus stored have a small size, even if they are cumbersome to store in a relational database. We strongly suggest that you write the objects to the "standard" object class, and do not use any lifecycle rules other than (optionally) deleting objects after a given time.

Specifically, moving objects to "archive" type storage classes is dangerous because the per-operation cost greatly exceeds the storage cost.

Objects are stored under the following prefixes:

- `offloading/rule_evaluations/`: rule execution details of new decisions. Deleting them does not cause errors, but the details of the corresponding decisions are permanently lost.
- `offloading/decision_rules/{status}`: rule execution details moved from the database by the background job, where `status` is one of `error`, `hit`, `no_hit`. It is possible in most blob storage solutions to configure different lifecycle rules for rules that did or did not result in a hit. Deleting these objects will not cause any errors in the application, but the details are lost.
- `offloading/score_computations/`: details of score computations.
- `screening/`: match payloads of screenings and continuous screenings.
- `scheduled_executions/{id}/manifest.txt`: manifest of a batch execution. Do not delete the manifest of a batch execution that is still running.
