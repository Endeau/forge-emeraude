# Forge Émeraude

Mods Valheim faits maison pour le serveur **Rêve Émeraude**. Ils sont publiés sur Thunderstore sous l'équipe
[Emeraude](https://thunderstore.io/c/valheim/p/Emeraude/) et s'installent avec r2modman.

Chaque mod a son propre dépôt, avec son code et l'historique de ses versions : cette page les rassemble.

## Les mods

| Mod | Version | Ce qu'il fait | Où l'installer |
|---|---|---|---|
| [emeraude-admin](https://github.com/Endeau/emeraude-admin) | 1.5.0 | Journal par joueur sur le serveur et commandes `adm:` (téléportation, objets, dieu, fantôme, vol…), aussi depuis le serveur | serveur + joueurs |
| [emeraude-sanctuaire](https://github.com/Endeau/emeraude-sanctuaire) | 1.1.0 | Statue émeraude : pas de monstres ni de raids dans son rayon | serveur + joueurs |
| [emeraude-prestige](https://github.com/Endeau/emeraude-prestige) | 1.0.1 | Les monstres ignorent un joueur dont l'armure a un biome d'avance | serveur + joueurs |
| [emeraude-coffres](https://github.com/Endeau/emeraude-coffres) | 1.4.1 | Complète Craft From Containers : ingrédients au choix, x10 / Tout, portée imposée par le serveur, panneau ouvert jusqu'à 8 m | serveur + joueurs |
| [emeraude-bois-resine](https://github.com/Endeau/emeraude-bois-resine) | 1.4.0 | Pièces en bois résiné qui ne s'usent plus à la pluie | serveur + joueurs |
| [emeraude-montures](https://github.com/Endeau/emeraude-montures) | 1.2.0 | Réglages de Mount Up Restored : montures permises (drake compris), vie, caméra | serveur + joueurs |
| [emeraude-repos](https://github.com/Endeau/emeraude-repos) | 1.0.0 | Buff Reposé 1,5 fois plus long | joueurs |
| [emeraude-minerais](https://github.com/Endeau/emeraude-minerais) | 1.1.0 | Compteurs de minerai par joueur pour le classement Discord | serveur + joueurs |
| [emeraude-deconstruction](https://github.com/Endeau/emeraude-deconstruction) | 1.2.0 | Déconstruire bateaux et charrettes au marteau | serveur + joueurs |
| [emeraude-construction](https://github.com/Endeau/emeraude-construction) | 1.1.0 | Retour arrière remet la pièce en position par défaut (rotation et accroche) ; lumières au charbon, Q éteint ou rallume les feux du marteau | joueurs |
| [emeraude-bucheron](https://github.com/Endeau/emeraude-bucheron) | 1.0.0 | Résine et graines garanties sur les grands arbres | serveur + joueurs (en test) |
| [emeraude-faune](https://github.com/Endeau/emeraude-faune) | 1.7.1 | Lord Reto et les lieux de Dyrnwyn (fragments, monument, murs) reviennent après 2 h, fragments ordinaires ; drakes apprivoisables et montables, ordres suis / reste / promène sur E, Y pour « reste », ordre gardé à la descente, 10 fois plus de vie apprivoisés ; Butin réglable en config (lox, loups, poils de Fenris, œil de nain gris garanti), petits étoilés, lox étoilé teinté, jeton de prime en fer revendu 50 pièces, cages de pêche sans restriction de biome, une tentative toutes les 5 minutes avec une chance sur deux | serveur + joueurs |
| [emeraude-carte](https://github.com/Endeau/emeraude-carte) | 1.0.0 | Table de cartographie sans épingles, tous les portails visibles sur la carte | serveur + joueurs |
| [emeraude-combat](https://github.com/Endeau/emeraude-combat) | 1.3.0 | Un chiffre de dégâts par type sur les créatures, chacun dans sa couleur ; la pénalité de vitesse de l'équipement ne coûte plus de stamina ; moins de recul en parade et en blocage ; uniques d’Epic Loot au maximum | joueurs |

Chaque dépôt a son `README.md` (fonctionnement, réglages) et son `thunderstore/CHANGELOG.md` (détail des versions).

## Compiler et publier

Chaque mod se construit seul, depuis son dépôt :

```bash
./build.sh     # compile et fabrique dist/<Mod>-<version>.zip
./publish.sh   # build puis publication sur Thunderstore
```

Il faut le SDK .NET (9, dans `~/.local/opt/dotnet-9` par défaut), Valheim et un profil r2modman avec BepInEx :
`build.sh` copie les DLL du jeu et de BepInEx dans `lib/`, qui n'est pas versionné. Les chemins se changent avec
`VALHEIM_MANAGED` et `BEPINEX_CORE`. `publish.sh` lit le jeton de l'équipe Thunderstore dans `.env`
(`THUNDERSTORE_TOKEN=…`, jamais commité).

## Journal des versions

Un commit par version, dans le dépôt du mod. Toutes les sorties, dans l'ordre :

| Date | Commit |
|---|---|
| 12/11 | emeraude-admin 1.2.0 : journal des joueurs et commandes admin |
| 12/11 | emeraude-admin : publication sous l'équipe Thunderstore Emeraude |
| 12/11 | emeraude-admin 1.3.0 : anglais par défaut, français en option |
| 17/11 | emeraude-sanctuaire 1.1.0 : statue émeraude contre les monstres et les raids |
| 18/11 | emeraude-prestige 1.0.1 : les monstres ignorent les joueurs bien équipés |
| 23/11 | emeraude-coffres 1.4.0 : fabrication depuis les coffres, portée imposée par le serveur |
| 23/11 | emeraude-bois-resine 1.1.0 : bois résiné qui ne pourrit plus |
| 23/11 | emeraude-montures 1.1.0 : réglages des montures de Mount Up Restored |
| 23/11 | emeraude-repos 1.0.0 : buff Reposé 1,5 fois plus long |
| 23/11 | emeraude-admin 1.4.0 : 16 nouvelles commandes admin, hôte solo ciblable |
| 23/11 | emeraude-minerais 1.1.0 : compteurs de minerai par joueur pour le classement |
| 23/11 | emeraude-admin 1.4.2 : dieu et fantôme gardés après la mort, adm:degats |
| 23/11 | emeraude-deconstruction 1.2.0 : déconstruire bateaux et charrettes au marteau |
| 23/11 | emeraude-construction 1.0.0 : Retour arrière remet l'accroche automatique |
| 24/11 | emeraude-bucheron 1.0.0 : résine et graines garanties sur les grands arbres |
| 24/11 | emeraude-bois-resine 1.2.0 : pentes, poutres en biais et toits de chaume résinés |
| 24/11 | emeraude-bois-resine 1.3.0 : pièces 67° résinées |
| 25/11 | emeraude-admin 1.5.0 : commandes depuis le serveur, dons aux joueurs absents |
| 26/11 | emeraude-faune 1.0.0 : butin des lox et des loups, poils de Fenris, petits étoilés et lox étoilé teinté |
| 26/11 | emeraude-bois-resine 1.4.0 : fenêtre, clôture et portillon en bois résiné |
| 26/11 | emeraude-construction 1.0.0 : Retour arrière remet la pièce en position par défaut |
| 28/11 | emeraude-coffres 1.4.1 : panneau des coffres fermé à 8 m au lieu de 4 m |
| 30/11 | emeraude-faune 1.1.0 : œil de nain gris garanti |
| 30/11 | emeraude-faune 1.2.0 : butin réglable par une liste en config |
| 30/11 | emeraude-faune 1.2.1 : la liste de butin se relit vraiment à chaud sur le serveur |
| 01/12 | emeraude-combat 1.0.0 : un chiffre de dégâts par type sur les créatures |
| 02/12 | emeraude-combat 1.1.0 : la pénalité de vitesse de l'équipement ne coûte plus de stamina |
| 03/12 | emeraude-faune 1.3.0 : prix de revente réglables, jeton de prime en fer à 50 pièces |
| 04/12 | emeraude-faune 1.4.0 : les cages de Fish Attractor attrapent tout poisson de leur appât |
| 05/12 | emeraude-faune 1.5.0 : cages de pêche toutes les 5 minutes, une chance sur deux, rattrapage des tentatives manquées |
| 07/12 | emeraude-construction 1.1.0 : lumières au charbon, Q éteint ou rallume les feux du marteau |
| 07/12 | emeraude-combat 1.2.0 : moins de recul en parade et en blocage |
| 07/12 | emeraude-faune 1.5.1 : les cages ne restent plus bloquées après un redémarrage |
| 09/12 | emeraude-carte 1.0.0 : table de cartographie sans épingles, portails visibles sur la carte |
| 09/12 | emeraude-faune 1.6.0 : drakes apprivoisables et montables |
| 09/12 | emeraude-faune 1.6.1 : ordres E pour les drakes, drake apprivoisé 10 fois plus solide |
| 09/12 | emeraude-montures 1.2.0 : le drake peut être monté |
| 10/12 | emeraude-combat 1.3.0 : les uniques d'Epic Loot ont tous leurs effets au maximum |
| 14/12 | emeraude-faune 1.7.1 : le drake garde son ordre à la descente, Y le met en « reste » |
| 10/12 | emeraude-faune 1.7.0 : Lord Reto et les lieux de Dyrnwyn reviennent après 2 h, fragments ordinaires, drakes jusqu’à 6 |

Pour une nouvelle version : un commit `<mod> <version> : <ce qui change>` dans le dépôt du mod, avec le détail dans le corps du message, et une ligne de plus ici.
