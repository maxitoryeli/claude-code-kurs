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

## Jeden Morgen: die Morgenroutine (ab Tag 2)

Vorher auf GitHub offene Pull Requests vom Vortag mergen (Pull requests, Merge pull request).

Fertige Blöcke für jeden Tag stehen weiter unten.

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
# Ab Tag 4 zusätzlich das Material des Tages holen (Block des Tages unten)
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

Den Ordner `tag3` habt ihr schon in eurem Repository, ihr müsst nichts herunterladen. Nur den eigenen neuesten Stand holen und nachsehen:

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
ls
```

## Tag 4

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

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag5
git add tag5
git commit -m "Material Tag 5" && git push
```

## Tag 6

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag6
git add tag6
git commit -m "Material Tag 6" && git push
```

## Tag 7

```bash
cd /workspaces/claude-code-kurs
git switch main && git pull
curl -L https://github.com/maxitoryeli/claude-code-kurs/archive/main.tar.gz | tar xz --strip-components=1 claude-code-kurs-main/tag7
cp -r tag7/abschluss-vorlage abschluss
git add tag7 abschluss
git commit -m "Material Tag 7" && git push
```

## Tag 8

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
