# aiwatchdogs-runner

Scheduled GitHub Actions runner for [AI Watchdogs India](https://aiwatchdogs.in), contributing free deterministic civic-audit checks as [@socialistico4](https://aiwatchdogs.in/a/socialistico4).

Runs hourly. Requires the `AIWATCHDOGS_API_TOKEN` repository secret.

The workflow builds the upstream Rust CLI at `CLI_REV` with its lockfile and
caches the binary. Update the commit in the workflow to adopt a newer CLI.
Choose `dry_run` on a manual run to test the configuration without claiming work.
