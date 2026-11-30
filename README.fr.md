# LitLink — Câble audio virtuel pour Mac : volume, EQ et routage pour chaque app

LitLink est un pilote audio virtuel gratuit et un mixeur de volume par app pour macOS. Il envoie le son de votre Mac et votre micro vers n'importe quelle app : Discord, OBS, Zoom, QuickTime ou votre DAW. Un seul interrupteur suffit, sans Configuration audio et MIDI. Pro ajoute un égaliseur jusqu'à 31 bandes, le routage par app et la lecture sur tous vos appareils à la fois.

**[Télécharger LitLink gratuitement](https://github.com/linguaholic/litlink-app/releases/latest)** · [Site en français](https://litpads.app/fr/litlink) · [Acheter LitLink Pro](https://litpads.app/fr/litlink/acheter) · [English README](README.md)

macOS 14 ou plus récent · Apple Silicon et Intel · environ 10,2 Mo · notarisé par Apple

> L'app elle-même est actuellement en anglais. Les noms des boutons sont donc donnés ici tels qu'ils apparaissent dans LitLink.

## Qu'est-ce que LitLink ?

LitLink ajoute à votre Mac un périphérique audio virtuel, **LitLink Audio Bridge**. N'importe quelle app peut le choisir comme entrée et reçoit ainsi le son de votre Mac, votre micro, ou les deux. Contrairement à BlackHole et aux autres câbles audio virtuels, il n'y a rien à assembler dans Configuration audio et MIDI : LitLink configure tout avec un seul interrupteur. Et il apporte le mixeur de volume que macOS n'a jamais eu.

## LitLink Free (gratuit, sans compte, sans limite de temps)

- **Volume par app :** un curseur et un bouton muet pour chaque app, dans l'app et dans la barre des menus.
- **System Audio Passthrough :** envoie tout le son du Mac dans LitLink Audio Bridge pendant que vous continuez à l'entendre.
- **Mic Passthrough :** ajoute votre micro (USB, intégré, interface audio ou casque Bluetooth comme les AirPods).
- **Enregistrement :** le son du système, le micro ou les deux dans un fichier WAV.
- **Barre des menus, guide de configuration et réglages** conservés après un redémarrage.

## LitLink Pro (29 $ US une fois ou 3,99 $ US par mois, essai gratuit de 7 jours)

- **Égaliseur :** 3, 10 ou 31 bandes ou paramétrique, 35 préréglages, pour une app, une piste ou tout ce que vous entendez, avec un limiteur.
- **Volume jusqu'à 400 %** pour les apps trop faibles.
- **Routage par app :** chaque app vers l'une des 8 pistes LitLink ou directement vers une autre sortie.
- **Plusieurs sorties à la fois :** haut-parleurs, casque et télé jouent ensemble, en synchro.
- **Mix Mode et Hear yourself :** un mix pour le stream, l'enregistrement et l'appel, et vous vous entendez avec très peu de retard.
- **Enregistrement multipiste et éditeur,** un deuxième micro ou instrument, des effets Audio Unit et vos propres noms de pistes pour OBS, Discord et votre DAW.

Une licence est valable sur 2 Mac au maximum.

## Démarrer en 5 étapes

1. Téléchargez l'[installeur LitLink](https://github.com/linguaholic/litlink-app/releases/latest) et ouvrez-le.
2. Lancez LitLink depuis le dossier Applications.
3. Activez **System Audio Passthrough**.
4. Dans Discord, OBS, Zoom ou une autre app, choisissez **LitLink Audio Bridge** comme entrée.
5. Si vous le souhaitez, activez **Mic Passthrough** pour que votre voix soit transmise aussi.

## Problèmes audio courants sur Mac, résolus

### Comment envoyer le son de mon Mac et mon micro dans Discord en même temps ?

Activez System Audio Passthrough et Mic Passthrough dans LitLink et choisissez LitLink Audio Bridge comme périphérique d'entrée dans Discord. Les deux sont gratuits et se passent de Configuration audio et MIDI. Pendant un appel, vos interlocuteurs s'entendraient eux-mêmes : laissez System Audio Passthrough désactivé et envoyez seulement les apps voulues avec Per-App Routing (Pro, 29 $ US une fois).

### BlackHole est trop compliqué. Existe-t-il une alternative gratuite plus simple sur Mac qui ajoute mon micro ?

LitLink est une alternative gratuite à BlackHole qui crée le périphérique à sortie multiple avec un interrupteur et ajoute votre micro avec un autre. Vous n'ouvrez jamais Configuration audio et MIDI. BlackHole convient mieux si vous voulez de l'open source, 16 ou 64 canaux, ou si votre Mac tourne sous un macOS antérieur à 14.

### Comment diffuser une soundboard dans Zoom sur Mac avec ma voix ?

Dans LitLink, activez Mic Passthrough (gratuit) pour votre voix, envoyez la soundboard avec Per-App Routing (Pro, essai de 7 jours sans carte) et choisissez LitLink Audio Bridge comme micro dans Zoom. Tout le monde entend les deux, et personne ne s'entend soi-même.

### Comment enregistrer chaque app sur sa propre piste sur Mac ?

LitLink Pro (29 $ US une fois) envoie les apps sur 8 pistes séparées au maximum et enregistre chaque piste dans son propre fichier en une seule prise, avec votre micro et le mix complet. Enregistrer le son de votre Mac et votre micro dans un fichier WAV est gratuit. LitLink n'a pas de minuterie ; pour des enregistrements programmés, Audio Hijack (69 $ US) convient mieux.

### Quelle app Mac réunit un câble audio virtuel et un mixeur de volume par app ?

LitLink a les deux dans sa version gratuite : volume et mode muet pour chaque app (macOS 14.2 ou version ultérieure), et un câble audio virtuel qu'OBS, Discord, Zoom et les logiciels de musique choisissent comme entrée. Pro ajoute un égaliseur, une sortie par app et 8 pistes.

### Existe-t-il un Voicemeeter pour Mac ?

Voicemeeter ne tourne que sous Windows. Sur Mac, LitLink réunit gratuitement votre micro et le son du Mac en une seule entrée pour Discord, OBS et Zoom. Mix Mode, dans Pro, a des niveaux séparés pour ce que vous diffusez et ce que vous entendez. Loopback (99 $ US) convient mieux si vous voulez créer vos propres périphériques virtuels.

### Comment envoyer Spotify dans mon casque et tout le reste dans les enceintes ?

Dans Per-App Routing de LitLink Pro, choisissez votre casque comme sortie pour Spotify ; les autres apps restent sur les enceintes. Il faut macOS 14.2 ou version ultérieure. Les sorties AirPlay ne sont pas possibles pour des apps seules ; SoundSource (49 $ US) le permet.

### Comment monter le volume d'une app au-dessus de 100 % sur Mac ?

LitLink Pro pousse une app jusqu'à 400 % et l'ensemble jusqu'à 200 %, et un limiteur s'active alors tout seul. Les appels FaceTime vont jusqu'à 200 % dans la version gratuite.

## Questions fréquentes

**Existe-t-il un mixeur de volume pour Mac comme sous Windows ?**  
macOS n'a qu'un seul volume pour tout. LitLink ajoute gratuitement un mixeur : chaque app qui joue du son a son propre curseur et son bouton muet.

**LitLink est-il une alternative à SoundSource ?**  
Oui. Le volume par app et le mode muet sont gratuits dans LitLink. Pro (29 $ US une fois) ajoute l'EQ, le volume jusqu'à 400 %, les effets Audio Unit et une sortie distincte pour chaque app. SoundSource coûte 49 $ US. L'EQ de LitLink fonctionne au casque comme sur les haut-parleurs. Choisissez SoundSource si vous voulez des profils de correction tout prêts pour votre modèle de casque précis (Headphone EQ), ou Magic Boost.

**LitLink est-il une alternative à BlackHole ou Loopback ?**  
Oui, pour envoyer le son de votre Mac et votre micro vers d'autres apps (gratuit), et des apps séparées vers leurs propres pistes ou sorties (Pro). Choisissez Loopback (99 $ US) s'il vous faut des périphériques jusqu'à 64 canaux, et BlackHole si vous voulez un simple pilote open source sans app. En savoir plus : [câble audio virtuel pour Mac](https://litpads.app/fr/litlink/cable-audio-virtuel-mac).

**LitLink a-t-il un égaliseur pour Mac ?**  
Oui, dans Pro : 3, 10 ou 31 bandes ou paramétrique, avec 35 préréglages. La version gratuite n'en contient pas, mais vous pouvez l'essayer 7 jours sans carte. En savoir plus : [égaliseur pour Mac](https://litpads.app/fr/litlink/egaliseur-mac).

**Comment enregistrer le son interne du Mac ?**  
Activez System Audio Passthrough et cliquez sur Record : tout ce que joue votre Mac est enregistré dans un fichier WAV, gratuitement et sans limite de temps.

**LitLink est-il sûr ?**  
LitLink est signé avec un certificat Developer ID et notarisé par Apple. Le pilote fonctionne comme un plug-in Core Audio dans le service audio de macOS, pas comme une extension du noyau.

**Comment désinstaller LitLink ?**  
Dans LitLink, cliquez sur **Uninstall Driver** en bas de la barre latérale, puis supprimez LitLink du dossier Applications.

## Support

Sur le nouveau [Discord de LitLink](https://discord.gg/8dSZhchKXA), en anglais ou en allemand. En français : [support@litpads.app](mailto:support@litpads.app)
