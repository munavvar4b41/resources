# Window buttons

GNOME often shows only a close button (`appmenu:close`). This puts minimize, maximize, and close on the right. The leading colon is the right-hand side. Run it on the host session, not inside the toolbox.

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ":minimize,maximize,close"
```

Check the current value:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```
