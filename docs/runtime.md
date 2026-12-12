# Runtime behaviour

## Signals

| Signal | Action |
|---|---|
| `SIGUSR1` | START: **deletes all stored data** (database and RAM buffer), then saves samples |
| `SIGUSR2` | STOP: saves everything still in RAM, then stops saving |
| `SIGINT`, `SIGTERM` | saves pending samples if logging, closes the database, exits with code 0 |

The program does not log until it receives START.

## Input format

One JSON object per line. All fields are required and numeric:

```json
{"pitch": 0, "roll": -1, "yaw": -2, "gnss_lon": -58.38, "gnss_lat": -34.60,
 "gnss_vel_lon": 0.0, "gnss_vel_lat": 0.0, "gnss_v": 0.0, "ts": 10.0}
```

(Shown on two lines here; send it as one.) Invalid lines are discarded.

## Data flow

```
serial_reader.c -> telemetry.c -> ring_buffer.c -> writer.c -> db.c
(reader thread)    (parse)        (RAM, 1000)      (writer thread) (SQLite)
```

- The writer commits every `N` samples (`-n`) in one transaction. Samples not yet
  committed are lost if power fails.
- A failed transaction is rolled back and retried.
- When the buffer is full the oldest record is overwritten. The writer logs
  `OVERRUN` and the loss shows as a gap in `seq`.
- SQLite uses `journal_mode=WAL` and `synchronous=NORMAL`.

## Inspecting the database

```sh
DB=/var/lib/telemetry/telemetry.db
sqlite3 $DB "SELECT COUNT(*) FROM telemetry;"
sqlite3 -header -column $DB "SELECT * FROM telemetry ORDER BY seq DESC LIMIT 10;"
sqlite3 $DB "SELECT MAX(seq)-MIN(seq)+1-COUNT(*) AS gaps FROM telemetry;"
sqlite3 -csv -header $DB "SELECT * FROM telemetry;" > /tmp/telemetry.csv
```

## Manual acceptance test

With the daemon running and telemetry arriving:

1. `kill -USR1 <pid>`: the row count grows in steps of `N`.
2. `kill -USR2 <pid>`: the count equals `saved X samples` in the log and `gaps` is 0.
3. `kill -USR1 <pid>`: the table is emptied and grows again.
4. `kill -TERM <pid>`: the log shows `writer: exit: saved X samples` and
   `/var/run/data-logger.pid` is removed.
5. `data-logger -n 1000` prints an error and exits with code 1.
