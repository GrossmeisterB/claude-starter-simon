# Update 003 – Schutzprogramm erklärt die Schlüssel-Prüfung

> **An Claude:** Regeln aus `updates/README.md` gelten (nie blind überschreiben, jeder Schritt doppelt ausführbar, Erklärungen ohne Fachwörter, jeder Befehl mit eigenem `cd`). Paket liegt in `~/claude-starter-simon-update/neu`. Eine Nummer 002 gibt es bewusst nicht (Simon hat eigene Anpassungen so genannt).

## Für Simon

Sinngemäss sagen: «Das Schutzprogramm, das deine Schlüssel bewacht, hat bisher manchmal auch die harmlose Prüfung gesperrt, ob ein Schlüssel für Bildentwürfe da ist – ohne zu sagen, wie es richtig geht. Jetzt sagt es das, damit ich mich selbst korrigieren kann, wenn du die Bildentwürfe einrichtest.»

## 1. Vergleichsbasis holen

Erklären: «Ich hole zum Vergleich die Version vom letzten Update. So sehe ich, ob du das Schutzprogramm seither selbst angepasst hast.»
```bash
BASIS="${BASIS:-https://github.com/GrossmeisterB/claude-starter-simon/archive/refs/tags/v2.zip}"
cd ~/claude-starter-simon-update || exit 1; [ -d alt-v2 ] && echo "schon da" || { curl -fsSL -o alt-v2.zip "$BASIS" && rm -rf alt-tmp && mkdir alt-tmp \
  && (cd alt-tmp && { /c/Windows/System32/tar.exe -xf ../alt-v2.zip 2>/dev/null || tar -xf ../alt-v2.zip; }) \
  && mv alt-tmp/claude-starter-simon-*/ alt-v2 && rm -rf alt-tmp alt-v2.zip; }; ls alt-v2
```

## 2. Schutzprogramm ersetzen

Erklären: «Ich tausche jetzt das Schutzprogramm aus. Nur sein Hinweistext wird länger, der Schutz selbst bleibt genau gleich.»
```bash
cd ~/claude-starter-simon-update && diff -q neu/claude-home/hooks/block-sensitive.mjs ~/.claude/hooks/block-sensitive.mjs && echo "Schutz: schon neu"
```
- **«Schutz: schon neu»** → nichts tun.
- Sonst prüfen, ob Simon es angepasst hat:
  ```bash
  cd ~/claude-starter-simon-update && diff alt-v2/claude-home/hooks/block-sensitive.mjs ~/.claude/hooks/block-sensitive.mjs && echo "Schutz: unverändert"
  ```
  - **Unverändert** → `cd ~/claude-starter-simon-update && cp neu/claude-home/hooks/block-sensitive.mjs ~/.claude/hooks/`
  - **Sonst** → zeigen, fragen. Nie den Schutz abschwächen; im Zweifel die neue Fassung nehmen und Simons Ergänzung wieder einbauen. Behält Simon seine Version: in der Prüfliste unter «Rückfragen» eintragen, die Kontrolle unten auslassen, weiter mit Schritt 3.

Kontrolle (nur wenn ersetzt oder zusammengeführt wurde):
```bash
cd ~ && grep -c "als eigener Befehl" ~/.claude/hooks/block-sensitive.mjs
```
`1` = in Ordnung. `0` = Ersetzen hat nicht geklappt → Ursache klären, Stand **nicht** setzen.

## 3. Abschluss

Stand setzen (`printf '%s' 3 > ~/.config/webwerkstatt/starter-version`). Dann diese Prüfliste ausfüllen und **jetzt im Chat als Block ausgeben**, mit dem Satz «Schick diesen Block bitte Roland»:
```
Update 003 bei Simon – Ergebnis
[ ] starter-version = 3
[ ] Schutz aktuell (Kontrolle aus Schritt 2 ergibt 1) – oder: Simon behält seine Version
[ ] Rückfragen wegen eigener Änderungen: …
[ ] Auffälligkeiten: …
```
