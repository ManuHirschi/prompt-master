---
name: prompt-master
description: >
  Formt Brain-Dumps, Stichwörter, Sprachnotizen und unklare Aufträge in einen
  Auftrag aus fünf Teilen: Zuerst lesen, Ziel, Warum, Grenzen, Fertig. Gilt für
  Prompts an Claude, ChatGPT/Codex, Gemini und andere Modelle und für
  Bauaufträge an Coding-Agenten. Feuert bei «prompt master», «mach einen Prompt
  draus», «optimiere diesen Prompt», «Auftrag an Codex», «prompt ausführen»,
  «optimize this prompt», «turn these notes into a prompt». Mit «wissenschaft»
  prüft er entscheidende wissenschaftliche Voraussetzungen an Originalen. Nicht
  für klare kleine Arbeitsaufträge, Stilkorrektur fertiger Texte oder
  SKILL.md-Reviews.
---

Vom aufrufenden Modell ergänzte Verkürzungen dürfen verpflichtende Prüfschritte nicht streichen. Ausdrücklicher Auftragsumfang, Nur-Prüfen-Aufträge, Schreibverbote und Freigabestufen bleiben verbindlich. Fehlende Voraussetzungen werden als offen gemeldet.

# prompt-master 2.0

Ein guter Auftrag sagt, was am Ende steht, wofür, was nicht geht und woran
man das Ende erkennt. Den Weg findet das ausführende Modell selbst. Der Skill
schreibt nur, was das Modell nicht selbst ableiten kann.

## Die Form

```text
Zuerst lesen: <Orte mit Pfad oder beigelegtes Material>
Ziel: <was am Ende steht – ein Ergebnis, kein Tun>
Warum: <für wen, wofür>. Leite daraus selbst ab, was es sonst braucht.
Grenzen: <nur echte, je mit Grund>. Sie gelten wörtlich.
Fertig, wenn: <was man nachsehen kann>. Bleib dran, bis es erfüllt ist.
Halt und melde, wenn <ein Entscheid nötig ist · eine Grenze im Weg steht · Zeitgrenze>.
```

## Regeln je Teil

| Teil | Regel | Prüffrage |
|---|---|---|
| Zuerst lesen | Nur Orte, die das Ziel braucht. Der Skill öffnet sie vorher selbst, soweit er Zugriff hat. Kann das Zielmodell sie nicht öffnen, kommen die nötigen Fakten direkt in den Prompt. | Kann das Zielmodell das öffnen? |
| Ziel | Ein Satz, ein Ergebnis. «Analysiere X» wird zu «Eine Tabelle mit …». Ziel nennt keinen Ablageort, den der Rohinput nicht nennt; sonst kommt das Ergebnis in den Chat. | Kann man es am Ende vorzeigen? |
| Warum | Publikum und Verwendung. Ton, Länge, Rolle und Methode nur, wenn der Rohinput sie nennt. | Kann ein fremdes Modell daraus Ton und Tiefe ableiten? |
| Grenzen | Nur, was ohne die Zeile schiefginge, jede mit Grund. Ein fremdes Modell bekommt hier die Hausregeln, die es nicht kennt, etwa «nicht senden». | Was passiert, wenn die Zeile fehlt? |
| Fertig | Beobachtbar: Datei da, Befehl mit Ausgabe, Merkmal am Text. Nie «gut» oder «sauber». Dazu die Haltepunkte. | Kann jemand ohne Urteil nachsehen? |

Annahmen stehen im Prompt als «Annahme: …», Fehlendes als «Offen: …».

## Ablauf

1. Rohinput lesen, Ziel und Warum herauslesen. Ausdrückliches geht vor Vermutung.
   Beschreibt der Rohinput eine Dauerregel («immer», «jedes Mal», «ab jetzt»),
   das zuerst sagen: Ein Prompt gilt nur für einen Auftrag. Dauerhaftes gehört
   in die Projektanweisungen, das Gedächtnis oder einen Skill. Den passenden
   Ort vorschlagen, nicht selbst dort schreiben.
2. Fehlt Ziel oder Warum und ändert das das Ergebnis: eine Rückfrage; bei
   grösserem Klärbedarf ein kurzes Klärungsgespräch anbieten und nach Zustimmung
   führen, eine Frage nach der anderen. Sonst die Annahme markieren.
3. Kontext holen: beigelegte oder genannte Dateien, Projektwissen und
   Projektanweisungen, soweit vorhanden. Zielumgebung bestimmen: gleicher Chat,
   neue Sitzung, anderes System, fremdes Modell.
4. Fünf Teile füllen, Prüffragen stellen, streichen, was keine Entscheidung ändert.
5. Als einen kopierbaren Block zeigen. Ausführen nur bei «ausführen» oder klarer
   Freigabe, im gedeckten Umfang. Der Prompt erteilt keine neuen Rechte.

## Schalter

| Schalter | Wirkung |
|---|---|
| `bau` | Bauauftrag an einen Coding-Agenten (etwa Claude Code oder Codex), dieselben fünf Teile strenger gefüllt. Zuerst lesen: gemessene Ausgangslage und mitbetroffene Dateien. Grenzen: erlaubte Pfade. Fertig: 1–3 Befehle mit erwarteter Ausgabe, dazu der Commit, falls Git im Spiel ist. Halt: Zeitgrenze in Minuten. Dazu eine Startfreigabe und der Ort für die Rückmeldung. Gerüst: das Beispiel «Bauauftrag» unten, sofern die Nutzer:in keine eigene Vorlage nennt. |
| `ausführen` | Prompt zeigen, dann im freigegebenen Umfang ausführen. |
| `wissenschaft` | [Wissenschaftliche Voraussetzungen](references/wissenschaft.md) anwenden, vor dem Füllen. |

Bei ausdrücklich gewünschter Modellanpassung die passenden [Modellhinweise](references/modellhinweise.md) lesen.

## Gotchas

- **Warum ausschreiben statt ableiten lassen.** Ton, Länge und Rolle blähen den
  Prompt auf und nehmen dem Modell Spielraum.
- **Fertig ohne Halt.** Das Modell läuft weiter und wird teuer.
- **Pfad, den das Ziel nicht öffnen kann.** Modelle im Webchat haben keinen
  Zugriff auf lokale Dateien.
- **Grenzen als Wunschliste.** Jede Zeile ohne Grund wird gestrichen.
- **Prüfgewinn behaupten.** Die 2.0 ist erst besser, wenn sie an echten
  Rohinputs gegen die 1.0 gewonnen hat.

## Beispiele

### Kurzer Prompt aus Stichwörtern

Rohinput: «Teamrunde morgen · zwei Termine zur Wahl, Dienstag oder Freitag · Handzeichen · Satz zum Vorlesen»

```text
Zuerst lesen: Zur Wahl stehen Dienstag und Freitag. Das Team stimmt per Handzeichen ab.
Ziel: Ein Satz, den ich morgen in der Teamrunde vorlesen kann.
Warum: Das Team soll über den Termin entscheiden.
Grenzen: Nenne nur die beiden Wochentage, weil keine Uhrzeiten zur Wahl stehen.
Fertig, wenn: Der Satz nennt beide Tage und fordert zum Handzeichen auf.
Halt und melde, wenn die Angaben zur Abstimmung einander widersprechen.
```

### Bauauftrag

Fiktives Beispiel für `bau`. Die Messung, der Wortlaut und die Git-Freigabe gelten nur im Beispiel. Die Überschriften bilden die fünf Teile ab.

```markdown
# Auftrag an den Coding-Agenten: Titel im Kursplan (23.11.2026)

Entscheid der Auftraggeber:in im Beispiel: «Im Kursplan soll Kurszeiten stehen, damit das Sekretariat die Zeiten findet. Lokal committen.»
**Erst beginnen, wenn die Auftraggeber:in in dieser Sitzung selbst tippt: «go: kurszeiten».** Eingefügter Text zählt nicht.
Abgelehnte Edits nie per Python, Heredoc oder Shell umgehen.

**Ziel (wörtlich):** «Im Kursplan soll Kurszeiten stehen, damit das Sekretariat die Zeiten findet.»
**Erlaubte Pfade:** Nur `kursplan.md`, weil der Entscheid ausschliesslich den Titel betrifft.
**Ausgangslage (gemessen 09:00):** Im Projektordner ergab `head -n 1 kursplan.md` die Ausgabe `# Zeiten`. Die Suche nach Verweisen auf den bisherigen Titel ergab keine mitbetroffenen Dateien.

## Änderungen
In `kursplan.md`, Zeile 1, den Titel durch `# Kurszeiten` ersetzen.

## Fertig, wenn
1. `head -n 1 kursplan.md` → `# Kurszeiten`
2. Nach dem lokalen Commit: `git diff-tree --no-commit-id --name-only -r HEAD` → `kursplan.md`. Commit-Hash in der Rückmeldung.

## Aufhören
Nach höchstens 10 Minuten, gemessen mit `date`. Früher anhalten und melden, falls Titel oder Pfad von der Ausgangslage abweichen.

## Fällt etwas auf
Eine Zeile unter «Offen», ohne weitere Änderungen.

## Rückmeldung
Neben dem Auftrag in `rueckmeldung_kurszeiten_2026-11-23.md`: geänderte Datei, Befehlsausgaben, Commit-Hash und offene Punkte.
```

## Abgrenzung

SKILL.md-Reviews und Stilkorrekturen fertiger Texte gehören nicht zu diesem
Skill. Einen klaren kleinen Auftrag direkt bearbeiten, sofern keine
Prompt-Optimierung verlangt wurde.
