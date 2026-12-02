# linux-backups

Standardized, self-updating backups for Linux hosts. One shared script is kept in
this git repo; each server only holds a small local config. On every run the
script pulls the latest version from git, creates a `tar.gz` of the paths you
declare (plus its own config), uploads **only the new archive** to Azure Blob
Storage with `azcopy copy`, keeps a rolling local history, and pushes
success/failure metrics to a Prometheus Pushgateway.

Remote retention is handled **server-side by an Azure Blob lifecycle policy** —
not by the script — to keep Azure transaction (API-call) costs low.

## How it works

```
git pull (self-update)  ->  tar -czf  ->  verify (gzip -t)  ->  purge local old
                                                                     |
        push metrics  <-  azcopy copy (new tarball only)  <----------+
```

- **No `azcopy sync` / `--delete-destination`.** `sync` indexes the whole
  destination on every run (List Blob operations) — the main driver of Azure
  transaction costs. `copy` uploads just today's tarball.
- Each node uploads under its own prefix: `<container>/<node>/<node>-<timestamp>.tar.gz`.
- Local retention (`RETENTION_DAYS`) and remote retention
  (`REMOTE_RETENTION_DAYS`, via lifecycle policy) are independent.

## Repository layout

| Path | Purpose |
| --- | --- |
| `backup.sh` | The shared backup + self-update script. |
| `conf/example.conf` | Template for a per-server `backup.conf`. |
| `secrets.env.example` | Template for a per-server `secrets.env`. |
| `lifecycle-policy.example.json` | Azure lifecycle policy template (remote retention). |
| `alerts/linux-backups-rules.yaml` | Prometheus alerting rules. |
| `dashboards/linux-backups.json` | Importable Grafana dashboard. |

Per-server configs and secrets are **never committed** — they live in `CONFIG_DIR`
on each host (default `/etc/linux-backups`) and are themselves included in the
backup so a node is fully restorable.

## Per-server setup

1. **Clone the repo** somewhere stable, e.g. `/opt/linux-backups`, and `cd`
   into it — the remaining commands in this README are run from the repo root
   and use relative paths (`./backup.sh`, ...); adjust them if you invoke a
   script from elsewhere:

   ```bash
   sudo git clone https://github.com/<you>/linux-backups.git /opt/linux-backups
   cd /opt/linux-backups
   ```

   **If you use an SSH remote instead** (`git@github.com:...`), pre-seed
   **root's** known_hosts before scheduling anything — self-update runs as
   whatever user cron/systemd runs the script as (typically root), and each
   user account needs its own SSH host-key trust the first time it connects.
   Skip this if a run as that user has never happened yet: it will otherwise
   hit `git fetch`'s interactive "authenticity of host ... can't be
   established" prompt, and since cron has no terminal to answer it,
   self-update silently fails every run (logged as a `WARNING`, not fatal —
   the backup itself still runs — but the checkout never updates) until this
   is done:

   ```bash
   sudo mkdir -p /root/.ssh
   sudo ssh-keyscan github.com | sudo tee -a /root/.ssh/known_hosts
   ```

2. **Create the config directory** and drop in your config + secrets:

   ```bash
   sudo mkdir -p /etc/linux-backups
   sudo cp conf/example.conf   /etc/linux-backups/backup.conf
   sudo cp secrets.env.example /etc/linux-backups/secrets.env
   sudo chmod 600 /etc/linux-backups/secrets.env
   sudoedit /etc/linux-backups/backup.conf      # set paths, retention, node name
   sudoedit /etc/linux-backups/secrets.env      # set DEST_URL, SAS_TOKEN, PROM_GTW
   ```

   `secrets.env` holds live credentials (`SAS_TOKEN`, `PROM_GTW`), so re-run
   `chmod 600` after any later `cp`/`touch`/editor save that re-creates the
   file -- none of those preserve permissions, and a plain `cp` in particular
   applies the current umask instead (commonly `644`, world-readable). Every
   run **refuses to proceed** (`ERROR`, exit 1) if the file is readable by
   group/other, rather than silently running with an exposed credential --
   fix the mode (or rotate the credentials if they may already have been
   exposed) and re-run.

3. **Test it** without uploading:

   ```bash
   sudo DRY_RUN=1 ./backup.sh
   ```

   `DRY_RUN=1` skips both the self-update and the `azcopy` upload, but still
   builds the archive and pushes metrics.

4. **Schedule it** via cron (self-update happens automatically on each run).
   Create `/etc/cron.d/linux-backups` with the following content. The `PATH` line
   matters: cron's default `PATH` is minimal and would not find `git`, `azcopy`
   or `curl`.

   ```cron
   SHELL=/bin/bash
   PATH=/usr/local/bin:/usr/bin:/bin

   # Run the backup daily at 02:30
   30 2 * * * root /opt/linux-backups/backup.sh
   ```

   The full run is already written to a per-run logfile under `$BACKUP_DIR/logs`
   (see [Logs](#logs)), so no output redirection is needed. Optionally, append
   `>> /var/log/linux-backups-cron.log 2>&1` to also capture the *early* phase
   (the git self-update and any config-loading errors that occur before that
   per-run logfile is opened); otherwise that output goes to cron mail.



### Testing a branch

To try changes from a non-default branch on a single host, pass `--branch`
(or set `BACKUP_BRANCH`) — this applies identically to `backup.sh` and
`docker-backup.sh`, which share the same self-update mechanism. The default,
with neither set, is always `main`:

```bash
sudo ./backup.sh --branch my-test-branch
sudo ./docker-backup.sh --branch my-test-branch
```

The script hard-resets its checkout to `origin/<branch>` before running. If git
is unreachable (offline), it logs a warning and continues with the current local
version — a backup is never skipped because of a failed update.

**Pass `--branch` (or set `BACKUP_BRANCH`) on every invocation for as long as
you're testing that branch — including cron/scheduled runs.** Self-update
resets to `origin/main` by default; a single manual run with `--branch
my-test-branch` does not "stick" for the next run. If a cron entry (or any
other invocation) omits it, that run hard-resets the checkout back to `main`,
silently discarding the branch's changes mid-testing. Either add `--branch` to
every cron line using that branch (or export `BACKUP_BRANCH=my-test-branch`
for the whole crontab/environment), or set `NO_SELF_UPDATE=1` to freeze the
checkout entirely while you work.

`docker-backup-init.sh` has no `--branch` flag and does **not** self-update at
all — it only ever runs whatever is currently checked out. If you're testing
on a branch, keep it in sync yourself (`git checkout <branch> && git pull`)
before running it; otherwise it can silently drift out of sync with
`lib.sh`/`docker-backup.sh` and produce misleading output.

## Backup targets

The built archive is delivered to one or more **targets** — one file per target
under `$CONFIG_DIR/targets/<name>.conf` (the filename stem is the target's name
and its Prometheus `target` label). Copy a template and fill it in:

```bash
sudo mkdir -p /etc/linux-backups/targets
sudo install -m 600 conf/targets/azure.example.conf /etc/linux-backups/targets/azure.conf
sudo install -m 600 conf/targets/rsync.example.conf /etc/linux-backups/targets/onsite.conf
sudoedit /etc/linux-backups/targets/azure.conf
sudoedit /etc/linux-backups/targets/onsite.conf
```

Two target types are supported:

- **azure** — `azcopy copy` to Azure Blob Storage (`DEST_URL`, `SAS_TOKEN`,
  `BLOCK_SIZE_MB`). Retention is `none`: enforced by the Azure lifecycle policy.
- **rsync** — `rsync` over ssh to `DEST=user@host:/path` (`SSH_KEY`, `SSH_OPTS`,
  `BW_LIMIT`). Retention `count` keeps only the newest `KEEP` archives per
  prefix, pruned over ssh after each successful upload.

  **TrueNAS / ZFS note:** the rsync transfer writes via the ssh POSIX user, not
  via an SMB/NFS share ACL. On a ZFS dataset the `aclmode` property can reject
  the receiver's file creation (`EPERM`, rsync rc 23) even though
  `--check-targets` reports the base path writable. Set the target dataset
  owner/group to the ssh user (or a group with `rwx`) and use `zfs set
  aclmode=passthrough <dataset>`, or point the target at a dedicated dataset
  (which defaults to `passthrough`). The preflight cannot detect this ZFS
  quirk.

Each target is attempted independently; one failing never blocks the others, and
the local archive is always kept (per `RETENTION_DAYS`). `backup_success` reflects
the **local archive**, `backup_all_targets_success` reflects delivery to **all**
targets, and per-target `backup_target_*` metrics carry a `target` label. Set
`ENABLED=false` in a target file to skip it without deleting it.

The same targets are used by the Docker Compose backup (each stack archive is
fanned out to every target under `<node>/docker/<stack>/`).

**Verify credentials before relying on a target.** Run a read-only preflight that
probes every enabled target and prints a pass/fail table (no backup is made):

```bash
sudo ./backup.sh --check-targets
sudo ./docker-backup.sh --check-targets
```

For **azure** it uploads a tiny `.healthcheck` probe blob (the only way to verify
a write-only SAS token) and best-effort deletes it; for **rsync** it opens an ssh
connection and checks the base path is writable. It exits non-zero if any target
fails.

**Compatibility:** if no `targets/*.conf` exist but `secrets.env` still has a
legacy `DEST_URL`/`SAS_TOKEN`, a single `azure` target named `azure` is
synthesised automatically (with an INFO hint to migrate).

## Remote retention (Azure lifecycle policy)

Retention of remote tarballs is enforced by an account-level Blob lifecycle
policy. It runs daily, server-side, costs nothing, and makes **zero** client API
calls — unlike client-side listing/deletion.

The policy holds **one rule per node**, each filtered on that node's prefix and
using its `REMOTE_RETENTION_DAYS` value. Edit
[`lifecycle-policy.example.json`](lifecycle-policy.example.json) — set the
container name in each `prefixMatch` (`<container>/<node>/`) and the
`daysAfterModificationGreaterThan` value — then apply it:

```bash
az storage account management-policy create \
  --account-name <storage-account> \
  --resource-group <resource-group> \
  --policy @lifecycle-policy.json
```

To update later (e.g. change a retention value or add a node), edit the same
JSON and re-run with `... management-policy update ...`. Inspect the current
policy with:

```bash
az storage account management-policy show \
  --account-name <storage-account> \
  --resource-group <resource-group>
```

> The management policy is **account-wide**: a single policy document contains
> the rules for all nodes. Keep all node rules in one JSON file and re-apply the
> whole document when changing any of them.

## Metrics, dashboard and alerts

On every run (unless `PROM_GTW` is empty) the script POSTs these gauges to the
Pushgateway under `job="linux_backup"`, `instance="<node>"`:

| Metric | Meaning |
| --- | --- |
| `backup_success` | 1 = local archive built & verified, 0 = failure. |
| `backup_all_targets_success` | 1 = archive delivered to **every** target, 0 = a target failed or none configured. |
| `backup_tar_rc` | `tar` exit code. |
| `backup_duration_seconds` | Total run time. |
| `backup_size_bytes` | Archive size. |
| `backup_last_run_timestamp_seconds` | When the last run happened. |
| `backup_last_success_timestamp_seconds` | Last run where the archive built **and** all targets received it (persists across failures). |
| `backup_retention_days` | Configured local retention. |

Per-target gauges are pushed under an extra `target="<name>"` label:
`backup_target_success`, `backup_target_rc` (transfer tool exit code),
`backup_target_duration_seconds`, `backup_target_bytes`,
`backup_target_pruned_files`, and `backup_target_last_success_timestamp_seconds`.

If `PROM_GTW` is empty the run logs an INFO line and still succeeds.

- **Dashboard:** import [`dashboards/linux-backups.json`](dashboards/linux-backups.json)
  in Grafana (Dashboards → New → Import) and pick your Prometheus data source.
- **Alerts:** deploy [`alerts/linux-backups-rules.yaml`](alerts/linux-backups-rules.yaml)
  with your Prometheus rules. `LinuxBackupFailed` fires on a failed archive;
  `LinuxBackupStale` fires when no fully-replicated success has occurred for >25h
  (also catching a job that stopped running); `LinuxBackupTargetFailed` /
  `LinuxBackupTargetStale` fire per target on delivery problems.

## Logs

Each run is tee'd to `"$LOG_DIR/run-<timestamp>.log"` (default
`$BACKUP_DIR/logs`). The **5 most recent** logs are kept; older ones are removed
automatically. To investigate a failure:

```bash
ls -1t /var/backups/linux-backups/logs/
less "$(ls -1t /var/backups/linux-backups/logs/run-*.log | head -1)"
```

## Migrating an existing host to this repo

If a server already runs an ad-hoc `backup.sh` + `env`, convert it before
adopting this repo. Map the old pieces into the two new files:

**Old `env`** → **`/etc/linux-backups/secrets.env`**

- Split the old `SAS_URL` (container URL + token) into:
  - `DEST_URL` — the container URL **without** the `?...` token and without a
    trailing slash, e.g. `https://acct.blob.core.windows.net/backups`.
  - `SAS_TOKEN` — the `?sv=...&sig=...` query string, **including** the leading `?`.
- Add `PROM_GTW` (or leave empty to disable metrics).

**Old `backup.sh`** → **`/etc/linux-backups/backup.conf`**

- The positional paths after `tar -czf <file>` become `INCLUDE_PATHS=( ... )`.
- Each `--exclude=...` becomes an entry in `EXCLUDE_PATHS=( ... )`.
- The old `RETENTION` becomes `RETENTION_DAYS` (local only); pick a separate
  `REMOTE_RETENTION_DAYS` for the lifecycle policy.
- The old backup output directory becomes `BACKUP_DIR`.

For example, a host that previously ran:

```bash
tar --exclude="/mnt/ssd/downloads" -cvzf /home/ubuntu/backups/server-$TODAY.tar.gz \
    /home/ubuntu/.config /mnt/ssd/ \
    "/var/lib/plexmediaserver/.../Preferences.xml"
find /home/ubuntu/backups/ -type f -mtime +30 -name '*.gz' -delete
```

becomes a `backup.conf` with:

```bash
NODE_NAME="srv-1"
BACKUP_DIR="/home/ubuntu/backups"
RETENTION_DAYS=30
REMOTE_RETENTION_DAYS=30
INCLUDE_PATHS=(
  "/home/ubuntu/.config"
  "/mnt/ssd/"
  "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml"
)
EXCLUDE_PATHS=(
  "/mnt/ssd/downloads"
)
```

Then add the matching lifecycle rule for the `srv-1/` prefix, schedule the new
cron job, and remove the old script/`env`/`purge.sh`.

## Docker Compose backups

`docker-backup.sh` creates **self-contained, disaster-recoverable** archives for
each Docker Compose stack — named volumes, bind-mount data, and the labelled
Compose config files plus top-level `.env`, in a single file. It runs
**independently** of the host FS backup; running one or both is a valid
configuration.

Each archive (layout v2) contains:

| Path in archive | Contents |
| --- | --- |
| `manifest.json` | Schema 2 metadata (stack, node, timestamp, captured files, bind list) |
| `compose/` | `docker-compose.yml`, override, `.env` — all compose project files |
| `volumes/<name>/` | Named volume data (stop-cold-copy) |
| `binds/<id>/` | Local bind-mount data (stop-cold-copy) |

Archive flow:

```
discover → for each allowlisted stack:
  classify bind mounts (fstype + rules)
  docker compose stop
    → tar manifest + compose/ + volumes/ + binds/
  docker compose start
  → verify → purge local old → deliver to targets (skipped if LOCAL_ONLY) → push metrics
```

Bind-mount classification uses the filesystem type (via `findmnt`):

- **Network/remote** (CIFS/SMB, NFS, fuse.sshfs, fuse.rclone, …) — **auto-excluded**.
  No need to list them in `BIND_IGNORE`; they appear in `docker_backup_network_binds`.
- **`BIND_IGNORE`** matches — excluded from the archive (transient local data:
  download queues, caches, scratch dirs).
- **Everything else** (local ext4/btrfs/xfs/overlayfs) — **captured** into `binds/<id>/`.

> The archive reads each volume and bind mountpoint **directly on the host**, so
> this requires a native Linux Docker engine (volumes live at
> `/var/lib/docker/volumes/<name>/_data`). Docker Desktop (macOS/Windows) stores
> volumes inside a VM; the run fails loudly rather than silently producing an
> incomplete archive.
>
> Only the Compose files named in `com.docker.compose.project.config_files`
> plus a top-level `working_dir/.env` (if present) are captured — `env_file:`
> directives and config files outside `working_dir` are not discovered and must
> be re-provisioned separately.

### Configuration

Create `$CONFIG_DIR/docker-backup.conf` from the template (**independent** of
`backup.conf` — no host backup required):

```bash
sudo mmdir -p /etc/linux-backups
sudo cp conf/docker-backup.example.conf /etc/linux-backups/docker-backup.conf
sudoedit /etc/linux-backups/docker-backup.conf   # set STACKS, retention, STOP_TIMEOUT
```

Only stacks listed in `STACKS` are backed up. `RETENTION_DAYS` controls the
**local** copies; remote retention is enforced by the Azure lifecycle policy on
the `<container>/<node>/docker/` prefix (see below).

### Local-only mode (no cloud/NAS destination)

Set `LOCAL_ONLY=true` in `docker-backup.conf` to keep archives on this host only.
No target delivery is attempted and none needs to be configured — `conf/targets/`
and `secrets.env` are not required. Local retention (`RETENTION_DAYS`) still
applies. `docker-backup.sh --check-targets` recognizes the mode and exits 0
without probing targets. This is the supported setup for a docker-compose-only
MVP where disaster recovery relies on this host's disk rather than an off-site
copy. `LOCAL_ONLY` must be exactly `true` or `false`; any other value (e.g. a
typo like `TRUE`) makes `docker-backup.sh` refuse to run rather than silently
falling back to remote delivery.

Without `LOCAL_ONLY=true`, a missing `secrets.env` is still a fatal
misconfiguration (it may hold target credentials the run depends on). With no
`secrets.env` at all, `PROM_GTW` is also unset, so metrics pushes are skipped
(logged, not an error) — if you still want the Pushgateway dashboard on a
local-only host, ship a `secrets.env` containing just `PROM_GTW=...` and
`chmod 600` it: a plain redirect/`touch` creates it under the process umask
(typically world-readable), and every run refuses to proceed against a
group/other-readable `secrets.env`.

### Per-stack stop policy (hot vs stop-cold-copy)

By default every managed stack is backed up **stop-cold-copy**: `docker compose
stop` → tar → `docker compose start`. Downtime is usually a few seconds, but it
is real downtime.

List a stack in `NO_STOP_STACKS` to back it up **hot** instead — the stack is
never stopped or started, `docker_backup_stop_seconds` is 0, and the archive's
`manifest.json` records `consistency.stopped: false` so a later `restore.sh`
prints a warning that the data may only be crash-consistent:

```bash
NO_STOP_STACKS=(
  "homepage"       # static dashboard, no writable state worth pausing for
)
```

Each entry is an exact Compose project name or a glob (e.g. `"static-*"`).
Only do this for stacks that cannot write inconsistent state while `tar` runs —
no embedded database, no SQLite/WAL files, no long-running writers.
`docker-backup-init.sh` (below) proposes candidates conservatively: it checks
every container's image against common database images (postgres, mysql,
mariadb, mongo, redis, influxdb, elasticsearch) and scans bind/volume roots for
`*.sqlite*`/`*.db`/WAL files, and only suggests a stack when none of that is
found *and* every root could actually be scanned — a missing/unreadable root or
a scan error is treated as "can't rule out a database" (keep stop-cold-copy),
not as a clean result. This is a heuristic hint, not a safety guarantee: always
review a suggestion before adding it.

### Discovering and reconciling stacks

`docker-backup-init.sh` inspects the running compose landscape and helps you manage
`docker-backup.conf`. Writing changes is manual-only (never from cron); `--check`
is read-only and is safe to schedule (see below):

```bash
sudo ./docker-backup-init.sh            # interactive
sudo ./docker-backup-init.sh --print    # report only, no changes
sudo ./docker-backup-init.sh --write    # apply STACKS suggestions non-interactively
sudo ./docker-backup-init.sh --check    # drift check only; exit 0/1, no changes
```

With no config it offers to create one from the discovered stacks. With an
existing config it reports stacks that are **running but unmanaged** or
**configured but gone**, and can append the missing stacks (additively, after
backing your file up to `docker-backup.conf.bak-<ts>`).

Each reported stack shows its named volumes and each bind mount with its on-disk
size, fstype, and verdict: `[capture]`, `[netfs-excluded]`, or `[bind-ignore]`,
plus its effective stop policy (stop-cold-copy or hot via `NO_STOP_STACKS`).

The tool also flags likely-transient or multi-stack bind sources and stacks with
no detected database signature, printing paste-ready `BIND_IGNORE+=( ... )` and
`NO_STOP_STACKS+=( ... )` suggestions. These are both heuristics — a shared or
transient-looking path isn't necessarily safe to exclude everywhere, and "no
database signature found" isn't a safety proof — so `--write`/`--yes` never
applies them on their own. Add `--apply-bind-ignore` and/or
`--apply-stop-policy` to also apply them, or approve each one individually in
interactive mode; `--print` only ever prints them.

The `BIND_IGNORE` candidate logic treats a bind mounted into several places as a
"shared" source and suggests ignoring it. For mounts that are all within the
**same** stack this is a false positive — the archive deduplicates one source to a
single copy already, and excluding it would wrongly drop needed data from the DR
archive (e.g. a stack's TLS private key). Review a suggestion before accepting,
and prefer stack-scoped entries (`stack:/path`) when only one stack should omit a
shared source.

For example:

```bash
sudo ./docker-backup-init.sh --write --apply-bind-ignore --apply-stop-policy
```

`--check` reports the same running-but-unmanaged / configured-but-gone drift as
above, writes nothing, and exits `1` if there is drift or `0` if the config is in
sync — suitable for cron/CI in addition to the `DockerBackupUnmanagedStack` alert.

### Scheduling

Give the compose backup its own cron entry (it self-updates like `backup.sh`,
defaulting to `main` — see [Testing a branch](#testing-a-branch) if you're
running this node on a non-default branch; the same `--branch`/`BACKUP_BRANCH`
line must be added to the cron entry too, not just an ad-hoc invocation):

```cron
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin

# Back up compose stacks daily at 03:00
0 3 * * * root /opt/linux-backups/docker-backup.sh
```

Test it without stopping anything or uploading:

```bash
sudo DRY_RUN=1 ./docker-backup.sh
```

`DRY_RUN=1` skips both the self-update and stop/tar/upload — it only discovers
stacks, classifies bind mounts, and pushes metrics. Because self-update is
skipped entirely, `--branch`/`BACKUP_BRANCH` is irrelevant here and can be
omitted even while testing a branch.

### Scheduling a drift check

`docker-backup-init.sh --check` is read-only (no stops, no writes) and safe to run
unattended, unlike the rest of the tool. Cron:

```cron
# Warn (via mail/MAILTO or your cron wrapper) if the config has drifted
15 3 * * * root /opt/linux-backups/docker-backup-init.sh --check || echo "docker-backup.conf drift detected on $(hostname -s)"
```

Or a systemd timer:

```ini
# /etc/systemd/system/docker-backup-check.service
[Unit]
Description=Check docker-backup.conf for drift

[Service]
Type=oneshot
ExecStart=/opt/linux-backups/docker-backup-init.sh --check
```

```ini
# /etc/systemd/system/docker-backup-check.timer
[Unit]
Description=Daily docker-backup.conf drift check

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

### Unmanaged stacks

`docker-backup.sh` never backs up a stack unless it is on the `STACKS` allowlist.
Stacks that own named volumes but are not listed raise `docker_backup_unmanaged_stacks`
(alert `DockerBackupUnmanagedStack`). Run `docker-backup-init.sh` to add them.

### Metrics

Pushed under `job="docker_backup"`, grouped per stack
(`instance="<node>"`, `stack="<stack>"`):

| Metric | Meaning |
| --- | --- |
| `docker_backup_success` | 1 = stack backup OK, 0 = failure. |
| `docker_backup_size_bytes` | Total archive size (volumes + compose + binds). |
| `docker_backup_volume_count` | Named volumes captured. |
| `docker_backup_bind_count` | **Unique** local bind-mount sources captured. A source mounted by several containers or at several destinations counts once. |
| `docker_backup_bind_bytes` | Raw size of captured bind data (bytes, before compression). |
| `docker_backup_excluded_binds` | Unique bind sources excluded via `BIND_IGNORE`. |
| `docker_backup_network_binds` | Unique network-fs bind sources auto-excluded. |
| `docker_backup_stack_stopped` | 1 = stop-cold-copy (default), 0 = hot backup via `NO_STOP_STACKS`. Only pushed alongside a valid archive; a failed stop/validation leaves the last successful value in place rather than reporting a misleading one. |
| `docker_backup_stop_seconds` | Per-stack downtime during stop-cold-copy. |
| `docker_backup_duration_seconds` | Total time for the stack. |
| `docker_backup_last_run_timestamp_seconds` | When the stack was last processed. |
| `docker_backup_last_success_timestamp_seconds` | Last successful stack backup (persists across failures). |
| `docker_backup_managed` | 1 = on the allowlist, 0 = detected-only. |

A node-level group (`instance="<node>"`, no `stack`) carries
`docker_backup_unmanaged_stacks` and `docker_backup_last_run_timestamp_seconds`.

### Restoring a stack

`restore.sh` rehydrates a stack end-to-end from an archive (run as root on the host):

```bash
# Full DR restore: named volumes + compose files + bind data
sudo ./restore.sh /var/backups/linux-backups/docker/srv-1-immich-2026-07-19-03-00.tar.gz

# Restore to a different project directory and remapped bind-root
sudo ./restore.sh <archive> --project-dir /opt/stacks/immich --bind-root /restore

# Restore volumes only (skip compose files and bind data)
sudo ./restore.sh <archive> --no-compose --no-binds

# Overwrite existing non-empty volumes, or restore only specific volumes
sudo ./restore.sh <archive> --force
sudo ./restore.sh <archive> --volume immich_pgdata
```

`restore.sh` reads `manifest.json`, recreates each named volume, extracts its
contents, restores compose files, and rehydrates bind-mount data. After restore it
prints any bind mounts that were **not** captured (network mounts, BIND_IGNORE
entries) as a reminder to re-provision them before `docker compose up -d`.

Schema-1 archives (volumes only, from older backups) are fully supported.

### Remote retention for stacks

Add a lifecycle rule for each node's `docker/` prefix (see
`lifecycle-policy.example.json`, which includes a `srv-1-docker-retention`
example) using the node's `REMOTE_RETENTION_DAYS`.

## Migrating from v0.1.0 to v0.2.0

v0.2.0 adds multiple backup targets and Docker Compose backups. The **host backup
keeps working with no config changes**, but the Prometheus **metrics were
restructured**, so the dashboard, alert rules, and any custom queries must be
updated in lockstep.

### Config — no action required (backward compatible)

- Your existing `secrets.env` with `DEST_URL` / `SAS_TOKEN` keeps working via a
  compatibility shim: when no `targets/*.conf` exist, a single `azure` target is
  synthesised automatically. `backup.conf` is unchanged.
- **Recommended (optional):** migrate to explicit target files so you can add more
  destinations and see per-target metrics:

  ```bash
  sudo mkdir -p /etc/linux-backups/targets
  sudo install -m 600 conf/targets/azure.example.conf \
      /etc/linux-backups/targets/azure.conf
  # move DEST_URL / SAS_TOKEN from secrets.env into azure.conf, then optionally
  # add /etc/linux-backups/targets/onsite.conf (TYPE=rsync) for a second target.
  ```

  `PROM_GTW` stays in `secrets.env`. Verify each target with
  `sudo backup.sh --check-targets`.

- **Docker Compose backups (opt-in, new):** create
  `/etc/linux-backups/docker-backup.conf` (see [Docker Compose
  backups](#docker-compose-backups)) and add a separate cron entry for
  `docker-backup.sh`. Nothing runs until you configure `STACKS`.

### Metrics — breaking changes (host backup, `job="linux_backup"`)

| v0.1.0 | v0.2.0 | Note |
| --- | --- | --- |
| `backup_azcopy_rc` | `backup_target_rc{target}` | **Renamed + labelled.** The old name is gone. |
| `backup_success` = tar && integrity && upload | `backup_success` = tar && integrity only | **Semantics narrowed.** Delivery moved out. |
| — | `backup_all_targets_success` | New: 1 iff every target received the archive. |
| — | `backup_target_success{target}` | New: per-target delivery. |
| — | `backup_target_{duration_seconds,bytes,pruned_files,last_success_timestamp_seconds}{target}` | New per-target gauges. |
| `backup_last_success_timestamp_seconds` = archive+upload | same name, now = archive + **all** targets | Slightly stricter; unchanged for a single target. |

**Impact:** an old alert on `backup_success == 0` no longer fires on an upload
failure — that is now `backup_target_success == 0` / `backup_all_targets_success == 0`.

### Dashboard & alerts — redeploy together with the scripts

- **Dashboard:** re-import [`dashboards/linux-backups.json`](dashboards/linux-backups.json).
  The "azcopy rc" panel is replaced by an all-targets health column, and new
  per-target and per-stack panels were added.
- **Alerts:** redeploy [`alerts/linux-backups-rules.yaml`](alerts/linux-backups-rules.yaml).
  New rules: `LinuxBackupTargetFailed`, `LinuxBackupTargetStale`,
  `DockerBackupFailed`, `DockerBackupStale`, `DockerBackupUnmanagedStack`,
  `DockerBackupTargetFailed`. `LinuxBackupFailed`
  now reflects an archive failure only; `LinuxBackupStale` reflects
  fully-replicated staleness.

### Upgrade checklist

1. Merge/deploy the new scripts (self-update pulls `lib.sh` automatically).
2. Re-import the Grafana dashboard JSON.
3. Redeploy the Prometheus alert rules (`promtool check rules …` first).
4. Fix any custom queries referencing `backup_azcopy_rc` or relying on the old
   `backup_success` meaning.
5. (Optional) migrate `secrets.env` → `targets/azure.conf`; run
   `backup.sh --check-targets`.
6. (Optional) set up `docker-backup.conf` + cron for Docker Compose backups.

## Requirements


`bash`, `git`, `tar`, `gzip`, `find`, `curl`, and
[`azcopy`](https://learn.microsoft.com/azure/storage/common/storage-use-azcopy-v10)
on each host. GNU `tar` is required (the Docker Compose backup uses
`--transform` / `--append`). The Docker Compose backup additionally needs the
`docker` CLI (with the Compose plugin) and access to the Docker daemon.
