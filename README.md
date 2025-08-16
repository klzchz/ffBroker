# StockStream

This repository is organized to support multiple stacks (each stack in its own folder at the repository root).

Current state:
- The `go/` folder contains the project's Go code (files such as `go.mod`, `cmd/`, `internal/`, `docker-compose.yaml`).
- The Go CI workflow is in `go/.github/workflows/test.yml`.
- License file: `LICENSE` at the root.

How it will be organized (simple view):
- Each stack will have its own folder at the repository root, for example `go/`.
- Each stack will have its own files, configuration and pipelines (in `.github/workflows/` inside the stack folder).

Next steps (awaiting your guidance):
- I will not make any additional changes nor add stacks/architecture without your instruction.

---

If you want, tell me which language/stack will follow in the next folder (e.g.: `nextjs/`, `nestjs/`, `infra/`) and I will create the requested structure.