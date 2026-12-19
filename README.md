# StreamHub – Téléchargements

Ce dépôt contient **uniquement les fichiers compilés** de l'application StreamHub
(aucun code source, aucun secret). Il sert à deux choses :

1. vous permettre de **télécharger StreamHub** sans compte GitHub ;
2. permettre à l'application de **se mettre à jour toute seule**.

## Télécharger StreamHub

Ouvrez la page **[Dernière version](../../releases/latest)** et prenez le fichier
qui correspond à votre appareil :

| Appareil | Fichier à télécharger |
|---|---|
| Téléphone ou tablette Android | `StreamHub_Android_v….apk` |
| Box TV Android (X96mini, etc.) | `StreamHub_Android_v….apk` |
| PC Windows | `StreamHub_Windows_v….exe` |

## Première installation

### Android (téléphone ou box TV)

1. Téléchargez le fichier `.apk` puis ouvrez-le.
2. Android demande d'autoriser l'installation d'applications inconnues :
   acceptez **pour cette application seulement** (navigateur ou gestionnaire
   de fichiers). C'est à faire **une seule fois par appareil**.
3. Touchez **Installer**.

Ensuite, StreamHub propose lui-même les nouvelles versions : il suffit de
choisir **Mettre à jour**. Android demande alors d'autoriser StreamHub à
installer des mises à jour (une seule fois).

### Windows

1. Téléchargez le fichier `.exe` puis lancez-le.
2. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur
   **Informations complémentaires** puis **Exécuter quand même**
   (l'application n'est pas signée par un éditeur payant, c'est normal).
3. Conseil : choisissez **« Installer pour moi uniquement »**. Les mises à jour
   automatiques pourront alors s'installer sans demander de droits
   administrateur.

## Licence et code source

StreamHub est **basé sur [Moonfin](https://github.com/Moonfin-Client/Moonfin-Core)**,
un client Jellyfin libre, et est distribué sous licence
**GNU GPL version 3** (voir le fichier [LICENSE](LICENSE)).

Conformément à cette licence, le **code source correspondant** à chaque version
est joint à la version elle-même (fichier `StreamHub_source_v….zip` sur la page
de la version), ou peut être demandé à l'auteur.
