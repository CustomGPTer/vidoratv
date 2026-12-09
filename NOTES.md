Vidora TV 1.1.0

- Updates itself: checks torusapps.com every day, downloads the new version, checks it against the signed list and the app's own signing key, and installs it keeping everything (core/SelfUpdate.kt, core/ApkSigner.kt, ui/Update.kt, UpdateWorker every 12 h).
- First time only, the TV asks to allow Vidora TV under Install unknown apps (the Update button opens that screen). Android 12+: installs while Vidora TV isn't in use, no tap. Android 10/11: a one-tap Update box.
- Settings › About: Update now with download progress, and Install updates by themselves (on by default).

Installs over the earlier version and keeps everything.
