GearBeacon checks for releases and prepares backups, but **never silently downloads or installs an application update**. Choose the target version and follow the procedure for the installation you actually use.

## Prepare every update

1. Open **Check for updates**, review release notes and schema/recovery requirements, and confirm the running version/build in **Settings > Operations**.
2. Select **Prepare safe update**. It flushes current regional state and creates a validated pre-update SQLite backup.
3. Confirm the backup succeeded, retain its matching `secrets.key`, and test recovery. Keep a recovery copy outside the application directory; a secondary copy helps with primary-disk failure.
4. Run the applicable update procedure below. Use a version such as `1.2.0`, without a leading `v`, for helper arguments.
5. Restart GearBeacon and refresh the browser. Verify the version/build, database health, watches, collection plans, fresh region checks, and notification configuration.

Do not replace a running executable or let two instances share the data directory. A refreshed browser alone does not activate a new backend or database migration.

## Installed Windows task

From the extracted standalone package, in elevated PowerShell:

```powershell
.\update-windows.ps1 -Version 1.2.0 -BackupConfirmed
```

Use your reviewed target version. The helper downloads the matching Windows archive, verifies SHA-256, stops the `GearBeacon` scheduled task, replaces the application binary/web/manifest, and starts the task. Its default application path is `%ProgramFiles%\GearBeacon`; use `-InstallDir` if installed in a supported custom location.

## Installed macOS or Linux service

From the extracted standalone package:

```bash
./update-mac-linux.sh 1.2.0 --backup-confirmed
```

The helper selects the operating system and architecture, downloads/verifies the matching archive, and uses administrative commands to stop the daemon/service, replace the binary/web/manifest, and restart. Its installed paths are `/usr/local/lib/gearbeacon` on macOS and `/opt/gearbeacon` on Linux.

Native helpers update application files. They do not automatically re-run every installer or replace all service/helper configuration. Review release notes for deployment changes and apply an updated installer deliberately when required, preserving custom configuration and data.

The checksum establishes consistency with the release's checksum file; it is not a native code signature. SBOM and GitHub provenance are separate release metadata.

## Portable standalone installation

After preparing the backup, stop the foreground process. Download and verify the target platform archive, extract it into a fresh application directory, and start its executable with the same intended data-path configuration. Keep the executable, `web`, and manifest together.

The native service updaters target installed services/tasks; they are not required for a portable copy. Retain the previous application package for rollback, and leave external live data in its existing location unless intentionally migrating it.

## Source checkout or source archive

After backup preparation and stopping the process, update a clean checkout of your intended branch with:

```bash
git pull --ff-only
```

If local changes or divergence prevent this, preserve them and review the difference before updating; do not discard them to force a pull. For a fixed published version, use its complete verified source archive in a fresh directory instead. Published compiled output can run without rebuilding; local TypeScript changes require the documented build/check workflow.

Restart using the launchers included with that checkout/archive. The v1.2.0 source ZIP has root-level launchers, while the current checkout uses `launchers/`; see [Source installation](https://github.com/alexphillips-dev/GearBeacon/wiki/Source-Installation).

## Docker / NAS

Keep the same Compose project and persistent data volume. Set the reviewed target tag in the project's `.env` first:

```dotenv
GEARBEACON_IMAGE_TAG=1.2.0
```

Then, after successful backup preparation:

```bash
docker compose pull gearbeacon
docker compose up -d --no-deps gearbeacon
docker compose ps
```

Alternatively, from the Compose project directory use the repository helper:

```bash
./deploy/update-docker.sh 1.2.0 --backup-confirmed
```

The helper exports the requested tag for **that invocation only**. Keep the tag in `.env` or your equivalent persistent Compose configuration so later commands retain it. Do not remove/recreate the data volume or use `down -v` for an update.

## Rollback

1. Stop the upgraded process/service/container and preserve its stopped database/sidecars and logs as a separate recovery set.
2. Select the previous known-good application or image version.
3. Restore the tested **pre-upgrade database compatible with that version**, retaining the matching `secrets.key`. Avoid mixing old WAL/SHM sidecars with the restored snapshot.
4. Start the previous version and verify integrity, owner access, watches, rules, and channels.

GearBeacon 1.2.0 uses **schema v11** and **recovery export format v7**. An older build that lacks support cannot open that database/export. Rolling back only the executable/image is insufficient. A rollback to an earlier backup also rolls saved state back to the time of that backup.

Detailed data locations and restore safeguards are in [Backups and recovery](https://github.com/alexphillips-dev/GearBeacon/wiki/Backups-and-Recovery). If an update fails before completion, inspect Operations/startup logs and preserve the backup before retrying.
