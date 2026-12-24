# go-mini-git

A small version control tool inspired by Git. It takes snapshots of a directory, shows what changed between two of them and restores any snapshot to a folder. You can use it from the command line or over HTTP.

I wrote it to practice Go concurrency and to see how content-addressed storage works. It uses the standard library plus one package for UUIDs.

## Quick start

You need Go 1.26 or newer.

```bash
git clone https://github.com/undndnwnkk/go-mini-git.git
cd go-mini-git
go build -o minigit ./cmd/app
./minigit init
```

Take a snapshot, change something and take another:

```bash
mkdir demo && echo hello > demo/a.txt
./minigit snapshot demo
echo changed > demo/a.txt && echo new > demo/c.txt
./minigit snapshot demo
./minigit list
```

`list` prints the snapshot IDs. Use them to compare and restore:

```bash
./minigit diff <old-id> <new-id>
# MODIFIED    a.txt
# ADDED    c.txt

./minigit restore <old-id> restored
```

## How it works

Each file is hashed with SHA-256 and stored under its hash, in `.minigit/objects/<first two characters>/<hash>`. Files with the same content are stored once. A snapshot is a JSON file listing paths, sizes, modification times and hashes, so a diff only compares hashes.

Hashing runs in a worker pool ([scan.go](internal/service/scan.go)):

1. One goroutine walks the directory and sends files to a channel.
2. A fixed number of workers hash them and send back results.
3. The first error cancels the context, which stops the walk and the workers.

Ctrl+C or `--timeout` cancels a snapshot the same way.

## Commands

| Command | What it does |
|---|---|
| `init` | creates the `.minigit` storage folders |
| `scan <path>` | lists files and their sizes |
| `snapshot <path> [--workers N] [--timeout 30s]` | saves a snapshot |
| `list` | lists snapshots |
| `diff <old-id> <new-id>` | shows added, modified and deleted files |
| `restore <id> <target-dir>` | writes a snapshot's files to a folder |
| `config` | prints the current settings |
| `serve` | starts the HTTP server on port 8080 |

## HTTP API

```bash
./minigit serve
curl -X POST http://localhost:8080/snapshots -d '{"root": "./demo", "workers": 4}'
```

| Method | Path | What it does |
|---|---|---|
| `GET` | `/snapshots`, `/snapshots/{id}` | lists snapshots or returns one |
| `POST` | `/snapshots` | takes a snapshot (`root`, `workers`) |
| `GET` | `/diff?from=<id>&to=<id>` | compares two snapshots |
| `POST` | `/restore` | restores a snapshot (`snapshot_id`, `target_dir`) |
| `GET` | `/healthz`, `/metrics`, `/config` | health check, counters as JSON, settings |

The middleware adds request IDs, JSON logs, panic recovery, counters and optional Basic Auth. On SIGINT or SIGTERM the server finishes active requests before it exits.

The API reads and writes any path the process can access. Run it locally, or turn on Basic Auth.

## Settings

Environment variables override the JSON file named in `MINIGIT_CONFIG`, which overrides the defaults. [minigit.example.json](minigit.example.json) shows every field.

| Variable | Sets |
|---|---|
| `MINIGIT_STORAGE` | storage folder, `.minigit` by default |
| `MINIGIT_PORT` | HTTP port |
| `MINIGIT_WORKERS` | number of hashing workers |
| `MINIGIT_LOG_LEVEL` | `debug`, `info`, `warn` or `error` |
| `MINIGIT_HTTP_READ_TIMEOUT`, `MINIGIT_HTTP_WRITE_TIMEOUT`, `MINIGIT_SHUTDOWN_TIMEOUT` | server timeouts, for example `5s` |
| `MINIGIT_BASIC_AUTH_USER`, `MINIGIT_BASIC_AUTH_PASSWORD` | Basic Auth, on when both are set |

## Tests

```bash
go test -race ./...
```

The tests cover object storage, diff, restore, cancellation, config loading and argument parsing.

## Limitations

There are no branches, commits or merges, and no ignore file. Snapshots store whole files without compression.
