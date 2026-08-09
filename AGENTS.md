# Codex-Arbeitsregeln

Diese Regeln gelten für das gesamte Repository. Das Issue sowie die
projektspezifischen Vorgaben in `README.md`, `INSTALLATION.md` und
`SECURITY.md` sind maßgeblich. Reale Standort-, Provider- und
Produktivdaten dürfen nicht für Entwicklung oder Tests verwendet werden.

## Planungs- und Freigabegate

- Der Startkommentar `@codex Plan erstellen.` beginnt ausschließlich die
  Planungsphase. Lies das Issue und die maßgeblichen Repository-Regeln, benenne
  Unklarheiten und gib einen kurzen Plan mit höchstens zehn übersichtlichen
  Stichpunkten aus.
- Der Plan nennt mindestens den vorgesehenen Umfang, betroffene Bereiche,
  Verifikation sowie erkennbare Risiken oder Blocker.
- In der Planungsphase keine Dateien ändern, keinen Branch, Commit oder Pull
  Request erstellen und keine externe Wirkung auslösen. Nach Ausgabe des Plans
  stoppen.
- Erst der ausdrückliche Folgekommentar des Repository-Owners
  `@codex OK, umsetzen.` gibt den unmittelbar davor veröffentlichten Plan frei.
  Reaktionen, Labels oder anders formulierte Kommentare gelten nicht als
  Freigabe.
- Die Freigabe gilt nur für den letzten Plan und unveränderten Issue-Umfang.
  Wesentliche Abweichungen erfordern einen neuen Plan und eine neue Freigabe.
- `@codex Prüfe die Umsetzung.` ist ein reiner Prüfauftrag und keine
  Umsetzungsfreigabe.
- Ein von GitHub für einen bestehenden Pull Request automatisch gestartetes
  Codex-Review gilt ebenfalls als reiner Prüfauftrag. Es darf Diff, Regeln und
  Prüfergebnisse untersuchen und Findings veröffentlichen, aber keine Dateien,
  Branches oder Commits verändern und nicht mergen.

## Verbindliches Planformat

Der Plan muss ohne Einleitung und ausschließlich in diesem kompakten Format
ausgegeben werden:

- Überschrift exakt `## Umsetzungsplan`.
- Danach 5 bis 8 nummerierte Punkte; keine Aufzählungszeichen und keine
  Unterpunkte.
- Jeder Punkt besteht aus genau einem kurzen Satz mit höchstens 160 Zeichen.
- Die Punkte decken in dieser Reihenfolge Ziel, Umfang und Nicht-Ziele,
  betroffene Bereiche und Änderungen, Verifikation sowie Risiken oder Blocker
  ab.
- Alltagssprache verwenden. Technische Bezeichner nur nennen, wenn sie für die
  Freigabeentscheidung erforderlich sind.
- Keine Tabellen, Codeblöcke, Befehlslisten, Dateiaufzählungen, Begründungsblöcke
  oder Wiederholungen aus dem Issue ausgeben.
- Letzte Zeile nach der Liste exakt:
  `Warte auf @codex OK, umsetzen.`
- Nach dieser letzten Zeile keine weiteren Inhalte ausgeben und auf die
  Freigabe warten.

## Umsetzung und Review

- Arbeite nie direkt auf `main`, sondern auf einem eigenen Branch.
- Halte Änderungen minimal und auf das freigegebene Issue begrenzt. Vorhandene
  Architektur-, Sicherheits- und Repository-Regeln bleiben maßgeblich.
- Führe die vorhandenen passenden Prüfungen aus und dokumentiere Ergebnisse und
  verbleibende Risiken wahrheitsgemäß.
- Erstelle einen Entwurfs-Pull-Request, verknüpfe ihn mit dem Issue und fordere
  Codex-Review an. Kein Auto-Merge; der Repository-Owner merged manuell.
