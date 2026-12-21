# PixelHain Downloads

Die öffentlichen Vorabversionen von PixelHain und seinen Serverkomponenten stehen unter [Releases](https://github.com/derIckeBrln/PixelHain-Release/releases). Jede Veröffentlichung nennt Quellstand, Zielsysteme, Prüfsummen und den getesteten Umfang. Frühere Pakete sind unter ihren damaligen Dateinamen verfügbar. [PixelHain-Website](https://pixelhain.initinsights.de/)

## PixelHain Beta 7 installieren

[PixelHain 0.5.0-beta.7](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/pixelhain-v0.5.0-beta.7) ist für Steam Deck und Linux x86_64 als Flatpak sowie für Ubuntu 26.04 amd64 als DEB verfügbar. Beim Release stehen die Prüfsummen und die zugehörigen Drittquellen.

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

PixelHain für native Installationen liest den öffentlichen Release-Index `releases.json` und bietet bei Bedarf den passenden Download an. Ein Flatpak bezieht Updates über seine konfigurierte Flatpak-Quelle. Installierte Android-APKs können über ein neueres, kompatibel signiertes Paket aktualisiert werden.

Der [Release-Index](https://derickebrln.github.io/PixelHain-Release/releases.json) verweist für jede Plattform auf die neueste tatsächlich freigegebene Version. Die originalen Drittanbieter-Quellarchive älterer Client-Pakete sind im [historischen Quellenarchiv](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/client-source-archive-2026-12-20) verfügbar. Dort stehen auch die jeweiligen SHA-256-Prüfsummen und die Zuordnung zu den veröffentlichten Binärpaketen. Quellanfragen können über den [öffentlichen Issue-Tracker](https://github.com/derIckeBrln/PixelHain-Release/issues/new) gestellt werden.

## Offline-Kartenpakete

Die Kartenpakete enthalten vollständige Weltkartenstufen und werden über die PixelHain-Einstellungen heruntergeladen.

- [Relief und Satellit, Stufen 5–8 (GeoTiles v1.0.0)](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/geotiles-v1.0.0)
- [Relief, Basisstufe 4 (GeoTiles v1.1.0)](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/geotiles-v1.1.0)

Die Dateien entsprechen den bisherigen GeoTiles-Archiven bytegenau. Die jeweiligen Releases enthalten Manifeste, SHA-256-Prüfsummen und `LICENSES.md` mit den Herkunfts- und Nutzungsbedingungen. Bildquelle: MODIS / NASA Earth Observatory, NASA Global Imagery Browse Services (GIBS), Teil von NASA ESDIS. Hier gelten die [NASA-GIBS-Nutzungshinweise](https://nasa-gibs.github.io/gibs-api-docs/#data-use-guidance-and-acknowledgements) sowie die in den Release-Lizenzdateien angegebenen Bedingungen.

## Bisherige Ubuntu-26.04-Pakete

Die früheren Pakete FrameFlow 0.5.0-beta.4, FrameFlow Relay 0.1.0-beta.2 und FrameFlow MediaServer 0.1.0-beta.3 bleiben im Archiv verfügbar. [Aktuelles PixelHain Relay](#pixelhain-relay-für-ubuntu)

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

FrameFlow-MediaServer:

```sh
sudo apt install frameflow-media-server
```

## PixelHain Relay für Ubuntu

PixelHain Relay **0.1.0-beta.3.3** ist für Ubuntu 24.04 LTS (Noble) und Ubuntu 26.04 LTS (Resolute) auf amd64 und arm64 verfügbar. Der Release enthält auch direkte DEBs, Windows- und macOS-ZIPs, Linux-Archive und Prüfsummen. [PixelHain Relay 0.1.0-beta.3.3](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/relay-v0.1.0-beta.3.3)

| System | Signierte APT-Quelle |
| --- | --- |
| Ubuntu 24.04 LTS (Noble) | [PixelHain-Ubuntu24.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain-Ubuntu24.sources) |
| Ubuntu 26.04 LTS (Resolute) | [PixelHain.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain.sources) |

Für eine neue APT-Quelle den [PixelHain-Archivschlüssel](https://derickebrln.github.io/PixelHain-Release/pixelhain-archive-keyring.gpg) und die zur Ubuntu-Version passende Quelldatei verwenden. Der APT-Abschnitt unten enthält den Fingerabdruck. Wenn die signierte Paketquelle bereits eingerichtet ist, dieselbe Quelle weiterverwenden. Vor dem Wechsel von `frameflow-relay` die Konfiguration, die Umgebungsdatei und lokale systemd-Ergänzungen sichern und den alten Dienst stoppen.

```sh
sudo apt update
sudo apt install pixelhain-relay
```

Beim Wechsel die gesicherten Einstellungen unter `/etc/pixelhain-relay/` übernehmen und mit `pixelhain-relay -check -config /etc/pixelhain-relay/relay.conf` prüfen. Danach lässt sich der neue Dienst mit `sudo systemctl enable --now pixelhain-relay` starten. Die vollständige Anleitung `INSTALL.md` liegt im Linux-Archiv und unter `/usr/share/doc/pixelhain-relay/`.

## PixelHain MediaServer für Debian und Ubuntu

[PixelHain MediaServer 0.1.0-beta.4](https://github.com/derIckeBrln/PixelHain-Release/releases/tag/pixelhain-mediaserver-v0.1.0-beta.4) steht für Debian 13 (einschließlich OMV), Debian 12 und Ubuntu 26.04 bereit, jeweils amd64. Der Release enthält direkte DEBs, Prüfsummen und die zugehörigen Drittquellen.

| System | Signierte APT-Quelle |
| --- | --- |
| Debian 13 / OMV | [PixelHain-Debian13.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain-Debian13.sources) |
| Debian 12 | [PixelHain-Debian12.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain-Debian12.sources) |
| Ubuntu 26.04 | [PixelHain.sources](https://derickebrln.github.io/PixelHain-Release/PixelHain.sources) |

Verwende den [öffentlichen APT-Schlüssel](https://derickebrln.github.io/PixelHain-Release/pixelhain-archive-keyring.gpg) und die zur Distribution passende Quelldatei. Bei einer bereits eingerichteten PixelHain-Quelle genügt:

```sh
sudo apt update
sudo apt install pixelhain-media-server
```

Der Dienst bleibt bis zur Einrichtung deaktiviert. Wechsle bei einer vorhandenen Installation gemäß der mitgelieferten Anleitung. Für die Erstkonfiguration liegen das CLI, die lokale Verwaltung und die Systemd-Unit unter den neuen Namen vor:

```sh
pixelhain-media-server --help-install
sudo pixelhain-media-admin --system
sudoedit /etc/pixelhain-media-server/config.json
sudo -u pixelhain-media-server /usr/bin/pixelhain-media-server --config /etc/pixelhain-media-server/config.json --check-config
sudo systemctl enable --now pixelhain-media-server.service
```

Verwende nur ausdrücklich freigegebene, schreibgeschützte Medienexporte. Die lokale Einrichtungsdokumentation liegt unter `/usr/share/doc/pixelhain-media-server/INSTALL.md`. Frühere Pakete für weitere Plattformen sind über die bisherigen Release-Einträge erreichbar.

### Pakete aktualisieren (Ubuntu und Debian)

```sh
sudo apt update
sudo apt upgrade
```

Der APT-Signaturschlüssel hat den Fingerabdruck `72E9 D4C9 FA16 C1F6 5B12 FF91 8860 C2C8 A2D7 83C8`.

## Android ARM64

[FrameFlow 0.5.0-beta.4 für Android herunterladen](https://github.com/derIckeBrln/PixelHain-Release/releases/download/client-source-archive-2026-12-20/FrameFlow-0.5.0-beta.4-android-arm64.apk). Android 9 oder neuer, Paket-ID `io.github.frameflow.app`. Die APK hat VersionCode 508 und ist mit dem dauerhaften PixelHain-Release-Schlüssel signiert. Bei der manuellen Installation verlangt Android gegebenenfalls die Freigabe für diese Installationsquelle. Weitere kompatibel signierte Versionen können als Update installiert werden. Eine ältere Test-APK mit abweichender Signatur erfordert eine getrennte Migration der Benutzerdaten. Prüfsumme und passendes Drittanbieter-Quellarchiv stehen beim jeweiligen Release.

## Windows x64

[PixelHain 0.5.0-beta.7 für Windows x64 herunterladen](https://github.com/derIckeBrln/PixelHain-Release/releases/download/pixelhain-v0.5.0-beta.7/PixelHain-0.5.0-beta.7-windows-x64.zip). Das ZIP vollständig in einen eigenen Ordner entpacken und `pixelhain.exe` starten. Die mitgelieferten DLLs und Plugins bleiben im selben Paketordner. Die App bietet Updates über den öffentlichen Releaseindex an. Das Paket nutzt das unveränderte Qt 6.10.2; die bekannten Qt-Sicherheitshinweise (Font-Pfad, QtWebSockets) sind zurückgestellt und noch nicht behoben. Es ist unsigniert und wurde nur unter Wine geprüft: Start, Smoke-Test, H.264-Pixel/Seek, injizierte SDL-Eingabe, HEIF und Profilmigration von Beta 4. Die Prüfung auf echter Windows-Hardware steht aus. Prüfsumme und passendes Drittanbieter-Quellarchiv stehen beim Release.

## macOS (Apple Silicon)

[PixelHain 0.5.0-beta.7 für macOS ARM64 herunterladen](https://github.com/derIckeBrln/PixelHain-Release/releases/download/pixelhain-v0.5.0-beta.7/PixelHain-0.5.0-beta.7-macos-arm64.dmg). DMG öffnen und PixelHain.app nach Programme ziehen. Das Paket ist ad-hoc signiert und nicht notarisiert; macOS kann den ersten Start blockieren. Es wurde auf einem GitHub-Actions-macOS-Runner mit Homebrew-Qt 6.12.1 gebaut und nur dort geprüft (Startprüfung, Signaturprüfung, Abhängigkeitsinventar), nicht auf echter Mac-Hardware. Die bekannten Qt-Sicherheitshinweise sind für dieses Paket zurückgestellt. Prüfsumme und passendes Drittanbieter-Quellarchiv stehen beim Release. Updates werden aus dem öffentlichen Releaseindex angeboten.

## Bisheriges FrameFlow-Flatpak

[FrameFlow.flatpakref](https://derickebrln.github.io/PixelHain-Release/FrameFlow.flatpakref) installiert die App und richtet den signierten Updatekanal ein. FrameFlow 0.5.0-beta.4 steht darüber bereit; das [signierte x86_64-Bundle](https://github.com/derIckeBrln/PixelHain-Release/releases/download/client-source-archive-2026-12-20/FrameFlow-0.5.0-beta.4-x86_64.flatpak) ist ebenfalls verfügbar. Der korrigierte Mountpunkt für die optionale Debug-Erweiterung bleibt erhalten. Die App-ID bleibt `io.github.frameflow.FrameFlow`, der Branch heißt `master`. Aktualisierungen laufen anschließend über Flatpak oder die eingebaute Updatefunktion. Der öffentliche Schlüssel hat den Fingerabdruck `9199 EDB4 040C 30DE C3B0 ADDB 8E92 0F45 333A B687`.

Die KDE-Laufzeit kommt separat von Flathub. Die genauen Quellarchive der mitgelieferten Flatpak-Bibliotheken stehen beim zugehörigen Release.

Wenn dieselbe App schon als Einzelpaket oder aus einem lokalen Remote installiert ist, wechsle die **Benutzerinstallation** so zur öffentlichen Quelle.

```sh
flatpak remote-add --user --if-not-exists frameflow-public https://derickebrln.github.io/PixelHain-Release/FrameFlow.flatpakrepo
flatpak install --user --reinstall frameflow-public io.github.frameflow.FrameFlow
```

Die App-ID und der Branch bleiben gleich. Die Neuinstallation löscht keine Nutzerdaten. Bei einer systemweiten Installation statt `--user` den bestehenden Installationsbereich verwenden.
