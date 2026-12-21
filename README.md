# ag-laptops

Konfiguration der AG-Laptops. Jeder Laptop holt sich dieses Repository
per ansible-pull (systemd-Timer: beim Start und alle 30 Minuten) und
wendet local.yml auf sich selbst an.

Regeln:
- Keine Geheimnisse im Klartext. Die Laptops lesen mit einem Deploy-Key.
- Aenderungen immer zuerst auf einem Test-Client pruefen.
