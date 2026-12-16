---
layout: default
title: "Add Files Fast: adding several files at once in Rider"
date: 2026-12-14
---

# Add Files Fast: adding several files at once in Rider

[Add Files Fast](https://github.com/doowruc/add-files-fast) is a JetBrains Rider plugin I've published. It is a port
of Mads Kristensen's Visual Studio extension
[Add Any File](https://github.com/madskristensen/AddAnyFile), and isn't affiliated with or endorsed by him.

Right-click in the Solution Explorer, choose **Add > Files...** and type what you want:

| Input | Creates |
|---|---|
| `Customer.cs` | `Customer.cs` from the C# class template |
| `scripts/app.js` | the `scripts` folder if needed, then `app.js` |
| `widget.(html,js,css)` | `widget.html`, `widget.js`, `widget.css` |
| `a.cs, b.cs` | both files |
| `folder/` | a folder |

## Templates

New file content comes from `.templates` folders near the file, then `~/.vs/.templates` (shared with the Visual
Studio extension), then the built-in templates. Names like `IThing` or `ColourEnum` pick the interface or enum
variant when there is one.

## What's different from the Visual Studio version

There is no default shortcut, because Shift+F2 already means "Previous Highlighted Error" in Rider. Files at the
solution root go into a "Solution Items" folder, and undoing an add takes one undo per change. The
[README](https://github.com/doowruc/add-files-fast#differences-from-the-visual-studio-extension) lists every
difference and the known gaps.
