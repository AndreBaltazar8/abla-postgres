# Abla Postgres

Abla Postgres is a PostgreSQL client written in
[Abla](https://github.com/AndreBaltazar8/ablac) for Abla Linux services. It
speaks the PostgreSQL v3 wire protocol directly, so applications do not need
`libpq`, a C wrapper, or a language-specific sidecar.

The current release includes:

- extended-protocol parameterized queries (`$1`, `$2`, ...);
- text and `NULL` parameters;
- named, nullable result cells;
- connection and read timeouts;
- reusable authenticated sessions for low-latency services;
- PostgreSQL server errors, SQLSTATE and explicit uncertain commit outcomes;
- transaction state retained across transport failures, including the session bridge;
- trust, cleartext password, MD5 challenge-response, and SCRAM-SHA-256
  authentication;
- RFC-compatible SHA-256/HMAC/PBKDF2 proofs from `abla/crypto`, with server-signature
  verification;
- TLS, by its own import (abla/tls/pure: no OpenSSL, no libc);
- pipelines and an optional prepared statement cache;
- an async pool;
- environment-based configuration; and
- numeric IPv4 plus Docker/Icy service-name resolution.

## Start

With [Abla](https://abla.dev) installed, make a project and add the package:

```sh
ablac new my-app
cd my-app
ablac package add AndreBaltazar8/abla-postgres
```

The client opens sockets itself, so Abla asks you to approve its native code.
Review it (`.abla/packages/abla-postgres/source`), then add this to `abla.toml`:

```toml
[dependencyCompileCapabilities]
abla-postgres = ["trusted.native"]
```

Replace `src/main.ab` with this program:

```abla
import github("AndreBaltazar8/abla-postgres")
import "abla/io"

fun main: int {
    val database = pgClient(pgConfigFromEnvironment())
    val found = database.query("SELECT \$1::int + 1 AS answer", [pgText("41")])
    database.close()
    if (!found.succeeded) {
        println("query failed: ${found.error}")
        return 1
    }
    println("answer: ${found.first("answer")}")
    0
}
```

Without a server at hand, start one with Docker, then run the program:

```sh
docker run -d --rm --name my-app-db -e POSTGRES_PASSWORD=change-me -p 127.0.0.1:5432:5432 postgres:16-alpine
export POSTGRES_HOST=127.0.0.1 POSTGRES_DB=postgres POSTGRES_USER=postgres POSTGRES_PASSWORD=change-me
ablac run        # answer: 42
```

The server takes a few seconds to start; until then the program says it could
not connect.

In a checkout beside this one, import the source directly:
`import "../../abla-postgres/src/postgres.ab"`.

## Before you upgrade

- **A server that authenticates with `password` or `md5` needs an opt-in, or verified TLS.** The client no longer
  answers a request for the password itself, or for its MD5, unless `sslMode` is `verify-ca` or `verify-full`: whoever
  answers an unverified connection could ask for it. Move the server to `scram-sha-256` (PostgreSQL's default since 14),
  connect with `verify-full`, or set `PgConfig.passwordAuthentication` (or `POSTGRES_PASSWORD_AUTHENTICATION`) to
  `always` for the old behaviour. The refusal says which.
- **`sslMode` defaults to `prefer`**, as libpq's: with the `tls` subpath added, the client asks every server for TLS
  and uses it when offered, and plain text otherwise. Set `disable` to keep never asking.
- **A query's rows are bounded** by `PgConfig.maximumResultBytes`, 256 MiB by default: a larger result fails with an
  error naming the option.


## Configuring from a URL

`pgConfigFromUrl("postgres://user:password@host:port/database?sslmode=verify-full&sslrootcert=/etc/ssl/db.pem")` reads the
query by libpq's names: `sslmode`, `sslrootcert`, `channel_binding`, `target_session_attrs`, `hostaddr` and
`connect_timeout` (seconds), plus `password_authentication` for `PgConfig.passwordAuthentication`. Parts may be
percent-encoded. A URL with any other key, or a key without a value, gets a config that refuses to connect, with an
error that names the key, so a misspelt `sslmode` doesn't leave the connection at `prefer`.

## TLS

`import github("AndreBaltazar8/abla-postgres/tls")` and a call to `pgTlsEnable()` add it, and then
a `PgConfig`'s `sslMode` and `sslRootCert`, or `POSTGRES_SSLMODE` and `POSTGRES_SSLROOTCERT`, ask for it:

- `disable`: plain;
- `prefer`, the default (as libpq's): encrypted when the server offers TLS and the program has added it, with no
  check of who answers; plain text with a server that answers it has no TLS, or in a program without it;
- `require`: encrypted, with no check of who answers;
- `verify-ca`: the certificate chains to the CA file in `sslRootCert` (or `system`);
- `verify-full`: that, and it names `host`, as a name or as an address.

Only `prefer` falls back, and only when the server answers that it has no TLS: a server that offers TLS and then
fails the handshake gets an error, not a plain connection. Under `require` and the verify modes, a server without
TLS, a certificate that doesn't check out, or a program that asks without having added it gets an error. Neither
`prefer` nor `require` checks who answers, so the password itself is never sent there (see below). Nothing here links OpenSSL. The async pool uses the same TLS policy through nonblocking SSLRequest, handshake, authentication and query states. `detachConnection(slot)` transfers both the fd and its TLS handle for a dedicated LISTEN connection; copying only an fd is insufficient. A pool can receive `resolvedCandidates` from an off-loop resolver while retaining the original host names for certificate checks.

### Password and MD5 authentication

A server whose pg_hba.conf says `password` or `md5` asks the client for the password itself, or for its MD5. Whoever
answers the connection can ask the same in place of the server's SCRAM, so by default (`PgConfig.passwordAuthentication`
or `POSTGRES_PASSWORD_AUTHENTICATION` `verified`) the client answers only when sslmode is `verify-ca` or `verify-full`,
and otherwise refuses with an error that says so. `always` answers as libpq does by default; `never` refuses it over any
connection. SCRAM (`scram-sha-256`, PostgreSQL's default since 14) never sends the password and is not affected.

### Channel binding (SCRAM-SHA-256-PLUS)

Over TLS, SCRAM can bind the password exchange to the TLS connection (RFC 5802, `tls-server-end-point` of RFC 5929, which
is what PostgreSQL implements): a man in the middle that terminates TLS with its own certificate and relays the exchange
to the real server is refused by the server. `PgConfig.channelBinding` or `POSTGRES_CHANNEL_BINDING` takes libpq's
`channel_binding` values:

- `prefer`, the default: use `SCRAM-SHA-256-PLUS` when the connection is TLS and the server offers it, else plain
  `SCRAM-SHA-256` (and, over TLS, say so with the GS2 flag `y`, so that a server that did offer PLUS refuses a stripped
  offer);
- `require`: only PLUS. Without TLS, without PLUS in the server's offer, or with any other authentication (trust,
  password, MD5, plain SCRAM) the connection is refused;
- `disable`: plain `SCRAM-SHA-256`, never bound.

The binding needs a certificate whose signature has one hash (RSA PKCS#1 and ECDSA with SHA-256/384/512); an Ed25519
certificate has none, and then `prefer` uses plain SCRAM and `require` refuses. `tools/test-postgres.sh` runs PostgreSQL 16
through a TLS-terminating relay with another certificate (refused), a relay that strips PLUS from the offer (refused),
and one that leaves PLUS only (works).

## Hosts, failover and tunnels

`POSTGRES_HOST` accepts ordered comma-separated IPv4/DNS candidates, with an
optional `:port` per candidate (otherwise `POSTGRES_PORT`). Authentication,
TLS, and a writable-target probe share one connect deadline across candidates;
`POSTGRES_TARGET_SESSION_ATTRS=any` explicitly permits read-only connections.
The default is `read-write`. Async pool callers must supply `resolvedCandidates` for DNS names from a resolver outside the event loop; uncached names are refused immediately rather than blocking `query()` or `step(0)`. Numeric addresses and localhost need no lookup. A `25006` read-only error discards that session and
fails the operation; a later independent operation can select a writer. No SQL
is replayed during failover. `pgConfigWithTimeouts` retains this policy when
giving a checkpoint connection a separate budget. The bounded connector uses
IPv4/DNS and `/etc/hosts`, without invoking arbitrary blocking NSS resolvers.

For an SSH tunnel, the optional trailing `PgConfig.hostAddress` can set an
IPv4 TCP destination while `host` stays the logical DNS name used by verify-full
TLS and SNI. For example, use `host="pg.example.test"`, `port=55472`,
`hostAddress="127.0.0.1"`, `sslMode="verify-full"` and the server CA.
The override accepts exactly one logical host and a numeric IPv4 address;
malformed addresses, IPv6 and multi-host overrides are refused. Empty (the
default) retains ordinary resolution and multi-host behavior. Sync clients,
async pools and timeout/candidate copies preserve this separation; an explicit
override takes precedence over an async off-loop address cache. No TLS policy
is weakened, and this constructor field does not introduce an ambient
`PGHOSTADDR` environment override.

## Querying

Configuration follows the variables used by the official PostgreSQL image:

```sh
POSTGRES_HOST=database
POSTGRES_PORT=5432
POSTGRES_DB=my_app
POSTGRES_USER=postgres
POSTGRES_PASSWORD=change-me
```

For Docker/Icy secrets, set `POSTGRES_PASSWORD_FILE` to the mounted secret
path instead. A direct `POSTGRES_PASSWORD` takes precedence.

`POSTGRES_CONNECT_TIMEOUT_MS` and `POSTGRES_READ_TIMEOUT_MS` are optional and
default to 3000 and 5000 milliseconds. The read timeout is how long the client
waits for the next bytes of a reply, so a query that takes longer than it fails
unless the query gives its own: `client.query(sql, parameters, 60000)`, and
likewise as the last argument of `execute`, `pgQuery`, `pgExecute`,
`pgSessionQuery` and, on a pool, `query` and `execute`. A query that runs out
loses its connection. Outside an explicit transaction, the next operation can open
another; statements are never automatically replayed. PostgreSQL may keep
working on it, so set `statement_timeout` where that matters. A single message
over 16 MiB is refused with an error that says so, and also loses its connection.
So is a result whose rows add up to more than `PgConfig.maximumResultBytes` (default
256 MiB): no rows are returned, and larger results are read in pieces (`LIMIT`, a cursor).

```abla
import github("AndreBaltazar8/abla-postgres")

fun main: int {
    val database = pgClient(pgConfigFromEnvironment())
    val found = database.query(
        "SELECT id::text AS id, email FROM users WHERE email = \$1",
        [pgText("alex@example.com")]
    )
    database.close()
    if (!found.succeeded) {
        // found.error has the connection, protocol, or server error.
        1
    } else if (found.rows.size == 0) 2
    else if (found.first("email") == "alex@example.com") 0
    else 3
}
```

The dollar sign is escaped in Abla source (`\$1`) so that PostgreSQL receives
the literal placeholder. Values remain separate protocol fields and are never
concatenated into SQL.

For a long-running single-threaded service, retain a `PgClient` locally and use
`client.query(...)` or `client.execute(...)` for consecutive operations. It
authenticates lazily on the first query and reuses that connection until
`client.close()` or a transport failure. `pgQuery(config, ...)` and
`pgExecute(config, ...)` remain convenient one-shot calls.

Abla deliberately prevents mutable borrowing of a managed global. Servers that
need a process-wide session retain an immutable `PgSessionState` and replace it
with each returned state:

```abla
val first = pgSessionQuery(config, PgSessionState(), "BEGIN")
val written = pgSessionQuery(config, first.state, "UPDATE items SET ready=true")
val ended = pgSessionQuery(config, written.state, "COMMIT")
```

The bridge now requires the complete state instead of separate descriptor and
buffer arguments. Check every result before proceeding or reporting success.
Migrate existing callers to retain `reply.state`, including on
failure. It contains `descriptor`, `buffered`, and `transactionState`; retaining
only the socket loses the distinction between a fresh session and a disconnected
transaction. A server can also retain these three scalar fields separately and
construct the next `PgSessionState` from them.

### Transaction loss and uncertain outcomes

`BEGIN`/`START TRANSACTION` and PostgreSQL's `ReadyForQuery` transaction state
are tracked. Losing the connection during an open transaction, or before BEGIN
is fully acknowledged, makes later statements and COMMIT fail without opening a
replacement connection. Explicit `ROLLBACK` or `client.close()` resets that
logical session; a bridge caller must carry the reset's returned state. Calling
`connect()` cannot silently abandon a live transaction.

Always check COMMIT's result. PostgreSQL reports an aborted transaction's COMMIT
as a `ROLLBACK` command; the client returns `succeeded=false` and SQLSTATE `25P02`
for that case. Ordinary SQL errors retain their server SQLSTATE and drain the
protocol so rollback remains possible.

If a COMMIT acknowledgement is lost, `result.outcomeUnknown` is true. The write
may have committed: resolve it using application idempotency or a durable
operation identity before retrying. A subsequent local ROLLBACK resets the
disconnected client but returns failure with `outcomeUnknown=true`; it does not
claim the original commit rolled back. An interrupted simple-query script is
conservative for the same reason. An interrupted autocommitted request can also
have an unknown outcome, even though a later independent operation may reconnect.

The asynchronous pool follows the same rule: a running COMMIT with a lost reply
is uncertain, while an unsent queued COMMIT is not. A failed transaction's queued
operations fail together, and its transaction ID cannot be revived on a different
connection. Neither client replays database statements automatically.
Use the pool's `begin()`, `commit()` and `rollback()` methods for transaction
boundaries; raw boundary SQL through `pool.query()` is refused. After connection
loss, `ROLLBACK AND CHAIN` is refused rather than claiming a new transaction
started on a missing connection; use a simple rollback/reset, then a fresh BEGIN.

### Pipelines

`client.pipeline(statements, parameters)` (or `pgSessionPipeline` on the
session bridge) sends several statements and one Sync, so they cost one round
trip. PostgreSQL runs them in order until one fails and skips the rest; the
result is the last statement's, or the first failure. A pipeline may start a
transaction only with its first statement, and only while none is open; it
cannot end one. So `["BEGIN", "SELECT … FOR SHARE"]` opens a transaction and
takes the lock together, and a refused BEGIN means the statement never ran
(the session stays idle). A lost reply leaves the client lost, exactly like a
lost BEGIN, never autocommitted. Settings made by an earlier statement
(`set_config`) hold for the later ones.

```abla
val opened = client.pipeline(["BEGIN", "SELECT id FROM organizations WHERE id=\$1::uuid FOR SHARE"], [[], [pgText(org)]])
```

### Statement cache

`pgStatementCache(true)` (off by default) keeps, per connection, a prepared
statement for each SQL text used a second time; later calls only bind and run
it, skipping PostgreSQL's parse, analysis and planning (on a session check:
459 → 171 µs on localhost). A text seen once is never prepared, so SQL with
values written into its text can't fill it; at most 256 names per connection,
the least recently used closed on the server with the next request. DISCARD,
DEALLOCATE, RESET, SET ROLE/SESSION AUTHORIZATION/search_path and any
`script` empty it; a lost connection takes its cache with it.

After a schema change PostgreSQL re-plans prepared statements itself. Only a
statement whose own result columns come from `*` changes shape, and PostgreSQL
refuses to run it (SQLSTATE 0A000, "cached plan must not change result type"):

```sql
SELECT * FROM items                       -- refused after ALTER TABLE items ADD COLUMN
UPDATE items SET n=n RETURNING *          -- refused
SELECT json_agg(r)::text FROM (SELECT * FROM items) r              -- adapts: the new key appears
WITH u AS (UPDATE items SET n=n RETURNING *) SELECT row_to_json(u)::text FROM u   -- adapts
SELECT id, n FROM items                   -- unaffected; a renamed column is an error, never the old name
```

A refused or vanished (26000) statement is prepared again and run once when
nothing of the request has run and no transaction was open, or the
transaction was the request's own pipeline (rolled back first). Inside a
caller's transaction it fails with that SQLSTATE (`pgStatementStale(result)`),
the transaction aborted like after any error; never misaligned columns. Name
the columns instead of `*` where an old binary may meet a new schema.

Use `pgNull()` for a SQL null value:

```abla
val result = pgExecute(
    pgConfigFromEnvironment(),
    "UPDATE profiles SET nickname = \$1 WHERE user_id = \$2",
    [pgNull(), pgText("42")]
)
```

Useful result APIs are:

- `result.succeeded`, `result.error`, `result.sqlState`, `result.command`, and `result.outcomeUnknown`;
- `result.columns` and `result.rows`;
- `result.first("column")` for the first non-null string value; and
- `result.cell(row, "column")`, which returns a `PgValue` with `value` and
  `isNull`.

All PostgreSQL values currently use text format. `pgInt(value)` is provided as
a small checked decimal conversion helper.

## Icy deployment

Keep PostgreSQL private and give the Abla service the internal Icy DNS name:

```jsonnet
{
  name: 'my-app',
  machine: 'oxente',
  targets: {
    production: {
      envs: {
        POSTGRES_HOST: 'my-app_database',
        POSTGRES_DB: 'my_app',
        POSTGRES_USER: 'postgres',
        POSTGRES_HOST_AUTH_METHOD: 'scram-sha-256',
      },
      services: {
        api: {
          type: 'abla-prebuilt',
          object_path: 'build/server-prebuilt.o',
          port: 8080,
          envs: [
            'POSTGRES_HOST',
            'POSTGRES_DB',
            'POSTGRES_USER',
            'POSTGRES_PASSWORD_FILE',
          ],
        },
        database: {
          type: 'postgres',
          envs: [
            'POSTGRES_DB',
            'POSTGRES_HOST_AUTH_METHOD',
            'POSTGRES_PASSWORD_FILE',
          ],
        },
      },
    },
  },
}
```

Place `POSTGRES_PASSWORD_FILE: <strong password>` in
`secrets/production.yaml`; Icy mounts it and provides its path to both
services. Icy addresses the database as `<project>_<service>`, hence
`my-app_database`. The Postgres service template supplies a persistent
`pgdata` volume. Do not set `published_port` or `expose_ports` in production.

See [Icy deployment notes](docs/icy.md) and the
[wire-protocol design](docs/protocol.md) for more detail.

## Build and test

Use an installed released compiler (`ablac` on PATH, or `ABLAC=/path/to/ablac`).
A compiler-only check is:

```sh
make check
```

The integration test starts temporary `postgres:16-alpine` containers on
random loopback ports. It verifies trust, cleartext password, actual legacy
MD5, and SCRAM-SHA-256 authentication, rejects wrong passwords for every
password mode, exercises parameterized write/read and null decoding, and
removes every container. It also checks killed transaction backends, loss of
BEGIN/COMMIT acknowledgements, persisted uncertain commits, the scalar bridge,
and asynchronous transaction queues:

```sh
make test
```

Set `ABLAC=/path/to/ablac` to select a different compiler binary.

## Security and current scope

Use `scram-sha-256` for new deployments. SCRAM validates the server proof and
never transmits the password. MD5 is implemented for compatibility but is
deprecated by PostgreSQL. Cleartext `password` authentication should only be
used over TLS. `trust` is
appropriate only for tightly controlled test networks.

SCRAM-SHA-256-PLUS (channel binding) is used over TLS, see above. GSSAPI, SSPI, LDAP, PAM, peer, and certificate authentication
are server/infrastructure mechanisms rather than PostgreSQL password exchanges
and are outside this client module.

One-shot helpers open one bounded connection per call. `PgClient` and
`pgSessionQuery` reuse an authenticated connection and drain ordinary SQL
errors through `ReadyForQuery`, while transport failures invalidate the session
and preserve explicit transaction loss. Binary values and cancellation remain
future additions.

## License

Abla Postgres is licensed under the [Mozilla Public License 2.0](LICENSE).

Authentication frames are limited to 64 KiB. Connection deadlines include CPU derivation, startup/password/SASL writes, TLS reads/handshake and teardown. Pre-detach NOTIFY frames are retained with a 256 KiB per-connection bound and transferred before any partial input frame.

### Checked SQL literals

Import the optional `sql` adapter alongside the usual client or pool module:

```abla
import "abla/sql"
import github("AndreBaltazar8/abla-postgres/sql")

val statement = $sql("SELECT name FROM players WHERE id=${id}::uuid")
val result = client.query(statement)
```

The adapter accepts neutral `SqlStatement` values for client/pool `query` and
`execute`, `pgSqlQuery`, `pgSqlExecute` and `pgSqlSessionQuery`. It forwards the template
and separately bound parameters to the existing extended-query APIs, preserving
transaction, timeout, statement-cache and uncertain-outcome handling. It never
interpolates parameter text into SQL. Raw string APIs remain available.
Use `sqlInt8Text(value)` for a bigint already represented as text, rather than
narrowing it through a host integer. Schema/type resolution and dynamic value
validation remain PostgreSQL checks; see the compiler's `abla/sql` reference
for the supported syntax subset and explicit-cast rules.

`make test-sql ABLAC=/path/to/new/compiler` runs the optional adapter integration
against a temporary local PostgreSQL 16 container. Existing checks work with
older compiler versions because this adapter is an opt-in module. When vendoring,
copy `src/sql.ab` with the other `src/*.ab` files and update the vendor revision.
