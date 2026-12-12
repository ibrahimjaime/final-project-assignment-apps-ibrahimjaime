# Database schema

One table, `telemetry`, with one row per record. The daemon creates it at startup.

- Definition: [`schema.sql`](schema.sql). `src/db.c` holds its own copy of the
  same SQL, so change both together.

| Column | Type | Meaning |
|---|---|---|
| `id` | INTEGER PRIMARY KEY AUTOINCREMENT | row id |
| `seq` | INTEGER NOT NULL UNIQUE | RAM buffer sequence number; gaps mean lost samples |
| `ts` | REAL | source timestamp in milliseconds |
| `created_at` | INTEGER | insert time, Unix seconds UTC |
| `pitch`, `roll`, `yaw` | REAL | attitude |
| `vel_lon`, `vel_lat`, `v` | REAL | speed |
| `lon`, `lat` | REAL | position |

## Design decisions

- Two timestamps: `ts` comes from the source, `created_at` from the device clock,
  which can be wrong on a board without an RTC.
- `STRICT` table: values of the wrong type are rejected (SQLite 3.37 or newer).
- Indexes on `ts` and `created_at` support time-range queries.
- `user_version = 1` identifies the schema version.