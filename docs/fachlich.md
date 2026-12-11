# Fachliche Dokumentation

## Problem und Ziel

Die IDP-Pipeline soll Kreditvertragsdokumente nicht nur technisch verarbeiten, sondern ihre Extraktionsqualität gegen einen nachvollziehbaren Referenzbestand messen. Dieses Repository stellt dafür Ground Truth, Normalisierungsregeln und aggregierte Evaluationsberichte bereit.

Der fachliche Nutzen liegt in drei getrennten Qualitätsaussagen:

- OCR-Qualität als Word Error Rate,
- Qualität strukturierter Felder als Precision, Recall und F1,
- Qualität erkannter Tilgungsplantabellen als strikter Zellvergleich und diagnostischer Vergleich bei vertauschten Spalten.

## Rollen

- **Annotierende Person:** markiert relevante Inhalte in Label Studio und prüft die Zuordnung zum Dokument.
- **Pipeline-Entwicklung:** erzeugt OCR-, Feld- und Tabellenergebnisse aus denselben Dokumenten.
- **Evaluierende Person:** konvertiert Annotationen, startet die Auswertung und interpretiert aggregierte Fehlerbilder.
- **Review:** entscheidet, ob Datenfreigabe, Metriken und Ergebnisdarstellung für den vorgesehenen Zweck ausreichen.

## Geschäftsprozess: Referenzbestand erstellen und auswerten

### Auslöser

Eine neue oder geänderte Extraktionspipeline soll gegen einen festgelegten Dokumentbestand bewertet werden.

### Eingaben

- Dokumentseiten beziehungsweise daraus erzeugte Bilder,
- manuelle Label-Studio-Annotationen,
- OCR-Texte, extrahierte Felder und erkannte Tabellen der Pipeline,
- Konfiguration für Vorverarbeitung, OCR, Layout und Metriken.

### Ablauf

1. Dokumente werden in Seitenbilder überführt und optional vorverarbeitet.
2. Eine annotierende Person markiert Felder und Tabellenbereiche in Label Studio.
3. Das Konvertierungsskript gruppiert Annotationen dokumentweise und normalisiert ausgewählte Werte.
4. Vor dem Vergleich bestätigt die auswertende Person den erwarteten Dokumentbestand, die eindeutige Zuordnung und das vereinbarte Feldformat. Abweichungen werden geklärt oder als begrenzte Stichprobe ausdrücklich ausgewiesen.
5. Die Auswertung erzeugt eine maschinenlesbare Zusammenfassung und einen HTML-Bericht.
6. Abweichungen werden nach OCR, Feldern und Tabellen getrennt bewertet; Verbesserungen an Pipeline oder Annotationen lösen einen neuen Lauf aus.

### Ergebnis

Ein datierter Bericht mit Dokumentabdeckung, aggregierten Qualitätsmetriken und Detailansichten pro Dokument oder Feld. Die Dokumentabdeckung ist derzeit bei der Abnahme separat zu erfassen. Der zuletzt versionierte Bericht belegt einen historischen Lauf.

### Fehlerfälle

- Referenz- und Vorhersageordner stimmen nicht überein.
- Annotationen fehlen, sind leer oder einem falschen Dokument zugeordnet.
- Feldwerte benötigen eine nicht dokumentierte Normalisierung.
- Eine Tabelle wird nicht gefunden oder ihre Spalten sind vertauscht.
- Paket- und Modellversionen sind nicht reproduzierbar festgelegt.
- Der Datensatz besitzt keine belegte Veröffentlichungs- oder Verarbeitungsfreigabe.

## Daten- und Freigabegrenze

Der Code verarbeitet realitätsnahe Vertrags- und Identifikationsfelder, darunter Namen, Adressen, Vertragsnummern, IBAN/BIC, Beträge, Laufzeiten und Sicherheiten. Maurice hat am 17.10.2026 bestätigt, dass der vollständige Bestand synthetisch ist und keine realen Personen oder Verträge abbildet.

Für die weitere Pflege gilt:

- neue Dokumente und Feldwerte bleiben vollständig synthetisch,
- die synthetische Herkunft wird bei neuen Datensatzversionen festgehalten,
- reale Dokumente werden nicht in dieses öffentliche Repository übernommen,
- Berichte verwenden möglichst aggregierte Metriken statt unnötiger Einzelfalldaten.

Der verbindliche Freigabeprozess für neue Datensatzversionen steht in [Datensatz-Governance](dataset-governance.md). Die aktuelle Bestätigung, der gebundene Git-Bestand und offene Herkunftslücken werden zusätzlich in `data/eval/dataset-card.json` geführt. Damit ist die synthetische Eigenschaft nicht nur eine README-Aussage, sondern ein prüfbarer Bestandteil jeder künftigen Datensatzänderung.

## Offene fachliche Fragen

- Mit welchem Generator oder manuellen Verfahren wurden die zwölf bestehenden Dokumente ursprünglich erzeugt? Die nachträgliche Bestätigung vom 17.10.2026 belegt den synthetischen Status, aber noch nicht den Erstellungsweg.
- Welche Qualitätsgrenzen gelten für OCR, Felder und Tabellen, und wer gibt sie frei?
- Welche Fehler sind für den späteren Fachprozess kritisch, auch wenn eine Gesamtmetrik gut aussieht?
- Wie werden Annotationen versioniert, reviewed und gegen unbeabsichtigte Änderungen geschützt?
