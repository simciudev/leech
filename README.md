![Leech: a pixel-art leech drinking the coloured strip that shows disk space](assets/banner.png)

# Leech

A disk cleaner for Windows that lives in the terminal. It finds what your PC can lose, shows you all of it, and removes only what you confirm. Written in [Blood](https://github.com/anomalyco/blood).

> [!WARNING]
> Leech deletes files and is new. Start with `-n`, which removes nothing. Cleaning, purging and Analyze were tested with real deletion on test folders. Running a program's uninstaller and the administrator items have only been tested as a preview.

![Analyze showing which folders fill a drive](assets/analyze.png)

## Run it

Download `leech.exe` from the [latest release](https://github.com/simciudev/leech/releases/latest), open a terminal in that folder and run:

    .\leech.exe -n

It needs 64-bit Windows 10 or 11. The file is not signed, so SmartScreen may warn you. GitHub Actions builds it from this code, and `gh attestation verify leech.exe --repo simciudev/leech` checks that.

`-n` is a preview: you can go through everything and nothing is removed. Leave it out when you mean it.

| Command | What it does |
| --- | --- |
| `leech` | The menu |
| `leech clean` | Caches, logs and temporary files |
| `leech uninstall` | Runs a program's own uninstaller, then shows what it left |
| `leech analyze [path]` | What fills a drive or a folder |
| `leech status` | Processor, memory, drives and the biggest programs |
| `leech purge` | `node_modules`, `target`, `.next` and other build folders |
| `leech installers` | Old setup files in Downloads and on the desktop |
| `leech history` | What was removed, and when |
| `leech keep` | Paths that must never be removed |
| `leech projects` | Folders `purge` looks in. Without a list it looks on every fixed drive |

In a list: space ticks, `a` all, `n` none, `g` the group, `/` finds, enter continues, esc goes back. When the output goes to a file or a pipe, Leech prints a plain list and never removes anything.

Leech looks for projects up to six folders below each search root. Once it finds a project, it checks for builds up to nine levels below that same root. For deeper projects, use `leech projects` to list a closer starting folder.

## What keeps your files safe

- Nothing goes before a question that says what is deleted for good and what goes to the Recycle Bin.
- Windows, Program Files, Windows' saved passwords and SSH keys are refused in code, whatever a rule says. So are the Documents, Pictures, Desktop and Downloads folders themselves.
- Links and junctions are never followed. Everything is checked again right before it goes: if it was swapped or moved since the scan, it stays.
- Caches of apps that are open are skipped, and the list names them.
- Temporary files stay if they changed in the last 2 days. Projects changed in the last 7 days start unticked.
- If you stop a scan early, temporary files and projects that could not be fully checked are left out or unticked.
- Leech runs as a normal user. Administrator items are a separate, unticked group and go through UAC.

Clean and purge delete for good. Installers and uninstall leftovers go to the Recycle Bin.

## Analyze

The strip at the top shows how the biggest folders share the space. The five biggest have a colour, the rest is grey, and on a whole drive the dark end is free space. Tab or the keys 1 to 7 change the view:

1. **Folders**: what is in this folder, biggest first.
2. **Biggest files**: the 500 biggest files, however deep they are.
3. **What grew**: folders that grew by 10 MB or more since an earlier scan. Leech keeps folder sizes from one scan a day, twelve at most.
4. **Old and big**: over 1 GB and unchanged for a year.
5. **Duplicates**: videos, pictures, music, documents and archives that are the same byte for byte. App folders and code projects are left out, and one copy always stays.
6. **Kinds**: space by kind of file. Enter lists the biggest of that kind.
7. **Windows tips**: space only Windows' own settings can give back, such as the hibernation file.

Every view covers the folder you are in. Space ticks, `d` moves to the Recycle Bin, `x` deletes for good. Both ask first. A green note such as "safe, npm cache" marks what an app or a build makes again.

## What it does not do

- Uninstall Microsoft Store apps. Use Windows settings for those.
- Clean the registry.
- Read a spinning disk quickly. Enter stops a scan and uses what was found so far.

## Build it yourself

You need [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25), Clang and the Visual Studio C++ build tools.

    git clone https://github.com/simciudev/leech.git
    cd leech
    .\build.ps1
    .\build\leech.exe -n

## Code

- `core/` finds, checks and removes. It draws nothing, so a window can be built on top of it later.
- `app/` is the terminal interface.
- `blood test` runs the tests, which only remove things from folders they make themselves.

Lists and history are kept in `%LOCALAPPDATA%\Leech`.

The idea comes from [hemorrhage](https://hemorrhage.console.so/), a cleaner for the Mac. None of its code is used here.

## Licence

[MIT](LICENSE)
