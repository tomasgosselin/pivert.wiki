# PiVErt

**Gérer son Proxmox VE facilement, au même endroit, pour de vrai.**

PiVErt est une application locale pour Windows x64, sous licence AGPL-3.0. Elle se connecte à ton nœud Proxmox VE en SSH et à ton pare-feu OPNsense par son API. Tu pars d’une machine ou d’un service, tu vois son état, tu agis et tu contrôles le résultat sans changer d’outil.

> **Projet jeune, en plein recentrage.** PiVErt a grandi très vite et s’est éparpillé. Certaines pages agissent réellement sur l’hôte, d’autres ne font que lire, dessiner ou simuler. Ce wiki dit lesquelles, et où va le projet.

## Par où commencer

| Tu veux… | Va voir |
| --- | --- |
| Savoir ce qui marche vraiment aujourd’hui | [Ce qui fonctionne](Ce-qui-fonctionne) |
| Comprendre la direction et l’ordre des travaux | [Cap et plan](Cap-et-plan) |
| Installer et connecter ton nœud | [Démarrage rapide du README](https://github.com/tomasgosselin/pivert#démarrage-rapide-sur-windows-x64) |
| Administrer un nœud pas à pas | [Guide de gestion](https://github.com/tomasgosselin/pivert/blob/main/docs/distribution.md#administrer-un-nœud) |
| Suivre les versions | [Journal des versions](https://github.com/tomasgosselin/pivert/blob/main/CHANGELOG.md) |

## En deux minutes

1. Télécharge [la dernière version stable](https://github.com/tomasgosselin/pivert/releases/latest) et installe le MSI.
2. Dans **Vue d’ensemble**, choisis **Connexion SSH**. Vérifie l’empreinte du nœud et utilise une clé de ton agent SSH ou du coffre chiffré de PiVErt.
3. Dans **Instances**, clique sur **Gérer** pour démarrer ou arrêter une machine, changer ses ressources ou son réseau, ajouter une clé SSH, prendre un snapshot.
4. Dans **Catalogue**, **Déployer une application** crée un CT, y installe Docker et pose les règles d’accès Proxmox et OPNsense.

Tu peux aussi tout essayer sans hôte avec **Ouvrir la simulation**, en bas du menu. Rien de ce que tu y fais ne touche une vraie machine.

## L’idée

- **Un seul endroit.** L’hôte, ses zones réseau, ses machines et leurs accès.
- **Des gestes cohérents.** Voir le plan, l’approuver, suivre le résultat, de la même façon partout.
- **Pour de vrai.** Une action affichée est une action exécutée et relue sur l’hôte. Un dessin ou une simulation est annoncé comme tel.
- **Un assistant qui agit.** À terme, tu demandes, le modèle propose un plan, tu l’approuves, il l’exécute avec les mêmes opérations que les boutons.

## Participer

- Un bug ou une idée ? [Ouvre un ticket](https://github.com/tomasgosselin/pivert/issues) avec des données fictives.
- Avant de contribuer, lis [le guide de contribution](https://github.com/tomasgosselin/pivert/blob/main/CONTRIBUTING.md) et [Cap et plan](Cap-et-plan).
- Dis toujours ce que tu as testé sur un vrai hôte et ce qui ne l’a été que sur des données simulées. C’est l’information la plus utile pour le projet.
- Pour un problème de sécurité, suis [SECURITY.md](https://github.com/tomasgosselin/pivert/blob/main/SECURITY.md).
