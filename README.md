# docstring-coverage

claude code skill that automatically generates docstrings for all functions, methods, and classes changed in your git diff.

## Install

```bash
npx skills add siddham-jain/docstring-coverage
```

## Usage

```
/docstring-coverage
```

That's it. Run the slash command in Claude Code and it handles the rest.

## Supported Languages

Python · JavaScript · TypeScript · Java · Kotlin · Go · Rust · Ruby · C · C++ · C# · Swift · PHP · Scala · Elixir · Lua · Shell

## How It Works

1. Reads your git diff (uncommitted changes, branch diff, or specific commits)
2. Extracts all added/modified functions, methods, and classes
3. Auto-detects your project's docstring convention
4. Generates and applies docstrings matching that style
5. Outputs a coverage summary
