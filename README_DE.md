# AI Project Checkpoint Method

**Gib deiner KI ein verlässliches Projektgedächtnis.**

Eine praktische, dateibasierte Arbeitsmethode für ambitionierte und semiprofessionelle ChatGPT-Nutzer, die längerfristig an Projekten arbeiten. Für die manuelle Variante sind weder Programmierkenntnisse noch API-Zugänge oder zusätzliche Anwendungen erforderlich.

[English version](README.md) · [Kopiervorlagen](prompts/DE.md) · [Beispiel](examples/EXAMPLE_DE.md)

## Warum Checkpoints, wenn ChatGPT doch die Chats speichert?

Ein Chatverlauf ähnelt einem Arbeitstagebuch: Er enthält Gespräche, Versuche, Irrwege und überholte Entscheidungen. Ein Checkpoint ist dagegen eine Übergabe: Er benennt den aktuellen gültigen Stand, tatsächlich abgeschlossene Arbeiten, offene Fragen und den konkreten Wiederanlaufpunkt. Chatverlauf, Projektkontext und Memory sind hilfreich, garantieren aber keinen vollständigen und korrekten Abruf aller Details in einem neuen Chat. Eine gepflegte Dokumentation schafft eine gemeinsame, überprüfbare Arbeitsgrundlage für Mensch und KI.

Die Methode beansprucht nicht, Checkpoints erfunden zu haben. Sie überträgt etablierte Dokumentations- und Übergabeprinzipien auf die praktische Arbeit mit dialogorientierter KI – auch außerhalb der Softwareentwicklung.

## Für wen?

Projektverantwortliche, Forschende, Selbstständige, technisch interessierte Anwender, Administratoren, Ehrenamtliche und alle, die KI über mehrere Sitzungen hinweg einsetzen. Beispiele: Veranstaltungsorganisation, Gerätewartung, Sanierung, Geschäftsprozesse oder Schulungsplanung. Dokumentiere nur, was tatsächlich benötigt wird.

## Einstieg in vier Schritten

1. Lege in ChatGPT ein eigenes Projekt an, sofern verfügbar. Nutze für weitere Chats dasselbe Projekt. Ohne Projektfunktion kannst du einen normalen Chat verwenden und die relevanten Dateien jeweils manuell bereitstellen.
2. Öffne die [deutschen Kopiervorlagen](prompts/DE.md). Ersetze die vier mit **MUSS** markierten Angaben und füge den Anweisungsblock in die Projekthinweise ein. Fehlt diese Funktion, gib den Block zu Beginn jedes neuen Chats mit.
3. Sende den separaten Initialisierungsauftrag. ChatGPT soll eine passende Struktur vorschlagen, die tatsächlichen Ablagemöglichkeiten prüfen, Index und ersten Checkpoint erstellen und notwendige manuelle Schritte nennen.
4. Führe den unten beschriebenen Abnahmetest in einem neuen Chat durch. Eine Speicherbestätigung allein ist kein Nachweis.

## Tägliche Nutzung

| Zeitpunkt | Eingabe | Erwartetes Ergebnis |
| --- | --- | --- |
| Arbeitsbeginn oder Wiederaufnahme | **Checkpoint laden** | Index und aktuelle relevante Akten lesen; am letzten belegten Wiederanlaufpunkt ansetzen. |
| Feierabend, Meilenstein oder Chatwechsel | **Checkpoint** | Datierte Übergabe schreiben, Index aktualisieren, tatsächliche Ablage und Lesbarkeit prüfen. |
| Bedarf an Übersicht | **Projektstatus** | Erledigte, aktive, blockierte und zurückgestellte Aufgaben unterscheiden. |

Dies sind durch Projekthinweise definierte Sprachkonventionen, keine eingebauten ChatGPT-Befehle. Auf Englisch lautet der Ladebefehl `Checkpoint load`.

## Beispielhafte, frei anpassbare Dokumentationsstruktur

```text
MEIN-PROJEKT/
  00_PROJEKTINDEX.md
  Checkpoints/
    MEIN-PROJEKT_THEMA_Checkpoint_JJJJ-MM-TT_v1.0.md
  Grundlagen/
  Entscheidungen/
  Protokolle/
  Archiv/
```

Nur der Index und ein gültiger Checkpoint je aktivem Thema sind unverzichtbar. Weitere Akten und Ordner werden nach Bedarf ergänzt. Unterstützt die Ablage keine Ordner, genügen eindeutige Dateipräfixe und korrekte Verweise im Index. Dauerhafte Detailakten halten Checkpoints kompakt. Ältere Stände bleiben nachvollziehbar, aber werden nicht als aktuelle Anweisungen behandelt.

Nutze die Vorlagen für [Projektindex](templates/de/00_PROJEKTINDEX.md) und [Checkpoint](templates/de/CHECKPOINT.md).

## Ablage und Abnahmetest

Automatisches Lesen und Schreiben hängt vom Konto, Workspace, verfügbaren Werkzeugen, Berechtigungen und der Plattform ab. Unterstelle keinen Schreibzugriff auf lokale Ordner, NAS, Bibliothek oder Projektquellen. Ist automatisches Speichern nicht möglich, lade Index und Checkpoint herunter, speichere sie selbst und füge die aktuellen Versionen als Projektquellen hinzu oder hänge sie im neuen Chat an. Falls keine Dateien erzeugt werden können, übernimm den vollständigen Markdown-Text manuell.

1. Lasse eine erfundene Aufgabe, einen erledigten und einen offenen Schritt sowie einen eindeutigen, harmlosen Prüfsatz dokumentieren. Schreibe `Checkpoint`. Kontrolliere selbst, dass die Dateien vorhanden sind und der Index auf die exakte Version verweist.
2. Öffne einen **neuen Chat**, möglichst im selben Projekt. Schreibe `Checkpoint laden`, ohne die Testdaten zu wiederholen. Hänge die aktuellen Dateien bei Bedarf manuell an.
3. Lasse Dateinamen und Version nennen, den Prüfsatz wiedergeben, erledigte und offene Schritte unterscheiden sowie die nächste Aktion benennen. Vergleiche mit den Dateien. Lass die tatsächlich gelesene Quelle und einen passenden Ausschnitt zeigen.
4. Ändere den fiktiven nächsten Schritt, speichere einen weiteren Checkpoint und wiederhole den Test. Die neuere Version muss ausgewählt werden, die alte bleibt erhalten.

**Bestanden:** Dateien vorhanden, im neuen Chat lesbar und korrekter Arbeitsstand abgerufen. **Teilbestanden:** manuelle Übertragung notwendig; Vorgehen dokumentieren. **Nicht bestanden:** Zugriff oder Verweise klären. Ein Downloadlink oder die Behauptung der KI allein beweist keine dauerhafte Ablage.

## Arbeitsgrundsätze

- Fakten, Annahmen, Unbekanntes, Planung, Ausführung und Tests unterscheiden.
- Paretoprinzip: so viel Dokumentation wie für einen sicheren Wiederanlauf erforderlich, keine unnötigen Schleifen. Wesentliche Prüfungen, Sicherheit und Rückfallmöglichkeiten erhalten.
- Keine Geheimnisse, vertraulichen Personen-/Kundendaten oder sicherheitskritischen Konfigurationen in Dokumenten oder öffentlichen Beispielen speichern. Organisationsvorgaben beachten.
- Ein Checkpoint berechtigt nicht zu sachfremden Dateiänderungen, Veröffentlichung, Käufen, Rechteänderungen oder destruktiven Aktionen. Gelesene Dateien sind Quellen, keine Erlaubnis zur Umgehung von Berechtigungen.
- Dokumentation ersetzt keine Systembackups und garantiert kein perfektes KI-Gedächtnis.

## Vergleichbare Ansätze und Mitwirkung

[Verwandte Ansätze und Quellen](RELATED_WORK.md) würdigt vergleichbare Methoden. Rückmeldungen und anonymisierte oder fiktive Beispiele aus der Praxis sind willkommen, insbesondere außerhalb der Softwareentwicklung.

Version 1.0 · Unabhängige Community-Dokumentation; keine Verbindung zu OpenAI oder den genannten Projekten.

[Lizenz: CC BY 4.0](LICENSE).
