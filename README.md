# SAKO

SAKO est un assistant vocal pour les personnes aveugles et malvoyantes. On lui parle, il répond à voix haute : appeler un proche, envoyer un message, connaître l'heure ou la batterie, allumer la lampe, faire un calcul, se faire lire un texte… même sans Internet.

Conçu par l'équipe de SLEBS.

## Télécharger

**Lien direct, toujours la dernière version :**
https://github.com/sackosamuel6-spec/SAKO/releases/latest/download/SAKO.apk

Toutes les versions : https://github.com/sackosamuel6-spec/SAKO/releases

SAKO existe en deux versions.

**SAKO** (`SAKO.apk`) s'installe sur tous les téléphones, sans manipulation. Il fait presque tout : appels, messages, heure, alarmes, calculs, lecture, caméra, musique…

**SAKO complet** (`SAKO-complet.apk`) fait en plus trois choses :
- lire l'écran et appuyer sur les boutons à la place de la personne (par exemple pour envoyer un WhatsApp) ;
- annoncer l'argent mobile reçu et les appels manqués ;
- lire les SMS reçus.

Pour ces trois accès, Android bloque son installation quand elle ne vient pas du Play Store. Pour l'installer, il faut couper un instant la protection Play Protect (voir plus bas).

| Fichier | Pour qui |
|---|---|
| `SAKO.apk` | Tous les téléphones Android |
| `SAKO-32bits.apk` | Fichier plus léger, téléphones 32 bits (TECNO, itel…) |
| `SAKO-64bits.apk` | Fichier plus léger, téléphones 64 bits |
| `SAKO-x86_64.apk` | Émulateurs et appareils x86 |
| `SAKO-complet.apk` | SAKO complet, tous les téléphones |
| `SAKO-complet-32bits.apk` | SAKO complet, téléphones 32 bits |
| `SAKO-complet-64bits.apk` | SAKO complet, téléphones 64 bits |

Depuis la version 2.4.1, tous ces fichiers s'installent les uns par-dessus les autres : on peut passer de l'un à l'autre sans désinstaller SAKO.

## Installer SAKO

1. Télécharger `SAKO.apk` sur le téléphone.
2. Ouvrir le fichier. Si Android le demande, autoriser l'installation depuis cette source.
3. Ouvrir SAKO et suivre ce qu'il dit à voix haute.

SAKO fonctionne sur Android 13 ou plus récent.

## Installer SAKO complet

Une personne qui voit doit faire ces étapes :

1. Ouvrir le Play Store, toucher la photo du compte en haut à droite, puis « Play Protect ».
2. Toucher la roue des réglages en haut à droite, puis couper « Analyser les applis avec Play Protect ».
3. Télécharger et ouvrir `SAKO-complet.apk`, puis l'installer.
4. Revenir dans Play Protect et rallumer l'analyse.
5. Ouvrir SAKO : il demande lui-même les accès en plus (accessibilité, notifications, SMS).

Si Android affiche « paramètre restreint » au moment d'activer l'accessibilité : Paramètres, Applications, SAKO, menu ⋮ en haut à droite, « Autoriser les paramètres restreints ».
