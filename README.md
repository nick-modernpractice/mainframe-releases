# Mainframe releases

Installers for Mainframe, the studio's desktop app. This page holds no code: only the
Windows installer, the Mac app and the file Mainframe checks for updates.

Download the newest version from **Releases** (on the right), under **Assets**.

## Mac

1. Download `Mainframe_…_universal.dmg`, open it and drag **Mainframe** to **Applications**.
2. Open Mainframe. macOS says it can't check the app. Click **Done**, not "Move to Trash".
3. Open **System Settings → Privacy & Security**, scroll down to the message about Mainframe and click
   **Open Anyway**. Click **Open Anyway** again and enter your Mac password.

From then on it opens normally. If you're comfortable with Terminal, this one line does the same as steps 2–3:

```
xattr -dr com.apple.quarantine /Applications/Mainframe.app
```

## Windows

1. Download `Mainframe_…_x64-setup.exe` and open it.
2. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**.

## Updates

Mainframe checks this page when it starts, and offers to update when a new version is out. It only
installs versions signed by the studio.
