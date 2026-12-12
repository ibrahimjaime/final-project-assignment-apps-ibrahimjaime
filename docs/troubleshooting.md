# Troubleshooting

Logs: `journalctl -t data-logger -f` (systemd), `grep data-logger /var/log/syslog`
(Ubuntu) or `logread -f` (BusyBox).

| Symptom | Cause and fix |
|---|---|
| `libserialport.h: No such file or directory` | Install `libserialport-dev`. |
| `sqlite3.h: No such file or directory` | Install `libsqlite3-dev`. |
| `ceedling not found` | `sudo gem install ceedling -v 1.2.2` |
| `error: cannot initialise database` | The directory is missing or not writable. Create it or pass `-b`. |
| `error: -n must be an integer with 0 < N < 1000` | Use a value from 1 to 999. |
| No rows in the database | Send `SIGUSR1`. Rows then appear after every `N` samples (default 900) or on `SIGUSR2`. |
| Running, but no data | Check the `-p` path and `dialout` group membership. A device that cannot be opened is retried silently. |
| `could not write pidfile` | Run as root. |

For Yocto and Raspberry Pi build problems, see the
[Yocto repository](https://github.com/ibrahimjaime/final-project-assignment-ibrahimjaime).
