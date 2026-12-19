[🇬🇧 English](README.md) · 🇩🇪 Deutsch

# UserScripts

Abhängigkeitsfreie [ScriptCat](https://scriptcat.org/)-Userscripts, die die nervigen Stellen von Streaming-Oberflächen beheben: Vollbild, das Folgenwechsel übersteht, eine Text-Baum-Ansicht der ganzen Seite, eine lokale Merkliste und ein Sleep-Timer.

| Script | Seite | Kurz |
|--------|-------|------|
| `JoynScriptV1.0.0.js` | joyn.de | festes Vollbild, „Meine Serien“, Baum-Ansicht, Sleep-Timer |
| `RTLPlusScriptV1.0.0.js` | plus.rtl.de | gleicher Kern wie JoynScript |
| `YouTubeScriptV1.0.0.js` | youtube.com | YouTube als Text-Baum, eigene Liste, Sleep-Timer |

## Kurzfassung

- **Warum:** Streaming-Seiten bauen den Player bei jedem Folgenwechsel neu auf, das beendet das Vollbild stillschweigend, und sie haben keine brauchbare eigene Merkliste. Außerdem wollte ich einen Sleep-Timer zum Einschlafen beim Schauen, der sich merkt, wo ich angefangen habe.
- **Was ich gebaut habe:** Drei Userscripts in reinem JavaScript ohne `@require`. Joyn und RTL+ teilen sich einen Kern, nur der `SITE`-Block unterscheidet sich. Die Scripts führen einen lokalen Verlauf, zeigen die Seite als Baum im Stil von `git log --graph` und haben einen Sleep-Timer, der sich den Startpunkt merkt.
- **Der schwierige Teil:** Das Vollbild. Der Player ruft `requestFullscreen()` auf einem Container auf, den React bei jedem Folgenwechsel ersetzt, also verwirft der Browser das Vollbild. Selektoren helfen nicht, weil sich die Klassennamen bei jedem Deploy ändern. Die Lösung hängt sich im Seiten-Kontext in `requestFullscreen`/`exitFullscreen` ein, verlegt das Vollbild auf `<html>` und findet den Player über das größte `<video>`.
- **Als Nächstes:** Joyn und RTL+ sind zu etwa 99 % derselbe Code; ein gemeinsamer Build-Schritt würde die Doppelung beseitigen.

Mit Claude Code als Helfer gebaut. Ich entscheide, prüfe und teste.

## Features

- **Festes Vollbild** (Joyn, RTL+): Der Vollbild-Button des Players funktioniert wie gewohnt, der Zustand liegt aber auf `<html>`, und ein CSS-Theater-Modus wird nach Folgenwechseln neu angewendet. `T` schaltet den Theater-Modus.
- **„Meine Serien“** (Stern-Button oder `/`): Alles, was du länger als 20 s schaust (Videos über 5 Min), wird lokal mit letzter Folge und Fortschrittsbalken gespeichert, ist anpinnbar und sofort filterbar.
- **Baum-Ansicht** (`Strg+K`): die ganze Seite als Text-Baum, Serien klappen bis Staffel und Folge auf, mit Gesehen-/Angefangen-Markierungen. Komplett per Tastatur bedienbar, Ausblend-Filter (Sport, News, Kinder, ...), Hintergrund-Themes, Sidebar-Modus.
- **Sleep-Timer** (`Z`): 15 / 30 / 45 / 60 / 90 Min oder „Ende dieser Folge“, danach Pause und Weiterleitung auf `about:blank`. Der Startpunkt (Folge + Zeit) wird gespeichert, damit du genau dort weiterschauen kannst.
- **YouTubeScript:** gleicher Baum und Timer für YouTube; Theater-Modus, Vollbild und `/` bleiben nativ.

## Tech-Stack

Vanilla JavaScript (ES2020+), ScriptCat / GM-API (`GM_getValue`, `GM_setValue`, `unsafeWindow`), MutationObserver. Keine externen Bibliotheken. Kommentare im Code sind deutsch.

## Schnellstart

1. [ScriptCat](https://scriptcat.org/) im Browser installieren.
2. Eine Script-Datei aus diesem Repo öffnen (Raw-Ansicht) und über ScriptCat installieren.
3. Die passende Seite öffnen. Getestet auf Brave.

## Tasten (Joyn / RTL+)

| Taste | Aktion |
|-------|--------|
| `Strg+K` | Baum an/aus |
| `/` oder Stern-Button | „Meine Serien“ |
| `Z` / `Shift+Z` | Sleep-Timer weiterschalten / aus |
| `T` | Theater-Modus |
| `Alt+S` / `Alt+P` | Baum-Einstellungen / Bezahl-Titel ein/aus |

## Credits

Diese Scripts sind aus meinem ersten Userscript entstanden, das auf einem Userscript unter GPL-3.0-or-later von **AniPlayer** ([Greasy-Fork-Profil](https://greasyfork.org/users/1400386)) aufgebaut war. Inzwischen ist alles neu geschrieben, die Lizenz dieses Ausgangspunkts bleibt aber.

## Verantwortungsvolle Nutzung

Komfortfunktionen nur fürs eigene Schauen; die Scripts ändern die Oberfläche lokal und umgehen weder DRM noch Paywalls oder Bot-Schutz. Keine Verbindung zu Joyn, RTL+ oder YouTube; deren Nutzungsbedingungen beachten.

## Lizenz

GPL-3.0, siehe [LICENSE](LICENSE). Copyright (c) 2026 Saos-EBB.
