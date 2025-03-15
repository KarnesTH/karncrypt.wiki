# Erste Schritte

## Erster Start
Beim ersten Start von KarnCrypt hast du zwei Möglichkeiten:

![Erste Schritte Hauptfenster](https://github.com/KarnesTH/karncrypt/blob/main/images/first_steps.png)

1. Neue Installation
2. Backup Wiederherstellen

### 1. Neue Installation

![Erste Schritte installation](https://github.com/KarnesTH/karncrypt/blob/main/images/first_steps_installation.png)

1. Hier gibst du der Datenbank-Datei einen Namen

> **Hinweis**
>
> Der Datenbankname muss nicht unbedingt geändert werden.
> Wenn ihr Änderungen macht stellt sicher das ihr der Name mit .db beendet wird z.B. `test_db.db`

2. Hier kannst du einen Pfad angeben, wo du die Datenbank-Datei speichern möchtest.

> **Hinweis**
> - Standardmäßig wird diese im Konfigurationsverzeichnis gespeichert.
> - Der gezeigte Pfad wird je nach Betriebssystem sich ändern. Bei Windows Systemen wird z.B.: `C:\Users\Dein Benutzername\AppData\Roaming\karnes-development\karncrypt` stehen.
> - Der Pfad kann durch klicken des Ordner-Icons ausgewählt werden.

3. Hier kannst du einen Pfad angeben, wo die Backup Dateien gespeichert werden sollen.

> **Hinweis**
>
> Wie bei dem Datenbank-Pfad ist dieser Optional und muss nicht geändert werden. Die Standard-Pfade sind im Konfigurationsverzeichnis.

Klicke auf den "Weiter"-Button und du kommst zu dieser Ansicht:

![Erste Schritte Registrierung](https://github.com/KarnesTH/karncrypt/blob/main/images/first_steps_installation_registiter.png)

1. Hier kannst du einen Benutzer zur Anmeldung eingeben
2. Wähle ein starkes Passwort aus oder lass dir ein Passwort über den "Generieren"-Button generieren.
3. Wiederhole dein Passwort

> **Hinweis**
>
> Das generierte Passwort hat standardmäßig eine Länge von 16 Zeichen

Sobald du dich erfolgreich registriert hast, wirst du zur Login-Seite weitergeleitet. Ab jetzt kannst du die Anwendung benutzen.

> **Achtung**
>
> Zur Zeit ist es noch nicht möglich das Passwort wiederherzustellen. Das Bedeutet, solltet ihr euer Passwort vergessen, gibt es keine möglichkeit eure gespeicherten Passwörter zu retten.

### 2. Backup Wiederherstellen

![Erste Schritte Backup Wiederherstellen](https://github.com/KarnesTH/karncrypt/blob/main/images/first_steps_recovery.png)

Sobald ihr auf den "Backup Wiederherstellen"-Button drückt, erscheint ein Dialog:

![Erste Schritte Backup Wiederherstellen Passwort verifizieren](https://github.com/KarnesTH/karncrypt/blob/main/images/first_steps_recovery_verify.png)

1. Hier müsst ihr euer Passwort eingeben mit dem ihr das Backup erstellt habt. Dies wird benötigt um die Datenbank zu öffnen und die Daten wiederherzustellen.

### Tipps zur Passwortwahl:
- Nutze einen ganzen Satz als Master-Passwort
- Kombiniere Groß/Kleinbuchstaben, Zahlen und Sonderzeichen
- Je länger, desto sicherer