# Angel Canon, patch français

![Écran titre : Angel Canon](apercu.jpg)

Traduction française non officielle d'*Angel Canon* (天使华音), un jeu de rôle musical fait avec RPG Maker. L'auteur est 熊的选民 (Xiong Da).

Les combats sont des énigmes, et chaque ennemi suit sa propre règle. Presque tous les personnages portent un nom de musique ou d'instrument. La version traduite est celle du 1er août 2020.

Tout est traduit directement depuis le chinois : les dialogues, les menus et les images avec du texte. Il faut déjà avoir le jeu, ce dépôt contient seulement le patch.

## Installation

1. Télécharge le jeu original. Le lien est sur [cette page](https://jeux-rpgmaker-fr.vercel.app/#jeux). Décompresse-le avec 7-Zip ou WinRAR, et garde une copie du dossier.
2. Télécharge le zip du patch sur la page [Releases](../../releases/latest) et mets tout son contenu dans le dossier du jeu, à côté de `Game.exe`.
3. Double-clique sur `Installer le patch.bat` et attends la fin.
4. Lance `Game.exe`. Si le jeu affiche « Fichier introuvable », c'est que ses fichiers ont des noms chinois et que ton Windows est réglé dans une autre langue. Il faut le lancer en chinois simplifié : avec Locale Emulator, ou en réglant la « langue des programmes non Unicode » de Windows sur le chinois simplifié. Évite le mode japonais, il manquerait des images et des musiques.

Windows peut afficher un avertissement, car le `.bat` n'est pas signé. Clique sur « Informations complémentaires » puis « Exécuter quand même ». Le script qui fait le travail est `patch-fr/_outil.ps1`, et tu peux le lire dans le Bloc-notes.

## Commandes

| Action | Touche |
|---|---|
| Se déplacer | flèches |
| Valider, parler, examiner | Espace, C ou Entrée |
| Annuler, ouvrir le menu | X ou Échap |
| Options pendant un combat | Z |
| Fiches des alliés et des ennemis | gauche et droite, pendant un combat |
| Indice pendant un combat difficile | F7 |
| Réglages | F1 |
| Quitter | F12 |
| Fenêtre / plein écran | Alt + Entrée |

Le jeu sauvegarde tout seul avant chaque combat. Après une défaite, appuie sur Espace pour recommencer.

## Ce que la version française ajoute

- des indices avec F7 pendant les combats difficiles. Chaque indice est plus précis que le précédent, et la réponse ne vient qu'à la fin, si tu la demandes.
- des notes du traducteur pour les références de musique et d'histoire.

Une scène a été rendue plus allusive que dans l'original. L'histoire n'est pas modifiée.

## Ce qui n'est pas vérifié

Personne n'a encore fini le jeu avec ce patch. Un programme a fait défiler les textes dans le jeu pour repérer ceux qui débordent et les plantages, et l'installation a été testée sur une copie propre du jeu. Il peut quand même rester des erreurs ou des phrases maladroites. Si tu en trouves, ouvre une [Issue](../../issues) avec une capture d'écran.

## Comment ça marche

L'installateur vérifie d'abord que tu as la bonne version du jeu, et il s'arrête sans rien changer si ce n'est pas le cas. Les fichiers chinois qu'il remplace sont gardés dans le dossier « Sauvegarde chinois ». Pour revenir en arrière, copie ce dossier par-dessus le jeu.

Le patch contient les fichiers du jeu où il y avait du texte, en version française : cartes, base de données, scripts et quelques images.

La traduction a été faite avec l'aide de Claude (Anthropic).

## Crédits

*Angel Canon* appartient à 熊的选民 (Xiong Da). Ce patch est une œuvre de fan, faite sans la participation de l'auteur. Si l'auteur souhaite son retrait, une Issue suffit.

本补丁为非官方爱好者法语翻译，不包含游戏本体。如作者希望下架，请在 Issue 中告知。
