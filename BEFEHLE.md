# Befehle zum Kopieren

Öffnet diese Datei im Browser auf eurem Remote-PC (github.com/maxitoryeli/claude-code-kurs, Datei BEFEHLE.md). Markiert einen Block, kopiert ihn und fügt ihn im Terminal eures Codespace ein. So müsst ihr nichts abtippen.

## Tag 1: Ins Kassenbuch wechseln (erst in Claude /exit eingeben)

```bash
cd /workspaces/claude-code-kurs/tag1/beispiel-kassenbuch
claude
```

## Tag 1: Profil schützen (im Ordner stellen-analyzer)

```bash
echo profil.md > .gitignore
echo privat/ >> .gitignore
cat .gitignore
```

## Tag 1: Auftrag für den Analyzer (in Claude einfügen, nicht ins Terminal)

```text
Schreibe ein Python-Skript analyzer.py. Es liest eine Stellenanzeige als Textdatei und eine Profildatei profil.md, findet Skills über eine Stichwortliste, berechnet die Passung in Prozent und gibt Stelle, Passung, erfüllte und fehlende Skills aus. Aufruf: python analyzer.py <anzeige.txt> --profil profil.md. Mach zuerst einen kurzen Plan.
```

## Jeden Morgen: Claude bringt alles auf den neuesten Stand (ab Tag 3)

Im Terminal:

```bash
cd /workspaces/claude-code-kurs
claude
```

Einmal einstellen, dass Claude immer nachfragt (in Claude, gilt ab dem nächsten Start, unten steht dann `manual mode on`):

```text
/config permissionMode=default
```

Dann der Auftrag für den Morgen:

```text
Bring mein Repository auf den Stand von heute. Prüfe zuerst mit git status, ob noch etwas nicht gespeichert ist. Zeig mir dann alle offenen Pull Requests in meinem eigenen Repository und sag mir zu jedem in einem Satz, was er ändert. Frag mich, bevor du etwas committest oder mergst. Gibt es einen Konflikt, erkläre ihn mir zuerst. Wechsle am Ende auf main und hole den neuesten Stand.
```

Kurz lesen, was Claude zeigt, dann erst Ja sagen. Ab Tag 4 danach noch das Material holen, der Auftrag steht unten beim jeweiligen Tag. Am Ende `/exit`.

Klappt es über Claude nicht, geht es auch von Hand: auf GitHub offene Pull Requests mergen (Pull requests, Merge pull request), dann im Terminal:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
```

## Tag 2

Den Ordner `tag2` habt ihr schon in eurem Repository, ihr müsst nichts herunterladen. Nur den eigenen neuesten Stand holen und nachsehen:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
ls
```

## Tag 2: Die drei CLAUDE.md Dateien anzeigen und öffnen

Im Terminal, nicht in Claude. Zuerst in den Projektordner gehen:

```bash
cd /workspaces/claude-code-kurs/tag2/tag2-startcode
```

`cat` zeigt den Inhalt an, `code` öffnet die Datei zum Schreiben (speichern mit Strg + S, dabei wird sie angelegt, falls es sie noch nicht gibt).

| | Anzeigen | Öffnen oder anlegen |
|---|---|---|
| Projekt | `cat CLAUDE.md` | `code CLAUDE.md` |
| Benutzer | `cat ~/.claude/CLAUDE.md` | `code ~/.claude/CLAUDE.md` |
| Lokal | `cat CLAUDE.local.md` | `code CLAUDE.local.md` |

In Claude zeigt `/memory` alle Dateien auf einen Blick.

## Tag 2: Testen, welche CLAUDE.md wo wirkt

Jede Zeile einzeln eingeben, nach jeder Enter.

Zwei Zettel schreiben (im Terminal):

```bash
cd /workspaces/claude-code-kurs/tag2/tag2-startcode
```
```bash
echo -e "\nBeende jede Antwort mit dem Wort Servus." >> ~/.claude/CLAUDE.md
```
```bash
echo "Beginne jede Antwort mit dem Wort Moin." > CLAUDE.local.md
```

Nachsehen, ob beide Zettel da sind:

```bash
cat ~/.claude/CLAUDE.md
```
```bash
cat CLAUDE.local.md
```

Den Klebezettel vor dem Hochladen schützen und prüfen (es muss `CLAUDE.local.md` erscheinen):

```bash
echo -e "\nCLAUDE.local.md" >> .gitignore
```
```bash
git check-ignore CLAUDE.local.md
```

Dann `claude` starten, fragen: `Was ist 2 plus 2?`, dann `/memory` ansehen (mit Esc schließen), danach `/exit`.

Dasselbe im Kassenbuch:

```bash
cd /workspaces/claude-code-kurs/tag1/beispiel-kassenbuch
```

Wieder `claude`, dieselbe Frage, wieder `/memory`, danach `/exit`.

Aufräumen (im Terminal):

```bash
sed -i '/Servus/d' ~/.claude/CLAUDE.md
```
```bash
rm /workspaces/claude-code-kurs/tag2/tag2-startcode/CLAUDE.local.md
```
```bash
cat ~/.claude/CLAUDE.md
```

## Tag 2: Beispieltest (Datei tests/test_demo.py in tag3/startstand-tag3)

Aus dem Browser kopieren, nicht aus dem Chat: Dort gehen die Einrückungen verloren.

```python
# tests/test_demo.py
# 1  Zwei Funktionen aus matching.py holen
from matching import vergleiche, passung

# 2  Ein Test ist eine Funktion, Name beginnt mit test_
def test_passung_gerundet():
    # Anzeige will Python, Git, SQL. Profil hat Python, Git.
    erfuellt, fehlt = vergleiche({"Python", "Git", "SQL"}, {"Python", "Git"})
    # 3  Stelle sicher: 2 von 3 sind gerundet 67 Prozent
    assert passung(erfuellt, {"Python", "Git", "SQL"}) == 67

# 4  Randfall: Anzeige ganz ohne Skills ergibt 0
def test_keine_anforderungen():
    assert passung(set(), set()) == 0
```

## Tag 2: Vorher- und Nachher-Stand beim Umbau (im Ordner tag2/tag2-startcode)

Vor dem Umbau (die erste Zeile wechselt in den Ordner, die zweite legt das Profil an, falls es noch fehlt):

```bash
cd /workspaces/claude-code-kurs/tag2/tag2-startcode
cp -n profil_beispiel.md profil.md
(for a in anzeigen/*.txt; do python analyzer.py $a --profil profil.md; done) > vorher.txt
```

Nach dem Umbau:

```bash
(for a in anzeigen/*.txt; do python analyzer.py $a --profil profil.md; done) > nachher.txt
diff vorher.txt nachher.txt
```

`diff` zeigt nichts: Vorher und nachher sind gleich. Zeigt es nur Zeile 1 mit Zeichen wie `]633;E`, ist das ein unsichtbares Zeichen von VS Code. Dann einmal entfernen und noch einmal vergleichen:

```bash
sed -i 's/\x1b\][^\x07]*\x07//g' vorher.txt nachher.txt
diff vorher.txt nachher.txt
```

Nach dem Merge den neuen Stand holen und aufräumen:

```bash
git switch main && git pull
rm vorher.txt nachher.txt
```

## Tag 2: Bug-Jagd im Team

```bash
cd /workspaces/claude-code-kurs/tag2/team-bugjagd
python -m pytest -q
code matching.py
```

## Tag 3

Den Ordner `tag3` habt ihr schon in eurem Repository, ihr müsst nichts herunterladen. Es reicht der Auftrag von oben (Jeden Morgen).

## Tag 3: In den Analyzer-Ordner und Claude starten

```bash
cd /workspaces/claude-code-kurs/tag2/tag2-startcode
claude
```

Nur wer gestern nicht fertig wurde, holt sich **vorher** den fertigen Stand in den Ordner (das eigene Profil bleibt erhalten):

```bash
cp -r /workspaces/claude-code-kurs/tag3/startstand-tag3/. /workspaces/claude-code-kurs/tag2/tag2-startcode/
cd /workspaces/claude-code-kurs/tag2/tag2-startcode
cp -n profil_beispiel.md profil.md
```

## Tag 3: Plan Mode üben (in Claude)

Zuerst Shift und Tab, bis unten `plan mode on` steht.

```text
Der Analyzer soll zusätzlich anzeigen, welcher fehlende Skill in allen Anzeigen am häufigsten gefordert wird. Erstelle einen Plan.
```

```text
Was passiert, wenn zwei Skills gleich oft fehlen?
```

## Tag 3: Vorlage für einen guten Planungsauftrag (in Claude, im Plan Mode)

```text
Der Analyzer soll auch Gehaltsangaben aus Anzeigen erkennen. Erstelle einen Plan. Welche Dateien sind betroffen, und welche Tests brauchst du? Welche Entscheidungen brauchst du noch von mir?
```

Den Plan beim Projekt aufheben:

```text
Speichere den Plan in plan.md.
```

Nach /clear mit dem Plan weitermachen:

```text
Lies plan.md und mach mit Schritt 3 weiter.
```

## Tag 3: Gespeicherte Pläne ansehen (im Terminal)

Claude Code löscht diese Dateien nach 30 Tagen von selbst. Wichtige Pläne deshalb als plan.md im Projekt speichern.

```bash
ls ~/.claude/plans
```

```bash
cat ~/.claude/plans/*.md
```

## Tag 3: Eingebaute Befehle ausprobieren (in Claude)

Eine Zwischenfrage stellen, ohne dass sie im Gespräch landet:

```text
/btw Was ist der Unterschied zwischen einem Commit und einem Pull Request?
```

Verbrauch ansehen:

```text
/usage
```

Eine frühere Unterhaltung wieder öffnen:

```text
/resume
```

## Tag 3: Der eigene Befehl /tests (von Hand geschrieben)

1. Claude mit `/exit` beenden. Dann im Terminal den Ordner für eigene Befehle anlegen (vor dem $ steht tag2-startcode):

```bash
mkdir -p .claude/commands
```

2. Links im Explorer aufklappen: tag2, tag2-startcode, .claude. **Rechtsklick genau auf den Ordner commands**, dann **New File...**, diesen Namen eintippen und Enter drücken:

```text
tests.md
```

3. Das in die Datei schreiben und mit Strg und S speichern:

```text
---
description: Startet die Tests und erklärt Fehler kurz
---

Führe python -m pytest -q aus und fasse rote Tests in zwei Sätzen zusammen.
```

4. Claude wieder starten:

```bash
claude
```

5. In Claude ausprobieren:

```text
/tests
```

Wer lieber nur im Terminal arbeitet, ersetzt Schritt 2 und 3 durch diese Zeile (dann ohne Beschreibung):

```bash
echo "Führe python -m pytest -q aus und fasse rote Tests in zwei Sätzen zusammen." > .claude/commands/tests.md
```

## Tag 3: Der eigene Befehl /pruefen (in Claude)

```text
Lege .claude/commands/pruefen.md an, mit der Beschreibung: Prüft meine Änderungen vor dem Abgeben. Der Auftrag darin: Sieh dir mit git status und git diff alle Änderungen an, die noch nicht committet sind. Nenne höchstens drei Probleme, das wichtigste zuerst, mit Datei und Zeile. Achte auf Fehler, fehlende Tests und Passwörter im Code. Ändere nichts, berichte nur.
```

Danach Claude neu starten. Benutzen, bevor ihr einen Pull Request abgebt:

```text
/pruefen
```

Hineinschauen: links im Explorer tag2, tag2-startcode, .claude, commands aufklappen und die Datei anklicken. Oder im Terminal:

```bash
code .claude/commands/pruefen.md
```

## Tag 3: Der persönliche Befehl /einfach für alle Projekte (in Claude)

Sagt Claude immer dazu, wo etwas gelten soll: "nur in diesem Projekt" oder "für alle meine Projekte".

```text
Baue mir einen Befehl /einfach, der für alle meine Projekte gilt. Er soll deine letzte Antwort noch einmal ganz einfach erklären, ohne Fachwörter und mit einem Beispiel aus dem Alltag.
```

Nachsehen, wo er liegt. Die Schlange ~ oder /home am Anfang heißt: im Benutzerordner. Ob dahinter commands oder skills steht, ist egal.

```text
Wo hast du /einfach gespeichert? Nenne mir nur den Pfad.
```

Claude mit `/exit` beenden und in einem anderen Ordner starten:

```bash
cd /workspaces/claude-code-kurs
claude
```

In Claude ausprobieren, nacheinander:

```text
Was ist ein Repository?
```

```text
/einfach
```

Zurück in den Analyzer-Ordner (vorher Claude mit `/exit` beenden):

```bash
cd /workspaces/claude-code-kurs/tag2/tag2-startcode
claude
```

## Tag 3: So sieht ein guter Befehl oder Skill aus (zum Abgucken)

**Als Befehl:** eine einzelne Datei, zum Beispiel `.claude/commands/protokoll.md`. Aufruf: `/protokoll notizen.txt`

```text
---
description: Macht aus Stichworten ein Protokoll
argument-hint: [datei-mit-stichworten]
---

Lies $ARGUMENTS und mache daraus ein Protokoll.

Achte darauf:
- Entscheidungen und Aufgaben getrennt auflisten
- Bei jeder Aufgabe: wer und bis wann

Ergebnis: höchstens eine Seite, in einfachen Sätzen.

Erfinde nichts dazu. Fehlt etwas, schreibe "offen".
```

**Als Skill:** ein eigener Ordner, weil eine Vorlage dazugehört. Aufruf: `/angebot Kunde Müller, 3 Tage Schulung`

```text
.claude/skills/angebot/
  SKILL.md       der Auftrag
  vorlage.md     eure Vorlage
```

In der SKILL.md steht:

```text
---
name: angebot
description: Schreibt ein Angebot nach unserer Vorlage. Nutzen, wenn ein Angebot erstellt werden soll.
---

Schreibe ein Angebot für: $ARGUMENTS

1. Lies zuerst vorlage.md in diesem Ordner.
2. Übernimm Aufbau und Ton genau so.
3. Speichere das Ergebnis als angebot.md.

Fehlt ein Preis oder ein Datum, frage nach. Erfinde nichts.
```

Merksatz: Was soll Claude tun? Worauf soll es achten? Wie soll das Ergebnis aussehen? Was darf es nicht tun?

## Tag 3: Ein Verbot in settings.json testen

1. Links im Explorer: **Rechtsklick genau auf den Ordner tag2-startcode** (er liegt in tag2), dann **New File...**, diesen Namen eintippen und Enter drücken:

```text
.claude/settings.json
```

2. Das in die Datei kopieren und mit Strg und S speichern:

```json
{
  "permissions": {
    "deny": ["Read(./profil.md)"]
  }
}
```

3. Claude neu starten (`/exit`, dann `claude`). Mit `/permissions` im Reiter Deny nachsehen, ob die Regel da ist. Dann testen:

```text
Lies profil.md.
```

4. Danach wieder entfernen: **Rechtsklick genau auf die Datei settings.json** (in tag2, tag2-startcode, .claude), **Delete**, bestätigen. Nur diese Datei, nicht den Ordner. Dann Claude noch einmal neu starten.

Das Beispiel von der Folie, nur zum Anschauen (allow = erlauben, ask = fragen, deny = verbieten):

```json
{
  "language": "german",
  "permissions": {
    "allow": ["Bash(python -m pytest *)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./profil.md)"]
  }
}
```

So lasst ihr Claude eine Regel eintragen (danach immer nachlesen, was in der Datei steht):

```text
Trage in .claude/settings.json ein, dass du profil.md nicht lesen darfst.
```

## Tag 3: Was will ich, und wohin gehört es?

| Was will ich? | Nur in diesem Projekt | Überall, für alle meine Projekte |
|---|---|---|
| Einen Wunsch, der immer gilt | `CLAUDE.md` | `~/.claude/CLAUDE.md` |
| Einen Auftrag, der oft wiederkommt | `.claude/commands/name.md` | `~/.claude/commands/name.md` |
| Dasselbe, aber mit Vorlage | `.claude/skills/name/SKILL.md` | `~/.claude/skills/name/SKILL.md` |
| Erlauben, fragen oder verbieten | `.claude/settings.json` | `~/.claude/settings.json` |
| Etwas Fertiges von anderen | In Claude `/plugin` eingeben | In Claude `/plugin` eingeben |

Nur ein einziges Mal? Dann einfach in den Chat schreiben.

## Tag 3: Muss und Kann unterscheiden

In Claude, im Plan Mode:

```text
Skills in Zeilen mit „Wünschenswert“ oder „Von Vorteil“ sollen als Kann-Anforderung zählen. Die Passung soll nur über Muss-Anforderungen berechnet werden. Plane die Änderung mit Tests.
```

```text
Was passiert, wenn eine Anzeige gar keine Muss-Anforderungen hat?
```

Selbst prüfen, im Terminal. Richtig sind 67 % für Leipzig und 43 % für München:

```bash
python analyzer.py anzeigen/01_python_entwickler_leipzig.txt --profil profil_beispiel.md
python analyzer.py anzeigen/02_devops_muenchen.txt --profil profil_beispiel.md
```

## Tag 3: Die Befehle /analysiere und /vergleiche (in Claude)

Nach jedem neuen Befehl Claude einmal neu starten.

```text
Lege .claude/commands/analysiere.md an. Der Befehl führt python analyzer.py mit dem übergebenen Pfad und profil.md aus und fasst zusammen: Passung bei Muss-Anforderungen, die zwei wichtigsten Lücken und einen Satz fürs Anschreiben.
```

```text
/analysiere anzeigen/02_devops_muenchen.txt
```

```text
Lege .claude/commands/vergleiche.md an. Der Befehl bekommt zwei Pfade zu Anzeigen, führt python analyzer.py für beide mit profil.md aus und zeigt eine kleine Tabelle: Passung, fehlende Muss-Skills. Am Ende ein Satz, welche Stelle besser passt und warum.
```

```text
/vergleiche anzeigen/01_python_entwickler_leipzig.txt anzeigen/02_devops_muenchen.txt
```

## Tag 3: Claude über MCP mit GitHub verbinden

Bildschirmfreigabe ausschalten. Dann das Token holen, mit diesem Link ist das meiste schon ausgefüllt:

https://github.com/settings/personal-access-tokens/new?name=mcp-test&expires_in=1&issues=write

Bei **Repository access** auf **Only select repositories** klicken und `claude-code-kurs` auswählen. Kurz prüfen, ob bei Permissions **Issues** mit **Read and write** steht. Dann **Generate token** klicken und die Seite offen lassen.

**Schritt 1:** Zuerst Claude mit `/exit` beenden, die Zeile beginnt dann mit `$`. Jetzt im Terminal diesen Befehl kopieren und Enter drücken:

```bash
read -s -p "Token einfügen, dann Enter: " TOKEN
```

**Schritt 2:** Jetzt fragt das Terminal nach dem Token. Kopiert zuerst euer Token auf der GitHub-Seite. **Nur hier** fügt ihr es ein (Strg und V), dann Enter. Man sieht dabei nichts, das ist Absicht.

**Schritt 3:** Prüfen, ob es angekommen ist. Es erscheint die Anzahl der Zeichen, bei einer Zahl unter 90 oder über 180 noch einmal ab Schritt 1:

```bash
echo ${#TOKEN}
```

**Schritt 4:** Diese Zeile genau so kopieren. `$TOKEN` **nicht ersetzen**, das Terminal setzt euer Token selbst ein:

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer $TOKEN"
```

**Schritt 5:** Aufräumen und nachsehen:

```bash
clear
claude mcp list
```

Hinter `github` muss `Connected` stehen. Steht dort `Failed to connect`, liegt es fast immer am Token. Dann `claude` starten, mit `/mcp` nachsehen und testen:

```text
Lege mit dem MCP-Server github in diesem Repository ein Issue mit dem Titel Hallo von MCP an.
```

Aufräumen (in Claude `/exit`, dann im Terminal) und das Token auf GitHub löschen:

```bash
claude mcp remove github
```

## Tag 3: Einen MCP-Server für euer eigenes Programm finden

1. Im Verzeichnis schauen, dort stehen geprüfte Connectoren: https://claude.ai/directory
2. Nicht dabei? Bei Google suchen: Name vom Programm und `MCP server`, zum Beispiel `Todoist MCP server`. Nur die Seite vom Hersteller nehmen.
3. In der Anleitung die Adresse suchen. Sie endet oft auf `/mcp`.

**In der Claude App:** bei den Connectoren `Add custom connector` wählen und die Adresse einfügen.

**In Claude Code:** im Terminal, hier am Beispiel Todoist:

```bash
claude mcp add --transport http todoist https://ai.todoist.net/mcp
```

Danach `claude` starten, `/mcp` eingeben, den Server auswählen und anmelden. Wieder entfernen:

```bash
claude mcp remove todoist
```

## Tag 3: Issues abarbeiten (in Claude)

```text
Lege die vier Issues aus /workspaces/claude-code-kurs/tag3/issues.md in meinem GitHub-Repository an.
```

```text
Lege einen Branch an, committe die Muss-Kann-Änderung und die Befehle in .claude/commands und erstelle einen Pull Request, der das Issue Muss- und Kann-Anforderungen schließt.
```

Nach jedem Pull Request auf GitHub ansehen, mergen, dann:

```text
Wechsle auf main und hole den neuesten Stand.
```

Vor jedem neuen Issue `/clear`, dann:

```text
Arbeite das Issue Verständliche Meldung, wenn eine Datei fehlt ab: neuer Branch, erst Plan, dann Code, Tests, Pull Request mit Closes und der Issue-Nummer.
```

```text
Arbeite das Issue Ausgabe als Tabelle ab: neuer Branch, erst Plan, dann Code, Tests, Pull Request mit Closes und der Issue-Nummer.
```

```text
Arbeite das Issue Mehrere Anzeigen auf einmal ab: neuer Branch, erst Plan, dann Code, Tests, Pull Request mit Closes und der Issue-Nummer.
```

## Tag 3: Ein Plugin ausprobieren (im Terminal)

Installieren:

```bash
claude plugin install commit-commands@claude-plugins-official
```

Hineinschauen:

```bash
code ~/.claude/plugins/cache/claude-plugins-official/commit-commands/*/commands/commit.md
```

Wieder entfernen:

```bash
claude plugin uninstall commit-commands@claude-plugins-official
```

Nach weiteren Plugins stöbern (in Claude, Reiter Discover):

```text
/plugin
```

Zusatz für Schnelle: Oberflächen, die gut aussehen. Im Terminal installieren, dann Claude neu starten:

```bash
claude plugin install frontend-design@claude-plugins-official
```

```text
Baue aus unserer Rangliste mit dem frontend-design Skill eine schöne Webseite, nur eine HTML-Datei, im Ordner privat.
```

## Tag 3: Echte Stellenanzeigen im Team (in Claude)

```text
Lege einen Ordner privat an und schließe ihn in der .gitignore aus.
```

Den ganzen Text der Anzeige kopieren, in `privat/anzeige1.txt` einfügen und speichern. Aufräumen ist nicht nötig, nur der Jobtitel soll in der ersten Zeile stehen. So bis `anzeige5.txt`.

```text
/analysiere privat/anzeige1.txt
```

```text
Werte alle Anzeigen im Ordner privat mit dem Analyzer aus und erstelle eine Rangliste. Welche Skills werden am häufigsten verlangt?
```

Nachsehen, was das Programm nicht erkannt hat:

```text
Lies die Anzeigen im Ordner privat selbst und vergleiche sie mit dem Ergebnis vom Analyzer. Welche Skills hat er übersehen oder falsch eingeordnet? Ändere nichts.
```

## Tag 3: Eure Idee fürs Abschlussprojekt (ohne Terminal)

Fünf Sätze in eine eigene Datei schreiben. Word, PDF oder Text, das ist egal:

1. Welches Problem löst euer Tool?
2. Für wen ist es gedacht?
3. Was gibt man ein, was kommt heraus?
4. Welche Claude-Code-Techniken nutzt ihr?
5. Was ist die kleinste Version, die schon nützt?

Die Datei bis 16:40 Uhr im Datenaustausch in den eigenen Ordner hochladen. Kurz vor Schluss stellt ihr eure Idee in einer Minute vor.

## Tag 4

In Claude, nach dem Auftrag für jeden Morgen:

```text
Hole das Material für Tag 4. Führe dafür genau diesen Befehl aus und sag mir danach, ob alles auf GitHub angekommen ist: cd /workspaces/claude-code-kurs && curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag4 && cp -r tag4/startstand-tag4 analyzer && cp analyzer/profil_beispiel.md analyzer/profil.md && git add tag4 analyzer && git commit -m "Material Tag 4" && git push
```

Oder von Hand im Terminal:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag4
cp -r tag4/startstand-tag4 analyzer
cp analyzer/profil_beispiel.md analyzer/profil.md
git add tag4 analyzer
git commit -m "Material Tag 4" && git push
```

## Tag 5

In Claude, nach dem Auftrag für jeden Morgen:

```text
Hole das Material für Tag 5. Führe dafür genau diesen Befehl aus und sag mir danach, ob alles auf GitHub angekommen ist: cd /workspaces/claude-code-kurs && curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag5 && git add tag5 && git commit -m "Material Tag 5" && git push
```

Oder von Hand im Terminal:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag5
git add tag5
git commit -m "Material Tag 5" && git push
```

## Tag 6

In Claude, nach dem Auftrag für jeden Morgen:

```text
Hole das Material für Tag 6. Führe dafür genau diesen Befehl aus und sag mir danach, ob alles auf GitHub angekommen ist: cd /workspaces/claude-code-kurs && curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag6 && git add tag6 && git commit -m "Material Tag 6" && git push
```

Oder von Hand im Terminal:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag6
git add tag6
git commit -m "Material Tag 6" && git push
```

## Tag 7

In Claude, nach dem Auftrag für jeden Morgen:

```text
Hole das Material für Tag 7. Führe dafür genau diesen Befehl aus und sag mir danach, ob alles auf GitHub angekommen ist: cd /workspaces/claude-code-kurs && curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag7 && cp -r tag7/abschluss-vorlage abschluss && git add tag7 abschluss && git commit -m "Material Tag 7" && git push
```

Oder von Hand im Terminal:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag7
cp -r tag7/abschluss-vorlage abschluss
git add tag7 abschluss
git commit -m "Material Tag 7" && git push
```

## Tag 8

In Claude, nach dem Auftrag für jeden Morgen:

```text
Hole das Material für Tag 8. Führe dafür genau diesen Befehl aus und sag mir danach, ob alles auf GitHub angekommen ist: cd /workspaces/claude-code-kurs && curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag8 && git add tag8 && git commit -m "Material Tag 8" && git push
```

Oder von Hand im Terminal:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag8
git add tag8
git commit -m "Material Tag 8" && git push
```

## Am Ende jedes Tages

Erst auf GitHub offene Pull Requests mergen (Pull requests, Merge pull request). Dann:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
git add notizen
git commit -m "Notizen" && git push
```

Dann links unten auf **Codespaces** klicken, **Stop Current Codespace**, und in cloud.alfanetz abmelden.

Hinweis: Meldet git *nothing to commit*, ist schon alles gespeichert. Das ist in Ordnung.
