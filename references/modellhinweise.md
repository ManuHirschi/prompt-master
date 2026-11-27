# Modellhinweise für prompt-master

Stand der Quellenprüfung: 2026-09-05. Anbieterhinweise und daraus abgeleitete
Anpassungen; kein eigener Leistungsvergleich. Nur den Abschnitt für das genannte
Zielmodell verwenden, wenn eine Modellanpassung gewünscht ist. Die Hinweise
ändern weder Auftrag noch Berechtigungen und wechseln kein Modell.

## Anwendung

Den Hauptteil des Skills (SKILL.md) zuerst anwenden. Nur Hinweise ergänzen, die für die
konkrete Aufgabe und Zielumgebung einen Unterschied machen; vorhandene Regeln
nicht wiederholen. Bei neuen oder unklaren Modellversionen modellneutral bleiben.
Wenn aktuelle Modelleigenschaften für die Anpassung entscheidend sind, die
offizielle Dokumentation für den genauen Namen prüfen; ist das nicht möglich,
den Stand als unbestätigt kennzeichnen und keine Eigenschaft erfinden.

Thinking, Effort, Werkzeugzugriff und Delegation hängen auch von der Anwendung
ab. Ein Prompt setzt keine API-Parameter und stellt keine Werkzeuge bereit.
Keine pauschalen Vorgaben wie «maximale Denkleistung», «immer Subagenten» oder
«prüfe alles mehrfach» einsetzen. Umfang und geforderte Nachweise führen.

## Claude Opus 5

Anthropic beschreibt eigenständige Verifikation und mögliche Auftragsausweitung.
Zusätzliche pauschale Selbstprüfungsrunden können übermässige Prüfung auslösen.

Ableitung: Auftragsumfang und gewünschte Länge konkret halten. Keine generischen
Nachprüfungsrunden oder Prüfsubagenten hinzufügen. Vorgeschriebene fachliche
Prüfungen und Ergebnisbelege erhalten. Bei engen Aufgaben die Grenze so benennen,
dass ein Nebenbefund nicht automatisch einen zusätzlichen Auftrag erzeugt.

Quelle: [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5),
Abschnitte «Task scope and over-verification» und «Self-correction».
Gilt nicht automatisch für Opus 4.x oder spätere Versionen.

## Claude Fable 5.1

Anthropic beschreibt bei langen Aufgaben mögliche vorzeitige Stopps und
Rückfragen zu schon beauftragten Schritten sowie gelegentliche Zusatzarbeit.

Ableitung: Bei Ausführungsaufträgen das vollständige Ergebnis und den erlaubten
Handlungsspielraum benennen; abhängige Rückfragen von unabhängig fortsetzbarer
Arbeit trennen. Bei Analyseaufträgen bleibt das Urteil das Ergebnis.
Keine unbestellte Umsetzung oder sachfremde Erweiterung durch Vollständigkeitsregeln
einschmuggeln. Bei reiner Prompt-Erstellung endet der Auftrag mit dem Prompt.

Quelle: [Prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1),
Abschnitte «Finish the whole task» und «Keep changes and tests to what the task asks for».

## GPT-5.6 Sol

OpenAI empfiehlt schlanke Prompts, Domänenkontext, harte Grenzen,
Erfolgskriterien und eine klare Trennung von Analyse und Ausführung.

Ableitung: Wiederholungen und unnötige Methodenvorgaben entfernen. Schwierige
fachliche Anforderungen explizit erhalten. Routineentscheidungen im beauftragten
Umfang erlauben und echte Freigabegrenzen an einer Stelle nennen.

Quelle: [GPT-5.6 Model guidance](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-5.6),
Abschnitte «Favor leaner prompts» und «Define autonomy and approval boundaries».

## GPT-6 Astra

OpenAI beschreibt höhere Empfindlichkeit für Skill-Anweisungen und mögliche
vorzeitige Pausen bei Unklarheiten. Umfangreiche Tests können bei kleinen
Aufgaben über das Erforderliche hinausgehen.

Ableitung: Widersprüche und doppelte Freigabeschritte beseitigen. Bereits
autorisierte Arbeit und notwendige Rückfragen klar unterscheiden. Den Umfang
der Nachweise am Ergebnis ausrichten, keine pauschalen Testschleifen hinzufügen.

Quelle: [GPT-6 Astra Model guidance](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra),
Abschnitte «Initiative and follow-through», «Instruction following» und
«Testing and verification».

## Gemini

Stand: 2026-11-24 (Erfahrungswert aus der Praxis; keine offizielle
Anbieterangabe zu Gemini 4 Neon).

Ableitung: Ziel, beobachtbares Fertig-Kriterium und erlaubte Schreibpfade klar
nennen. Unabhängige Lese- oder Prüfschritte in einem Auftrag bündeln statt
kleinteilig vorzuschreiben. Bei reinen Analyse-, Plan- oder Prompt-Aufträgen
ausdrücklich «noch nichts ändern / nur Vorschlag» setzen, damit kein stilles
Ausführen entsteht. Keine pauschalen Selbstprüfschleifen oder doppelten
Subagenten-Runden verlangen; konkrete Prüfkommandos oder Kriterien genügen.
