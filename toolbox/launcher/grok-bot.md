# Grok Bot launcher

Grok Bot is installed in the `dev` toolbox. The desktop id and icon name are `grok-bot`, and the binary is `/usr/bin/grok-bot`.

The host entry is `~/.local/share/applications/grok-bot.desktop`. `gtk-launch` forwards `%U`, which covers the `grokbot` and `sand` URL schemes from the toolbox desktop file.

## Icon

Icons are already sized inside the toolbox. Copy each size into the host hicolor theme. `~` in an `Icon=` line is not expanded, so the desktop file uses the icon name `grok-bot`.

```bash
for size in 16 24 32 48 64 128 256 512; do
  mkdir -p ~/.local/share/icons/hicolor/${size}x${size}/apps
  toolbox run -c dev cp /usr/share/icons/hicolor/${size}x${size}/apps/grok-bot.png ~/.local/share/icons/hicolor/${size}x${size}/apps/grok-bot.png
done
```

## Desktop file

```desktop
[Desktop Entry]
Name=Grok Bot
Exec=toolbox run -c dev gtk-launch grok-bot %U
Terminal=false
Type=Application
Icon=grok-bot
StartupWMClass=grok-bot
Comment=Grok Bot desktop agent
MimeType=x-scheme-handler/grokbot;x-scheme-handler/sand;
Categories=Development;
```

Refresh the menu cache after saving the file so the URL schemes are registered:

```bash
update-desktop-database ~/.local/share/applications
```
