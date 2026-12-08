# Nom du projet

Une phrase qui explique ce que fait le circuit et à quoi il sert.

![Aperçu de la carte](images/apercu.png)

## Présentation

Contexte du projet (cadre BUT, projet perso, etc.), objectif et principe de fonctionnement en 3-4 lignes.

## Caractéristiques

- Tension d'alimentation : …
- Composants principaux : …
- Entrées / sorties : …
- Dimensions de la carte : …

## Contenu du dépôt

```
├── nom-du-projet.kicad_pro   Fichier projet KiCad
├── nom-du-projet.kicad_sch   Schéma électrique
├── nom-du-projet.kicad_pcb   Routage du circuit imprimé
├── libs/                     Bibliothèques de symboles et d'empreintes
├── fabrication/              Fichiers Gerber / liste de composants (BOM)
└── images/                   Captures du schéma, du PCB et du montage
```

## Ouvrir le projet

1. Installer [KiCad](https://www.kicad.org/) (version X.X ou supérieure).
2. Cloner le dépôt ou télécharger l'archive ZIP.
3. Ouvrir le fichier `nom-du-projet.kicad_pro`.

## Fabrication

Les fichiers Gerber se trouvent dans `fabrication/`. Ils peuvent être envoyés tels quels à un fabricant de PCB. La liste des composants (BOM) est fournie au format CSV.

## Résultats / tests

Mesures effectuées, validation du fonctionnement, limites connues.

## Auteur

Prénom Nom, [LinkedIn](lien) · [GitHub](lien)

## Licence

Préciser la licence (par exemple MIT ou CC BY-NC-SA 4.0), ou « Tous droits réservés ».
