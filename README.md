# Data Logging System

[![app-tests](https://github.com/ibrahimjaime/-final-project-assignment-apps-ibrahimjaime/actions/workflows/app-tests.yml/badge.svg?branch=master)](https://github.com/ibrahimjaime/-final-project-assignment-apps-ibrahimjaime/actions/workflows/app-tests.yml)

A Raspberry Pi 4 daemon that reads vehicle telemetry (one JSON object per line)
from a USB serial device, buffers it in RAM and saves it to SQLite in batches.
Logging is controlled at runtime with POSIX signals.

- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Native build](#native-build)
- [Tests](#tests)
- [Build for the Raspberry Pi 4](#build-for-the-raspberry-pi-4)
- [Project structure](#project-structure)
- [More documentation](#more-documentation)

## Quick start

On Ubuntu 24.04:

```sh
sudo apt update
sudo apt install -y git build-essential libsqlite3-dev libserialport-dev sqlite3
git clone https://github.com/ibrahimjaime/-final-project-assignment-apps-ibrahimjaime.git data-logger-apps
cd data-logger-apps
make
./data-logger -p /dev/ttyACM0 -b /tmp/telemetry.db
```

The program prints its PID. From a second terminal:

```sh
kill -USR1 <pid>   # START logging. Deletes all previously stored data.
kill -USR2 <pid>   # STOP logging and save what is still in RAM
kill -TERM <pid>   # exit
```

The program starts even if the serial device is absent, and keeps retrying.

## Prerequisites

### Native build

| Package | Purpose |
|---|---|
| `git` | clone the repository |
| `build-essential` | `gcc` and `make` |
| `libsqlite3-dev` | SQLite headers and library (3.37 or newer, for `STRICT` tables) |
| `libserialport-dev` | serial port headers and library |
| `sqlite3` | optional: inspect the database |

[cJSON](https://github.com/DaveGamble/cJSON) (MIT) is included in `vendor/cjson/`.

### Unit tests

Ruby 3.0 or newer and Ceedling 1.2.2:

```sh
sudo apt install -y ruby
sudo gem install ceedling -v 1.2.2 --no-document
```

### Serial device access

```sh
sudo usermod -aG dialout $USER    # log out and back in afterwards
ls -l /dev/serial/by-id/          # stable name of your adapter
```

The port is opened at 115200 baud, 8N1, without flow control. Prefer the
`/dev/serial/by-id/...` path: `/dev/ttyACM0` can change after a reconnect.

## Native build

```sh
make          # produces ./data-logger, objects in build/
make clean    # removes build/, build_test/ and the binary
```

Warnings are errors (`-Werror`). The Makefile does not track header changes, so
run `make clean` after editing a file in `include/`.

### Options

| Option | Meaning | Default |
|---|---|---|
| `-d` | run as a background daemon | off |
| `-p <path>` | serial device | `/dev/ttyACM0` |
| `-b <path>` | database file | `/var/lib/telemetry/telemetry.db` |
| `-n <N>` | samples per database transaction, `0 < N < 1000` | `900` |

The database directory must already exist. For the default path:

```sh
sudo mkdir -p /var/lib/telemetry
sudo chown $USER /var/lib/telemetry
```

With `-d`, always give `-b` an absolute path, because the daemon changes its
working directory to `/`. Writing `/var/run/data-logger.pid` needs root.

## Tests

```sh
make test                      # all unit and mock tests
ceedling test:ring_buffer      # a single module
```

Tests run on the development computer, not on the Pi, with AddressSanitizer and
UndefinedBehaviorSanitizer enabled. CI runs `make` and `make test` on every push
([workflow](.github/workflows/app-tests.yml)).

## Build for the Raspberry Pi 4

The Yocto image, the BitBake recipe for this application and the deployment
steps are documented in the
[Yocto repository](https://github.com/ibrahimjaime/final-project-assignment-ibrahimjaime).

## Project structure

```
.
├── .github/workflows/app-tests.yml   CI: build and tests
├── Makefile                          build, test and clean targets
├── project.yml                       Ceedling (test) configuration
├── include/                          public headers
├── src/
│   ├── main.c                        arguments, signals, main loop
│   ├── config.c                      validation of -n
│   ├── daemon.c                      double-fork daemonization
│   ├── logger.c                      syslog setup
│   ├── pidfile.c                     PID file
│   ├── serial_reader.c               serial reader thread, reconnection
│   ├── telemetry.c                   JSON parsing
│   ├── ring_buffer.c                 1000-record RAM buffer, drops oldest
│   ├── writer.c                      persistence thread
│   └── db.c                          SQLite access
├── db/                               schema.sql and design notes
├── scripts/                          init script, schema validation
├── tests/                            unit tests (config, ring buffer, telemetry, writer)
└── vendor/cjson/                     bundled JSON library
```

## More documentation

- [Runtime behaviour and database](docs/runtime.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Contributing](CONTRIBUTING.md)
- [Database schema](db/README.md)