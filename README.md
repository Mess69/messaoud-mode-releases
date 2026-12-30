# messaoud-mode releases

Prebuilt binaries for `messaoud-mode` - the source lives in a private repo; this one is public so
the installer can read from it without a token.

One Rust binary that checks code quality for Rust, Java, JavaScript, TypeScript (with TSX/JSX),
Swift and Python:

- `crap` scores each function's CRAP from its complexity and its test coverage;
- `dry` finds functions whose structure is nearly the same;
- `mutate` changes the code in an isolated copy and runs the tests, to see whether they notice;
- `gate` runs all three and gives the worst verdict;
- `mcp` serves the same tools to an agent over MCP (JSON-RPC on stdio);
- `doctor` says which tools are installed and how much disk the tool's state uses;
- `clean` removes that state.

The `messaoud-mode` skill (`SKILL.md`) is the discipline that goes with the tools: First Make it
Work, Then Make it Right, then Follow Practice.

## Supported platform

macOS, on Apple Silicon and on Intel. There is no build for any other platform.

## Install

The tool needs `rg` (ripgrep) on the `PATH`, and `git` to find the changed code. The URLs below
start working with the first published release.

Install the binary. The script puts it in `~/.cargo/bin` and adds that directory to your `PATH` if
it is not there:

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/Mess69/messaoud-mode-releases/releases/latest/download/messaoud-mode-installer.sh | sh
```

Install the skill, with its MIT notice:

```bash
mkdir -p ~/.claude/skills/messaoud-mode
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/Mess69/messaoud-mode-releases/releases/latest/download/messaoud-mode-skill.tar.gz | tar -xzf - -C ~/.claude/skills/messaoud-mode
```

Open a new terminal, so that the `PATH` is up to date, and register the MCP server:

```bash
claude mcp add --scope user messaoud-mode -- messaoud-mode mcp
```

Then `messaoud-mode doctor` says which tools it finds. To upgrade, run the first two steps again.

Each [release](https://github.com/Mess69/messaoud-mode-releases/releases) also has the archives to
download by hand, with a `.sha256` for each. An archive holds the binary, the full README, the
licence and the skill with its notice.

## Licence

messaoud-mode is under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).

## Credit

messaoud-mode is my own version of Uncle Bob's
[`unclebob/ub-mode`](https://github.com/unclebob/ub-mode) skill and of his three tools, `crapper`,
`dryer` and `mutator`. The skill keeps ub-mode's structure and most of its words. ub-mode is under
the MIT licence: every copy of `SKILL.md` published here comes with its notice, `LICENSE-ub-mode`.
Keep the two files together if you pass the skill on.
