# mynote

A minimal CLI tool for capturing quick notes from the terminal.

## Installation

1. Copy the script to a directory in your `PATH`:

```bash
cp mynote ~/.local/bin/mynote
chmod +x ~/.local/bin/mynote
```

2. Make sure `~/.local/bin` is in your `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Usage

```bash
mynote "This is my thought"
mynote Fix the login bug tomorrow
```

Notes are appended to `~/notes.md`, grouped under daily headings:

```markdown
## 2026-02-22
- 14:33 This is my thought
- 14:35 Fix the login bug tomorrow
```

## Custom notes file

Set the `MYNOTE_FILE` environment variable to write to a different file:

```bash
export MYNOTE_FILE=~/work/log.md
```

## License (If needed)

MIT
