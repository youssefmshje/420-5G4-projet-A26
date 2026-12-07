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
La base sur laquelle Proton repose est **Wine** (*Wine Is Not an Emulator*), un projet open source qui permet d'exécuter des programmes Windows sous Linux.

### Traduction des appels système et des DLL

En temps normal, une application Windows ne parle pas directement au matériel. En effet, celle-ci passe par des bibliothèques Windows appelées **DLL** (*Dynamic Link Libraries*), comme `kernel32.dll`, `ntdll.dll` ou encore `user32.dll`, afin de lire un fichier, allouer de la mémoire ou ouvrir une fenêtre.

Cependant, ces DLL n'existent pas sur Linux, puisque le noyau Linux utilise l'interface **POSIX** (`open`, `read`, `mmap`, etc.) alors que Windows utilise l'API Win32/NT. Pour régler cela, Wine réimplémente ces DLL en code natif Linux. C'est comme si l'on avait un traducteur en temps réel : par exemple, quand un `.exe` demande à `kernel32.dll` d'ouvrir un fichier, Wine convertit la demande en appel POSIX vers le noyau Linux. Pour les fenêtres, celui-ci communique avec X11 ou Wayland.


## 4. La traduction graphique vers Vulkan


## 5. Performance et synchronisation des threads sous Linux


## 6. Écosystème, cas d'utilisation et limites


## 7. Sources

