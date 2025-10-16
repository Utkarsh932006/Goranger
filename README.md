# Goranger — A Terminal File Explorer in Go

Goranger is a lightweight, text-based file browser for your terminal. It’s designed to make navigating directories faster and more convenient without switching to a graphical interface.

## What is Goranger?
Goranger is built in [Go](https://go.dev/) using [tview](https://github.com/rivo/tview) and [tcell](https://github.com/gdamore/tcell). It’s a simple, practical tool for anyone who prefers working in a terminal and wants quick file navigation.

## Current Features
- Dual-pane layout with a file list and a preview pane.
- Fast, asynchronous text file previews with configurable size limits.
- File operations: open with system default, delete, rename, copy, and move.
- Bookmarking system to quickly save and jump to frequent directories.
- Search/filter functionality to quickly find files in the current directory.
- Cross-platform support for Linux, macOS, and Windows.

## Installation
```bash
git clone https://github.com/yourusername/goranger.git
cd goranger
go mod tidy
go build
```

## Usage
- Use the arrow keys to move through directories.
- **Enter**: Open a directory or preview a file.
- **Backspace**: Go up to the parent directory.
- **o**: Open the selected file with the system's default application.
- **d**: Delete the selected file or directory (with confirmation).
- **r**: Rename the selected file or directory.
- **c**: Copy the selected file or directory.
- **m**: Move the selected file or directory.
- **b**: Toggle a bookmark for the current directory.
- **B**: List all saved bookmarks.
- **/**: Start a search to filter files in the current view.
- **h**: Show the help modal with all keybindings.
- **q** or **Ctrl+C**: Exit the application.

## Why This Exists
Sometimes a quick, terminal-based file browser is all you need. Goranger keeps it simple while remaining functional.

## License
This project is licensed under the [CC0 1.0 Universal License](https://creativecommons.org/publicdomain/zero/1.0/). This means it has been dedicated to the public domain, and you are free to use, copy, modify, and distribute it without any restrictions.