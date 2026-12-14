# Source provenance — RC.2

- Upstream: `splitti/MuPiBox-NG-DEV` (private)
- Branch: `feat/classic-ng-migration-20261213`
- Commit: `6237bf027b15ae17eb0032fc5672193f43b382ca`
- Artifact: `mupibox-ng-1.1.0-migration-rc.2-linux-arm64.tar.gz`
- Checksum: `SHA256SUMS`
- Converter source: `cmd/mupibox-classic-migrate/`, `internal/classicmigration/`, dependent NG store/server/provider packages.
- The upstream checkout is left unchanged. Build the matching native converter with `go build -o /tmp/mupibox-classic-migrate ./cmd/mupibox-classic-migrate` from that checkout.
- Offline checks: `go test ./internal/classicmigration`, `MUPIBOX_MIGRATION_CONVERTER=/tmp/mupibox-classic-migrate bash scripts/migrate-classic-to-ng.sh --self-test`, `python3 scripts/test-restore-classic-image.py`, `bash -n scripts/migrate-classic-to-ng.sh`.
- Real device migration, reboot, recovery and package cleanup remain unverified.
