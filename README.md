# Dienst-App

Android-App für Kolleginnen und Kollegen im Rettungsdienst. Sie vergleicht den Dienstplan in **Geocon** mit den Schichten in **TAZE** und zeigt, was in TAZE oder Geocon noch fehlt.

**Aktuelle Version: 0.35.005** vom 02.01.2027 · [App herunterladen](https://github.com/Dirli01/dienst-app/raw/main/dienst-app-0.35.005.apk)

Alle Änderungen stehen in der [Änderungsliste](CHANGELOG.md).

## Was die App kann

| Bereich | Anzeigen | Speichern |
|---|---|---|
| Umkleidezeit in TAZE | ja | ja, nach deiner Bestätigung |
| Schichtende in TAZE, wenn ein Einsatz länger ging | ja | ja, zusammen mit der Umkleidezeit |
| Pause in TAZE | ja | ja, nach deiner Bestätigung und erst nach der Umkleidezeit |
| Fehlende Schicht in TAZE | ja | ja, nach deiner Bestätigung |
| Früherer Schichtbeginn in TAZE | ja | nein, bitte von Hand eintragen |
| Überstunden mit Einsatznummer in Geocon | ja | ja, nach deiner Bestätigung. Enden sie um oder nach Mitternacht, bestätigst du sie immer selbst in der App. Bei mehreren Diensten am Tag bitte von Hand in Geocon eintragen |

Mit „Automatisch speichern“ in den Einstellungen trägt die App nach „Dienste holen“ ohne Nachfrage ein, was sicher ist. Der Schalter ist zuerst aus. Bei Unklarheiten fragt sie weiterhin, nach einer Störung hört sie auf und versucht denselben Tag nicht noch einmal von allein.

Außerdem:

- Tage, an denen etwas nicht stimmt, stehen aufgeklappt oben. Tage ohne Handlungsbedarf sind zusammengeklappt, mit einer kurzen Zusammenfassung. Ältere und in TAZE gesperrte Dienste stehen ganz unten.
- Ladebalken mit geschätzter Restzeit und Anzeige, wie gut die Verbindung ist. Bricht sie ab, zeigt die App keine halb geladenen Dienste.
- Eine kurze Einführung mit Bildern, die du überspringen und jederzeit wiederholen kannst.
- Einsätze der Folgeschicht erkennen und nicht mitzählen. Ist die App unsicher, fragt sie, ob der Einsatz deiner war.
- Einzelne Tage auslassen, wenn ein Einsatz nicht zu dir gehört. Das passiert, wenn sich die Folgeschicht am NIDApad nicht mit eigenen Daten anmeldet.
- Erinnerung 7 und 12 Tage nach dem letzten Lauf, weil TAZE ältere Tage sperrt. Du kannst sie abschalten, ändern, löschen und eigene hinzufügen. Die App warnt dich, wenn eine Erinnerung für den eingestellten Rückblick zu spät kommt.
- Updates direkt aus der App, mit einer Liste der Änderungen.
- Vorschläge und Fehler direkt aus der App melden, auf Wunsch auch per WhatsApp.

- Nie die Bearbeitung einer Schicht in TAZE abschließen und nichts löschen. Beides ist in der App fest gesperrt.

Die App ist ein Prototyp. Umkleide, Pause, fehlende Schicht und Überstunden hat sie bis zum 29.12.2026 jeweils mindestens einmal an echten Diensten gespeichert. Ein geändertes Schichtende, Zeiten nach Mitternacht und das automatische Speichern liefen bisher nur an nachgebauten Seiten. Prüfe deine Zeiten immer selbst.

## Installieren

Du brauchst ein Handy mit Android 8 oder neuer.

1. Lade oben die aktuelle Version herunter.
2. Öffne die Datei auf dem Handy.
3. Android fragt, ob du Apps aus dieser Quelle erlauben willst. Stimme zu.
4. Tippe auf „Installieren“.

**Samsung:** Meldet das Handy, dass die Installation blockiert ist, schalte in den Einstellungen unter „Sicherheit und Datenschutz“ den „Auto Blocker“ für die Installation aus. Schalte ihn danach wieder ein.

## Benutzen

1. Tippe auf „Einstellungen“, dann auf „Zugangsdaten“ und gib deine Daten für Geocon und TAZE ein.
2. Tippe auf „Dienste holen“ und lass die App offen, bis die Liste erscheint. Das dauert ein paar Minuten.
3. Schau dir jeden Tag an.
4. Fehlt etwas, tippe auf „Alles in TAZE eintragen …“ oder „Überstunden in Geocon speichern …“. Die App zeigt dir alte und neue Zeiten und speichert erst, wenn du zustimmst.

Ein Dienst wird 24 Stunden nach Dienstende ausgewertet, weil Einsätze in TAZE verspätet erscheinen. Diese Wartezeit kannst du unter „Einstellungen“, „Erweiterte Einstellungen“ zwischen 0 und 336 Stunden frei eintippen. Dort lassen sich auch der Rückblick (3 bis 14 Tage, mehr hilft wegen der Sperre in TAZE nicht) und die Geduld mit langsamen Webseiten (normal, doppelt, dreifach) ändern. Ändere diese Werte nur, wenn du dich auskennst. Unter 12 Stunden liegen Einsätze in TAZE vielleicht noch nicht vor. Ab 144 Stunden können Tage schon gesperrt sein, bevor die App sie auswertet. Öffne die App am besten einmal pro Woche. TAZE sperrt Tage nach etwa zwei Wochen.

Unter „Einstellungen“ kannst du außerdem deine Zugangsdaten ändern, das Design fest auf hell oder dunkel stellen (im Standard richtet es sich nach dem Handy) und das Fenster mit den Webseiten von Geocon und TAZE während des Laufs ganz ausblenden. Die App arbeitet dann im Hintergrund weiter.

## Datenschutz und Sicherheit

- Deine Zugangsdaten bleiben verschlüsselt auf deinem Handy. Die App benutzt sie nur zum Anmelden bei TAZE und Geocon.
- Deine Dienste und Zeiten bleiben auf dem Handy. Für Updates ruft die App dieses Repository auf.
- Meldungen gehen nur ab, wenn du sie sendest. Sie laufen über Cloudflare und werden in einem privaten GitHub-Repository gespeichert. Dienste, Uhrzeiten und Zugangsdaten hängt die App dabei nicht an.
- Ein Schreibschutz sperrt Änderungen an TAZE und Geocon. Er öffnet sich nur für den einen Eintrag, den du bestätigt hast oder den die App mit „Automatisch speichern“ gerade einträgt.
- Nach dem Speichern lädt die App den Tag neu und prüft, ob alles stimmt.
- Berichte verschickst du nur selbst. Du siehst sie vorher vollständig.
- Vor jedem Update prüft die App die Prüfsumme der Datei. Android nimmt nur Updates an, die mit demselben Schlüssel signiert sind.

Fingerabdruck des Signaturzertifikats (SHA-256):

```
7cf209b96b768bbeb50dc68c33be46bc2f9b46352c75757983f77aafc7255a48
```

## Was in diesem Repository liegt

| Datei | Zweck |
|---|---|
| `dienst-app-X.Y.apk` | Die fertige App. Ältere Versionen bleiben liegen, damit verschickte Links weiter funktionieren. |
| `version.json` | Daran erkennt die App, ob es ein Update gibt. Enthält Dateiname, Prüfsumme und Neuerungen. |
| `CHANGELOG.md` | Änderungen aller Versionen mit Datum und Prüfsumme. |
| `README.md` | Diese Beschreibung. |

Der Quellcode ist hier nicht veröffentlicht. Bitte stell hier keine persönlichen Daten, Dienstpläne oder Zugangsdaten ein, denn alles in diesem Repository ist öffentlich.

## Fehler und Vorschläge

Tippe in der App ganz unten auf „Fehler melden“ oder „Vorschlag machen“ und dann auf „Senden“. Ohne Netz hebt die App die Meldung auf und sendet sie beim nächsten Öffnen. Über „Per WhatsApp“ kannst du sie auch selbst verschicken.

## Hinweis

Das ist ein privates Projekt und keine offizielle App der Hersteller von TAZE oder Geocon. Du benutzt sie auf eigene Verantwortung.
