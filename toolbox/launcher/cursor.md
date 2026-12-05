# Grok Build launcher

Grok Build is installed in the `dev` toolbox. The menu name is Grok Build. The desktop id is still `cursor`, and the binary is `/usr/share/cursor/grokbuild`.

The host entry is `~/.local/share/applications/cursor.desktop`. It starts the toolbox app with `gtk-launch`. New Empty Window calls the binary directly, because `gtk-launch` only forwards URIs and would treat `--new-window` as a file.

## Icon

The pixmap is inside the toolbox (`/usr/share/pixmaps/co.anysphere.cursor.png`, 1024×1024). Copy it into the host hicolor theme. `~` in an `Icon=` line is not expanded, so the desktop file uses the icon name `co.anysphere.cursor`.

```bash
mkdir -p ~/.local/share/icons/hicolor/512x512/apps
toolbox run -c dev cp /usr/share/pixmaps/co.anysphere.cursor.png ~/.local/share/icons/hicolor/512x512/apps/co.anysphere.cursor.png
```

`512x512/apps` is the largest applications size in the hicolor theme. There is no `1024x1024` directory.

## Desktop file

```desktop
[Desktop Entry]
Name=Grok Build
Comment=The AI Code Editor.
GenericName=Text Editor
Exec=toolbox run -c dev /usr/share/cursor/grokbuild
Icon=co.anysphere.cursor
Type=Application
Terminal=false
StartupNotify=false
StartupWMClass=Cursor
Categories=TextEditor;Development;IDE;
MimeType=application/x-cursor-workspace;
Actions=new-empty-window;
Keywords=cursor;

[Desktop Action new-empty-window]
Name=New Empty Window
Exec=toolbox run -c dev /usr/share/cursor/grokbuild --new-window %F
Icon=co.anysphere.cursor
```

Refresh the menu cache after saving the file:

```bash
update-desktop-database ~/.local/share/applications
```
