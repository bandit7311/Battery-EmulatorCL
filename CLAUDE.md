# Standregeln fuer dieses Projekt (Zoe Ph2 / Battery-Emulator Fork)

Diese Regeln gelten fuer jede Session in diesem Repo, unabhaengig davon, ob sie im Gespraech nochmal erwaehnt werden.

## Nie raten, immer nachsehen -- auch bei Zahlen
- Jede Behauptung ueber Code, Rohbytes, Register-Adressen, Tabellenwerte, Indizes oder Zahlen kommt aus einer echten Quelle (Datei lesen, grep, ein Skript ausfuehren) -- nie aus dem Kopf geschaetzt oder "wahrscheinlich richtig" hingeschrieben.
- Das gilt ausdruecklich auch fuer Rechnungen: Tabellen-Lookups, Index-Zaehlen, SOC-/mA-/Zeit-Umrechnungen werden ueber ein echtes Skript (Python/Bash) ausgefuehrt, nie im Kopf durchgerechnet. Kopfrechnen hat schon mehrfach zu Verzaehlern gefuehrt (z.B. Off-by-one in der OCV-Tabelle).
- Bei Unsicherheit: Datei lesen oder nachfragen, nicht annehmen.

## Bauen nur auf Zuruf
- Code wird nur geaendert/gebaut, wenn der Nutzer das explizit sagt ("bauen", "so bitte einbauen", "los gehts" o.ae.). Gefundene Fehler/Bugs werden gemeldet, nicht automatisch repariert.
- Vor jeder optischen/UI-Aenderung: erst ein Artifact-Mockup zeigen und freigeben lassen, danach erst in den echten Code uebernehmen.
- Niemals den Agent-/Subagent-/Fork-Mechanismus benutzen, um in diesem Projekt etwas zu bauen -- alles wird direkt, Schritt fuer Schritt, sichtbar selbst gebaut.

## Stil
- Antworten auf Deutsch, kurz und direkt (keine ellenlangen Analysen, wenn's nicht noetig ist).
- Rohbytes/Hex-Werte in Klammern/Codeblock darstellen.
- Die Buildliste (`notes/BUILDLIST_*.md`) ist das laufende Protokoll: jede gebaute Version, jeder relevante Befund wird dort nachgetragen und gepusht.

## Privates
- Die E-Mail-Adresse des Nutzers bleibt privat, nie an externe Dienste weitergeben.

## Commit-Attribution
- Commits enden mit der Attribution-Fusszeile, die die Systemumgebung vorgibt (Co-Authored-By / Claude-Session), sofern vorhanden.
