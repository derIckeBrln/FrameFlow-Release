# PixelHain Downloads

The public pre-releases of PixelHain and its server components are available under [Releases](https://github.com/derIckeBrln/PixelHain-Release/releases). Every release lists the source revision, target systems, checksums and the verified scope. Earlier packages remain available under their original file names. [PixelHain website](https://pixelhain.initinsights.de/)

## Install PixelHain Beta 7

[PixelHain 0.5.0-beta.7](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/pixelhain-v0.5.0-beta.7) is available for Steam Deck and Linux x86_64 as a Flatpak, for Ubuntu 26.04 amd64 as a DEB, and for Android, Windows x64 and macOS Apple Silicon. Checksums and the corresponding third-party sources are attached to the release.

### Steam Deck and Linux x86_64

```sh
flatpak install --user https://derickebrln.github.io/PixelHain-Release/PixelHain.flatpakref
```

The signed ref is `io.github.pixelhain.PixelHain//master`. When switching from an older FrameFlow installation, back up the profiles and settings you need first. The older Flatpak ID has its own app storage.

### Ubuntu 26.04 amd64

If an APT source already set up for PixelHain exists, this is enough:

```sh
sudo apt update
sudo apt install pixelhain
```

For a new package source, use the [public APT key](https://derickebrln.github.io/PixelHain-Release/pixelhain-archive-keyring.gpg) and [PixelHain.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain.sources). The key fingerprint is listed in the APT section below. The new DEB can directly replace the previous FrameFlow DEB.

## Updates

For native installations, PixelHain reads the public release index `releases.json` and offers the matching download when needed. A Flatpak receives updates through its configured Flatpak remote. Installed Android APKs can be updated with a newer, compatibly signed package.

The [release index](https://derickebrln.github.io/PixelHain-Release/releases.json) points to the newest actually released version for each platform. The original third-party source archives of older client packages are available in the [historical source archive](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/client-source-archive-2026-12-20), together with their SHA-256 checksums and the mapping to the published binary packages. Requests for source code can be made through the [public issue tracker](https://github.com/derIckeBrln/PixelHain-Release/issues/new).

## Offline map packages

The map packages contain complete world map levels and are downloaded from the PixelHain settings.

- [Relief and satellite, levels 5–8 (GeoTiles v1.0.0)](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/geotiles-v1.0.0)
- [Relief, base level 4 (GeoTiles v1.1.0)](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/geotiles-v1.1.0)

The files are byte-identical to the previous GeoTiles archives. Each release contains manifests, SHA-256 checksums and `LICENSES.md` with the origin and terms of use. Image source: MODIS / NASA Earth Observatory, NASA Global Imagery Browse Services (GIBS), part of NASA ESDIS. The [NASA GIBS data use guidance](https://nasa-gibs.github.io/gibs-api-docs/#data-use-guidance-and-acknowledgements) and the terms stated in the release license files apply.

## Previous Ubuntu 26.04 packages

The earlier packages FrameFlow 0.5.0-beta.4, FrameFlow Relay 0.1.0-beta.2 and FrameFlow MediaServer 0.1.0-beta.3 remain available in the archive. [Current PixelHain Relay](#pixelhain-relay-for-ubuntu)

### Set up the package source

```sh
sudo apt update
sudo apt install -y ca-certificates curl

download_dir="$(mktemp -d)"
curl -fsSL https://derickebrln.github.io/PixelHain-Release/frameflow-archive-keyring.gpg -o "$download_dir/frameflow-archive-keyring.gpg"
sudo install -Dm644 "$download_dir/frameflow-archive-keyring.gpg" /usr/share/keyrings/frameflow-archive-keyring.gpg
curl -fsSL https://derickebrln.github.io/PixelHain-Release/FrameFlow.sources -o "$download_dir/frameflow.sources"
sudo install -Dm644 "$download_dir/frameflow.sources" /etc/apt/sources.list.d/frameflow.sources
rm -r -- "$download_dir"
sudo apt update
```

### Install products

FrameFlow (desktop):

```sh
sudo apt install frameflow
```

FrameFlow MediaServer:

```sh
sudo apt install frameflow-media-server
```

## PixelHain Relay for Ubuntu, Debian and Raspberry Pi OS

PixelHain Relay **0.5.0-beta.7** is available for Ubuntu 24.04 LTS (Noble), Ubuntu 26.04 LTS (Resolute), Debian 12 (Bookworm) and Debian 13 (Trixie) on amd64 and arm64. Raspberry Pi OS is Debian-based and uses the Debian sources on arm64. The release also contains direct DEBs, Windows and macOS ZIPs, Linux archives and checksums. [PixelHain 0.5.0-beta.7 release](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/pixelhain-v0.5.0-beta.7) The Relay now carries the same version as the client; server and protocol are unchanged from 0.1.0-beta.3.3. The ARM64 packages were tested only under QEMU emulation, not on Raspberry Pi hardware. The Windows ARM64 and macOS builds were only inspected, not started.

| System | Signed APT source |
| --- | --- |
| Ubuntu 24.04 LTS (Noble) | [PixelHain-Ubuntu24.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain-Ubuntu24.sources) |
| Ubuntu 26.04 LTS (Resolute) | [PixelHain.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain.sources) |
| Debian 12 (Bookworm) / Raspberry Pi OS (Debian 12 base) | [PixelHain-Debian12.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain-Debian12.sources) |
| Debian 13 (Trixie) / Raspberry Pi OS (Debian 13 base) | [PixelHain-Debian13.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain-Debian13.sources) |

For a new APT source, use the [PixelHain archive key](https://derickebrln.github.io/PixelHain-Release/pixelhain-archive-keyring.gpg) and the source file that matches your distribution. The APT section below contains the fingerprint. If the signed package source is already set up, keep using the same source. Before switching from `frameflow-relay`, back up the configuration, the environment file and local systemd additions, and stop the old service.

```sh
sudo apt update
sudo apt install pixelhain-relay
```

When switching, carry the backed-up settings over to `/etc/pixelhain-relay/` and verify them with `pixelhain-relay -check -config /etc/pixelhain-relay/relay.conf`. Then start the new service with `sudo systemctl enable --now pixelhain-relay`. The full guide `INSTALL.md` is part of the Linux archive and available under `/usr/share/doc/pixelhain-relay/`.

## PixelHain MediaServer for Debian, Ubuntu, Windows and macOS

[PixelHain MediaServer 0.5.0-beta.7](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/pixelhain-v0.5.0-beta.7) is available for Debian 13 (including OMV), Debian 12 and Ubuntu 26.04, each on amd64 and arm64, as a portable Windows x64 ZIP and as a macOS (Apple Silicon) archive. The MediaServer now carries the same version as the client. The release contains direct DEBs, the ZIP and archive, checksums and the corresponding runtime sources. Earlier versions (0.1.0-beta.4 and older) remain available in the archive and in their own releases.

- **Linux DEBs** bundle Qt 6.12.1 with the font CVE-2026-124650 fix. The ARM64 packages (Raspberry Pi OS is Debian-based) were tested only under QEMU emulation, not on Raspberry Pi or other ARM64 hardware.
- **Windows x64** is unsigned and uses unmodified Qt 6.10.2; the known Qt security advisories are deferred for this package and not yet fixed. It was tested only under Wine, not on real Windows.
- **macOS (Apple Silicon)** was built on a GitHub Actions runner with unmodified Qt 6.10.2 (advisories deferred), is ad-hoc signed and not notarized, and has not been tested on real Mac hardware. There is no Intel build.

See the release notes for details.

| System | Signed APT source |
| --- | --- |
| Debian 13 / OMV / Raspberry Pi OS | [PixelHain-Debian13.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain-Debian13.sources) |
| Debian 12 | [PixelHain-Debian12.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain-Debian12.sources) |
| Ubuntu 26.04 | [PixelHain.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain.sources) |

Use the [public APT key](https://derickebrln.github.io/PixelHain-Release/pixelhain-archive-keyring.gpg) and the source file that matches your distribution. If a PixelHain source is already set up, this is enough:

```sh
sudo apt update
sudo apt install pixelhain-media-server
```

The service stays disabled until it is configured. When switching an existing installation, follow the bundled guide. For the initial setup, the CLI, the local administration tool and the systemd unit are available under their new names:

```sh
pixelhain-media-server --help-install
sudo pixelhain-media-admin --system
sudoedit /etc/pixelhain-media-server/config.json
sudo -u pixelhain-media-server /usr/bin/pixelhain-media-server --config /etc/pixelhain-media-server/config.json --check-config
sudo systemctl enable --now pixelhain-media-server.service
```

Use only explicitly approved, read-only media exports. The local setup documentation is at `/usr/share/doc/pixelhain-media-server/INSTALL.md`. Earlier packages for other platforms remain reachable through the previous release entries.

### Update packages (Ubuntu and Debian)

```sh
sudo apt update
sudo apt upgrade
```

The APT signing key has the fingerprint `72E9 D4C9 FA16 C1F6 5B12 FF91 8860 C2C8 A2D7 83C8`.

## Android ARM64

[Download PixelHain 0.5.0-beta.7 for Android](https://github.com/derIckeBrln/PixelHain-Release/releases/download/pixelhain-v0.5.0-beta.7/PixelHain-0.5.0-beta.7-android-arm64.apk). Android 9 or later, package ID `io.github.frameflow.app`. The APK has version code 511 and is signed with the permanent PixelHain release key. For a manual installation, Android may ask you to allow this installation source. Other compatibly signed versions can be installed as updates. An older test APK with a different signature requires a separate migration of user data. The checksum and the corresponding third-party source archive are attached to the release.

## Windows x64

[Download PixelHain 0.5.0-beta.7 for Windows x64](https://github.com/derIckeBrln/PixelHain-Release/releases/download/pixelhain-v0.5.0-beta.7/PixelHain-0.5.0-beta.7-windows-x64.zip). Extract the ZIP completely into its own folder and start `pixelhain.exe`. The bundled DLLs and plugins stay in the same package folder. The app offers updates through the public release index. The package uses unmodified Qt 6.10.2; the known Qt security advisories (font path, QtWebSockets) are deferred and not yet fixed. It is unsigned and was tested only under Wine: startup, smoke test, H.264 pixels/seek, injected SDL input, HEIF and profile migration from Beta 4. Testing on real Windows hardware is still pending. The checksum and the corresponding third-party source archive are attached to the release.

## macOS (Apple Silicon)

[Download PixelHain 0.5.0-beta.7 for macOS ARM64](https://github.com/derIckeBrln/PixelHain-Release/releases/download/pixelhain-v0.5.0-beta.7/PixelHain-0.5.0-beta.7-macos-arm64.dmg). Open the DMG and drag PixelHain.app to Applications. The package is ad-hoc signed and not notarized; macOS may block the first start. It was built on a GitHub Actions macOS runner with Homebrew Qt 6.12.1 and only checked there (startup check, signature check, dependency inventory), not on real Mac hardware. The known Qt security advisories are deferred for this package. The checksum and the corresponding third-party source archive are attached to the release. Updates are offered from the public release index.

## Previous FrameFlow Flatpak

[FrameFlow.flatpakref](https://derickebrln.github.io/PixelHain-Release/FrameFlow.flatpakref) installs the app and sets up the signed update channel. FrameFlow 0.5.0-beta.4 is available through it; the [signed x86_64 bundle](https://github.com/derIckeBrln/PixelHain-Release/releases/download/client-source-archive-2026-12-20/FrameFlow-0.5.0-beta.4-x86_64.flatpak) is available as well. The corrected mount point for the optional debug extension is preserved. The app ID remains `io.github.frameflow.FrameFlow` and the branch is named `master`. Updates then run through Flatpak or the built-in update function. The public key has the fingerprint `9199 EDB4 040C 30DE C3B0 ADDB 8E92 0F45 333A B687`.

The KDE runtime comes separately from Flathub. The exact source archives of the bundled Flatpak libraries are attached to the corresponding release.

If the same app is already installed as a single package or from a local remote, switch the **user installation** to the public source like this.

```sh
flatpak remote-add --user --if-not-exists frameflow-public https://derickebrln.github.io/PixelHain-Release/FrameFlow.flatpakrepo
flatpak install --user --reinstall frameflow-public io.github.frameflow.FrameFlow
```

The app ID and the branch stay the same. Reinstalling does not delete user data. For a system-wide installation, use the existing installation scope instead of `--user`.
