+++
title = "Veille technologique"
weight = 1
+++

## 1. Premiers prompts et réponse avec un LLM

### Outil utilisé
- **Assistant / Modèle** : Antigravity — Gemini 4 Neon (Medium)
- **Mode actif** : Recherche web activée (`search_web`)
- **Date** : 25 novembre 2026

### Prompt initial
 >Le sujet est l'outil de compatibilité Proton sur linux. Fait une recherche sur le web pour avoir une idée de ce que c'est et comment cela fonctionne en bref.

### Réponse générée

#### Qu'est-ce que Proton ?

**Proton** est une **couche de compatibilité open-source** développée par **Valve** (en collaboration avec CodeWeavers) et intégrée à Steam (Steam Play) ainsi qu'à SteamOS / Steam Deck. Elle permet d'exécuter des jeux et applications conçus pour Windows sur Linux, **sans émulation ni machine virtuelle**.

Au lieu d'émuler un CPU ou Windows au complet, Proton **traduit à la volée** les appels d'API Windows vers leurs équivalents natifs Linux (POSIX, Vulkan, noyau Linux), ce qui permet d'obtenir des performances proches du natif.

#### Comment ça fonctionne en bref ?

```text
[ Jeu / Application Windows ]
            │  (Appels Win32 + Direct3D)
            ▼
   [ Wine (noyau Proton) ] ──► Traduit les appels système Win32 en appels POSIX (Linux)
            │
            ├──► [ DXVK ]          (Direct3D 8/9/10/11 ──► Vulkan)
            └──► [ VKD3D-Proton ]  (Direct3D 12        ──► Vulkan)
                                          │
                                          ▼
                              [ Pilotes GPU Linux ] (Mesa / AMD / NVIDIA)
                                          │
                                          ▼
                                     [ Matériel ]
```

**Les briques principales :**
1. **Wine (la fondation)** : réimplémente les DLL système Windows (`kernel32.dll`, `ntdll.dll`, `user32.dll`, etc.) et traduit les appels système (fichiers, fenêtres, mémoire) en appels POSIX. Proton crée un **préfixe Wine** (`pfx`) isolé par jeu (faux disque `C:`, registre Windows, dépendances Visual C++).
2. **DXVK** : traduit les appels graphiques **DirectX 8, 9, 10 et 11** vers **Vulkan** et compile les shaders HLSL/DXBC en **SPIR-V** (avec un cache de shaders pour limiter les saccades).
3. **VKD3D-Proton** : fork spécialisé par Valve qui traduit **DirectX 12** vers **Vulkan** (incluant des fonctionnalités modernes comme le Ray Tracing / DXR et les Mesh Shaders).
4. **Synchronisation des threads (ESync / FSync / NTSync)** : les primitives de synchronisation Windows ne correspondent pas directement à Linux. Proton a d'abord utilisé **ESync** (`eventfd`) puis **FSync** (`futex2`), et intègre désormais **NTSync** (pilote intégré dans le noyau Linux 6.14+ et dans SteamOS 3.7.20+) qui reproduit nativement la synchronisation NT dans le noyau pour réduire la latence CPU.
5. **Audio, médias et manettes** : traduction audio (FAudio / PulseAudio / PipeWire), décodage vidéo via GStreamer, et gestion unifiée des manettes via Steam Input.
6. **Écosystème & variantes** : en plus du Proton officiel (dépôt `ValveSoftware/Proton`), la communauté maintient **GE-Proton** (GloriousEggroll) qui intègre des correctifs plus récents et des codecs supplémentaires, ainsi que **ProtonDB** pour suivre la compatibilité par jeu.

**Sources mentionnées par le LLM :**
- Dépôt officiel Valve Proton : https://github.com/ValveSoftware/Proton
- Articles techniques & presse Linux : GamingOnLinux, Phoronix, TechPowerUp, Linux Journal, Dev.to, Wikipédia (Proton)
- Communauté : ProtonDB, forums Steam Community, Reddit (`r/linux_gaming`, `r/SteamDeck`)

### Discussion critique de la réponse

- Le LLM a généré une réponse qui explique brièvement et en détail ce que j'ai demandé. Il a même fait un diagramme que je n'ai pas demandé pour mieux expliquer. Il a ajouté aussi les sources utilisés lors de la recherche web. Les informations données me semble bons par rapport à ce que je connais mise à part l'explication des briques principales que je connais moins. Sinon, pour la description de Proton, c'est très cohérent.
---

## 2. Audit des citations
- Après avoir ouvert les sources citées par le LLM, le lien github explique dans le readme comment proton fonctionne et c'est avec cela qu'il a pu faire les briques principales. Cependant, le LLM ne m'a pas donnée les liens directes vers les sites web comme protondb, GamingOnLinux ou encore Reddit. Il a m'a juste donné le nom alors je dois faire une recherche sur le web avec cela sans savoir quels articles précisément il a utilisé. Le LLM n'a pas fait une recherche sur des documentations techniques mise à part le dépôt github. 
---

## 3. Comparaison méthodologique

### Deuxième modèle testé
- **Assistant / Modèle** : Antigravity — Gemini 3.8 Flash (Medium)
- **Mode actif** : Recherche web activée (`search_web`)
- **Date** : 30 novembre 2026
- **Prompt identique** : 
  > *Le sujet est l'outil de compatibilité Proton sur linux. Fait une recherche sur le web pour avoir une idée de ce que c'est et comment cela fonctionne en bref.*

#### Résumé de la réponse du second modèle
Le second modèle a également fourni une synthèse structurée avec un diagramme d'architecture mettant en évidence les flux suivants :
1. **Fondation Wine** : réimplémentation en espace utilisateur des DLL système Windows (Win32/Win64 vers appels système POSIX Linux), avec insistance sur les **préfixes Wine** isolés (`pfx` simulant un disque `C:` et une base de registre par jeu) et le support des anti-triches (Easy Anti-Cheat et BattlEye).
2. **Couche graphique DXVK & VKD3D-Proton** : traduction de Direct3D 9/10/11 (DXVK) et Direct3D 12 (VKD3D-Proton) vers l'API Vulkan bas niveau, soulignant l'évitement du goulot d'étranglement historique d'OpenGL.
3. **Sous-systèmes d'appoint** : audio via FAudio/WinePulse/PipeWire, gestion unifiée des contrôleurs via Steam Input/SDL (DirectInput/XInput), codecs vidéo via GStreamer, et mise en cache précompilée des shaders (*Shader Pre-caching*) pour éliminer le bégaiement graphique (*stuttering*).

---

### Analyse comparative : Modèle 1 (Gemini 4 Neon) vs Modèle 2 (Gemini 3.8 Flash)

| Critère d'évaluation | Modèle 1 (Gemini 4 Neon) | Modèle 2 (Gemini 3.8 Flash) |
| :--- | :--- | :--- |
| **Pédagogie & Structure** | Structure en 6 briques claires avec schéma en pipeline séquentiel. | Structure modulaire mettant en parallèle graphismes, audio et entrée utilisateur. |
| **Précision bas niveau (Noyau/CPU)** | **Supérieure** : détaille précisément la synchronisation multithread (`ESync`, `FSync` via futex2, et le pilote noyau `NTSync`). | Standard : mentionne la gestion multithread sans expliciter les modules d'ordonnancement noyau. |
| **Pratique & Écosystème de jeu** | Mentionne GE-Proton et la base communautaire ProtonDB. | **Supérieure sur les freins réels** : met en lumière les anti-triches (EAC, BattlEye) et le système de pré-mise en cache des shaders de Steam. |
| **Qualité des sources citées** | Noms de médias et forums pertinents (GamingOnLinux, Phoronix, ProtonDB), mais sans hyperliens précis vers les articles. | Sources web crawlées avec correspondances exactes, mais liens d'ancrage parfois redirigés via l'API de grounding. |

---

## 4. Source pivot

### Ressource de référence identifiée
La ressource centrale retenue comme source pivot est le dépôt GitHub officiel de Valve : **[ValveSoftware/Proton](https://github.com/ValveSoftware/Proton)**, en particulier :
- son **`README.md`** (vue d'ensemble du projet, options de configuration au lancement et instructions de compilation),
- ses **sous-modules Git** (`.gitmodules`, qui référencent directement les composants intégrés),
- son **[Wiki officiel](https://github.com/ValveSoftware/Proton/wiki)** (guides techniques, exigences matérielles/logicielles et journal des versions),
- ses **[Releases](https://github.com/ValveSoftware/Proton/releases)** (notes de version officielles détaillant les ajouts et correctifs récents).

Les informations trouvés dans ce dépôt concorde avec les recherches des LLM, on y retrouve les mêmes données cohérentes. 

---

## 5. Corpus pour les notes de cours

Voici les sources primaires que j'ai retenues pour rédiger les notes de cours :

- **[ValveSoftware/Proton](https://github.com/ValveSoftware/Proton)** : c'est le dépôt officiel de Valve. Je l'utilise comme base principale pour expliquer comment Proton fonctionne et comment ses composants sont assemblés.
- **[Documentation Steamworks (Proton)](https://partner.steamgames.com/doc/steamdeck/proton)** : documentation officielle de Valve pour expliquer l'intégration avec Steam, le Steam Deck et le support des anti-triches (EAC, BattlEye).
- **[Documentation WineHQ](https://gitlab.winehq.org/wine/wine/-/wikis/home)** : pour bien expliquer la base Wine, la traduction des appels Windows vers Linux et le fonctionnement des préfixes Wine.
- **[Dépôt officiel DXVK](https://github.com/doitsujin/dxvk)** et **[VKD3D-Proton](https://github.com/HansKristian-Work/vkd3d-proton)** : les deux dépôts officiels qui permettent d'expliquer la traduction graphique de DirectX (9 à 12) vers Vulkan.
- **[Spécification Vulkan (Khronos)](https://registry.khronos.org/vulkan/)** : référence officielle sur Vulkan pour expliquer pourquoi Proton passe par cette API plutôt qu'OpenGL.
- **[Documentation noyau Linux (`ntsync`)](https://docs.kernel.org/userspace-api/ntsync.html)** : source officielle du noyau Linux pour expliquer simplement la synchronisation des threads Windows sous Linux.

J'ai choisi ces sources parce que ce sont toutes des documentations officielles directement liées aux composants de Proton. Elles sont fiables, à jour et couvrent chaque partie importante de l'architecture sans passer par des articles secondaires.

---

## 6. Sources communautaires et veille continue

Pour suivre les nouveautés de Proton sans tomber uniquement sur du contenu promotionnel, voici les sources communautaires et techniques que je peux suivre :

- **Chaînes YouTube** : **[GamingOnLinux](https://www.youtube.com/@gamingonlinux)** (suivi indépendant des mises à jour de Proton et de SteamOS).
- **Sites spécialisés (avec flux RSS)** : **[Phoronix](https://www.phoronix.com/)** pour les nouvelles techniques et les tests de performance (Mesa, Vulkan, noyau Linux, Proton) et **[GamingOnLinux](https://www.gamingonlinux.com/)** pour les nouvelles quotidiennes.
- **Dépôts GitHub à suivre** : **[ValveSoftware/Proton](https://github.com/ValveSoftware/Proton/releases)** pour les versions officielles et **[GloriousEggroll/proton-ge-custom](https://github.com/GloriousEggroll/proton-ge-custom)** pour suivre les correctifs communautaires de GE-Proton.
- **Communauté et retours d'expérience** : **[ProtonDB](https://www.protondb.com/)** pour voir l'état réel de la compatibilité des jeux 

La communauté autour de Proton est très active, autant du côté des utilisateurs que des développeurs indépendants, ce qui montre que la technologie est bien vivante et continue d'évoluer rapidement.
