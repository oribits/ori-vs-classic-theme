# Visual Studio Classic Ori Edition

![Visual Studio Classic Ori Edition with TypeScript code in the editor, the Explorer side bar and a dark terminal](images/screenshots/editor.png)

A light VS Code colour theme built on **Visual Studio Classic** (from [DotRush](https://github.com/JaneySprings/DotRush) by Nikita Romanov). It keeps the classic editor and syntax colours and changes the window around them:

- **Navy frame:** the title bar, activity bar and status bar are deep navy, with gold accents for badges, the active tab and the panel title.
- **Clear tabs:** the active tab is gold with a top border; inactive tabs have navy text on a light periwinkle strip.
- **Tinted side bar and panel:** a soft blue-white sets them apart from the white editor.
- **Editor:** a warm current-line highlight, a navy cursor and muted line numbers.
- **Dark terminal:** a dark background and an ANSI palette tuned to be readable on it.
- **Readable chat:** stronger secondary text and code blocks in chat views.
- **Works with the new VS Code look:** the side bar, tabs and panel titles are styled for the modern layout as well as the classic one.

![The dark terminal with its ANSI colour palette](images/screenshots/terminal.png)

## Install

Open the Extensions view, search for **Visual Studio Classic Ori Edition**, and install it. Then run **Preferences: Color Theme** and pick it.

## Suggested settings

A colour theme can't set fonts or icons, so set these yourself. For the Visual Studio look, use **Cascadia Mono**, the default editor font in Visual Studio 2022 (it comes with Visual Studio and Windows Terminal, or from [GitHub](https://github.com/microsoft/cascadia-code/releases)):

```jsonc
"editor.fontFamily": "Cascadia Mono, Consolas, monospace",
"terminal.integrated.fontFamily": "Cascadia Mono, Consolas, monospace",
"workbench.iconTheme": "vscode-icons"
```

If you prefer ligatures, use `"Cascadia Code"` or `"Fira Code"` with `"editor.fontLigatures": true`.

## License

MIT. Based on the Visual Studio Classic theme © 2025 Nikita Romanov.
