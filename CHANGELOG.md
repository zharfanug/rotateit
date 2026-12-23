# Changelog

## v1.0.1 - 2026-12-24

### Fixed
- `add` refuses log and archive paths (`-f`, `-z`) that contain `"`, `$`, `` ` ``, `\` or a line break. Before, these went unchecked into the script logrotate runs after each rotation: `$(...)` in a path ran as a command, and archives could land in a different folder.
- `ls` warns about existing configs whose paths contain these characters. Replace them with `rotateit add NAME ... -y`.

## v1.0.0 - 2026-12-04

First release as a standalone tool (previously part of linux-helper).

### Added
- Install with one command: system-wide to `/opt/rotateit` (linked as `/usr/local/bin/rotateit`) or per user to `~/.local/rotateit`.
- Bash and POSIX `sh` builds; the installer picks one and verifies its SHA-256 checksum.
- `-U` to update, `-v` to show the version.
- Logs in folders writable by a non-root user or group now rotate: rotateit adds the `su` line logrotate requires.
- `ls` shows the archive folder.

### Changed
- Commands are now `add NAME -f PATH`, `ls`, `rm NAME` and `-x NAME` (were `-a`, `-l`, `-rm`, `-x`). The gzip level option is `-c` (was `-co`).
- A second rotation on the same day keeps both archives instead of overwriting.
- Empty logs are skipped for the day instead of producing an empty archive.
- Configs are always created readable by all users (`644`), whatever the umask.
- Also recognises Alpine's daily schedule and systemd's `logrotate.timer`.
- Without `-y`, replacing a config when rotateit can't ask is refused.

### Compatibility
- Configs made by the previous rotateit are listed and can be removed.
