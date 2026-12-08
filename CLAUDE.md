@AGENTS.md

## Gemeinsame Weiterentwicklung (Issue Wolfoeden/x-portal-dashboard#8, 08.12.2026)
- Kein Agent (Claude, GPT/Astra, Codex) pusht auf `main` oder mergt. Jede Änderung kommt über einen eigenen Branch und einen Pull Request.
- Gemergt wird erst nach fachlicher Freigabe durch Roman und technischer Freigabe durch die Projektleitung, beide im PR festgehalten. Die Veröffentlichung wird gesondert freigegeben.
- Ein Auftrag, ein Issue, ein Branch, ein Agent. Wer anfängt, schreibt ins Issue „in Arbeit: <Agent>, Branch <name>“. Ein zweiter Agent fasst dasselbe Issue nicht an.
- Kein Force-Push, keine destruktiven Migrationen, keine vertraulichen Betriebsdaten oder Schlüssel im Repo.
- `main` ist technisch nicht geschützt (kein GitHub Pro). Die Regel gilt deshalb als Absprache und wird von jedem Agenten selbst eingehalten.
