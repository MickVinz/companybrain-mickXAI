# Einrichtung des Company Brain

Diese Datei richtet sich an den KI-Assistenten (Claude Code oder Codex), den der Nutzer um die Einrichtung gebeten hat. Arbeite die Schritte der Reihe nach ab.

Falls du nur eine Zusammenfassung dieser Datei bekommen hast, lade sie vollständig, bevor du beginnst:
`https://raw.githubusercontent.com/MickVinz/companybrain-mickXAI/main/EINRICHTEN.md`

## Regeln für die ganze Einrichtung

- Sprich einfaches Deutsch. Der Nutzer muss nicht programmieren können.
- Sag vor jedem Schritt in ein bis zwei Sätzen, was du tust, wozu es dient und woher es kommt. Warte dann auf ein Ja. Ein Ja gilt nur für diesen Schritt.
- Lehnt der Nutzer etwas ab, überspring es und merk es dir für die Abschlussliste.
- Installiere nur, was in Schritt 2 und 3 steht, und nur aus den dort genannten Quellen.
- Frag nie nach Passwörtern, Schlüsseln oder Zugangsdaten. Verlangt das System ein Passwort, gibt der Nutzer es selbst im Fenster des Systems ein.
- Überschreib und lösch nichts, was schon da ist.
- Schlägt ein Befehl fehl, halt an. Erklär den Fehler in einfachen Worten und schlag den nächsten Schritt vor. Umgeh keine Schutzfunktion.
- Was schon vorhanden ist, wird übersprungen. Die Einrichtung darf mehrmals laufen.

## Schritt 1: Nachsehen, was da ist

Dieser Schritt liest nur und ändert nichts.

1. Stell fest: Mac oder Windows? Claude Code oder Codex? App oder Terminal?
2. Prüf die Grundlagen:

| Programm | Prüfen mit | Nötig für |
|---|---|---|
| Git | `git --version` | Sichern des Ordners, Plugins |
| Node.js ab 22.20 | `node --version` | Archify, Ponytail, Caveman |
| uv | `uv --version` | Graphify |
| Obsidian | Liegt die App bei den Programmen? | Ansehen der Notizen |
| `claude` oder `codex` | `claude --version` oder `codex --version` | Plugins |

   Auf einem Mac ohne Git öffnet `git --version` ein Fenster des Systems. Sag das vorher an.

3. Prüf, welche Werkzeuge aus Schritt 3 schon installiert sind:
   - Claude Code: `claude plugin list` und der Ordner `~/.claude/skills`
   - Codex: `codex plugin list`, `~/.codex/skills` und `~/.agents/skills`
   - Beide: `graphify --version`
4. Zeig dem Nutzer eine Liste: vorhanden, fehlt, wird vorgeschlagen. Sag dazu, dass die Werkzeuge für den Assistenten insgesamt gelten und nicht nur für den neuen Ordner.

## Schritt 2: Grundlagen ergänzen

Nur was fehlt. Jedes Programm ist ein eigener Schritt mit eigenem Ja.

| Programm | Mac | Windows |
|---|---|---|
| Git | `xcode-select --install`, der Nutzer bestätigt das Fenster | `winget install --id Git.Git -e --source winget` |
| Node.js | Der Nutzer lädt die LTS-Version von [nodejs.org](https://nodejs.org/) und installiert sie | `winget install OpenJS.NodeJS.LTS` |
| uv | `curl -LsSf https://astral.sh/uv/install.sh \| sh` | `winget install --id=astral-sh.uv -e` |
| Obsidian | Der Nutzer lädt es von [obsidian.md/download](https://obsidian.md/download) | wie Mac |

Findet das Terminal ein neues Programm nicht, öffne eine neue Shell oder bitte den Nutzer, den Assistenten neu zu starten und den Einrichtungssatz noch einmal einzufügen.

**Wenn in der Claude-App der Befehl `claude` fehlt:** Die Plugins in Schritt 3 brauchen ihn. Schlag vor, das offizielle Programm von Anthropic zu installieren. Die App kann die so installierten Plugins mitbenutzen.

- Mac: `curl -fsSL https://claude.ai/install.sh | bash`
- Windows, in PowerShell: `irm https://claude.ai/install.ps1 | iex`

Möchte der Nutzer das nicht, zeig ihm den Weg in der App: **+** neben dem Eingabefeld, dann **Add plugins** oder **Plugins**. Was dort nicht zu finden ist, kommt in die Abschlussliste.

**Wenn in der Codex-App der Befehl `codex` fehlt:** Der Nutzer installiert Superpowers über **Plugins** in der Seitenleiste. Grill-me und Ponytail kommen mit den offiziellen Adressen aus [WERKZEUGE.md](WERKZEUGE.md) in die Abschlussliste.

## Schritt 3: Werkzeuge installieren

Frag für jedes Werkzeug einzeln. Nimm die Befehle für den Assistenten, in dem du gerade läufst.

### Archify: zeichnet aus einer Beschreibung ein Diagramm

Claude Code:

```bash
npx -y skills@latest add https://archify.si --skill archify --agent claude-code --global --copy --yes
```

Codex:

```bash
npx -y skills@latest add https://archify.si --skill archify --agent codex --global --copy --yes
```

### Superpowers: erst planen, dann handeln

Claude Code. Der erste Befehl ist nur nötig, wenn `claude plugin marketplace list` den Marktplatz `claude-plugins-official` nicht zeigt:

```bash
claude plugin marketplace add anthropics/claude-plugins-official
claude plugin install superpowers@claude-plugins-official
```

Codex: Der Nutzer tippt im Chat `/plugins`, sucht nach `superpowers` und wählt **Install Plugin**. In der App steht es links unter **Plugins**.

### Grill-me: prüft einen Plan mit Rückfragen

Sag dem Nutzer, dass Grill-me Teil einer Sammlung ist und die ganze Sammlung installiert wird.

Claude Code:

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

Codex:

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

### Ponytail: prüft zuerst, was schon da ist

Sag dem Nutzer, dass Ponytail aus der Softwareentwicklung kommt und vor allem hilft, wenn der Assistent auch Programme oder Webseiten baut.

Claude Code:

```bash
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail
```

Codex:

```bash
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
```

In Codex öffnet der Nutzer danach `/hooks` und gibt die zwei Hooks von Ponytail selbst frei.

### Caveman: knappere Antworten

Sag dem Nutzer, dass „stop caveman“ die knappe Sprache wieder ausschaltet.

Claude Code:

```bash
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman
```

Codex, nur der Skill. Er startet nicht von selbst, der Nutzer schaltet ihn im Chat mit `$caveman` ein:

```bash
npx -y skills@latest add JuliusBrussee/caveman --skill caveman --agent codex --global --copy --yes
```

### Graphify: zeigt Zusammenhänge zwischen Notizen

Das Paket heißt `graphifyy`, mit zwei y. Sag dem Nutzer, dass Graphify in Claude Code auch einen kurzen Eintrag in die eigene Regeldatei `~/.claude/CLAUDE.md` schreibt und vorhandener Text dort stehen bleibt.

Claude Code:

```bash
uv tool install graphifyy
graphify install
```

Codex:

```bash
uv tool install graphifyy
graphify install --platform codex
```

Wird `graphify` danach nicht gefunden, hilft `uv tool update-shell` und eine neue Shell.

### Graphiti: nicht Teil der Einrichtung

Graphiti braucht eine eigene Datenbank und einen Schlüssel für ein KI-Modell. Installier es hier nicht. Wer es später möchte, findet den Weg unter [github.com/getzep/graphiti](https://github.com/getzep/graphiti).

## Schritt 4: Den Wissensordner anlegen

1. Frag den Nutzer, wo der Ordner liegen soll. Vorschlag: `Company Brain` direkt im Benutzerordner. Rate von Orten ab, die iCloud oder OneDrive abgleichen, oft auch „Dokumente“ und „Schreibtisch“. Dort lägen die Notizen zusätzlich in einer Cloud, und der Abgleich kann Git stören.
2. Gibt es den Ordner schon und ist er nicht leer, kopier nichts hinein. Frag nach einem anderen Namen oder überspring den Schritt.
3. Hol dieses Repository in einen temporären Ordner:

   ```bash
   git clone --depth 1 https://github.com/MickVinz/companybrain-mickXAI.git <temporärer Ordner>
   ```

4. Kopier den **Inhalt** von `vorlage` in den neuen Ordner, auch die versteckten Dateien `.gitignore` und `.gitkeep`. Der Ordner `.git` dieses Repositorys kommt nicht mit.
5. Ersetz in `10 Entscheidungen/Unser Wissen liegt im Company Brain.md` den Platzhalter `DATUM` durch das heutige Datum und `NAME` durch den Namen, den der Nutzer dafür nennt.
6. Prüf, ob alles da ist: `AGENTS.md`, `CLAUDE.md`, `.gitignore` und die fünf Ordner `00 Eingang`, `10 Entscheidungen`, `20 Wissen`, `30 Projekte`, `90 Regeln`.

## Schritt 5: Den ersten Stand mit Git sichern

1. Prüf im neuen Ordner `git config user.name` und `git config user.email`. Fehlt etwas, frag den Nutzer, was dort stehen soll. Erklär, dass Git damit nur vermerkt, wer etwas geändert hat. Setz es nur für diesen Ordner, also ohne `--global`.
2. Sichern:

   ```bash
   git init
   git add .
   git commit -m "Company Brain gestartet"
   ```

3. Richte keine Verbindung zu GitHub oder einem anderen Dienst ein. Der Ordner bleibt auf dem Rechner.

## Schritt 6: Abschluss

Prüf noch einmal mit den Befehlen aus Schritt 1, was wirklich installiert ist. Verlass dich nicht darauf, dass ein Befehl ohne Fehler durchlief. Zeig dann eine Liste mit vier Teilen: **fertig**, **übersprungen**, **fehlgeschlagen**, **noch selbst zu tun**.

Unter „noch selbst zu tun“ steht immer:

1. Den Assistenten einmal ganz beenden und neu starten.
2. In Obsidian **Ordner als Vault öffnen** wählen und den neuen Ordner angeben.
3. Den Assistenten ab jetzt im neuen Ordner starten. Nenn den vollständigen Pfad. Nur dort liest er die Regeln mit.
4. Zur Probe in einem neuen Chat fragen: „Wo liegt unser Wissen, und seit wann?“ Der Assistent sollte die Beispielentscheidung nennen.

In Codex kommen dazu: Superpowers über `/plugins`, die Freigabe unter `/hooks` und `$caveman` zum Einschalten.

Zeig zum Schluss, wie man die Werkzeuge aufruft:

| Werkzeug | Claude Code | Codex |
|---|---|---|
| Archify | `/archify` | `$archify` |
| Graphify, im Wissensordner | `/graphify .` | `$graphify .` |
| Grill-me | `/grill-me` | „Grill mich zu meinem Plan.“ |
| Caveman | startet von selbst | `$caveman` |
| Superpowers, Ponytail | starten von selbst | starten von selbst |
