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
