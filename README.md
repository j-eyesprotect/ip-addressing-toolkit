# IP Addressing Toolkit

Outils Excel / LibreOffice Calc pour planifier l'adressage IP et le découpage VLSM.

## Contenu

- **`Calculateur-VLSM.xlsx`** — à partir d'une liste de réseaux et du nombre de machines sur chacun, calcule automatiquement : le CIDR minimum nécessaire, le masque décimal, le wildcard mask, et découpe l'adressage séquentiellement à partir d'un réseau de base (adresse réseau, première/dernière IP utilisable, broadcast). Les réseaux sont saisis dans n'importe quel ordre et triés automatiquement du plus grand au plus petit (règle VLSM).
- **`Plan-adressage-IP.xlsx`** — table de suivi pour documenter l'adressage réel d'une topologie (appareil, interface, IP, masque, rôle), avec masque décimal et wildcard calculés à partir du CIDR saisi.
- **`Aide-memoire-CIDR.xlsx`** — table de référence rapide masque/CIDR/wildcard/hôtes utilisables, de `/24` à `/32`.

## Utilisation

Ouvrir les fichiers dans Excel ou LibreOffice Calc. Les cellules bleues sont à remplir, les cellules grises se calculent automatiquement par formule (pas de macro, pas de script — tout est natif Excel/Calc, donc portable).
