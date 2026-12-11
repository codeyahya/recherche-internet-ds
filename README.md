# Recherche sur Internet et intelligence artificielle

## Présentation

Ce projet est un rapport en français pour le cours Digital Skills à l'ISITCom, Université de Sousse. Il présente la recherche sur Internet et son évolution avec l'intelligence artificielle.

Le rapport contient deux chapitres :

1. La recherche documentaire sur Internet ;
2. La recherche sur Internet avec l'intelligence artificielle.

## Fichiers du projet

- `main.tex` : fichier principal du rapport ;
- `chapitres/chapitre1.tex` : premier chapitre ;
- `chapitres/chapitre2.tex` : deuxième chapitre ;
- `chapitres/conclusion.tex` : conclusion générale ;
- `references.bib` : sources citées dans le rapport ;
- `images/` : logos utilisés sur la page de garde.

## Compiler le rapport sur un ordinateur

Installez MiKTeX, puis ouvrez un terminal dans le dossier du projet. Lancez ces commandes dans l'ordre :

```powershell
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

Le fichier `main.pdf` apparaît dans le dossier du projet. Si MiKTeX demande d'installer des paquets, acceptez l'installation.

## Utiliser TeXPage

TeXPage permet de modifier et de compiler le rapport en ligne. Pour relier le projet à GitHub, ouvrez le projet dans TeXPage, puis choisissez **Sync**, puis **Git**. Sélectionnez le dépôt GitHub du projet.

Après une modification sur l'ordinateur, envoyez les changements sur GitHub :

```powershell
git add .
git commit -m "Décrire les changements"
git push
```

Après une modification dans TeXPage, synchronisez le projet avec Git. Évitez de modifier le même fichier en même temps sur TeXPage et sur l'ordinateur.

## Avant de rendre le rapport

- Remplacez « Étudiant 1 » et « Étudiant 2 » par les noms des étudiants dans `main.tex`.
- Vérifiez les informations de la page de garde.
- Vérifiez les sources dans `references.bib` et les citations dans les chapitres.
- Compilez le rapport et relisez le PDF final.
