# home-assistant

Household smart-home stack: Home Assistant core, a loopback-only mosquitto
MQTT broker, and ring-mqtt (Ring integration). Deployed on **robstinybox**
by the unified engine off this repo's `compose.yaml` -- see the header
comment there for the per-service rationale (host network for mDNS/SSDP
discovery, MQTT on localhost).

This is a one-time **migration from the NAS**, not a fresh install -- HA's
config (including its git history) moves over as-is. Full cutover runbook:
Obsidian `Tech-Learning/Wave3-HA-Cutover`. This file covers only the
bring-up mechanics that live with the stack.

## Pre-cutover: directory + copy

Run on the box, as `svc` (or via `sudo -u svc`):

```
mkdir -p /home/svc/appdata/homeassistant /home/svc/appdata/ring-mqtt /home/svc/appdata/mosquitto
```

Then rsync each NAS config dir over (commands + exact flags in the
runbook's §C -- this is done from the box, over the NAS's SSH port 7600,
excluding HA's `backups/` and rotated logs, which are handled separately
below), followed by `chown -R svc:svc` on both destination trees.

## Backups

HA writes its `Settings > Backups` archives to the box's own disk, at
`${APPDATA_ROOT}/homeassistant/backups` (HA's default `/config/backups`;
gitignored in the config repo). The nightly `box-backup` DAG's
`ha-backup-archive` step (`dagu-dags/scripts/ha_backup_archive.py`) moves
them to `/mnt/nasdata/backups/home-assistant` on the NAS's redundant
disks, leaves only the newest on the box, and keeps the newest 7
automatic backups on the NAS. A backup therefore reaches the NAS up to a
day after HA makes it.

The stack binds nothing on the NAS on purpose: HA has to start when the
NAS is down or still booting, and a bind source on an NFS mount that
isn't serving fails the container start. With the NAS down, HA keeps
backing up locally and only that DAG step goes red.

To restore from a backup that is only on the NAS, copy the tarball back
into `${APPDATA_ROOT}/homeassistant/backups` and HA lists it.

## Config edits required before the DNS flip

The copied `configuration.yaml` `http:` block and `.storage/core.config`
still point at the NAS (`trusted_proxies`, `internal_url`/`external_url`).
Both need editing to the box's addresses and the new `homeassistant.rig`
name **before** traffic is flipped to it -- exact values are in the
runbook, not duplicated here since they're one-time edits, not stack
config.

## Git remote

The config dir is a `homeassistant-config` git checkout whose origin is
`git@forgejo.rig-homeassistant-config:robg/homeassistant-config.git` --
Forgejo SSH on `:2222` with svc's single-repo deploy key
(`dagu-dags/scripts/bootstrap-robstinybox.sh` §8c converges it). The repo is
unprotected on Forgejo (a nightly snapshot of live state, not authored
source) and push-mirrors to its GitHub twin. The nightly autocommit is
`dagu-dags/dags-robstinybox/ha-git-backup.yaml`.

## Rollback

`docker start` the NAS's original `homeassistant`/`ring-mqtt`/
`eclipse-mosquitto` containers (stopped, never removed, at cutover) and
flip DNS back. Full steps: runbook §E.
