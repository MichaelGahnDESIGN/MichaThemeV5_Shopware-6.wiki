# Installation

⚠️ Mach vor jeder Installation und vor jedem Update eine Sicherung von Shop und Datenbank. Probiere Neues zuerst in einem Test-Shop.

Du brauchst: Shopware 6.6 oder 6.7, PHP ab 8.2. Geprüft auf einem Demo-Shop mit Shopware 6.7.15.1.

## Datei

`MichaThemeV5.zip` aus dem [Release v2.3.0](https://github.com/MichaelGahnDESIGN/MichaThemeV5_Shopware-6/releases/tag/v2.3.0).

Zu jeder ZIP-Datei gibt es eine Datei mit der Endung `.sha256` (Prüfsumme). So prüfst du auf dem Mac im Terminal, ob die Datei unverändert ist:

```
shasum -a 256 -c MichaThemeV5.zip.sha256
```

Es muss `OK` erscheinen.

## Schritt für Schritt

1. Admin öffnen: **Erweiterungen, Meine Erweiterungen, Erweiterung hochladen**.
2. `MichaThemeV5.zip` wählen. Dann **installieren** und **aktivieren**.
3. **Inhalte, Themes**: MichaThemeV5 deinem Verkaufskanal zuweisen.
4. Cache leeren.

## Mit der Konsole (für Technik-Leute)

```
bin/console plugin:refresh
bin/console plugin:install --activate MichaThemeV5
bin/console theme:change
bin/console theme:compile
bin/console assets:install
bin/console scheduled-task:register
```
