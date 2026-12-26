# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.6.12] - 2026-12-26

### Changed

- **`b3log/siyuan:v3.8.12` moved to `b3log/siyuan:v3.9.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.11] - 2026-11-25

### Changed

- **`b3log/siyuan:v3.8.11` moved to `b3log/siyuan:v3.8.12`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.10] - 2026-11-20

### Changed

- **`b3log/siyuan:v3.8.10` moved to `b3log/siyuan:v3.8.11`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.9] - 2026-11-11

### Changed

- **`b3log/siyuan:v3.8.9` moved to `b3log/siyuan:v3.8.10`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.6.8] - 2026-10-29

### Changed

- **`b3log/siyuan:v3.8.8` moved to `b3log/siyuan:v3.8.9`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.7] - 2026-10-20

### Changed

- **`b3log/siyuan:v3.8.7` moved to `b3log/siyuan:v3.8.8`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **The data archive is read back before it is called a backup.** The loop renamed the `.partial` archive after `gzip -t`, which tests the compression and nothing inside it: a tar stream tar cannot read, compressed without error, passes. It now lists the whole archive with `tar -tzf` first, and one that does not list is kept as `.failed`. The fleet's conformance rule asks for this read-back and had not been reading this repository's backup loop at all: it did not recognise `tar -C … -zcpf`.
- **What a restore sets aside stays inside the volume.** Here that is `temp`, `.siyuan/history`. Moved through the backups container's `/tmp`, each kept path was copied into the container's own layer and out again; inside the volume a move is a rename and nothing is copied, however large the kept paths are.
- **The restore no longer hands the data root to root.** `siyuan-restore-data.sh` put the paths it sets aside back with `cp -a /tmp/restore-keep/. <root>/`, which copies the directory's own owner and mode onto the data root, and the restored database was then given that owner. SiYuan's entrypoint runs `chown -R` over its workspace on every start, so it repaired the owner itself and no restore of this template was broken. Kept paths now go back one by one, and nothing is copied over the root. Found by the AnythingLLM template's first restore test, where an application running as uid 1000 came back unable to write.

## [1.6.6] - 2026-10-15

### Changed

- **`b3log/siyuan:v3.8.6` moved to `b3log/siyuan:v3.8.7`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.6.5] - 2026-09-29

### Changed

- **`b3log/siyuan:v3.8.5` moved to `b3log/siyuan:v3.8.6`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.4] - 2026-09-23

### Fixed

- **The restore merged instead of restoring, and CI never ran it.** It
  unpacked the archive over the live data, and tar does not delete, so files
  created after the backup survived the restore. The end-to-end test did the
  clearing itself, which is how it passed while the shipped script merged. The
  script also carried the compose project, the backup directory and both
  backup names as literals. It now takes every path and name from the running
  backups container, accepts the timestamp as an argument, stops every service
  that writes what it restores, clears what the archive holds while keeping
  what the archive leaves out on purpose, and starts the services again
  whatever happens. CI runs it.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.6.3] - 2026-09-22

### Changed

- **`b3log/siyuan:v3.8.4` moved to `b3log/siyuan:v3.8.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.2] - 2026-09-17

### Changed

- **`b3log/siyuan:v3.8.3` moved to `b3log/siyuan:v3.8.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.
- **`b3log/siyuan:v3.8.2` moved to `b3log/siyuan:v3.8.3`** (automated: the freshness check reported the lag, the deploy job booted the stack on the new image before this landed).

one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

### Added

- **`tests/e2e-backup-restore.sh`**: scenarios against the live stack,
  run by CI on every push: the required-variable guard fires, a backup
  set is produced, the archive is readable, a cycle that cannot
 write its archive is reported as `FAILED`, **restore 
  replaces the data** (the application is stopped, the baseline archive is unpacked over the data directory, and a file created after the baseline is gone), and pruning removes only old files.

## [1.3.0] - 2026-09-02

### Added

- **A `backups` service** for the whole workspace: notebooks, assets, plugins: on a loop it takes a `tar.gz` of the rest of the data directory (live database files excluded), logs `OK` or `FAILED` per artefact (a failed archive is kept as `.failed`), and prunes only its own files. Schedule knobs (`SIYUAN_BACKUP_INIT_SLEEP`, `SIYUAN_BACKUP_INTERVAL`, `SIYUAN_BACKUP_PRUNE_DAYS`, path and names) have defaults listed in `.env.example`.
- **`siyuan-restore-data.sh`**: interactive restore of a backup set: stops siyuan, unpacks the data archive, restores each database copy, starts siyuan.
- CI waits for the first backup cycle and proves the archives are readable.

## [1.2.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.1.0] - 2026-09-02

### Added

- **`update.sh`**: unattended updates to the newest tagged release,
  and nothing else: a tag is cut only after CI has booted the pinned
  images and passed the smoke tests, so "update to the latest tag" means
  "update to a combination a machine has already run". It refuses to
  cross a major version on its own (`--allow-major` after reading the
  notes), refuses a checkout with local modifications, and supports
  `--dry-run`. Put it on a cron timer for hands-off minor/patch updates.

## [1.0.0] - 2026-09-01

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Fixed (the container restart-looped on current SiYuan)

- **The kernel invocation was outdated**: SiYuan v3.8 made the kernel a
  subcommand CLI, so the old `--accessAuthCode` flag just printed the
  help text and the container restarted forever. The compose now runs
  `serve` and passes the access code via `SIYUAN_ACCESS_AUTH_CODE`;
  your `SIYUAN_AUTH_CODE` value in `.env` keeps working unchanged.

### Changed

- **SiYuan pinned to v3.8.2 by `tag@sha256:digest`** in the compose
  `x-images` block. `git pull` delivers the tested version;
  `SIYUAN_IMAGE_TAG` in `.env` overrides deliberately.
- `SIYUAN_AUTH_CODE` is required with a fail-fast guard; the timezone has
  a default.

### Added

- **Deployment Verification workflow**: actionlint; a Trivy scan of the
  pinned image; weekly `check-pin-freshness` (digest drift + SiYuan
  release lag); and a deploy-and-test job that boots the kernel and
  requires it to answer on its port.
- `.env.example`; `.gitignore` for `.env` and the workspace data.

[Unreleased]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.6.3...HEAD
[1.6.3]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/siyuan-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/siyuan-docker-compose/releases/tag/v1.0.0
