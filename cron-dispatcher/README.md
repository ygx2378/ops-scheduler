# Cron dispatcher Worker

GitHub Actions drops many `schedule` events for frequent crons: the AI monitor's
`*/15` cron ran about four times a day in November 2026. This Cloudflare Worker
fires every 15 minutes and starts the workflows through `workflow_dispatch`:

| UTC tick | Workflow |
| --- | --- |
| Five half-hourly batches from 00, 06, 12, 18, then two recovery slots | `refresh-ai-app-store-prices.yml` |
| `:15` | `refresh-popularity-snapshots.yml` |
| `:15`, `:45` | `publish-price-updates.yml` (`immediate`; Sunday `04:15` runs `cycle`) |
| `:30` on even hours | `refresh-purchase-channel-offers.yml` (`all-sources`) |
| `:00` at 01, 07, 13, 19 | `export-price-change-feed.yml` |

The workflow files stay the only definition of each job. Their own GitHub crons
are sparse fallbacks (every 3-6 hours); every workflow uses a concurrency group,
so an extra trigger queues instead of overlapping. After changing this schedule,
redeploy the Worker with the command below.

## Deploy

No identifiers are committed here. Supply them when deploying:

```bash
cd cron-dispatcher
npx wrangler secret put GITHUB_TOKEN --name <worker-name>
npx wrangler deploy --name <worker-name> --var GITHUB_REPOSITORY:<owner/repo>
```

`GITHUB_TOKEN` is a fine-grained token limited to this repository with
**Actions: Read and write** and nothing else.

## Test

```bash
node --test cron-dispatcher/src/schedule.test.mjs
```
