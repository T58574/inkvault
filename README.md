# InkVault

Lightweight desktop notes application built with Go, Wails v2, and TypeScript/Vite. Features local end-to-end encryption (`internal/crypto`), filesystem storage (`internal/storage`), and optional Git-based synchronization (`internal/sync`).

## Architecture

```text
app.go                  # Wails application bindings
main.go                 # Desktop window bootstrap
internal/
├── crypto/             # Symmetric encryption and unit tests (golang.org/x/crypto)
├── storage/            # Local note persistence and ordering
└── sync/               # Optional Git repository synchronization (go-git)
frontend/               # TypeScript + Vite UI
```

## Requirements

- Go `1.23+`
- Node.js `>= 18` and npm
- [Wails v2 CLI](https://wails.io/docs/gettingstarted/installation)

## Development & Build

```bash
git clone https://github.com/T58574/inkvault.git
cd inkvault

# Run Go crypto tests
go test ./...

# Launch in live-reload dev mode
wails dev

# Build native desktop binary
wails build
```

## License

MIT. See [LICENSE](LICENSE).
