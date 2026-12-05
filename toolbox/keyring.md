# Secret storage in the toolbox

Install `libsecret` inside the `dev` toolbox. Editors there use it to talk to the Secret Service. The keyring daemon stays on the host GNOME session, so `gnome-keyring` is not installed in the toolbox.

```bash
toolbox run -c dev sudo dnf install libsecret
```
