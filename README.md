# blake-scripts

A dumping ground for small, standalone scripts I want to fetch and run on any machine.

Each script below comes with a copy-paste command that runs it as-is. Read a script
before piping it to a shell.

## Scripts

### `add-local-bin-to-path.ps1`

Windows. Adds `%USERPROFILE%\.local\bin` to the user `Path` if it is not already there.

```powershell
irm https://raw.githubusercontent.com/BlakeHastings/blake-scripts/main/add-local-bin-to-path.ps1 | iex
```

## Standards

The rules that keep a one-liner working. They exist so a script can be fetched and run
on a machine that has nothing installed and no checkout of this repo.

**Flat root.** Every script lives in the repo root. No subfolders, no grouping by OS.
The raw URL is then always
`https://raw.githubusercontent.com/BlakeHastings/blake-scripts/main/NAME.EXT`, which is
what makes the run commands predictable.

**Native and self-contained.** A script runs on a stock install of the OS it targets:
no runtime to install first, no dependencies, no build step, no helper files from this
repo. If it needs a second file, it does not belong here yet.

**The extension is the contract.** `.ps1` targets Windows PowerShell, `.sh` targets
POSIX shells on Linux and macOS. Nothing else is implied and nothing is cross-platform.

**Idempotent.** Running a script twice does the same thing as running it once. Check
before you mutate, the way `add-local-bin-to-path.ps1` tests the `Path` for its entry
before appending.

**Every script is documented here.** Add a `###` heading under Scripts naming the file,
then one line on what it does, the OS it targets, and its run command.

**Run commands are literal.** Full URL, real owner and branch, no `<placeholder>` for
the reader to fill in. Paste and run.

- PowerShell: `irm https://raw.githubusercontent.com/BlakeHastings/blake-scripts/main/NAME.ps1 | iex`
- Shell: `curl -fsSL https://raw.githubusercontent.com/BlakeHastings/blake-scripts/main/NAME.sh | sh`

**PowerShell uses `irm`, not `curl`.** In Windows PowerShell, `curl` is an alias for
`Invoke-WebRequest` and yields a response object, so `curl URL | iex` does not reliably
work. `irm` returns the script text directly. Shell scripts use real `curl`.

**LF in the repo.** `.gitattributes` stores every file with LF endings. A `.sh` served
with CRLF fails under bash with `bad interpreter: no such file or directory`. `.ps1`
files still check out as CRLF locally; PowerShell reads either.

**The repo stays public.** `raw.githubusercontent.com` returns 404 without a token on a
private repo, which breaks every command above.

**Verify after pushing.** Fetch the raw URL once and confirm it returns the script.
A run command that was never fetched is a guess.
