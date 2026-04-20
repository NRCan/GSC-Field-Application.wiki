# Version 3

## Installation - Android

Make sure to enable Chrome or Android files app the rights to install third party package, else the installation from the .apk file won't be launched.

## Debug/dev mode activation

About page > tap on app logo 10 times in order to enable developer mode. This should add a new option the settings for user to download a debug log file for troubleshooting.

## Samsung devices

Some Samsung phones experience the Ruler button not being fully visible. Correct the issue with this fix:
1. Open Settings.
2. Navigate to Display > Screen Zoom.
3. Set the slider to the lowest value possible.

****

## Installation - Android

Veuillez-vous assurer de donner les droits d'installer des applications tiers à Chrome ou l'application Fichiers d'Android afin de compléter l'installation correctement.

## Mode debug/développeur

Page À propos > appuyer sur le logo de l'application dix fois afin d'activer le mode développeur. Ce mode permet d'ajoute quelques fonctionalités, dont une option de sauvegarde d'une copie du journal de debug.

## Appareils Samsung 

Certains appareils Samsung n'affiche pas totalement l'icône de règle dans la page de carte. Voici comment corriger ce problème d'affichage:

1. Ouvrir les Configurations.
2. Repérer le menu d'Affichage > Repérer Zoom d'écran.
3. Ajuster la barre de zoom à sa plus petite valeure.

# Version 2

## Installation

### User reported a lack of "Run with Powershell" when right-clicking on the .ps1 file

#### Solution

1. Start a command prompt window by clicking on the Windows Start button and typing 'cmd'.

2. Inside the command prompt window, navigate to the folder containing the install file.

`cd C:\Users\<user name>\Downloads\GSCFieldApp_1.0.0.0_x64_Debug_Test\GSCFieldApp_1.0.0.0_x64_Debug_Test`

3. Install by calling PowerShell with some special arguments

`Powershell.exe -executionpolicy remotesigned -File "Install.ps1"`

[Back to the Wiki Page](https://github.com/NRCan/GSC-Field-Application/wiki)

-----------------------
## Installation

### Certain usager on rapporté l'option manquante "Run with Powershell" lors d'un clique de droit avec la souris sur le fichier .ps1.

#### Procédure

1. Démarrer une invite de commande en appuyant sur le bouton démarré de Windows et taper "cmd".

2. Une fois dans l'invite de commande, naviguer vers le dossier contenant le fichier d'installation (.ps1).

`cd C:\Users\<user name>\Downloads\GSCFieldApp_1.0.0.0_x64_Debug_Test\GSCFieldApp_1.0.0.0_x64_Debug_Test`

3. Toujours dans l'invite de commande, installer l'application à l'aide de PowerShell et de certains arguments spéciaux.

`Powershell.exe -executionpolicy remotesigned -File "Install.ps1" `

[Retour à la page Wiki](https://github.com/NRCan/GSC-Field-Application/wiki)

### Python default installation x86 vs x64

For some new desktops or laptops that comes already comes with ArcGIS 10.6, the default python version is the 64 bits version. This breaks the spatialite extension dll that the scripts use to get some features and spatial queries. The current dll stored in extended libraries is made for a 32 bits system, from the time when everyone was working with ArcGIs 10.2.

#### SOLUTION:

This bug can be easily fixed by installing this version of Python: https://www.python.org/ftp/python/2.7.14/python-2.7.14.msi

Make sure to select an install path other than the arcgis64x10.6 folder which the installer defaults and make sure to check the option to add python to Path exe.

[Back to the Wiki Page](https://github.com/NRCan/GSC-Field-Application/wiki)

-----------------------
### Installation par défaut de Python x86 vs x64

Pour certains nouveaux ordinateurs de bureau ou portables qui sont déjà livrés avec ArcGIS 10.6, la version par défaut de Python est la version 64 bits. Cela casse la dll d'extension spatialite que les scripts utilisent pour obtenir certaines fonctionnalités et requêtes spatiales. La dll actuelle stockée dans les bibliothèques étendues est faite pour un système 32 bits, de l'époque où tout le monde travaillait avec ArcGIs 10.2.

#### SOLUTION :

Ce bogue peut être facilement corrigé en installant cette version de Python : https://www.python.org/ftp/python/2.7.14/python-2.7.14.msi.

Assurez-vous de sélectionner un chemin d'installation autre que le dossier arcgis64x10.6 que l'installateur propose par défaut et assurez-vous de cocher l'option pour ajouter python à Path exe.

[Retour à la page Wiki](https://github.com/NRCan/GSC-Field-Application/wiki)

## Google data not being added to TPK files in ArcGIS Pro

### User reported that Google map data is not being added to the Table of Contents in ArcGIS Pro or the TPK files

#### Solution

This feature requires an ESRI organizational account. Please get in touch with Bruno Avard to get an ESRI organizational account.

## Les données Google ne sont pas ajoutées aux fichiers TPK dans ArcGIS Pro

### L'utilisateur a signalé que les données cartographiques de Google ne sont pas ajoutées à la table des matières dans ArcGIS Pro ou dans les fichiers TPK.

#### Solution

Cette fonctionnalité nécessite un compte organisationnel ESRI. Veuillez contacter Bruno Avard pour obtenir un compte organisationnel ESRI.

[Back to the Wiki Page](https://github.com/NRCan/GSC-Field-Application/wiki)

-----------------------