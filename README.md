# prompt-master

prompt-master ist ein Skill für Claude, also ein Ordner mit einer Anleitung in der Datei `SKILL.md`. Er macht aus Stichwörtern, Notizen oder unklaren Aufträgen einen klaren Prompt aus den fünf Teilen «Zuerst lesen», «Ziel», «Warum», «Grenzen» und «Fertig».

Du rufst ihn mit «prompt master» oder `/prompt-master` auf. Drei Schalter erweitern den Aufruf.

- `bau` macht aus dem Prompt einen Bauauftrag an einen Coding-Agenten.
- `ausführen` zeigt den Prompt und führt ihn danach aus.
- `wissenschaft` prüft vorher die wissenschaftlichen Voraussetzungen an den Originalen.

## Einrichten in Claude Code

Dieser Weg gilt auch für den Code-Tab der Claude-Desktop-App. Laut der Doku von Claude Code (Anthropic, o. D.-a) liegt jeder persönliche Skill unter `~/.claude/skills/<skill-name>/SKILL.md`. Mit diesem Befehl im Terminal holst du prompt-master an diesen Ort.

```bash
git clone https://github.com/ManuHirschi/prompt-master ~/.claude/skills/prompt-master
```

Claude Code erkennt neue Skills nach der Doku schon in der laufenden Sitzung. Erscheint prompt-master nicht, führst du `/reload-skills` aus. Ohne Terminal geht es auch, wenn du Claude im Code-Tab bittest, genau diesen Befehl auszuführen.

Eine neue Fassung holst du mit diesem Befehl.

```bash
git -C ~/.claude/skills/prompt-master pull
```

Willst du den Skill nur in einem einzelnen Projekt nutzen, legst du ihn im Projektordner unter `.claude/skills/prompt-master/` ab.

## Einrichten in der Claude-App und auf claude.ai

Im Chat lädst du den Skill als Zip-Datei hoch. Laut dem Hilfeartikel zu Skills (Anthropic, o. D.-b) muss dafür die Codeausführung eingeschaltet sein (Settings > Capabilities). Skills gibt es in den Plänen Free, Pro, Max, Ultra, Team und Enterprise. Bei Team und Enterprise kann die Organisation das Hochladen abschalten.

So richtest du den Skill ein.

1. Lade die Datei [prompt-master.zip](https://github.com/ManuHirschi/prompt-master/releases/latest/download/prompt-master.zip) herunter.
2. Öffne «Customize > Skills» und klicke auf «+».
3. Wähle «+ Create skill» und danach «Upload a skill».
4. Wähle die heruntergeladene Zip-Datei aus.
5. Schalte den Skill ein.

Die Menünamen stehen hier englisch wie in der Doku. In der deutschen App können sie anders heissen.

Nimm nicht den grünen GitHub-Knopf «Code > Download ZIP». Dessen Ordner heisst `prompt-master-main`, der Ordnername muss aber dem Skillnamen entsprechen.

## Stand

Ich habe den Skill für fremde Umgebungen angepasst, dort aber noch nicht getestet. Rückmeldungen sind willkommen, am besten als [Issue auf GitHub](https://github.com/ManuHirschi/prompt-master/issues).

## Quellen

- Anthropic. (o. D.-a). *Extend Claude with skills*. Claude Code Docs. Abgerufen am 27. November 2026, von https://code.claude.com/docs/en/skills <!-- apa-ok: Buchstabenzusatz bei o. D. ist APA-7-Form für zwei undatierte Werke derselben Autorschaft -->
- Anthropic. (o. D.-b). *Use skills in Claude*. Claude Help Center. Abgerufen am 27. November 2026, von https://support.claude.com/en/articles/12512180-using-skills-in-claude <!-- apa-ok: Buchstabenzusatz bei o. D. ist APA-7-Form für zwei undatierte Werke derselben Autorschaft -->
