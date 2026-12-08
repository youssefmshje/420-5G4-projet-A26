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

## Étape 2 : Créer une bouteille et lancer une application Windows

Pour tester Proton sans télécharger un gros jeu, on va utiliser **Notepad++** en version portable. C'est un éditeur de texte Windows léger qui pèse seulement quelques mégaoctets.

### 2.1 Télécharger Notepad++

Créer un dossier de travail et télécharger la version portable 64 bits de Notepad++ :

```bash
mkdir -p ~/atelier-proton
cd ~/atelier-proton
curl -L -o npp.zip https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v8.7.5/npp.8.7.5.portable.x64.zip
unzip npp.zip -d ~/atelier-proton/notepadpp
```

### 2.2 Créer une bouteille dans Bottles

1. Lancer Bottles depuis le menu d'applications ou avec le terminal :

```bash
flatpak run com.usebottles.bottles
```

2. Cliquer sur **Créer une nouvelle bouteille**.
3. Donner le nom `AtelierProton` à la bouteille.
4. Choisir l'environnement **Jeux** afin que les options graphiques comme DXVK et VKD3D soient déjà activées.
5. Sélectionner votre runner **GE-Proton** ou **Soda**, puis cliquer sur **Créer**.

Attendre quelques secondes pendant que Bottles initialise le préfixe Wine.

### 2.3 Lancer Notepad++

1. Ouvrir la bouteille `AtelierProton`.
2. Cliquer sur **Exécuter un exécutable**.
3. Sélectionner le fichier `~/atelier-proton/notepadpp/notepad++.exe`.
4. Une fois Notepad++ ouvert, écrire une courte phrase dedans et enregistrer le fichier sous `C:\test_proton.txt`. Fermer ensuite l'application.

## Étape 3 : Exercices pratiques

### Exercice 1 : Explorer le préfixe Wine créé par Bottles

Chaque bouteille créée dans Bottles correspond à un préfixe Wine isolé stocké dans `~/.var/app/com.usebottles.bottles/data/bottles/bottles/`.

1. Lister le contenu de votre bouteille dans le terminal :

```bash
ls -la ~/.var/app/com.usebottles.bottles/data/bottles/bottles/AtelierProton/
```

2. Retrouver le fichier `test_proton.txt` enregistré dans Notepad++ à partir du terminal Linux.
3. Comparer la taille du dossier de Notepad++ et la taille de votre bouteille :

```bash
du -sh ~/atelier-proton/notepadpp
du -sh ~/.var/app/com.usebottles.bottles/data/bottles/bottles/AtelierProton
```

**Questions :**
- Dans quel chemin exact sur Linux se retrouve votre fichier `C:\test_proton.txt` ?
- Que remarquez-vous en comparant la taille de `notepadpp` et celle de la bouteille `AtelierProton` ? Pourquoi existe-t-il une si grande différence ?

### Exercice 2 : Observer les composants de Proton dans Bottles

1. Dans Bottles, ouvrir la bouteille `AtelierProton` puis aller dans **Paramètres**.
2. Repérer les composants vus dans les notes de cours : **DXVK**, **VKD3D**, **Synchronisation** et **Variables d'environnement**.
3. Ouvrir la section **Variables d'environnement** et ajouter une variable nommée `DXVK_HUD` avec la valeur `fps`.
4. Essayer ensuite de désactiver temporairement **DXVK** et relancer `notepad++.exe`.

**Questions :**
- À quoi servent les options **DXVK**, **VKD3D** et la synchronisation **Esync** ou **Fsync** visibles dans Bottles ?
- Pourquoi Notepad++ continue-t-il de fonctionner normalement même lorsque **DXVK** est désactivé ?

### Exercice 3 : Tableau de comparaison

Ouvrir maintenant l'éditeur de texte natif de votre système Ubuntu comme `gnome-text-editor` ou `gedit`, puis le comparer avec Notepad++ lancé dans Bottles.

Mesurer le temps de démarrage approximatif, l'espace disque utilisé et la mémoire RAM consommée avec le Moniteur système ou la commande `ps`. Compléter ensuite le tableau suivant :

| Critère | Notepad++ via Bottles et Proton | Éditeur natif Linux |
| :--- | :--- | :--- |
| Temps de démarrage au premier lancement | | |
| Temps de démarrage aux lancements suivants | | |
| Espace disque utilisé | | |
| Utilisation mémoire RAM | | |
| Accès aux fichiers du système | | |
| Apparence et intégration au bureau | | |

### Exercice 4 : Observer les limites de Proton

1. **Test d'isolement du préfixe** : créer une seconde bouteille nommée `AtelierTest` dans Bottles avec le même runner.
2. Lancer `~/atelier-proton/notepadpp/notepad++.exe` depuis `AtelierTest` et essayer d'ouvrir `C:\test_proton.txt`.
3. **Analyse des limites** : répondre aux trois questions ci-dessous à partir de vos tests et des notes de cours :
   - Pourquoi votre fichier `test_proton.txt` n'est-il plus visible dans la bouteille `AtelierTest` ?
   - Pourquoi un jeu compétitif comme Valorant ne fonctionne-t-il pas sous Proton alors qu'un jeu utilisant Easy Anti-Cheat peut fonctionner ?
   - Que se passe-t-il si un étudiant essaie de lancer un jeu 3D récent avec Proton sur une vieille carte graphique qui ne supporte pas bien Vulkan ?

## Corrigé des exercices

{{% expand title="Afficher le corrigé complet" %}}

### Corrigé de l'exercice 1

- Le fichier `C:\test_proton.txt` se trouve dans `~/.var/app/com.usebottles.bottles/data/bottles/bottles/AtelierProton/drive_c/test_proton.txt`. En effet, le lecteur `C:` de Windows est simplement un lien vers le dossier `drive_c` à l'intérieur de la bouteille.
- On remarque que le dossier `notepadpp` pèse seulement environ 10 à 15 Mo alors que la bouteille `AtelierProton` dépasse souvent 300 à 500 Mo. Cette différence s'explique par le fait que Bottles et Proton créent un faux environnement Windows complet avec les DLL Wine, les dossiers système et les fichiers de registre dans chaque bouteille.

### Corrigé de l'exercice 2

- **DXVK** traduit les appels graphiques Direct3D 8 à 11 vers Vulkan et **VKD3D** s'occupe de Direct3D 12 vers Vulkan. La synchronisation **Esync** ou **Fsync** évite de ralentir le CPU en contournant `wineserver` dans les programmes qui utilisent plusieurs threads.
- Notepad++ fonctionne toujours sans **DXVK**, car c'est une application bureautique simple qui n'utilise pas de rendu 3D Direct3D. Wine seul suffit donc pour afficher sa fenêtre sous Linux.

### Corrigé de l'exercice 3

Les valeurs exactes varient selon l'ordinateur, mais on observe généralement les résultats suivants :

| Critère | Notepad++ via Bottles et Proton | Éditeur natif Linux |
| :--- | :--- | :--- |
| Temps de démarrage au premier lancement | Lent, souvent 5 à 15 secondes pour créer la bouteille | Quasi instantané, moins d'une seconde |
| Temps de démarrage aux lancements suivants | Moyen, environ 1 à 3 secondes | Quasi instantané |
| Espace disque utilisé | Élevé, environ 300 à 500 Mo pour la bouteille | Très faible, quelques mégaoctets seulement |
| Utilisation mémoire RAM | Plus élevée, car Wine et `wineserver` tournent en arrière-plan | Faible, un seul processus natif |
| Accès aux fichiers du système | Passe par les faux lecteurs `C:` et `Z:` | Accès direct à l'arborescence Linux `/` |
| Apparence et intégration au bureau | Style visuel Windows, thème différent de celui d'Ubuntu | Intégration complète avec le thème et les raccourcis Linux |

Bref, une application native reste plus légère et plus rapide au démarrage. Par contre, Bottles avec Proton permet de lancer un logiciel Windows absent de Linux sans installer de machine virtuelle ni créer de compte Steam.

### Corrigé de l'exercice 4

- Le fichier `test_proton.txt` n'est pas visible dans `AtelierTest`, car chaque bouteille possède son propre préfixe isolé avec un disque `C:` séparé. Si on supprime une bouteille sans copier ses données, on perd donc les fichiers enregistrés dans son `drive_c`.
- Un jeu comme Valorant utilise un logiciel anti-triche conçu uniquement pour le noyau Windows, donc Proton ne peut pas le faire tourner sous Linux. Pour Easy Anti-Cheat ou BattlEye, Proton les prend déjà en charge. Cependant, le studio du jeu doit quand même activer explicitement le support Linux.
- Sur une vieille carte graphique sans bon support Vulkan, DXVK et VKD3D risquent d'échouer ou d'être instables. Il faut alors désactiver DXVK pour revenir vers OpenGL, ce qui réduit beaucoup les performances dans les jeux 3D récents.

{{% /expand %}}