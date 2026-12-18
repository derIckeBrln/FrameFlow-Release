# FrameFlow Downloads

Öffentliche Vorabversionen von FrameFlow, FrameFlow-Relay und MediaServer stehen unter [Releases](https://github.com/derIckeBrln/FrameFlow-Release/releases). Jede Veröffentlichung nennt Quellstand, Zielsysteme, Prüfsummen und den getesteten Umfang.

## Aktualisierungen

FrameFlow für native Installationen liest den öffentlichen Release-Index `releases.json` und bietet bei Bedarf den passenden Download an. Ein Flatpak bezieht Updates über seine konfigurierte Flatpak-Quelle. Installierte Android-APKs können über ein neueres, kompatibel signiertes Paket aktualisiert werden.

Eine leere Plattformliste im Release-Index bedeutet, dass es derzeit für diese Plattform keinen freigegebenen Download gibt.

## Ubuntu 26.04

Die signierte APT-Quelle enthält FrameFlow für amd64 und arm64, FrameFlow-Relay für amd64 und arm64 sowie MediaServer für amd64.

### Paketquelle einrichten

```sh
sudo apt update
sudo apt install -y ca-certificates curl

frameflow_download="$(mktemp -d)"
curl -fsSL https://derickebrln.github.io/FrameFlow-Release/frameflow-archive-keyring.gpg -o "$frameflow_download/frameflow-archive-keyring.gpg"
sudo install -Dm644 "$frameflow_download/frameflow-archive-keyring.gpg" /usr/share/keyrings/frameflow-archive-keyring.gpg
curl -fsSL https://derickebrln.github.io/FrameFlow-Release/FrameFlow.sources -o "$frameflow_download/frameflow.sources"
sudo install -Dm644 "$frameflow_download/frameflow.sources" /etc/apt/sources.list.d/frameflow.sources
rm -r -- "$frameflow_download"
sudo apt update
```

### Produkte installieren

FrameFlow (Desktop):

```sh
sudo apt install frameflow
```

FrameFlow-Relay:

```sh
sudo apt install frameflow-relay
```

FrameFlow-MediaServer:

```sh
sudo apt install frameflow-media-server
```

## Ubuntu 24.04 LTS (FrameFlow-Relay)

FrameFlow-Relay ist auch für amd64 und arm64 unter Ubuntu 24.04 verfügbar. Eine vorhandene manuelle Relay-Installation kann auf das APT-Paket migriert werden. Die [Relay-Installationsanleitung](https://github.com/derIckeBrln/FrameFlow-Relay/blob/main/deploy/INSTALL.md) beschreibt den sicheren Wechsel von der alten lokalen systemd-Unit.

```sh
sudo apt update
sudo apt install -y ca-certificates curl

frameflow_download="$(mktemp -d)"
curl -fsSL https://derickebrln.github.io/FrameFlow-Release/frameflow-archive-keyring.gpg -o "$frameflow_download/frameflow-archive-keyring.gpg"
sudo install -Dm644 "$frameflow_download/frameflow-archive-keyring.gpg" /usr/share/keyrings/frameflow-archive-keyring.gpg
curl -fsSL https://derickebrln.github.io/FrameFlow-Release/FrameFlow-Ubuntu24.sources -o "$frameflow_download/frameflow.sources"
sudo install -Dm644 "$frameflow_download/frameflow.sources" /etc/apt/sources.list.d/frameflow.sources
rm -r -- "$frameflow_download"
sudo apt update
sudo apt install frameflow-relay
```

[FrameFlow-Relay 0.1.0-alpha.5](https://github.com/derIckeBrln/FrameFlow-Release/releases/tag/relay-v0.1.0-alpha.5) enthält zusätzlich die Windows- und macOS-ZIPs.

## Debian 12 und Debian 13 (MediaServer)

Für Debian 12 LTS (bookworm) und Debian 13 (trixie) gibt es getrennte native MediaServer-DEBs für amd64.

### Debian 12 (bookworm)

```sh
sudo apt update
sudo apt install -y ca-certificates curl

frameflow_download="$(mktemp -d)"
curl -fsSL https://derickebrln.github.io/FrameFlow-Release/frameflow-archive-keyring.gpg -o "$frameflow_download/frameflow-archive-keyring.gpg"
sudo install -Dm644 "$frameflow_download/frameflow-archive-keyring.gpg" /usr/share/keyrings/frameflow-archive-keyring.gpg
curl -fsSL https://derickebrln.github.io/FrameFlow-Release/FrameFlow-Debian12.sources -o "$frameflow_download/frameflow.sources"
sudo install -Dm644 "$frameflow_download/frameflow.sources" /etc/apt/sources.list.d/frameflow.sources
rm -r -- "$frameflow_download"
sudo apt update
sudo apt install frameflow-media-server
```

### Debian 13 (trixie)

```sh
sudo apt update
sudo apt install -y ca-certificates curl

frameflow_download="$(mktemp -d)"
curl -fsSL https://derickebrln.github.io/FrameFlow-Release/frameflow-archive-keyring.gpg -o "$frameflow_download/frameflow-archive-keyring.gpg"
sudo install -Dm644 "$frameflow_download/frameflow-archive-keyring.gpg" /usr/share/keyrings/frameflow-archive-keyring.gpg
curl -fsSL https://derickebrln.github.io/FrameFlow-Release/FrameFlow-Debian13.sources -o "$frameflow_download/frameflow.sources"
sudo install -Dm644 "$frameflow_download/frameflow.sources" /etc/apt/sources.list.d/frameflow.sources
rm -r -- "$frameflow_download"
sudo apt update
sudo apt install frameflow-media-server
```

Für optionale kleine Video-Varianten:

```sh
sudo apt install ffmpeg
```

### Pakete aktualisieren (Ubuntu und Debian)

```sh
sudo apt update
sudo apt upgrade
```

Der APT-Signaturschlüssel hat den Fingerabdruck `72E9 D4C9 FA16 C1F6 5B12 FF91 8860 C2C8 A2D7 83C8`.

## Steam Deck und Flatpak auf Linux

[FrameFlow.flatpakref](https://derickebrln.github.io/FrameFlow-Release/FrameFlow.flatpakref) installiert die App und richtet den signierten Updatekanal ein. Die App-ID bleibt `io.github.frameflow.FrameFlow`, der Branch heißt `master`. Aktualisierungen laufen anschließend über Flatpak oder die eingebaute Updatefunktion. Der öffentliche Schlüssel hat den Fingerabdruck `9199 EDB4 040C 30DE C3B0 ADDB 8E92 0F45 333A B687`.

Die KDE-Laufzeit kommt separat von Flathub. Die genauen Quellarchive der mitgelieferten Flatpak-Bibliotheken stehen beim zugehörigen Release.

Wenn dieselbe App schon als Einzelpaket oder aus einem lokalen Remote installiert ist, wechsle die **Benutzerinstallation** so zur öffentlichen Quelle.

```sh
flatpak remote-add --user --if-not-exists frameflow-public https://derickebrln.github.io/FrameFlow-Release/FrameFlow.flatpakrepo
flatpak install --user --reinstall frameflow-public io.github.frameflow.FrameFlow
```

Die App-ID und der Branch bleiben gleich. Die Neuinstallation löscht keine Nutzerdaten. Bei einer systemweiten Installation statt `--user` den bestehenden Installationsbereich verwenden.
