# TSV Eningen Playbook

Animierte Handball-Spielzüge für die Männer des TSV Eningen.

**Link fürs Team:** https://bbrjzdvzp4-ctrl.github.io/tsv-playbook/

## So funktioniert's

- `index.html` ist die komplette App (eine Datei, keine Installation nötig).
- `data.json` enthält Spielzüge, Kader und Aufstellung. Die App lädt sie bei jedem Öffnen frisch.
- Änderungen: In der App das Schloss öffnen (Editor-PIN) → bearbeiten → **Veröffentlichen**.
  Beim ersten Mal fragt die App nach einem GitHub-Schlüssel (Fine-grained token, nur dieses Repository, *Contents: Read and write*). Er bleibt nur auf dem jeweiligen Gerät.
- Nach dem Veröffentlichen dauert es etwa eine Minute, bis alle die neue Version sehen. Der Link bleibt immer gleich.
- Notfall ohne App: `data.json` direkt hier auf GitHub bearbeiten oder eine exportierte Sicherung einfügen.
