# CI/CD-Workshop: Unsere Team-Seite

In diesem Projekt liegt eine kleine Website. Jede Änderung wird automatisch **geprüft** (CI) und **veröffentlicht** (CD).

## Was liegt hier?

| Datei | Was ist das? |
|---|---|
| `index.html` | Unsere Website, also das, was ihr bearbeitet |
| `.github/workflows/qualitaetscheck.yml` | **CI**: prüft jeden Pull Request automatisch |
| `.github/workflows/veroeffentlichen.yml` | **CD**: baut die Website und stellt sie online |

## Spickzettel

- **Commit** = eine gespeicherte Änderung mit Kommentar
- **Branch** = eure eigene Arbeitskopie, ähnlich wie der Vorschlagsmodus
- **Pull Request (PR)** = „Bitte übernehmt meine Änderung“
- **Merge** = die Änderung wird übernommen
- **Merge-Konflikt** = zwei Leute haben dieselbe Stelle unterschiedlich geändert, und ein Mensch muss entscheiden

## So bearbeitet ihr die Seite

1. Klickt auf `index.html` und dann oben rechts auf das **Stift-Symbol**.
2. Ändert die Zeile mit dem Lieblingsessen.
3. Klickt auf **Commit changes…**, wählt **Create a new branch for this commit and start a pull request** und bestätigt.
4. Klickt auf **Create pull request** und beobachtet den Qualitätscheck.
