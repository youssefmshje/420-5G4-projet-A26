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

{{% expand title="Voir la réponse générée (Gemini 4 Neon)" %}}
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
{{% /expand %}}

### Discussion critique de la réponse

- Le LLM a généré une réponse qui explique brièvement et en détail ce que j'ai demandé. Il a même fait un diagramme que je n'ai pas demandé pour mieux expliquer. Il a ajouté aussi les sources utilisés lors de la recherche web. Les informations données me semble bons par rapport à ce que je connais mise à part l'explication des briques principales que je connais moins. Sinon, pour la description de Proton, c'est très cohérent.
---

## 2. Audit des citations
- Après avoir ouvert les sources citées par le LLM, le lien github explique dans le readme comment proton fonctionne et c'est avec cela qu'il a pu faire les briques principales. Cependant, le LLM ne m'a pas donnée les liens directes vers les sites web comme protondb, GamingOnLinux ou encore Reddit. Il a m'a juste donné le nom alors je dois faire une recherche sur le web avec cela sans savoir quels articles précisément il a utilisé. Le LLM n'a pas fait une recherche sur des documentations techniques mise à part le dépôt github. 
---

## 3. Comparaison méthodologique

### Deuxième modèle testé
- **Assistant / Modèle** : GLM-5.3-Flash
- **Mode actif** : Interface web
- **Date** : 30 novembre 2026
- **Prompt identique** : 
  > *Le sujet est l'outil de compatibilité Proton sur linux. Fait une recherche sur le web pour avoir une idée de ce que c'est et comment cela fonctionne en bref.*

#### Réponse du second modèle

{{% expand title="Voir la réponse du second modèle (GLM-5.3-Flash)" %}}
Voici un résumé de ce qu'est Proton et de son fonctionnement :
Qu'est-ce que Proton ?

Proton est un outil de compatibilité développé par Valve (avec des contributions de la communauté, notamment CodeWeavers) qui permet de faire tourner des jeux Windows sur Linux via Steam. Annoncé en août 2018, il est open source et disponible directement dans le client Steam : les utilisateurs n'ont qu'à cocher « Activer Steam Play » pour lancer des titres Windows normalement réservés à Windows.
Comment ça fonctionne ?

Proton repose sur plusieurs briques technologiques combinées :

    Wine : une couche de compatibilité historique qui traduit à la volée les appels système Windows vers des équivalents Linux, permettant d'exécuter des programmes Windows sans machine virtuelle.
    DXVK : un traducteur d'API graphiques qui convertit DirectX 9, 10 et 11 en Vulkan, l'API graphique native de Linux.
    VKD3D-Proton : l'équivalent pour DirectX 12, également traduit vers Vulkan.
    Des adaptations spécifiques : préchargement de bibliothèques, contrôle du版本 des dépendances, utilisation d'ESync/Fsync pour améliorer les performances, etc.

En pratique, Proton met tout cela ensemble dans un paquet intégré à Steam, avec des versionnages réguliers (ex. Proton 10.0, 9.0…) et des variantes comme Proton Experimental pour les derniers jeux.
Points importants

    Performances : contrairement à une émulation classique, la traduction d'API offre souvent des performances proches de Windows, parfois même meilleures.
    Anti-cheat : les jeux avec anti-triche au niveau noyau (ex. Easy Anti-Cheat, BattlEye) nécessitent que l'éditeur active le support Linux ; certains fonctionnent, d'autres non.
    ProtonDB : un site communautaire où les joueurs partagent des rapports de compatibilité et des astuces pour chaque jeu.
    Steam Deck : la console portable de Valve tourne sous SteamOS (Linux) et repose entièrement sur Proton — c'est un des grands moteurs de son développement.
    ProtonGE : une version alternative maintenue par la communauté (GloriousEggroll) avec des correctifs additionnels pour certains jeux.

En résumé, Proton est la couche de traduction « magique » de Valve qui a largement contribué à rendre le gaming sous Linux viable et grand public. Veux-tu que j'approfondisse un aspect en particulier (DXVK, anti-cheat, Steam Deck, installation…) ?
{{% /expand %}}

---

### Analyse comparative : Modèle 1 (Gemini 4 Neon) vs Modèle 2 (GLM-5.3-Flash)

| Critère | Modèle 1 (Gemini 4 Neon) | Modèle 2 (GLM-5.3-Flash) |
| :--- | :--- | :--- |
| **Clarté** | Très structuré avec un schéma visuel. | Simple à lire, style conversationnel sans schéma. |
| **Détails techniques** | Très complet (DLL, shaders, audio, manettes, `NTSync`). | Basique (Wine, DXVK, VKD3D, `ESync`/`Fsync`)|
| **Aspects pratiques** | Parle de GE-Proton, ProtonDB et Steam Deck. | Ajoute les **anti-triches** (EAC, BattlEye) et les versions de Proton. |
| **Sources** | Donne le lien GitHub officiel et des noms de sites. | Aucune source ni lien donné. |

**En résumé :** Le **Modèle 1** est meilleur pour comprendre comment Proton fonctionne en détail et vérifier l'information grâce aux sources. Le **Modèle 2** donne une bonne vue rapide pour un joueur (notamment sur les anti-triches), mais manque de précision et de sources.

---

## 4. Source pivot

### Ressource de référence identifiée
La ressource centrale retenue comme source pivot est le dépôt GitHub officiel de Valve : **[ValveSoftware/Proton](https://github.com/ValveSoftware/Proton)**, en particulier :
- son **`README.md`** (vue d'ensemble du projet, options de configuration au lancement et instructions de compilation),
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
