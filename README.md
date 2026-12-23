# rotateit

Rotate a log daily and keep every day as a dated gzip archive, by writing a logrotate config for it.

```
/var/log/myapp/archives/
└── 2026/
    └── 12/
        ├── 03-myapp.log.gz
        └── 04-myapp.log.gz
```

rotateit only writes files to `/etc/logrotate.d`. The rotation itself is done by logrotate's normal daily run (`/etc/cron.daily/logrotate`, Alpine's `/etc/periodic/daily/logrotate`, or `logrotate.timer` on systemd). rotateit warns if it can't find any of them.

## Install

System-wide (installs to `/opt/rotateit`, available to all users as `rotateit`):

```sh
curl -fsSL https://github.com/zharfanug/rotateit/releases/latest/download/install.sh | sudo sh
```

Current user only (installs to `~/.local/rotateit`, no root needed; adding configs still needs root):

```sh
curl -fsSL https://github.com/zharfanug/rotateit/releases/latest/download/install.sh | sh
```

No curl? Use `wget -qO- <url> | sh` instead.

The installer uses the bash build when bash is available and the POSIX `sh` build otherwise, and verifies the download against its published SHA-256 checksum. Requires `logrotate` and `gzip`.

## Usage

```
rotateit add NAME -f LOG_PATH [-z ARCHIVE_DIR] [-r DAYS] [-c LEVEL] [-y]
rotateit ls
rotateit rm NAME
rotateit -x NAME
```

| Command | Description |
|---|---|
| `add NAME` | Create or replace `/etc/logrotate.d/NAME` (root) |
| `ls` | List rotateit configs |
| `rm NAME` | Remove a rotateit config; archives are kept (root) |
| `-x NAME` | Dry run: show what logrotate would do with the config |

| `add` option | Description |
|---|---|
| `-f LOG_PATH` | Absolute path of the log. A glob is allowed: quote it, `-f '/var/log/app/*.log'` |
| `-z ARCHIVE_DIR` | Where archives go (default: `<log dir>/archives`) |
| `-r DAYS` | Delete archives older than `DAYS` (default: keep forever) |
| `-c LEVEL` | gzip level 1–9 (default: 9) |
| `-y` | Replace an existing config without asking |

| Option | Description |
|---|---|
| `-U` | Update to the latest release |
| `-v`, `--version` | Show version |
| `-h`, `--help` | Show help |

`NAME` may contain letters, digits, `_` and `-`.

### Examples

```sh
sudo rotateit add myapp -f /var/log/myapp/myapp.log
sudo rotateit add web -f '/var/log/web/*.log' -r 30 -c 6
rotateit ls
rotateit -x web
sudo rotateit rm web
```

```
$ rotateit ls
NAME   LOG                          KEEP     ARCHIVE
myapp  /var/log/myapp/myapp.log     forever  /var/log/myapp/archives
web    /var/log/web/*.log           30d      /var/log/web/archives
```

## How it rotates

Every day logrotate rotates the log, compresses the copy, and rotateit's hook moves it to `ARCHIVE_DIR/YYYY/MM/DD-<file>.gz`:
- A second rotation on the same day gets a time suffix instead of overwriting.
- With `-r`, older archives are deleted.
- Empty month and year folders are removed.
- An empty log is skipped that day.

If the log's folder can be written by a non-root user or group, logrotate refuses to rotate it unless the config says which user to rotate as. rotateit adds that `su <owner> <group>` line for you.

Glob paths can't contain spaces. Plain paths can.

Log and archive paths can't contain `"`, `$`, `` ` ``, `\` or line breaks: logrotate runs the archive step as a shell script, where these characters would act as code.

## Update

```sh
sudo rotateit -U   # system-wide install
rotateit -U        # current-user install
```

## Uninstall

```sh
sudo rotateit rm NAME                           # for each config, see: rotateit ls
sudo rm -rf /opt/rotateit /usr/local/bin/rotateit   # system-wide
rm -rf ~/.local/rotateit                        # current user
```

## License

[GPL-3.0-or-later](LICENSE)
