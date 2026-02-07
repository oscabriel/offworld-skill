# Offworld Installation

Use this when Offworld CLI or opencode is not installed.

## 1) Check opencode

```bash
opencode --version
```

If missing:

```bash
curl -fsSL https://opencode.ai/install | bash
```

## 2) Check Offworld CLI

```bash
ow --version
```

If missing:

```bash
curl -fsSL https://offworld.sh/install | bash
```

## 3) Initialize Offworld (non-interactive)

```bash
ow init --yes --agents "<agent-list>" --repo-root "<clone-dir>" --model "<provider/model>"
```

Example:

```bash
ow init --yes --agents "opencode,codex" --repo-root "~/ow" --model "anthropic/claude-sonnet-4-20250514"
```

## 4) Initialize current project

```bash
ow project init --yes --all --generate
```

## 5) Verify

```bash
ow config show
ow list
```
