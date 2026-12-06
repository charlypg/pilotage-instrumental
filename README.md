# Projet PSO de Pilotage Instrumental

## Sujet

Réaliser un système permettant à un créateur de contenu de se filmer seul tout en restant mobile, en utilisant des commandes gestuelles pour déterminer l'orientation de la caméra, contrôler le zoom et les effets.

Chaque groupe devra réaliser une vidéo explicative de **1 à 2 minutes** présentant et démontrant les possibilités de sa solution technique.

Le système, constitué d'une **Raspberry Pi 5 équipée d'une caméra et d'une platine XYZ**.

## Rendu

- **Vidéo** de démonstration de 2 minutes montrant les capacités du système
- **Rapport.** Il peut prendre la forme d'un pdf ou d'un site web sur GitHub Pages. Il expliquera le fonctionnement du système et permettant sa reproduction. Il comportera un schéma général et des perspectives d'amélioration. Bonus: avec le même matériel, qu'auriez-vous aimer faire comme projet ?
- Dossier du projet avec les **codes**

## Matériel

### Fourni

- Raspberry Pi 5, 8 Go de RAM ;
- caméra Module 3 ;
- carte microSD de 32 Go ;
- différents modèles de platines motorisées ;
- câbles et accessoires divers.

### À prévoir

Chaque binôme devra disposer au minimum :

- d'un PC portable ;
- d'un téléphone disposant d'une connexion à Internet et permettant le partage de connexion ;
- d'un lecteur de carte SD, si le PC n'en possède pas ;
- d'une clé USB.

Si vous en disposez, vous pouvez également apporter des **chargeurs USB-C, câbles USB-C, cartes SD ou batteries externes**. Même si certains de ces équipements ne sont finalement pas adaptés au système, ils pourront être utiles lors des essais et apporter davantage de flexibilité.

## Organisation de la connexion

La configuration recommandée consiste à travailler sur la **Raspberry Pi depuis le PC portable**, tout en fournissant à la Raspberry Pi un accès à Internet à l'aide du partage de connexion du téléphone.

L'utilisation du réseau **Eduroam** peut entraîner des difficultés de configuration. De même, une connexion directe par câble avec les PC des salles, associée à un partage de connexion, peut nécessiter des autorisations ou des configurations supplémentaires.

Afin de limiter les difficultés de connexion indépendantes du projet lui-même, l'utilisation d'un **PC portable et du partage de connexion d'un téléphone** est donc privilégiée.

## Architecture

<figure align="center">
  <img src="./images/sch.svg" width="500">
  <figcaption>Figure 1 : Schéma de principe.</figcaption>
</figure>

## Préliminaires

- Faire un schéma de principe.
- Flasher **Raspberry Pi OS Bookworm** (pas la dernière version !!!) sur une carte SD.
- Insérer la carte SD dans le Raspberry Pi et le démarrer.
- Suivre la procédure d'installation.
- Effectuer une mise à jour des logiciels. Suivre les options par défaut.
- Créer un environnement virtuel Python

**IMPORTANT :** Pour vous aider dans votre apprentissage de l'utilisation du terminal sur le Raspberry, vous trouverez sur ce dépôt un fichier texte résumant un certain nombre de points importants.

## Partie 1 : Gestion du flux vidéo avec caméra fixe
***Les parties 1 et 2 sont indépendantes.***

Dans ce projet, la gestion de l'image comporte deux aspects : le **streaming** et le **traitement numérique de l'image**. 

Pour la **partie streaming**, nous suggérons l'utilisation de *MediaMTX*. Plus de détails plus bas.

Pour les aspects traitement d'image, et notamment reconnaissance de gestes, nous suggérons *OpenCV*, *NumPy* et *MediaPipe*.


### Streaming avec *MediaMTX*

Config de base:

```yaml
paths:
  cam:
    source: rpiCamera
```

### MediaPipe

*TODO*

## Partie 2 : Gestion des servomoteurs
***Les parties 1 et 2 sont indépendantes.***

Comment faire ?

## Partie 3 : Fusion vers application finale

TODO

## Crédits

- René Farcy, Professeur à Université Paris-Saclay
- Charly Pecqueux--Guézénec, Enseignant à Polytech Paris-Saclay
