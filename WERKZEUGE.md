# Werkzeuge und ihre Quellen

**Zuletzt gegen die Originale gelesen:** 16.12.2026

Installiert wird immer die aktuelle Version. Die Spalte „Gelesen“ nennt die Version, deren Anleitung zuletzt mit den Befehlen in [EINRICHTEN.md](EINRICHTEN.md) verglichen wurde. Ein Testlauf auf frischen Rechnern steht noch aus.

| Werkzeug | Wofür | Quelle | Gelesen | Lizenz |
|---|---|---|---|---|
| Archify | Diagramm aus einer Beschreibung | [tt-a1i/archify](https://github.com/tt-a1i/archify) | 3.3.5 | Apache-2.0 |
| Superpowers | erst planen, dann handeln | [obra/superpowers](https://github.com/obra/superpowers) | 7.1.0 | MIT |
| Grill-me | Rückfragen zum Plan | [mattpocock/skills](https://github.com/mattpocock/skills) | 1.3.2 | MIT |
| Ponytail | Vorhandenes zuerst nutzen | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | 5.4.0 | MIT |
| Caveman | knappere Antworten | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | 5.1.0 | Apache-2.0 |
| Graphify | Wissensgraph aus Notizen | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify), Paket `graphifyy` | 0.9.130 | Apache-2.0 |
| Graphiti, nicht enthalten | Wissen mit Zeitbezug | [getzep/graphiti](https://github.com/getzep/graphiti) | MCP-Server 1.1.5 | Apache-2.0 |

Grundlagen: [Git](https://git-scm.com/), [Node.js](https://nodejs.org/) ab 22.20, [uv](https://docs.astral.sh/uv/), [Obsidian](https://obsidian.md/). Archify wird über die Adresse `archify.si` geladen, die das Projekt in seiner eigenen Anleitung nennt. Der Installer dafür heißt [skills](https://www.npmjs.com/package/skills).

## Aktualisieren

| Werkzeug | Claude Code | Codex |
|---|---|---|
| Superpowers | von selbst | über `/plugins` |
| Grill-me | von selbst | von selbst |
| Ponytail | `claude plugin marketplace update ponytail`, dann `claude plugin update ponytail@ponytail` | nach der Anleitung des Projekts |
| Caveman | `claude plugin marketplace update caveman`, dann `claude plugin update caveman@caveman` | Installationsbefehl erneut ausführen |
| Archify | Installationsbefehl erneut ausführen | Installationsbefehl erneut ausführen |
| Graphify | `uv tool upgrade graphifyy`, dann `graphify install` | `uv tool upgrade graphifyy`, dann `graphify install --platform codex` |

Danach den Assistenten neu starten.
