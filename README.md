<p align="center">
  <img src="https://i.ibb.co/N6YFyMPx/Background-Scene-Principale.webp" alt="Background Scene Principale" width="900">
</p>

# Pavillon Noir 2ᵉ édition - Module pour Foundry VTT
Module Foundry VTT pour le jeu de rôle Pavillon Noir 2ᵉ édition

Ahoy Pirates, Flibustiers et Frères de la Côte ! 

Voici les étapes à réaliser pour installer le module Pavillon Noir 2ᵉ édition sur Foundry VTT : 
-----------------------------------------------------
SOMMAIRE
-----------------------------------------------------

- [Introduction et pré-requis](#introduction)
- [Installation](#etapes-installation-module-sur-foundry)
- [Mise en place du module](#mise-en-place-du-module-dans-votre-monde)
- [Créer une fiche personnage / PNJ / Navire](#creer-une-fiche-personnage--pnj--navire)
- [Les armes](#items-armes)
- [Modifier l'initiative](#modifier-linitiative-dans-csb)
- [Screenshots du module](#screenshots)
- [Infos diverses MJ](#infos-diverses-mj)
- [Conclusion et remerciements](#conclusion-et-remerciements)


-----------------------------------------------------
INTRODUCTION
-----------------------------------------------------
`Module créé sous : Foundry VTT 14.369 / Custom System Builder 6.1.2 `

**Système pré-requis pour l'installation du module PN 2ed :**

| Nom du Système | Description | Lien |
| --- | --- | --- |
| **Custom System Builder** | Système Obligatoire pour le fonctionnement | [Lien direct](https://foundryvtt.com/packages/custom-system-builder) |

**Modules :**

| Nom du module | Description | Lien |
| --- | --- | --- |
| **Dice So Nice!** | Obligatoire pour le visuel des dés | [Lien direct](https://foundryvtt.com/packages/dice-so-nice) |

**Conseillés :** 

- **Smart Target** (https://foundryvtt.com/packages/smarttarget)<br>*Vous permettra d'avoir un ciblage permanent sur un token et facilité la gestion des combats, lancés de dés contre une cible, etc..*

- **Card Hands List** (https://foundryvtt.com/packages/card-hands-list)<br>*Pour ceux utilisant les cartes d'escrime, un module intéressant pour leur gestion, joueur par joueur*

- **UI Scaler** (https://foundryvtt.com/packages/uiscaler)<br>*Redimensionner la taille des fiches de personnage, UI pour s'adapter à la résolution de votre écran*


-----------------------------------------------------
ETAPES INSTALLATION MODULE SUR FOUNDRY
-----------------------------------------------------
1) Installez le système pré-requis CSB et le module Dice So Nice (et les optionnels si vous le désirez)

2) Installez le module "pavillon-noir-2ed" sur Foundry VTT via le lien direct *(Addon-On Modules > coller le lien ci-dessous dans Manifest URL > Install)* :<br> https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/releases/latest/download/module.json

3) Installez la police d'écriture AquilineTwo, qui se trouve ici : pavillon-noir-2ed\PavillonNoir\font

4) Créez un monde sous le système "Custom System Builder"

5) Activez le module "pavillon-noir-2ed" dans votre monde.

<a href="https://ibb.co/b5jsB9Wz"><img src="https://i.ibb.co/9HmbT58s/Screenshot-17.png" alt="Screenshot-17" border="0"></a>

-----------------------------------------------------
MISE EN PLACE DU MODULE DANS VOTRE MONDE
-----------------------------------------------------

1) Vous devriez avoir lors du premier lancement de votre monde, un message chat qui vous invite à installer les compendiums pour le module. Cliquez, c'est installé.

<p align="center">
  <img src="https://media.discordapp.net/attachments/1580955903694340126/1581642182807527545/image.png?ex=6b1fda91&is=6b1e8911&hm=ad39f1efb1305728e27a4d466496bd37f43c91aa17170586734af3dc9fd8c889&format=webp&quality=lossless" alt="Image" width="250">
</p>


-----------------------------------------------------
CREER UNE FICHE PERSONNAGE / PNJ / NAVIRE
-----------------------------------------------------
1) Depuis l'onglet Actors/Acteur, créez un Acteur, puis sélectionnez le type d'acteur (Fiche Joueur/Fiche Navire/Fiche PNJ) à créer, et rafraîchissez la fiche.

- La taille des images pour les avatars sur la fiche Personnage/PNJ : **140x140px**
- La taille des images pour les avatars sur la fiche Navire : **250x140px**

<p align="center">
  <a href="https://ibb.co/BHCDR1D2">
    <img src="https://i.ibb.co/HLHvQJvT/Screenshot-23.png" border="0" width="250">
  </a>
</p>

<p align="center">
  <a href="https://ibb.co/bRCBsSRr">
    <img src="https://i.ibb.co/bRCBsSRr/Screenshot-11.png" border="0" width="250">
  </a>
</p>

PS 1 : Une fois la/les fiches créées, je vous conseille d'actualiser avec F5, pour que tout se mette bien en place. (ex : la bonne limitation de la taille de la fenêtre de la fiche perso)

PS : Si en cliquant sur une des compétences, vous avez "la compétence XXX n'existe pas", passez une des compétences au score de 0, et cela débloquera tous les lancers de compétences. Ceci n'arrive qu'en cas de fiche vierge

-----------------------------------------------------
ITEMS ARMES
-----------------------------------------------------
Si vous souhaitez doter un de vos personnages d'une arme, vous pouvez la glisser-déposer depuis l'onglet Items vers la fiche de personnage dans l'onglet combat.

<p align="center">
  <a href="https://ibb.co/qYrv3K3M">
    <img src="https://i.ibb.co/QvK43L3F/Screenshot-25.png" border="0" width="700">
  </a>
</p>


-----------------------------------------------------
MODIFIER L'INITIATIVE DANS CSB
-----------------------------------------------------
### Initiative dans Custom System Builder (CSB)

De base, l’initiative de chaque personnage est **déterminée** par un lancer de **D20** sur CSB.

#### Comment modifier la formule

Vous pouvez modifier la valeur d’initiative en allant dans :  
**Game Settings** → **Configure Settings** → **Custom System Builder** → **Initiative Formula**

#### Règles officielles de Pavillon Noir 2ᵉ édition

Les règles de **PN 2ᵉ édition** indiquent que l’initiative est égale à la valeur d’**adaptabilité** du personnage.

Si vous voulez jouer avec ces règles, remplacez la formule dans **Initiative Formula** par :

```text
score_adaptabilite
```

#### Ma recommandation personnelle

Personnellement, pour avoir des combats et des initiatives qui changent vraiment d’un combat à l’autre (et qu’un personnage ne soit pas toujours le même à engager le combat, etc.), j’ajoute de la RNG avec la formule suivante :

```text
score_adaptabilite + [1d20]
```

L’initiative est donc calculée selon le score d’adaptabilité du personnage + 1D20.
Cela permet d’avoir un ordre d’action toujours différent, rend les combats plus incertains et force les joueurs à appréhender chaque rencontre différemment.

-----------------------------------------------------
SCREENSHOTS
-----------------------------------------------------

<div align="center">

### Fiche Joueur

| | | | | | |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <a href="./docs/screenshots/Screenshot_1.webp" target="_blank"><img src="./docs/screenshots/Screenshot_1.webp" width="130"/></a> | <a href="./docs/screenshots/Screenshot_2.webp" target="_blank"><img src="./docs/screenshots/Screenshot_2.webp" width="130"/></a> | <a href="./docs/screenshots/Screenshot_3.webp" target="_blank"><img src="./docs/screenshots/Screenshot_3.webp" width="130"/></a> | <a href="./docs/screenshots/Screenshot_4.webp" target="_blank"><img src="./docs/screenshots/Screenshot_4.webp" width="130"/></a> | <a href="./docs/screenshots/Screenshot_5.webp" target="_blank"><img src="./docs/screenshots/Screenshot_5.webp" width="130"/></a> | <a href="./docs/screenshots/Screenshot_6.webp" target="_blank"><img src="./docs/screenshots/Screenshot_6.webp" width="130"/></a> |

### Fiche Navire

| | | |
|:---:|:---:|:---:|
| <a href="./docs/screenshots/Screenshot_7.webp" target="_blank"><img src="./docs/screenshots/Screenshot_7.webp" width="200"/></a> | <a href="./docs/screenshots/Screenshot_8.webp" target="_blank"><img src="./docs/screenshots/Screenshot_8.webp" width="200"/></a> | <a href="./docs/screenshots/Screenshot_9.webp" target="_blank"><img src="./docs/screenshots/Screenshot_9.webp" width="200"/></a> |

### Quelques Items

| | | |
|:---:|:---:|:---:|
| <a href="./docs/screenshots/Screenshot_10.webp" target="_blank"><img src="./docs/screenshots/Screenshot_10.webp" width="200"/></a> | <a href="./docs/screenshots/Screenshot_11.webp" target="_blank"><img src="./docs/screenshots/Screenshot_11.webp" width="200"/></a> | <a href="./docs/screenshots/Screenshot_12.webp" target="_blank"><img src="./docs/screenshots/Screenshot_12.webp" width="200"/></a> |

### Exemple Résultats des lancers dans le chat

| | | |
|:---:|:---:|:---:|
| <a href="./docs/screenshots/Screenshot_13.webp" target="_blank"><img src="./docs/screenshots/Screenshot_13.webp" width="200"/></a> | <a href="./docs/screenshots/Screenshot_14.webp" target="_blank"><img src="./docs/screenshots/Screenshot_14.webp" width="200"/></a> | <a href="./docs/screenshots/Screenshot_15.webp" target="_blank"><img src="./docs/screenshots/Screenshot_15.webp" width="200"/></a> |

</div>


-----------------------------------------------------
INFOS DIVERSES MJ
-----------------------------------------------------
Maître de jeu, vous avez des macros spécifiques disponibles pour vous aider dans vos parties, les macros se trouvent dans Macros/ PN-Macros Aide MJ : 

- **Ajout XP Compétences Auto :** Permet en un seul clic d'attribuer les points d'expérience de compétences en fin de partie et de décocher automatiquement les cases des compétences qui ont vu leur expérience active.
- **Butin Abordage :** Vous permet de déterminer selon le type de navire et son remplissage théorique, différents butins qui se trouveraient dans ses cales. 
- **Combats de Groupe :** Vous permet de faire différents tests inhérents à un groupe type de PNJ ou personnalisé, que vos joueurs peuvent rencontrer (cf Tableau AFAS p133.)
- **Générateur Nom PNJ :** Vous donnera un nom et prénom de PNJ aléatoire dans le chat (uniquement visible par les MJ)
- **Grenade :** Crée un cercle de zone d'effet des grenades, déplaçable sur votre scène. Utile pour déterminer quels PNJ/PJ sont touchés dans la zone d'impact.


Depuis la fenêtre des macros (à gauche de la barre de raccourci) vous pouvez glisser-déposer la macro vers votre barre de raccourci pour l'utiliser.



-----------------------------------------------------
CONCLUSION ET REMERCIEMENTS
-----------------------------------------------------
Je souhaite remercier : 

- **Renaud Maroy**, créateur du JDR *Pavillon Noir*, qui nous a honorés d'un travail dantesque et documenté aux limites de l’encyclopédie sur la Marine et le monde de la piraterie. 
- **Black Book Éditions (BBE)** pour l'édition de ce jeu et le travail fabuleux réalisé sur les différents ouvrages *(si vous avez une édition complète physique pour moi, je suis preneur :D)*.
- **LinkedFluuuush** pour la création de son module *Custom System Builder (CSB)*, sans qui le portage de multiples JDR n'existerait pas.
- **Le Discord FR de Foundry VTT** (spécialement le salon CSB), et tous ceux qui partagent leur expertise pour aider les débutants à se lancer dans la création.
- **Le Discord FR de Pavillon Noir** pour leurs conseils et leur soutien.
- **Amatheus / Mickaël**, pour ses idées, son aide, son soutien et son apport graphique sur le projet — [découvrir son studio](https://amatheus.fr/).
- **Lucky / SoLeKalt**, pour ses conseils, son amour du JDR et sa façon singulière de toujours vouloir me pousser à « le faire », même si ça prend une semaine de plus de taf.
- **Les autres copains et copines** *(qui se reconnaîtront)*, qui supportent ma passion pour la piraterie et mes *« Hey, mais tu savais pourquoi certains pirates portent le cache-œil ?! Alors écoute bien... »* à trois heures du matin.
- **Ludovic de Ludic-RPG**, pour son travail sur [Le Comptoir de Pavillon Noir](https://pavillon-noir.ludicrpg.com/) et son autorisation d'utiliser des éléments pour le module ! Vous pouvez retrouver son blog, des aides de jeu (*C.O.P.S.* ❤️, *Alien*...) et d'autres créations sur [Ludic-RPG](https://ludicrpg.com/) <a href="https://ludicrpg.com/" target="_blank"><img src="https://ludicrpg.com/assets/ludic-rpg-logo-header.webp" width="22" alt="Logo Ludic RPG"/></a>.

Et merci à **vous**, d'avoir été jusqu'ici et de faire rêver d'autres personnes dans vos parties, autour de cet univers fantastique qu'est le JDR, la piraterie et la camaraderie.


`Macros du module généré via vibe-coding avec Claude IA`

Si vous voulez m'offrir un café, supporter mon taf bénévole sur le module, c'est par ici que ça se passe ;) Merci à tous ! https://ko-fi.com/scapin
