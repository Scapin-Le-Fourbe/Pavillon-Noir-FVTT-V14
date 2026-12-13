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
- <a href="https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/blob/main/README.md#introduction">Introduction et pré-requis</a>
- <a href="https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/blob/main/README.md#etapes-installation-module-sur-foundry">Installation</a>
- <a href="https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/blob/main/README.md#mise-en-place-du-module-dans-votre-monde">Mise en place du module</a>
- <a href="https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/blob/main/README.md#creer-une-fiche-personnage--pnj--navire">Créer une fiche personnage</a>
- <a href="https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/blob/main/README.md#items-armes">Les armes</a>
- <a href="https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/blob/main/README.md#modifier-linitiative-dans-csb">Modifier l'initiative</a>
- <a href="https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/blob/main/README.md#screenshots">Screenshots du module</a>
- <a href="https://github.com/Scapin-Le-Fourbe/Pavillon-Noir-FVTT-V14/blob/main/README.md#conclusion-et-remerciements">Conclusion et remerciements</a>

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
| <a href="https://media.discordapp.net/attachments/1580955903694340126/1581749274415472870/Screenshot_1.png?ex=6b203e4e&is=6b1eecce&hm=8c47f2e1a1d22feed70c066872152ee4ccd5a9822fe49734e3dec32090236f93&format=webp&quality=lossless&width=1024&height=616" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581749274415472870/Screenshot_1.png?ex=6b203e4e&is=6b1eecce&hm=8c47f2e1a1d22feed70c066872152ee4ccd5a9822fe49734e3dec32090236f93&format=webp&quality=lossless&width=1024&height=616" width="130"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581749275266646086/Screenshot_2.png?ex=6b203e4e&is=6b1eecce&hm=0c8ebf95fd7591d6e8f6ec85c10331fca558f9fd91f12dc30d23a349d61266de&format=webp&quality=lossless&width=1024&height=616" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581749275266646086/Screenshot_2.png?ex=6b203e4e&is=6b1eecce&hm=0c8ebf95fd7591d6e8f6ec85c10331fca558f9fd91f12dc30d23a349d61266de&format=webp&quality=lossless&width=1024&height=616" width="130"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581749277313605662/Screenshot_3.png?ex=6b203e4f&is=6b1eeccf&hm=1f2e271c5fa1eb6b6b0a54451ddb6f827087930d8a70b8d6597052ba798ac944&format=webp&quality=lossless&width=1024&height=618" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581749277313605662/Screenshot_3.png?ex=6b203e4f&is=6b1eeccf&hm=1f2e271c5fa1eb6b6b0a54451ddb6f827087930d8a70b8d6597052ba798ac944&format=webp&quality=lossless&width=1024&height=618" width="130"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581749277854535770/Screenshot_4.png?ex=6b203e4f&is=6b1eeccf&hm=680b62c7b84435b4d171c9a37eb269756a75b74a08400a9ff9fe71cc2d52a2ad&format=webp&quality=lossless&width=1024&height=613" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581749277854535770/Screenshot_4.png?ex=6b203e4f&is=6b1eeccf&hm=680b62c7b84435b4d171c9a37eb269756a75b74a08400a9ff9fe71cc2d52a2ad&format=webp&quality=lossless&width=1024&height=613" width="130"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581749278349721742/Screenshot_5.png?ex=6b203e4f&is=6b1eeccf&hm=64f988b27e058a1d419e12d5b863eb32c9e5f5f911ee173c306dcd8ab9553cb2&format=webp&quality=lossless&width=1024&height=614" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581749278349721742/Screenshot_5.png?ex=6b203e4f&is=6b1eeccf&hm=64f988b27e058a1d419e12d5b863eb32c9e5f5f911ee173c306dcd8ab9553cb2&format=webp&quality=lossless&width=1024&height=614" width="130"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581749278857236480/Screenshot_6.png?ex=6b203e4f&is=6b1eeccf&hm=eedd41eecf69e28a3d66f20874db720bd8996b137b2fc961168352de8b26bd9f&format=webp&quality=lossless&width=1024&height=613" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581749278857236480/Screenshot_6.png?ex=6b203e4f&is=6b1eeccf&hm=eedd41eecf69e28a3d66f20874db720bd8996b137b2fc961168352de8b26bd9f&format=webp&quality=lossless&width=1024&height=613" width="130"/></a> |

### Fiche Navire

| | | |
|:---:|:---:|:---:|
| <a href="https://media.discordapp.net/attachments/1580955903694340126/1581750753767194827/Screenshot_7.png?ex=6b203faf&is=6b1eee2f&hm=b06202592a8267937ddaeb5b3eb40dc76229d2e9568bff72e83e730dbfe8470f&format=webp&quality=lossless&width=1024&height=612" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581750753767194827/Screenshot_7.png?ex=6b203faf&is=6b1eee2f&hm=b06202592a8267937ddaeb5b3eb40dc76229d2e9568bff72e83e730dbfe8470f&format=webp&quality=lossless&width=1024&height=612" width="200"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581750754467909843/Screenshot_8.png?ex=6b203faf&is=6b1eee2f&hm=01328d76e5de130c2d1955776e335c49295f94e14c5a56e72ce93bbcbaa15d30&format=webp&quality=lossless&width=1024&height=614" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581750754467909843/Screenshot_8.png?ex=6b203faf&is=6b1eee2f&hm=01328d76e5de130c2d1955776e335c49295f94e14c5a56e72ce93bbcbaa15d30&format=webp&quality=lossless&width=1024&height=614" width="200"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581750755176488970/Screenshot_9.png?ex=6b203faf&is=6b1eee2f&hm=b7844dfca6ad09eb432128dc8258bb8a23bc0898fd5bdacd0c81331538098deb&format=webp&quality=lossless&width=1024&height=614" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581750755176488970/Screenshot_9.png?ex=6b203faf&is=6b1eee2f&hm=b7844dfca6ad09eb432128dc8258bb8a23bc0898fd5bdacd0c81331538098deb&format=webp&quality=lossless&width=1024&height=614" width="200"/></a> |

### Quelques Items

| | | |
|:---:|:---:|:---:|
| <a href="https://media.discordapp.net/attachments/1580955903694340126/1581751083452338206/Screenshot_10.png?ex=6b203ffd&is=6b1eee7d&hm=34c7c899e3292791cc8e0d30548ca14db22246f3f20055ec5594d2392e516d1a&format=webp&quality=lossless" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581751083452338206/Screenshot_10.png?ex=6b203ffd&is=6b1eee7d&hm=34c7c899e3292791cc8e0d30548ca14db22246f3f20055ec5594d2392e516d1a&format=webp&quality=lossless" width="200"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581751083804532907/Screenshot_11.png?ex=6b203ffd&is=6b1eee7d&hm=94ca3e880b6658d41d36a2221fd8cf3a09c44d18bc602a5758f66fdb73fbbef4&format=webp&quality=lossless" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581751083804532907/Screenshot_11.png?ex=6b203ffd&is=6b1eee7d&hm=94ca3e880b6658d41d36a2221fd8cf3a09c44d18bc602a5758f66fdb73fbbef4&format=webp&quality=lossless" width="200"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581751084257386706/Screenshot_12.png?ex=6b203ffe&is=6b1eee7e&hm=9a04e88193d912cbfc078e5e12eac50328f5df9ae18204860800644bb6f8e3eb&format=webp&quality=lossless" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581751084257386706/Screenshot_12.png?ex=6b203ffe&is=6b1eee7e&hm=9a04e88193d912cbfc078e5e12eac50328f5df9ae18204860800644bb6f8e3eb&format=webp&quality=lossless" width="200"/></a> |

### Exemple Résultats des lancers dans le chat

| | | |
|:---:|:---:|:---:|
| <a href="https://media.discordapp.net/attachments/1580955903694340126/1581751564899459172/Screenshot_13.png?ex=6b204070&is=6b1eeef0&hm=064155c81c0be04b86f53b505d31f0876e3e78e9364a6b0f3b0e83efd3f45df7&format=webp&quality=lossless&width=398&height=640" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581751564899459172/Screenshot_13.png?ex=6b204070&is=6b1eeef0&hm=064155c81c0be04b86f53b505d31f0876e3e78e9364a6b0f3b0e83efd3f45df7&format=webp&quality=lossless&width=398&height=640" width="200"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581751565486792824/Screenshot_14.png?ex=6b204070&is=6b1eeef0&hm=59fa3d2236bced2e1ce4874a174e57100f0a43eafb0c1c371b661a850695085f&format=webp&quality=lossless" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581751565486792824/Screenshot_14.png?ex=6b204070&is=6b1eeef0&hm=59fa3d2236bced2e1ce4874a174e57100f0a43eafb0c1c371b661a850695085f&format=webp&quality=lossless" width="200"/></a> | <a href="https://media.discordapp.net/attachments/1580955903694340126/1581751566086570135/Screenshot_15.png?ex=6b204070&is=6b1eeef0&hm=01deee47282929575695a3d4eacbcca58c7284a8bcd01057ee39514388b51eac&format=webp&quality=lossless&width=333&height=640" target="_blank"><img src="https://media.discordapp.net/attachments/1580955903694340126/1581751566086570135/Screenshot_15.png?ex=6b204070&is=6b1eeef0&hm=01deee47282929575695a3d4eacbcca58c7284a8bcd01057ee39514388b51eac&format=webp&quality=lossless&width=333&height=640" width="200"/></a> |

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

- Renaud Maroy, créateur du JDR Pavillon Noir, qui nous a honorés d'un travail dantesque et documenté aux limites de l’encyclopédie sur la Marine et le monde de la piraterie. 
- Black Book Editions (BBE) pour l'édition de ce jeu et le travail fabuleux qui a été fait sur les différents livres (si vous avez une édition complète physique pour moi, je suis preneur :D)
- LinkedFluuuush pour la création de son module CSB, sans qui le portage de multiples JDR n'existerait pas.
- Le Discord FR de Foundry VTT, spécialement le channel CSB, et à tous ceux qui partagent leur expertise pour aider les débutants à se lancer dans la création et la passion pour le JDR.
- Le Discord FR de Pavillon Noir pour leurs conseils et leur soutien.
- Amatheus/Mickaël, pour ses idées, son aide, son soutien, son approche et son aide graphique sur le projet. Son site internet : https://amatheus.fr/
- Lucky/SoLeKalt, pour ses conseils, pour son amour du JDR et sa façon singulière de toujours vouloir me pousser à "le faire", même si ça prend une semaine de plus de taf.
- Aux autres copains et copines (qui se reconnaîtront), et qui supportent mon amour pour la piraterie et mes "Hey mais tu savais pourquoi certains pirates portent le cache-œil ?! Alors écoute bien..." à trois heures du mat'
- Merci à Ludovic de Ludic-RPG pour son travail sur le site https://pavillon-noir.ludicrpg.com/ et son autorisation de pouvoir utiliser des éléments pour le module ! Vous pouvez retrouver leur blog sur différents JDR et pas mal d'aides de jeu (Cops <3) et bien d'autres sur leur site ! <a href="https://ludicrpg.com/"><img src="https://ludicrpg.com/assets/ludic-rpg-logo-header.webp" width="15" border="0"></a>. 

Et merci à vous, d'avoir été jusqu'ici et peut-être fait rêver d'autres personnes dans vos parties, sur cet univers fantastique qu'est le JDR, la piraterie, et la camaraderie.

`Macros du module généré via vibe-coding avec Claude IA`

Si vous voulez m'offrir un café, supporter mon taf bénévole sur le module, c'est par ici que ça se passe ;) Merci à tous ! https://ko-fi.com/scapin
