# Custom Grove Shield

Ceci est un shield custom pour Arduino uno. Les pins ont été redirigés pour que : 
- 6 ports utilisent chacun 2 pins I/O 
- 4 ports utilisent chacun 1 pin I/O
- 2 ports utilisent chacun 1 pin analogique
- 3 ports sont IIC 
- 1 port soir UART

## Aperçu carte

Version Simple :
![Dessus](images/GEII_dessus.png)
![Dessous](images/GEII_dessous.png)

Version GEII :
![Dessus](images/VS_dessus.png)
![Dessous](images/VS_dessous.png)

## Présentation

La création de ce shield intervient dans le cadre d'un projet de BUT3 - Mesures Physiques.  
Dans ce projet visant à améliorer une réplique 1:4 du rover persévérence, mon équipe à été amenée à utiliser une carte Arduino UNO Q.  
Hors le shield officiel de SeedStudio comporte des pins redondant sur tout ses ports.  
Il a donc été nécessaire de modifer le shield officiel pour l'adapter au projet.  

## Caractéristiques

- Tension d'alimentation : 3,3 ou 5V
- Entrées / sorties : les mêmes que le shield officiel
- Dimensions de la carte : 10.0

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
3. Ouvrir un des fichiers `Base Shield v2.kicad_pro` selon votre besoin.

## Résultats / tests

`Mesures effectuées, validation du fonctionnement, limites connues.`

## Auteur

Clément Chataigner, [LinkedIn](https://www.linkedin.com/in/clement-chataigner/) · [GitHub](https://github.com/clemchataigner)  
Jérémy (technicien GEII) pour la version adaptée à la fabrication par le département GEII de Gradignan.
