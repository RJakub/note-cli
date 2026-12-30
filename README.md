# note-cli

Ein kleines Kommandozeilentool, mit dem man Notizen speichern, auflisten und löschen kann.

Jede Notiz ist eine einfache Textdatei unter `.notes/db/`. Der Dateiname ist der
SHA-1-Hash des Notiztextes, ohne Titel und ohne Endung.

## Commands

| Command | Wirkung | Branch |
| --- | --- | --- |
| `./note.sh add <text>` | Speichert die Notiz unter `.notes/db/<hash>` | `main` |
| `./note.sh list` | Listet die Hashes aller Notizen auf | `main` |
| `./note.sh delete <hash>` | Löscht die Notiz mit diesem Hash | `feature/delete` |

Benötigt werden nur Bash und `sha1sum`. Im Codespace steht das Tool auch als `note` bereit.

## Links

- [Landingpage](https://RJakub.github.io/note-cli/)
- [Wiki](https://github.com/RJakub/note-cli/wiki)
- [Discussions](https://github.com/RJakub/note-cli/discussions)

## Lizenz

[MIT](LICENSE)
