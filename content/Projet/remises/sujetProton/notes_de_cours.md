+++
title = "Notes de cours"
weight = 2
+++

## 1. Introduction : qu'est-ce que Proton ?
Proton est projet développé par Valve. Il permet d'exécuter des applications .exe windows pour linux. Par exemple, les joueurs steam l'utilisent et la majorité des jeux fonctionnent mise à part ceux qui ont un anti cheat non compatible avec le kernel linux comme Valorant ou Fc 27. Aussi, on peut l'utiliser pour des applications comme NotePad++ ou encore le lanceur Epic games. 

## 2. Architecture globale de Proton

Proton est un ensemble d'outils open source que Valve rassemble et intègre dans Steam afin de faire fonctionner des applications Windows sur Linux. En effet, au lieu de créer un programme à partir de zéro, Valve se base sur plusieurs projets existants qui travaillent ensemble.

### Différence entre couche de compatibilité, émulation et machine virtuelle

Pour bien comprendre Proton, il faut le comparer à une machine virtuelle et à un émulateur.

Premièrement, une machine virtuelle, comme VirtualBox ou VMware, simule un ordinateur au complet dans lequel on installe Windows avec son propre noyau. Cela prend beaucoup de RAM et de CPU, en plus de demander une licence Windows et une configuration complexe pour la carte graphique. Deuxièmement, un émulateur simule une autre architecture. Par exemple, un processeur ARM sur un PC x86 traduit chaque instruction CPU ce qui réduit beaucoup les performances.

De son côté, Proton est une **couche de compatibilité**. Cela veut dire que l'on ne simule ni un ordinateur ni un processeur, étant donné que sur un PC x86_64, notre processeur comprend déjà les instructions d'un fichier `.exe`. Proton va simplement traduire à la volée les appels faits à Windows vers leurs équivalents Linux. C'est pourquoi les performances restent très proches de celles sur Windows.

### Vue d'ensemble des composants

Quand on lance une application Windows avec Proton, ses demandes passent par plusieurs couches :

```text
[ Application / Jeu Windows (.exe) ]
                 │  (Appels Win32 + Direct3D)
                 ▼
┌───────────────────────────────────────────────────┐
│                      Proton                       │
│   ┌──────────┐    ┌────────────┐    ┌──────────┐  │
│   │   Wine   │    │    DXVK    │    │  VKD3D-  │  │
│   │  (Win32) │    │ (DX 8-11)  │    │  Proton  │  │
│   └────┬─────┘    └─────┬──────┘    │  (DX 12) │  │
│        │                └─────┬─────┴────┘        │
└────────┼──────────────────────┼───────────────────┘
         │ (POSIX)              │ (Vulkan)
         ▼                      ▼
[ Noyau Linux ]        [ Pilotes GPU Linux (Mesa / NVIDIA) ]
         │                      │
         └──────────┬───────────┘
                    ▼
               [ Matériel ]
```
Schéma réalisé à l'aide d'un LLM.

En plus de Wine et des traducteurs graphiques, Proton inclut aussi des outils pour l'audio (FAudio), la vidéo (GStreamer) ou encore les manettes grâce à Steam Input. Bref, chaque composant gère une partie précise du système Windows.

> [!info]
> Dans Steam, Proton s'exécute dans un environnement isolé appelé **Steam Linux Runtime** (basé sur *pressure-vessel*). C'est pourquoi une application va toujours utiliser les mêmes bibliothèques Linux, peu importe la distribution comme Ubuntu, Fedora ou encore SteamOS.

## 3. La fondation : Wine et les appels système

Proton repose sur **Wine** (*Wine Is Not an Emulator*). C'est un projet open source qui permet de lancer des programmes Windows sur Linux.

### Traduction des appels système et des DLL

En temps normal, une application Windows ne parle pas directement au matériel. Elle passe plutôt par des bibliothèques Windows appelées **DLL** (*Dynamic Link Libraries*). Par exemple, elle va utiliser `kernel32.dll` ou `user32.dll` pour lire un fichier ou ouvrir une fenêtre.

Ces DLL n'existent pas sous Linux. Le noyau Linux fonctionne avec l'interface **POSIX** (avec des appels comme `open` ou `read`) alors que Windows utilise l'API Win32/NT. Wine règle ce problème en recréant ces DLL directement pour Linux. C'est un peu comme un traducteur en temps réel. Quand un fichier `.exe` demande à `kernel32.dll` d'ouvrir un fichier, Wine transforme cette demande en appel POSIX pour le noyau Linux. Pour afficher les fenêtres, il passe ensuite par X11 ou Wayland.

### Le préfixe Wine (`pfx`)

Un logiciel Windows s'attend toujours à trouver un disque `C:`. Il a aussi besoin des dossiers habituels comme `Program Files` ou `Windows/System32` et d'une base de registre. C'est pourquoi Proton crée un dossier isolé pour chaque application. On appelle ce dossier un **préfixe Wine** et il se trouve dans `steamapps/compatdata/<AppID>/pfx/` :

```text
pfx/
├── dosdevices/
├── drive_c/
├── system.reg
└── user.reg
```

- `dosdevices/` : contient les liens vers les lecteurs virtuels (`c:` vers `drive_c` et `z:` vers `/`).
- `drive_c/` : représente une fausse partition `C:` qui contient `Program Files` et les dossiers utilisateurs.
- `system.reg` et `user.reg` : sont des fichiers texte qui remplacent le registre Windows.

On remarque que cet isolement ressemble beaucoup aux conteneurs Docker. Si un jeu installe une ancienne version de Visual C++ ou modifie le registre, il ne va pas briser les autres applications.

> [!tip]
> Si une application ne démarre plus à cause d'une mauvaise configuration, on peut supprimer son dossier `pfx`. Proton va simplement en recréer un neuf au prochain lancement. Il faut quand même faire attention aux sauvegardes locales dans `drive_c/users/steamuser/` qui seront effacées.

## 4. La traduction graphique vers Vulkan

Avec Wine seulement, un logiciel simple comme Notepad++ fonctionne déjà bien. Par contre, les jeux 3D posent un plus gros défi au niveau graphique. La majorité des jeux Windows utilisent **Direct3D**, qui fait partie de DirectX. Cette API appartient à Microsoft et n'existe pas sous Linux.

### Pourquoi Vulkan plutôt qu'OpenGL ?

Avant Proton, Wine traduisait Direct3D vers **OpenGL** avec `WineD3D`. Cela fonctionne bien pour d'anciens jeux. Cependant, OpenGL est une vieille API qui gère mal le multithreading et qui cache le fonctionnement du matériel. Traduire un jeu récent vers OpenGL entraînait donc souvent de grosses pertes de performance.

C'est pourquoi Proton se base sur **Vulkan**. C'est une API graphique moderne et multiplateforme gérée par le Khronos Group. Elle est disponible nativement sur Linux avec les pilotes Mesa pour AMD et Intel ainsi qu'avec les pilotes NVIDIA. Vulkan est une API de bas niveau qui contrôle directement la carte graphique et le multithreading. Son fonctionnement ressemble beaucoup à Direct3D 12. On remarque alors que la traduction demande beaucoup moins d'effort au CPU.

### DXVK et VKD3D-Proton

Proton inclut deux traducteurs graphiques open source :

- **DXVK** : traduit **Direct3D 8 à 11** vers Vulkan. Il remplace les DLL graphiques Windows comme `d3d9.dll` ou `d3d11.dll` dans le préfixe par ses propres versions Vulkan.
- **VKD3D-Proton** : c'est un fork maintenu par Valve qui traduit **Direct3D 12** vers Vulkan. Il supporte aussi des fonctions récentes comme le *Ray Tracing*.

Ces deux outils traduisent aussi les **shaders**. Ce sont les petits programmes qui roulent sur le GPU pour calculer la lumière, les ombres ou encore les textures. Par exemple, les shaders conçus pour DirectX sont convertis en **SPIR-V**. C'est le format compris par les pilotes Vulkan.

### Le cache de shaders

Compiler des shaders pendant que l'on joue peut causer des ralentissements la première fois qu'un effet apparaît à l'écran. Pour réduire ce problème, Proton sauvegarde les shaders déjà compilés dans un **cache de shaders** sur le disque. Il peut ainsi les réutiliser directement aux lancements suivants sans refaire le calcul. De plus, Steam peut télécharger des caches déjà prêts pour plusieurs jeux afin d'offrir un jeu fluide dès le début.

{{% expand title="Variables d'environnement utiles pour le débogage graphique" %}}
Dans les options de lancement Steam, on peut ajouter des variables avant `%command%` pour tester le rendu graphique :

- `DXVK_HUD=fps` : affiche les images par seconde et quelques infos sur DXVK à l'écran.
- `PROTON_USE_WINED3D=1` : force l'utilisation d'OpenGL avec `WineD3D` au lieu de Vulkan sur une ancienne carte graphique.
- `PROTON_LOG=1` : crée un fichier de log dans le dossier personnel pour aider à trouver la cause d'un plantage.
{{% /expand %}}

## 5. Performance et synchronisation des threads sous Linux

La traduction graphique ne suffit pas toujours pour avoir de bonnes performances. En effet, les jeux modernes utilisent plusieurs threads en même temps. Par exemple, un thread peut gérer la physique pendant qu'un autre s'occupe du son ou prépare l'affichage. Il faut donc bien coordonner tous ces threads pour éviter qu'ils se bloquent entre eux.

### Le problème de `wineserver`

Sur Windows, les logiciels coordonnent leurs threads avec des outils du système comme des verrous ou des signaux.

Dans une installation classique de Wine, toutes ces demandes passent par un processus central appelé `wineserver`. Cela fonctionne bien pour des logiciels simples. Par contre, un jeu récent envoie des milliers de demandes de synchronisation chaque seconde. Tous ces allers-retours vers `wineserver` créent alors un goulot d'étranglement. On remarque rapidement une baisse de performance au niveau du CPU.

### Esync et Fsync

Pour éviter de passer par `wineserver`, Proton a ajouté deux méthodes plus rapides pour synchroniser les threads.

Premièrement, **esync** permet aux threads d'attendre et de se signaler directement grâce aux outils de base de Linux sans déranger `wineserver`. Il fonctionne sur la majorité des distributions sans devoir modifier le noyau Linux.

Deuxièmement, **fsync** est une amélioration plus récente qui communique encore plus directement avec le noyau Linux. Il utilise moins de ressources système qu'esync et réduit davantage la charge sur le CPU. Par défaut, Proton va choisir fsync si le noyau Linux le supporte. Sinon, il va utiliser esync automatiquement. Si un jeu rencontre un problème avec ces options, on peut les désactiver dans les options de lancement Steam avec `PROTON_NO_FSYNC=1` ou `PROTON_NO_ESYNC=1`.

### Le pilote `ntsync` du noyau Linux

Même si esync et fsync améliorent beaucoup les performances, ils restent des solutions de contournement. Ils ne reproduisent pas parfaitement tous les comportements exacts de Windows. C'est pourquoi le noyau Linux intègre maintenant un pilote spécial appelé **ntsync**.

Ce pilote reproduit directement dans le noyau Linux la façon dont Windows synchronise ses threads. Proton et Wine obtiennent donc à la fois une meilleure compatibilité et une bonne vitesse d'exécution.

> [!info]
> Selon la documentation du noyau Linux, le pilote `ntsync` est conçu uniquement pour des outils comme Wine et Proton. Les applications Linux natives continuent d'utiliser les outils standards de Linux.

## 6. Écosystème, cas d'utilisation et limites

Aujourd'hui, Proton est devenu un élément central pour utiliser des logiciels Windows sous Linux. Il répond à plusieurs besoins concrets tout en gardant certaines limites importantes.

### Cas d'utilisation

Le cas d'utilisation le plus connu reste le jeu vidéo sur PC Linux et sur le **Steam Deck** qui fonctionne sous SteamOS. Valve intègre Proton directement dans Steam avec des versions stables et une branche **Proton Experimental** qui reçoit les correctifs plus rapidement. Un joueur peut donc lancer sa bibliothèque Windows presque comme s'il était sur Windows.

Comme Proton repose sur Wine, on peut aussi l'utiliser pour d'autres applications Windows. Par exemple, un utilisateur peut lancer des utilitaires comme Notepad++ ou encore d'autres lanceurs de jeux dans un préfixe isolé.

Du côté du développement, la documentation Steamworks montre aussi un autre avantage. Les studios peuvent tester leurs jeux Windows sur Linux et sur Steam Deck grâce à Proton. Ils n'ont pas besoin de réécrire leur code ni de compiler une version Linux native.

### Les limites de Proton

Malgré ses progrès, Proton ne peut pas tout faire fonctionner.

La principale limite concerne les logiciels **anti-triche** qui fonctionnent directement dans le noyau Windows. D'après la documentation Steamworks, Proton prend déjà en charge **Easy Anti-Cheat** et **BattlEye**. Cependant, ce sont les studios qui doivent activer le support Linux pour leur jeu. Par exemple, un développeur doit ajouter le module Linux d'Easy Anti-Cheat dans son jeu ou demander à BattlEye d'activer le support Proton. Si le studio refuse ou utilise un anti-triche conçu uniquement pour Windows, le jeu ne va pas démarrer.

Une autre limite vient du matériel et des pilotes graphiques. Puisque DXVK et VKD3D-Proton demandent des pilotes Vulkan récents de Mesa ou NVIDIA, une vieille carte graphique sans bon support Vulkan va avoir de la difficulté. Dans ce cas, il faut parfois revenir vers OpenGL avec `WineD3D`. Cela réduit malheureusement les performances. Bref, Proton offre une très bonne compatibilité. Il dépend cependant encore des pilotes Vulkan et des décisions des éditeurs pour les jeux en ligne.

> [!warning]
> Avant d'acheter un jeu multijoueur pour y jouer sous Linux avec Proton, il est important de vérifier si l'éditeur a activé le support Linux de son anti-triche.

## 7. Sources

Les informations présentées dans ces notes de cours proviennent des documentations officielles suivantes :

- **ValveSoftware/Proton** : https://github.com/ValveSoftware/Proton
- **Documentation Steamworks sur Proton et Steam Deck** : https://partner.steamgames.com/doc/steamdeck/proton
- **Documentation WineHQ** : https://gitlab.winehq.org/wine/wine/-/wikis/home
- **Dépôt officiel DXVK** : https://github.com/doitsujin/dxvk
- **Dépôt officiel VKD3D-Proton** : https://github.com/HansKristian-Work/vkd3d-proton
- **Spécification officielle Vulkan par le Khronos Group** : https://registry.khronos.org/vulkan/
- **Documentation du noyau Linux sur `ntsync`** : https://docs.kernel.org/userspace-api/ntsync.html

