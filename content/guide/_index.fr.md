+++
title = "Meilleurs réglages Boosteroid : navigateur, résolution 4K et 120 FPS"
description = "Quel navigateur utiliser pour Boosteroid, comment changer la résolution ou passer en 4K, et les réglages qui donnent l'image la plus nette et le moins de latence."
template = "guide.html"

[extra]
updated = "2026-12-02"
+++

Boosteroid tourne dans votre navigateur : c'est lui, avec quelques réglages, qui décide de la netteté de l'image et de la réactivité du jeu. Ce guide présente le meilleur navigateur, la façon de changer la résolution et les réglages que nous recommandons. Pour les réglages que Boosteroid n'affiche pas, il s'appuie sur [Boosteroid Optimizer Plus](/fr/), un script gratuit et open source.

## Meilleur navigateur pour Boosteroid

**Utilisez Google Chrome ou Microsoft Edge.** Les deux décodent l'AV1 et le HEVC sur la carte graphique. Les deux gèrent aussi WebGPU : Optimizer Plus s'en sert pour dessiner l'image dans un fil séparé, si bien que la souris ne bloque jamais la vidéo. Brave et Opera utilisent le même moteur et fonctionnent aussi.

Firefox fonctionne, mais sans WebGPU : le script passe alors par WebGL2. Sur Mac, utilisez aussi Chrome ou Edge.

Dans tous les navigateurs, gardez l'accélération matérielle activée. Dans les paramètres Système du navigateur, activez **Utiliser l'accélération graphique si disponible**.

## Comment changer la résolution sur Boosteroid

Sans script, le lecteur web de Boosteroid choisit la résolution d'après votre écran. Un écran 1080p reçoit au mieux du 1080p, et les écrans ultrawide ont souvent des bandes noires.

Avec Optimizer Plus :

1. Installez [Tampermonkey](https://www.tampermonkey.net/), puis [installez le script](https://raw.githubusercontent.com/optimizerplus/optimizer-plus/main/Boosteroid-Optimizer-Plus.user.js).
2. Sur le tableau de bord Boosteroid, ouvrez le widget flottant Optimizer Plus, choisissez une résolution et rechargez la page. En jeu, vous pouvez aussi ouvrir le menu en jeu, choisir une résolution dans le panneau Optimizer Plus et cliquer sur **Appliquer**.
3. Un message affiche la résolution réellement obtenue. S'il indique que le flux est encore à l'ancienne résolution, rechargez la page.

La liste ne propose que les résolutions acceptées par le serveur Boosteroid : 16:9 et 16:10 jusqu'à la 4K (3840×2160), ultrawide 21:9 (2560×1080, 3440×1440) et 32:9 (3840×1080). **Auto** utilise la résolution native de votre écran.

### Comment avoir la 4K sur Boosteroid

Choisissez **3840×2160 (4K)**. Pas besoin d'un écran 4K : sur un écran 1080p ou 1440p, le navigateur réduit le flux 4K, et l'image est plus nette qu'un flux 1080p. La 4K demande une connexion rapide et stable, et une carte graphique qui décode la vidéo 4K en matériel. Si le message « Décodeur vidéo surchargé » apparaît, choisissez une résolution plus basse ou 60 FPS.

## Meilleurs réglages pour Boosteroid

- **120 FPS, même sur un écran 60 Hz.** Choisissez-les dans les réglages du flux Boosteroid ; le script les rend disponibles sur tous les écrans. Dans nos tests à 35 Mbit/s, le passage à 120 FPS a réduit l'attente d'une image dans le tampon de réception de 12–14 ms à 4–5 ms, et une nouvelle image arrivait toutes les 8 ms au lieu de 17 ms. Sur un écran 60 Hz, le navigateur saute les images que l'écran ne peut pas afficher. C'est normal.
- **Codec : automatique.** Le script choisit l'AV1 quand votre carte graphique le décode en matériel (par exemple NVIDIA RTX série 30 et plus récentes, ou Intel Arc), sinon le HEVC ou le H.264. L'AV1 donne une image plus nette à débit égal.
- **Débit : laissez Boosteroid le gérer.** Le script ne le force jamais. Si l'image se découpe en blocs, c'est votre connexion qui limite.
- **Preset :** Compétitif pour les jeux de tir (le moins de traitement), Cinématique pour les jeux narratifs, Confort pour les longues sessions, Qualité Parfaite sur une carte graphique puissante. Les filtres avancés restent désactivés tant que vous ne les activez pas.
- **Mode Performance** sur les PC portables et les cartes graphiques modestes : des filtres plus légers et plus de FPS.

## Comment réduire la latence

- Utilisez un câble Ethernet. En Wi-Fi, passez en 5 GHz et restez près de la box.
- Arrêtez les téléchargements, les vidéos et les onglets lourds pendant que vous jouez.
- Optimizer Plus règle déjà le tampon de réception et, dans les jeux de tir, envoie les mouvements de souris dès que la souris les signale.

## Récapitulatif

1. Chrome ou Edge, accélération matérielle activée.
2. Boosteroid Optimizer Plus installé.
3. Résolution sur Auto, ou 4K pour une image plus nette.
4. 120 FPS.
5. Codec automatique, débit laissé à Boosteroid.
6. Un câble Ethernet.

> Boosteroid Optimizer Plus est un projet de fan gratuit. Il n'est pas édité par Boosteroid.
