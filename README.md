# ag-laptops

Konfiguration der Laptops einer Schul-AG (Linux Mint 22 und 27). Jeder Laptop
holt sich dieses Repo alle 30 Minuten vom eigenen Forgejo-Server und wendet es
auf sich selbst an (`ansible-pull`).

**Eingerichtet wird alles über den Assistenten im Schwester-Repo `ag-server`.**
Dort steht auch die Anleitung.

## Rollen

- **schueler:** Software, Austauschordner, Fernwartung, Veyon und das
  gemeinsame Konto `ag`, dessen Ordner bei jeder Anmeldung zurückgesetzt wird
- **lehrer:** dieselbe Software, dazu Veyon Master und Starter auf dem
  Schreibtisch, ohne Zurücksetzen

## Aufbau des Repos

- `local.yml`: Playbook, das jeder Laptop ausführt
- `bootstrap.yml`: einmalige Aufnahme eines neuen Laptops
- `vars/beispiel.yml`: Vorlage für die Werte einer Umgebung
- `roles/`: die einzelnen Bausteine

Alle Laptops können dieses Repo lesen. Passwörter im Klartext, private Schlüssel
und Namen von Kindern gehören deshalb nicht hinein.

## Lizenz

MIT, siehe `LICENSE`.
