# Agent Guidelines for go-server

## Build/Test Commands
- Build: `go build .` or `go build ./...`
- Run: `go run .` or `go run main.go`
- Test all: `go test ./...`
- Test single package: `go test ./path/to/package`
- Test with verbose: `go test -v ./...`
- Format: `go fmt ./...`
- Lint: `golangci-lint run` (if installed) or `go vet ./...`
- Mod tidy: `go mod tidy`

## Code Style
- Use `gofmt` for consistent formatting
- Import order: standard library, third-party, local packages
- Use descriptive names: prefer `userHandler` over `handler`
- Constants in UPPER_CASE, variables in camelCase
- Package names lowercase, single word when possible
- Error handling: always check errors, use `fmt.Errorf` for wrapping
- Use context.Context for cancellation and timeouts
- Prefer interfaces for testing and abstraction
- Keep functions small and focused
- Use struct embedding over inheritance patterns