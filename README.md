# FrameFlow Downloads

Öffentliche Vorabversionen von FrameFlow, Controller-Proxy und MediaServer stehen unter [Releases](https://github.com/derIckeBrln/FrameFlow-Release/releases). Jede Veröffentlichung nennt Quellstand, Zielsysteme, Prüfsummen und den getesteten Umfang.

## Aktualisierungen

FrameFlow für native Installationen liest den öffentlichen Release-Index `releases.json` und bietet bei Bedarf den passenden Download an. Ein Flatpak bezieht Updates über seine konfigurierte Flatpak-Quelle. Installierte Android-APKs können über ein neueres, kompatibel signiertes Paket aktualisiert werden.

Eine leere Plattformliste im Release-Index bedeutet, dass es derzeit für diese Plattform keinen freigegebenen Download gibt.

## Ubuntu 26.04

Die signierte APT-Quelle enthält FrameFlow für amd64 und arm64, den Controller-Proxy für amd64 und arm64 sowie MediaServer für amd64. Nach einmaligem Einrichten folgen Aktualisierungen über die normale Ubuntu-Paketverwaltung.

1. [Öffentlichen APT-Schlüssel herunterladen](https://derickebrln.github.io/FrameFlow-Release/frameflow-archive-keyring.gpg) und als `/usr/share/keyrings/frameflow-archive-keyring.gpg` installieren.
2. [APT-Quelldatei laden](https://derickebrln.github.io/FrameFlow-Release/FrameFlow.sources) und in `/etc/apt/sources.list.d/` ablegen.
3. `sudo apt update` ausführen und bei Bedarf `sudo apt install frameflow`, `sudo apt install frameflow-relay` oder `sudo apt install frameflow-media-server` wählen.

## Debian 12 und Debian 13 (MediaServer)

Für Debian 12 LTS (bookworm) und Debian 13 (trixie) gibt es getrennte native MediaServer-DEBs für amd64. Die APT-Quelle nutzt die gleichen öffentlichen Signierschlüssel wie Ubuntu.

1. [Öffentlichen APT-Schlüssel herunterladen](https://derickebrln.github.io/FrameFlow-Release/frameflow-archive-keyring.gpg) und als `/usr/share/keyrings/frameflow-archive-keyring.gpg` installieren.
2. Die zur Distribution passende [Debian-12-Quelldatei](https://derickebrln.github.io/FrameFlow-Release/FrameFlow-Debian12.sources) oder [Debian-13-Quelldatei](https://derickebrln.github.io/FrameFlow-Release/FrameFlow-Debian13.sources) in `/etc/apt/sources.list.d/` ablegen.
3. `sudo apt update` und `sudo apt install frameflow-media-server` ausführen. Für kleine Video-Varianten ist das separate Debian-Paket `ffmpeg` erforderlich.

## Steam Deck und Flatpak auf Linux

[FrameFlow.flatpakref](https://derickebrln.github.io/FrameFlow-Release/FrameFlow.flatpakref) installiert die App und richtet den signierten Updatekanal ein. Die App-ID bleibt `io.github.frameflow.FrameFlow`, der Branch heißt `master`. Aktualisierungen laufen anschließend über Flatpak oder die eingebaute Updatefunktion. Der öffentliche Schlüssel hat den Fingerabdruck `9199 EDB4 040C 30DE C3B0 ADDB 8E92 0F45 333A B687`.

Die KDE-Laufzeit kommt separat von Flathub. Die genauen Quellarchive der mitgelieferten Flatpak-Bibliotheken stehen beim zugehörigen Release.

Wenn dieselbe App schon als Einzelpaket oder aus einem lokalen Remote installiert ist, wechsle die **Benutzerinstallation** so zur öffentlichen Quelle.

```sh
flatpak remote-add --user --if-not-exists frameflow-public https://derickebrln.github.io/FrameFlow-Release/FrameFlow.flatpakrepo
flatpak install --user --reinstall frameflow-public io.github.frameflow.FrameFlow
```

Die App-ID und der Branch bleiben gleich. Die Neuinstallation löscht keine Nutzerdaten. Bei einer systemweiten Installation statt `--user` den bestehenden Installationsbereich verwenden.
