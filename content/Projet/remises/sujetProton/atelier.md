+++
title = "Atelier"
weight = 3
+++

## Objectif

Dans cet atelier, on va installer **Bottles** sous Ubuntu pour utiliser **Proton** sans avoir besoin de Steam. On va ensuite lancer une vraie application Windows, explorer son préfixe Wine, comparer son comportement avec une application native Linux et observer les limites de Proton.

## Prérequis

- Un poste ou une machine virtuelle sous Ubuntu Linux avec interface graphique.
- Une connexion Internet et aucun compte requis.
- Environ 2 Go d'espace disque libre.

## Étape 1 : Installation de Bottles et d'un runner Proton

**Bottles** est une application gratuite et open source qui permet de gérer facilement des préfixes isolés appelés bouteilles. Elle permet d'exécuter des logiciels Windows sous Linux avec des runners basés sur Proton comme **Soda** ou **GE-Proton**.

1. Ouvrir un terminal et installer Flatpak ainsi que les outils nécessaires :

```bash
sudo apt update
sudo apt install flatpak vulkan-tools unzip curl -y
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

2. Vérifier que Vulkan est bien détecté sur la machine :

```bash
vulkaninfo --summary
```

3. Installer **Bottles** depuis Flathub et lui donner accès à votre dossier personnel :

```bash
flatpak install flathub com.usebottles.bottles -y
flatpak override --user com.usebottles.bottles --filesystem=home
```

4. Installer aussi **ProtonUp-Qt** si vous souhaitez télécharger facilement la dernière version de **GE-Proton** pour Bottles :

```bash
flatpak install flathub net.davidotek.pupgui2 -y
```

5. Ouvrir **ProtonUp-Qt**, choisir **Bottles** comme cible et installer une version récente de **GE-Proton**.

> [!info]
> Si vous ne voulez pas installer ProtonUp-Qt, vous pouvez aussi utiliser **Soda** directement dans Bottles. C'est le runner par défaut de Bottles et il est déjà basé sur Proton.

