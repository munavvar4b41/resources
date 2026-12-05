# Visual Studio Code launcher

Visual Studio Code is installed in the `dev` toolbox. The desktop id is `com.microsoft.VSCode`, and the binary is `/usr/share/code/code`.

The host entry is `~/.local/share/applications/vscode.desktop`. It starts the toolbox app with `gtk-launch`. New Empty Window calls the toolbox binary. The host also has `/usr/share/code/code`; launching that path opens the host install instead of the toolbox one.

`gtk-launch` only forwards URIs, so `--new-window` cannot be passed through it.

## Icon

The pixmap is inside the toolbox (`/usr/share/pixmaps/vscode.png`, 1024×1024). Copy it into the host hicolor theme. `~` in an `Icon=` line is not expanded, so the desktop file uses the icon name `vscode`.

```bash
mkdir -p ~/.local/share/icons/hicolor/512x512/apps
toolbox run -c dev cp /usr/share/pixmaps/vscode.png ~/.local/share/icons/hicolor/512x512/apps/vscode.png
```

`512x512/apps` is the largest applications size in the hicolor theme. There is no `1024x1024` directory.

## Desktop file

```desktop
[Desktop Entry]
Name=Visual Studio Code
Comment=Code Editing. Redefined.
GenericName=Text Editor
Exec=toolbox run -c dev gtk-launch com.microsoft.VSCode %F
Icon=vscode
Type=Application
Terminal=false
StartupNotify=false
StartupWMClass=com.microsoft.VSCode
Categories=TextEditor;Development;IDE;
MimeType=application/x-code-workspace;
Actions=new-empty-window;
Keywords=vscode;

[Desktop Action new-empty-window]
Name=New Empty Window
Exec=toolbox run -c dev /usr/share/code/code --new-window %F
Icon=vscode
```

Refresh the menu cache after saving the file:

```bash
update-desktop-database ~/.local/share/applications
```
