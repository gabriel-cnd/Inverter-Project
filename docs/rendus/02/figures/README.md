# Schémas du rendu 02

Les quatre schémas du rapport sont disponibles ici en TikZ (`.tikz`), en sources LaTeX autonomes (`.tex`), en PDF vectoriel et en PNG. Le rapport importe directement les fichiers `.tikz` : ils sont la source unique des dessins.

| Fichier | Contenu |
| --- | --- |
| `pont_en_h` | Pont en H, RC et affectation des drivers |
| `domaines_driver` | Carte de contrôle, deux drivers et trois domaines de grille |
| `commande_grille` | Canal driver, résistances d'allumage et d'extinction, grille |
| `snubber_rc` | RC série aux bornes du MOSFET et inductance de boucle |

Pour régénérer un export, compiler le `.tex` correspondant avec `pdflatex`, puis convertir le PDF en PNG avec `pdftocairo -png`.
