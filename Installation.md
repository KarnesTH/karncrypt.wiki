# Installation

## Windows
1. Geh auf die [Releases](https://github.com/KarnesTH/karncrypt/releases/latest) Seite
2. Lade dir die `karncrypt_v*_x64-setup.exe` oder die `karncrypt_v*_x64_de-DE.msi` runter
3. Führe die Installation aus

**Hinweis**: Dein Browser oder Windows SmartScreen zeigt eventuell eine Warnung. Das ist normal, da die App (noch) nicht signiert ist. Du kannst die Installation trotzdem fortsetzen:
- Klick bei Windows SmartScreen auf "Weitere Informationen" → "Trotzdem ausführen"
- Die App ist Open Source - du kannst den Code jederzeit prüfen

## macOS
1. Lade die `.dmg` Datei von der [Releases](https://github.com/KarnesTH/karncrypt/releases/latest) Seite
2. Öffne die .dmg Datei
3. Zieh KarnCrypt in deinen Applications Ordner
4. Beim ersten Start: Rechtsklick auf die App → "Öffnen"

**Hinweis**: Auch unter macOS könnte eine Sicherheitswarnung erscheinen.

## Linux
Such dir das passende Paket für deine Distribution aus:
- `.deb` für Debian/Ubuntu-basierte Systeme
- `.rpm` für Fedora/RHEL-basierte Systeme
- `.AppImage` für universelle Linux-Kompatibilität

### Debian/Ubuntu
```bash
sudo dpkg -i karncrypt_x.x.x_amd64.deb
```

### Fedora/RHEL
```bash
sudo rpm -i karncrypt-x.x.x.x86_64.rpm
```

### AppImage
1. Lade die .AppImage Datei runter
2. Mach sie ausführbar: `chmod +x KarnCrypt_x.x.x_amd64.AppImage`
3. Starte die App durch Doppelklick oder über's Terminal

## Systemanforderungen
- **Betriebssystem**: 
  - Windows 10/11 (64-bit)
  - macOS 11 (Big Sur) oder neuer
  - Linux (moderne 64-bit Distribution)
- **Speicherplatz**: ~100 MB
- **RAM**: 4GB
- **CPU**: 
  - x86_64 (64-bit) Prozessor
  - Apple Silicon (aarch64)