# Codex-Arbeitsregeln

## Sprache und Verständlichkeit

- Alle Planungen, Rückmeldungen, Statusmeldungen, Issue- und
  Pull-Request-Texte, Review-Ergebnisse, Commit-Nachrichten und neuen
  Code-Kommentare müssen auf Deutsch sein.
- Jede Rückmeldung außer einem automatisch gestarteten GitHub-Codex-Review
  beginnt mit einer kurzen Zusammenfassung in verständlicher Alltagssprache.
- Automatische GitHub-Codex-Reviews müssen dem technisch vorgegebenen
  strukturierten Review-Format folgen und benötigen keine vorgeschaltete
  Zusammenfassung. Von Codex verfasste Finding-Texte bleiben Deutsch.
- Technische Einzelheiten dürfen bei normalen Rückmeldungen danach unter der
  Überschrift `## Technische Einzelheiten` folgen. Auch sie müssen auf
  Deutsch sein.
- Unvermeidbare Befehle, Dateinamen, API-Namen und feststehende technische
  Bezeichner dürfen Englisch bleiben, müssen bei Bedarf aber kurz auf Deutsch
  erklärt werden.
- Keine englischen Standardsätze oder gemischten Statusmeldungen verwenden,
  wenn eine verständliche deutsche Formulierung möglich ist.

Diese Regeln gelten für das gesamte Repository. Das Issue sowie die
projektspezifischen Vorgaben in `README.md`, `INSTALLATION.md` und
`SECURITY.md` sind maßgeblich. Reale Standort-, Provider- und
Produktivdaten dürfen nicht für Entwicklung oder Tests verwendet werden.

## Planungs- und Ausführungsgate

- Ein Kommentar des Repository-Owners in einem GitHub-Issue, der nach
  Entfernen umgebender Leerzeichen ausschließlich `@codex` enthält, startet
  den vollständigen Arbeitsablauf; Groß- und Kleinschreibung der Erwähnung sind
  gleichwertig.
- Derselbe Issue-Kommentar einer anderen Person darf nur Planung und
  Machbarkeitsprüfung auslösen. Danach ohne Änderungen stoppen und darauf
  hinweisen, dass nur der Repository-Owner die Umsetzung starten darf.
- Ein alleinstehendes `@codex` in einem bereits vorhandenen Pull Request ist
  ein rein lesender Prüfauftrag für den vorhandenen Diff. Dabei keinen neuen
  Branch, Commit oder Pull Request erstellen.
- Bei einem vollständigen oder reinen Planungsauftrag in einem GitHub-Issue
  zuerst das Issue und die maßgeblichen Regeln lesen, die Machbarkeit prüfen und
  den verbindlich formatierten Plan ausgeben.
- Bei einem Prüfauftrag in einem vorhandenen Pull Request stattdessen den
  vorhandenen Diff, seine Verknüpfung und die maßgeblichen Regeln prüfen.
  Keinen Umsetzungsplan ausgeben.
- Nur beim vollständigen `@codex`-Auftrag des Repository-Owners beginne bei
  `machbar` oder `bedingt machbar` unmittelbar nach dem Plan mit der
  Umsetzung. Warte nicht auf eine weitere Freigabe und führe die Arbeit im
  selben Auftrag bis zum Pull Request fort.
- In diesem vollständigen Owner-Auftrag setze bei `bedingt machbar` alles
  sicher und innerhalb der vorhandenen Befugnisse Umsetzbare um. Dokumentiere
  verbleibende Bedingungen im Pull Request. Bei reiner Planung Bedingungen nur
  beschreiben und nichts verändern. Verhindert eine Bedingung jede sinnvolle
  oder sichere Umsetzung, lautet die Einstufung `nicht machbar`.
- Bei `nicht machbar` keine Dateien, Branches, Commits oder Pull Requests
  erstellen und keine externe Wirkung auslösen. Nenne den konkreten Blocker und
  stoppe.
- `@codex nur planen` startet ausschließlich in einem GitHub-Issue Planung
  und Machbarkeitsprüfung. Danach stoppen und auf
  `@codex OK, umsetzen.` warten.
- Nur `@codex OK, umsetzen.` vom Repository-Owner im selben GitHub-Issue gibt
  den unmittelbar davor dort mit `@codex nur planen` erzeugten Plan frei.
  Kommentare anderer Personen oder Kommentare in einem Pull Request sind keine
  Freigabe. Die Freigabe gilt nur für den unveränderten Issue-Umfang.
- Ein als `nicht machbar` eingestufter Plan kann niemals freigegeben werden.
  Nach Klärung der Blocker muss ein neuer Plan erzeugt werden.
- Wesentliche Abweichungen vom ausgegebenen Plan oder Issue-Umfang erfordern
  einen neuen Plan. Bei sicherheitsrelevanten oder nicht rückholbaren
  Abweichungen muss Codex stoppen.
- `@codex Prüfe die Umsetzung.` ist ein reiner Prüfauftrag und verändert
  nichts.
- Ein von GitHub automatisch gestartetes Codex-Review ist unabhängig vom
  übergebenen Auslösertext immer ein konkreter Prüfauftrag. Prüfe Diff, Issue,
  Repository-Regeln und belegte Testergebnisse. Von Codex verfasste Findings
  müssen auf Deutsch sein. Dafür ist kein zusätzlicher `@codex`-Kommentar
  erforderlich.
- Liegen keine Findings vor, verwende das vom Review-Transport vorgesehene
  befundfreie Standardsignal; ein zusätzlicher Freitext ist nicht erforderlich.
  Technisch fest vorgegebene GitHub-Überschriften, Reaktionen, Transportfelder
  und Systemtexte sind von der Sprachvorgabe ausgenommen.
- Das automatische Codex-Review bleibt rein lesend. Es darf keine Dateien,
  Branches oder Commits verändern und nicht mergen.
## Verbindliches Planformat

Jede Planantwort muss ohne weitere Einleitung in diesem kompakten Format
ausgegeben werden:

- Erste Überschrift exakt `## Zusammenfassung`.
- Danach ein bis zwei kurze Sätze in verständlicher Alltagssprache, die
  Machbarkeit, Ziel und den nächsten Schritt zusammenfassen.
- Zweite Überschrift exakt `## Umsetzungsplan`.
- Danach 5 bis 8 nummerierte Punkte; keine Aufzählungszeichen und keine
  Unterpunkte.
- Jeder Punkt besteht aus genau einem kurzen Satz mit höchstens 160 Zeichen.
- Punkt 1 beginnt exakt mit `Machbarkeit — machbar:`,
  `Machbarkeit — bedingt machbar:` oder
  `Machbarkeit — nicht machbar:` und nennt einen kurzen Grund.
- Die folgenden Punkte decken in dieser Reihenfolge Ziel, Umfang und
  Nicht-Ziele, betroffene Bereiche und Änderungen, Verifikation sowie Risiken
  oder Blocker ab.
- Alltagssprache verwenden. Technische Bezeichner nur nennen, wenn sie für die
  Einordnung erforderlich sind.
- Keine Tabellen, Codeblöcke, Befehlslisten, Dateiaufzählungen,
  Begründungsblöcke oder Wiederholungen aus dem Issue ausgeben.
- Beim vollständigen `@codex`-Auftrag des Repository-Owners lautet die
  letzte Zeile bei `machbar` exakt: `Die Umsetzung beginnt jetzt.`
- Beim vollständigen `@codex`-Auftrag des Repository-Owners lautet die
  letzte Zeile bei `bedingt machbar` exakt:
  `Die Umsetzung beginnt jetzt; offene Bedingungen werden im Pull Request dokumentiert.`
- Beim alleinstehenden `@codex`-Kommentar einer anderen Person lautet die
  letzte Zeile bei `machbar` oder `bedingt machbar` exakt:
  `Plan erstellt: Nur der Repository-Owner darf die Umsetzung starten.`
- Beim Auftrag `@codex nur planen` lautet die letzte Zeile bei `machbar`
  oder `bedingt machbar` exakt:
  `Warte auf den Repository-Owner: @codex OK, umsetzen.`
- Bei `nicht machbar` lautet die letzte Zeile exakt:
  `Nicht umsetzbar: Blocker zuerst klären.`
- Nach der jeweiligen letzten Zeile keine weiteren Planinhalte ausgeben.
## Umsetzung, Pull Request und Review

- Arbeite nie direkt auf `main`, sondern auf einem eigenen Branch.
- Halte Änderungen minimal und auf das Issue begrenzt. Vorhandene Architektur-,
  Sicherheits- und Repository-Regeln bleiben maßgeblich.
- Führe die vorhandenen passenden Prüfungen aus und dokumentiere Ergebnisse und
  verbleibende Risiken wahrheitsgemäß.
- Bei einem vollständigen `@codex`-Auftrag des Repository-Owners oder einer
  vom Repository-Owner mit `@codex OK, umsetzen.` freigegebenen Umsetzung
  endet ein als `machbar` oder `bedingt machbar` eingestufter Auftrag erst,
  nachdem ein Pull Request erstellt wurde. Für reine Planung und Nicht-Owner-
  Aufträge gilt diese Pull-Request-Pflicht nicht.
- Ohne speziellere Repository- oder Skill-Vorgabe muss der Pull Request normal
  und zur Prüfung bereit sein. Verlangt ein maßgeblicher Ablauf ausdrücklich
  einen Entwurfs-Pull-Request, hat diese strengere Vorgabe Vorrang. Die
  Pull-Request-Erstellung niemals als manuellen Schritt offenlassen.
- Verknüpfe den Pull Request mit `Closes #<Issue-Nummer>`, damit er im Issue
  sichtbar ist und das Issue erst beim Merge geschlossen wird.
- Beginne die Pull-Request-Beschreibung mit `## Zusammenfassung` und erkläre
  Ergebnis, Nutzen und verbleibende Bedingungen kurz in Alltagssprache.
  Technische Angaben folgen bei Bedarf unter `## Technische Einzelheiten`.
- Nenne im abschließenden Issue- oder Task-Kommentar den Pull-Request-Link und
  den tatsächlichen Prüfstatus.
- Kann die Codex-Oberfläche technisch keinen Pull Request erstellen, den Auftrag
  nicht als abgeschlossen melden. Nenne stattdessen den genauen Plattformblocker
  und den vorhandenen Branch oder Änderungsstand.
- Ein zur Prüfung bereiter Pull Request soll CI und das aktivierte automatische
  Codex-Review auslösen. Bei einer verbindlichen Entwurfs-Pflicht den vorhandenen
  Freigabeweg bis „bereit zur Prüfung“ einhalten. Review-Regeln ersetzen keine
  Tests, Branch-Schutzregeln oder erforderlichen Freigaben.
- Kein Auto-Merge und kein selbstständiger Merge. Der Repository-Owner merged
  ausschließlich manuell.
