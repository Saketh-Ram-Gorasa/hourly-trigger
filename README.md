# hourly-trigger

An hourly timer for a workflow in a private repository. GitHub Actions cron schedules do not fire in private repositories on the free plan, so this public repository runs the schedule and starts the private workflow through the API.

Secrets (Settings → Secrets and variables → Actions): `TRIGGER_TOKEN` (fine-grained token with **Actions: read and write** on the target repository only), `TARGET_REPO` (`owner/name`) and `TARGET_WORKFLOW` (workflow file name).
