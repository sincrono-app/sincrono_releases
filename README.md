# Sincrono downloads

Desktop builds of [Sincrono](https://sincrono.app), published here by the release
workflow of Sincrono's (private) client repository. Every build on this page talks to
Sincrono's **staging** servers over TLS.

## Install

Open the latest release under **Releases** on the right and download the file for your
system. Each release lists the files' SHA-256 checksums in `SHA256SUMS`.

| System | File | How to run it |
| --- | --- | --- |
| Linux | `Sincrono-<version>-x86_64.AppImage` | `chmod +x Sincrono-*.AppImage`, then run it. Or unpack `sincrono-<version>-linux-x64.tar.gz` and run `sincrono` inside it. Needs a system keyring (GNOME Keyring or KWallet). |
| Windows | `Sincrono-<version>-windows-x64-setup.exe` | Run the installer. It isn't signed yet, so Windows SmartScreen warns on first run: choose **More info → Run anyway**. |
| macOS | `Sincrono-<version>.dmg` | Not published yet. |

## Signing up

Staging is open to invited testers only: the address you sign up with must be on its
allowlist. Ask the Sincrono team to add you, then create your account in the app with
your email and a password, and confirm it with the email you receive.

## Reporting problems

Use **Send feedback** in the app's sidebar.
