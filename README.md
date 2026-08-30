# blake-scripts

A dumping ground for small, standalone scripts I want to fetch and run on any machine.

Every script lives in the root of the repo and runs natively on the OS it targets, no
dependencies and no build step. The file extension tells you what runs it: `.ps1` for
PowerShell (Windows), `.sh` for POSIX shells (Linux/macOS).

Each script below comes with a copy-paste command that runs it as-is. Read a script
before piping it to a shell.

## Scripts

### `add-local-bin-to-path.ps1`

Windows. Adds `%USERPROFILE%\.local\bin` to the user `Path` if it is not already there.

```powershell
irm https://raw.githubusercontent.com/BlakeHastings/blake-scripts/main/add-local-bin-to-path.ps1 | iex
```

## Adding a script

Drop the file in the root, then add a section above with its one-liner:

- PowerShell: `irm https://raw.githubusercontent.com/BlakeHastings/blake-scripts/main/NAME.ps1 | iex`
- Shell: `curl -fsSL https://raw.githubusercontent.com/BlakeHastings/blake-scripts/main/NAME.sh | sh`
