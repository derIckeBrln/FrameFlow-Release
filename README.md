# PixelHain Downloads

Die öffentlichen Vorabversionen von PixelHain und seinen Serverkomponenten stehen unter [Releases](https://github.com/derIckeBrln/PixelHain-Release/releases). Jede Veröffentlichung nennt Quellstand, Zielsysteme, Prüfsummen und den getesteten Umfang. Frühere Pakete sind unter ihren damaligen Dateinamen verfügbar. [PixelHain-Website](https://pixelhain.initinsights.de/)

## PixelHain Beta 5 installieren

[PixelHain 0.5.0-beta.5](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/pixelhain-v0.5.0-beta.5) ist für Steam Deck und Linux x86_64 als Flatpak sowie für Ubuntu 26.04 amd64 als DEB verfügbar. Beim Release stehen die Prüfsummen und die zugehörigen Drittquellen.

### Steam Deck und Linux x86_64

```sh
flatpak install --user https://derickebrln.github.io/PixelHain-Release/PixelHain.flatpakref
```

Der signierte Ref ist `io.github.pixelhain.PixelHain//master`. Beim Wechsel einer älteren FrameFlow-Installation zuerst die benötigten Profile und Einstellungen sichern. Die ältere Flatpak-ID hat ihren eigenen App-Speicher.

### Ubuntu 26.04 amd64

Bei einer bereits eingerichteten, auf PixelHain umgestellten APT-Quelle genügt:

```sh
sudo apt update
sudo apt install pixelhain
```

Für eine neue Paketquelle den [öffentlichen APT-Schlüssel](https://derickebrln.github.io/PixelHain-Release/pixelhain-archive-keyring.gpg) und die [PixelHain.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain.sources) verwenden. Der Fingerabdruck des Schlüssels steht im Abschnitt zu APT. Das neue DEB kann das bisherige FrameFlow-DEB direkt ersetzen.

## Aktualisierungen

FrameFlow für native Installationen liest den öffentlichen Release-Index `releases.json` und bietet bei Bedarf den passenden Download an. Ein Flatpak bezieht Updates über seine konfigurierte Flatpak-Quelle. Installierte Android-APKs können über ein neueres, kompatibel signiertes Paket aktualisiert werden.

Der [Release-Index](https://derickebrln.github.io/PixelHain-Release/releases.json) verweist für jede Plattform auf die neueste tatsächlich freigegebene Version. Die neuen geprüften Client-Pakete stehen beim [FrameFlow-Beta-4-Archiv](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/client-source-archive-2026-12-20). Die originalen Drittanbieter-Quellarchive älterer Client-Pakete sind im [historischen Quellenarchiv](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/client-source-archive-2026-12-20) verfügbar. Dort stehen auch die jeweiligen SHA-256-Prüfsummen und die Zuordnung zu den veröffentlichten Binärpaketen. Quellanfragen können über den [öffentlichen Issue-Tracker](https://github.com/derIckeBrln/PixelHain-Release/issues/new) gestellt werden.

## Offline-Kartenpakete

Die Kartenpakete enthalten vollständige Weltkartenstufen und werden über die FrameFlow-Einstellungen heruntergeladen.

- [Relief und Satellit, Stufen 5–8 (GeoTiles v1.0.0)](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/geotiles-v1.0.0)
- [Relief, Basisstufe 4 (GeoTiles v1.1.0)](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/geotiles-v1.1.0)

Die Dateien entsprechen den bisherigen GeoTiles-Archiven bytegenau. Die jeweiligen Releases enthalten Manifeste, SHA-256-Prüfsummen und `LICENSES.md` mit den Herkunfts- und Nutzungsbedingungen. Bildquelle: MODIS / NASA Earth Observatory, NASA Global Imagery Browse Services (GIBS), Teil von NASA ESDIS. Hier gelten die [NASA-GIBS-Nutzungshinweise](https://nasa-gibs.github.io/gibs-api-docs/#data-use-guidance-and-acknowledgements) sowie die in den Release-Lizenzdateien angegebenen Bedingungen.

## Bisherige Ubuntu-26.04-Pakete

Die signierte APT-Quelle enthält FrameFlow 0.5.0-beta.4 für amd64 und arm64, FrameFlow-Relay 0.1.0-beta.2 für amd64 und arm64 sowie MediaServer 0.1.0-beta.3 für amd64.

### Paketquelle einrichten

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

download_dir="$(mktemp -d)"
curl -fsSL https://derickebrln.github.io/PixelHain-Release/frameflow-archive-keyring.gpg -o "$download_dir/frameflow-archive-keyring.gpg"
sudo install -Dm644 "$download_dir/frameflow-archive-keyring.gpg" /usr/share/keyrings/frameflow-archive-keyring.gpg
curl -fsSL https://derickebrln.github.io/PixelHain-Release/FrameFlow-Ubuntu24.sources -o "$download_dir/frameflow.sources"
sudo install -Dm644 "$download_dir/frameflow.sources" /etc/apt/sources.list.d/frameflow.sources
rm -r -- "$download_dir"
sudo apt update
sudo apt install frameflow-relay
```

[FrameFlow-Relay 0.1.0-beta.2](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/relay-v0.1.0-beta.2) enthält zusätzlich die Windows- und macOS-ZIPs sowie Linux-Archive und die Prüfsummen.

## Debian 12 und Debian 13 (MediaServer)

Für Debian 12 LTS (bookworm) und Debian 13 (trixie) gibt es getrennte native MediaServer-DEBs für amd64 und arm64. Beta 3 ist auf beiden Debian-Versionen für amd64 verfügbar; für arm64 bleibt Beta 1 bis zur Freigabe der aktualisierten Pakete verfügbar. Die APT-Quelle wählt automatisch das passende Paket.

### Debian 12 (bookworm)

```sh
sudo apt update
sudo apt install -y ca-certificates curl

download_dir="$(mktemp -d)"
curl -fsSL https://derickebrln.github.io/PixelHain-Release/frameflow-archive-keyring.gpg -o "$download_dir/frameflow-archive-keyring.gpg"
sudo install -Dm644 "$download_dir/frameflow-archive-keyring.gpg" /usr/share/keyrings/frameflow-archive-keyring.gpg
curl -fsSL https://derickebrln.github.io/PixelHain-Release/FrameFlow-Debian12.sources -o "$download_dir/frameflow.sources"
sudo install -Dm644 "$download_dir/frameflow.sources" /etc/apt/sources.list.d/frameflow.sources
rm -r -- "$download_dir"
sudo apt update
sudo apt install frameflow-media-server
```

### Debian 13 (trixie)

```sh
sudo apt update
sudo apt install -y ca-certificates curl

download_dir="$(mktemp -d)"
curl -fsSL https://derickebrln.github.io/PixelHain-Release/frameflow-archive-keyring.gpg -o "$download_dir/frameflow-archive-keyring.gpg"
sudo install -Dm644 "$download_dir/frameflow-archive-keyring.gpg" /usr/share/keyrings/frameflow-archive-keyring.gpg
curl -fsSL https://derickebrln.github.io/PixelHain-Release/FrameFlow-Debian13.sources -o "$download_dir/frameflow.sources"
sudo install -Dm644 "$download_dir/frameflow.sources" /etc/apt/sources.list.d/frameflow.sources
rm -r -- "$download_dir"
sudo apt update
sudo apt install frameflow-media-server
```

Für optionale kleine Video-Varianten:

```sh
sudo apt install ffmpeg
```

### MediaServer konfigurieren und als Dienst starten

Beta 1 stellt eine lokale Verwaltungsoberfläche bereit. Im Terminal, beispielsweise auf einem Headless-Linux-System mit einer regulären SSH-Sitzung, verwendest du:

```sh
sudo frameflow-media-admin --system
```

Für eine eigene portable Konfiguration stehen Terminal- und Desktop-Oberfläche zur Verfügung:

```sh
frameflow-media-admin --config /absoluter/pfad/config.json
frameflow-media-admin-gui --config /absoluter/pfad/config.json
```

Die Verwaltung unterstützt mehrere getrennte Medienfreigaben, Ordnerfilter, Geräteeinladungen und Widerruf. Die Programme öffnen keinen Verwaltungsport. Aktivierte Quellen stehen den gekoppelten Clients nach dem Dienstneustart zur Auswahl.

Das MediaServer-Paket liefert eine Konfigurationsdatei, einen systemd-Dienst und ein separates Dienstkonto aus. Die Einrichtungsanleitung liegt lokal unter `/usr/share/doc/frameflow-media-server/INSTALL.md`.

```sh
frameflow-media-server --help-install
frameflow-media-server --print-config
frameflow-media-server --print-systemd
sudoedit /etc/frameflow-media-server/config.json
```

Trage den ausdrücklich freigegebenen Medienordner und die TLS-Zertifikatsdateien ein. Originalmedien müssen für das eigene Dienstkonto ausschließlich lesbar sein. Der Dienst prüft den schreibgeschützten Medienmount beim Start. Geräteverwaltung und Varianten liegen im separaten privaten Dienstzustand. Beschreibbare Bind-Mount-Aliase auf den Medienordner, seine Unterordner oder darauf verweisende beschreibbare Zustandsordner werden ab Alpha 3 abgewiesen. Unter Windows ist ein eigens eingerichtetes Nicht-Administrator-Konto mit nachweislich ausschließlich lesenden Medien-ACLs (vorzugsweise ein schreibgeschütztes Volume) für die portable Vorabversion erforderlich. Die automatische Prüfung der effektiven Windows-Rechte ist in Arbeit.

Nach vollständiger Konfiguration prüfe und starte den Dienst.

```sh
sudo -u frameflow-media-server frameflow-media-server --config /etc/frameflow-media-server/config.json --check-config
sudo systemctl enable --now frameflow-media-server.service
sudo systemctl status frameflow-media-server.service
```

Eine Einmaleinladung für einen neuen Client erzeugst du mit:

```sh
sudo -u frameflow-media-server frameflow-media-server --config /etc/frameflow-media-server/config.json --approve-device "Gerät"
```

Der [MediaServer-Beta-3-Release](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/mediaserver-v0.1.0-beta.3) enthält Windows x64, Ubuntu 26.04 amd64 sowie Debian 12 und Debian 13 amd64. Weitere aktualisierte Linux-DEBs folgen nach ihrer Einzelprüfung. Der [Beta-2-Release](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/mediaserver-v0.1.0-beta.2) und frühere [Beta-1-Pakete](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/mediaserver-v0.1.0-beta.1) bleiben verfügbar.

### Pakete aktualisieren (Ubuntu und Debian)

```sh
sudo apt update
sudo apt upgrade
```

Der APT-Signaturschlüssel hat den Fingerabdruck `72E9 D4C9 FA16 C1F6 5B12 FF91 8860 C2C8 A2D7 83C8`.

## Android ARM64

[FrameFlow 0.5.0-beta.4 für Android herunterladen](https://github.com/derIckeBrln/PixelHain-Release/releases/download/client-source-archive-2026-12-20/FrameFlow-0.5.0-beta.4-android-arm64.apk). Android 9 oder neuer, Paket-ID `io.github.frameflow.app`. Die APK hat VersionCode 508 und ist mit dem dauerhaften PixelHain-Release-Schlüssel signiert. Bei der manuellen Installation verlangt Android gegebenenfalls die Freigabe für diese Installationsquelle. Weitere kompatibel signierte Versionen können als Update installiert werden. Eine ältere Test-APK mit abweichender Signatur erfordert eine getrennte Migration der Benutzerdaten. Prüfsumme und passendes Drittanbieter-Quellarchiv stehen beim jeweiligen Release.

## Windows x64

[FrameFlow 0.5.0-beta.4 für Windows x64 herunterladen](https://github.com/derIckeBrln/PixelHain-Release/releases/download/client-source-archive-2026-12-20/FrameFlow-0.5.0-beta.4-windows-x64.zip). Das ZIP vollständig in einen eigenen Ordner entpacken und `frameflow.exe` starten. Die mitgelieferten DLLs und Plugins bleiben im selben Paketordner. Die App bietet Updates über den öffentlichen Releaseindex an. Die Vorabversion wurde unter Wine und in einer Windows-11-KVM geprüft: Start, Profilmigration, H.264-Pixel/Seek, TLS, injizierte SDL-Eingabe und HEIF. Die physische Geräteabnahme steht aus. Prüfsumme und passendes Drittanbieter-Quellarchiv stehen beim jeweiligen Release.

## macOS (Apple Silicon)

[FrameFlow 0.5.0-alpha.4 für macOS ARM64 herunterladen](https://github.com/derIckeBrln/PixelHain-Release/releases/download/client-source-archive-2026-12-20/FrameFlow-0.5.0-alpha.4-macos-arm64.dmg). DMG öffnen und FrameFlow.app nach Programme ziehen. Alpha 4 bleibt verfügbar, bis ein neuer geprüfter Build vorliegt. Die Vorabversion ist ad-hoc signiert. Eine Apple-Developer-ID-Signatur und Notarisierung stehen noch aus; die macOS-Sicherheitseinstellungen können den Start einer solchen Vorabversion blockieren. Prüfsumme und passendes Drittanbieter-Quellarchiv stehen im historischen Quellenarchiv. Updates werden aus dem öffentlichen Releaseindex angeboten.

## Bisheriges FrameFlow-Flatpak

[FrameFlow.flatpakref](https://derickebrln.github.io/PixelHain-Release/FrameFlow.flatpakref) installiert die App und richtet den signierten Updatekanal ein. FrameFlow 0.5.0-beta.4 steht darüber bereit; das [signierte x86_64-Bundle](https://github.com/derIckeBrln/PixelHain-Release/releases/download/client-source-archive-2026-12-20/FrameFlow-0.5.0-beta.4-x86_64.flatpak) ist ebenfalls verfügbar. Der korrigierte Mountpunkt für die optionale Debug-Erweiterung bleibt erhalten. Die App-ID bleibt `io.github.frameflow.FrameFlow`, der Branch heißt `master`. Aktualisierungen laufen anschließend über Flatpak oder die eingebaute Updatefunktion. Der öffentliche Schlüssel hat den Fingerabdruck `9199 EDB4 040C 30DE C3B0 ADDB 8E92 0F45 333A B687`.

Die KDE-Laufzeit kommt separat von Flathub. Die genauen Quellarchive der mitgelieferten Flatpak-Bibliotheken stehen beim zugehörigen Release.

Wenn dieselbe App schon als Einzelpaket oder aus einem lokalen Remote installiert ist, wechsle die **Benutzerinstallation** so zur öffentlichen Quelle.

```sh
flatpak remote-add --user --if-not-exists frameflow-public https://derickebrln.github.io/PixelHain-Release/FrameFlow.flatpakrepo
flatpak install --user --reinstall frameflow-public io.github.frameflow.FrameFlow
```

Die App-ID und der Branch bleiben gleich. Die Neuinstallation löscht keine Nutzerdaten. Bei einer systemweiten Installation statt `--user` den bestehenden Installationsbereich verwenden.
