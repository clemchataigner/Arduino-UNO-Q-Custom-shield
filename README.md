# Custom Grove Shield

Ceci est un shield custom pour Arduino uno Q. Les pins ont été redirigés pour que : 
- 6 ports utilisent chacun 2 pins I/O 
- 4 ports utilisent chacun 1 pin I/O
- 2 ports utilisent chacun 1 pin analogique
- 3 ports sont IIC 
- 1 port soir UART

## Aperçu carte

### Version Simple :
![Dessus](images/VS_dessus.png) ![Dessous](images/VS_dessous.png)

### Version GEII :
![Dessus](images/GEII_dessus.png) ![Dessous](images/GEII_dessous.png)

## Présentation

La création de ce shield intervient dans le cadre d'un projet de BUT3 - Mesures Physiques.  
Dans ce projet visant à améliorer une réplique 1:4 du rover persévérence, mon équipe à été amenée à utiliser une carte Arduino UNO Q.  
Hors le shield officiel de SeedStudio comporte des pins redondant sur tout ses ports.  
Il a donc été nécessaire de modifer le shield officiel pour l'adapter au projet.  

## Caractéristiques

- Tension d'alimentation : 3,3 ou 5V
- Entrées / sorties : les mêmes que le shield officiel
- Dimensions de la carte : X.X

## Contenu du dépôt

```
├── adapté_GEII               Fichier projet KiCad pour GEII
├── images                    Contients les visualisations 3D du PCB
├── version_simple            Fichier projet KiCad
└── README.md                 
```

## Ouvrir le projet

1. Installer [KiCad](https://www.kicad.org/) (version 10.0 ou supérieure).
2. Cloner le dépôt ou télécharger l'archive ZIP.
3. Ouvrir un des fichiers `Base Shield v2.kicad_pro` selon votre besoin.

## Résultats / tests

`Aucunes mesures ou validations effectuées pour le moment.`

## Auteur

Clément Chataigner, [LinkedIn](https://www.linkedin.com/in/clement-chataigner/) · [GitHub](https://github.com/clemchataigner)  
Jérémy Lindois (technicien GEII) pour la version adaptée à la fabrication par le département GEII de Gradignan.
