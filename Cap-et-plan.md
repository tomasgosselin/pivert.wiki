Mis à jour le 13 décembre 2026.

## Le cap

**Gérer son Proxmox VE facilement, au même endroit, pour de vrai.**

- Des écrans logiques et cohérents. Le même geste se fait de la même façon partout.
- Pouvoir changer les adaptateurs et les zones réseau d’une machine, et la déplacer d’une zone à l’autre en tenant compte des règles de pare-feu à modifier.
- À terme, c’est le modèle qui exécute les actions. L’interface montre l’état, fait approuver un plan et permet de suivre ce qui a été fait.
- Le plus simplement possible, mais pour de vrai.

## Pourquoi un recentrage

PiVErt est passé de la version 0.4 à la 2.5 en deux jours, en suivant [la feuille de route](https://github.com/tomasgosselin/pivert/blob/main/ROADMAP.md) comme une liste à cocher. Le résultat est large mais peu profond. Trois produits cohabitent dans le même menu.

- **La simulation**, l’idée d’origine : des zones, un catalogue, des déplacements, un plan de règles. Tout reste dans le navigateur.
- **La cartographie** : relevés, projets, versions, rapports, audit. Elle lit et documente, elle n’agit pas.
- **La gestion réelle par SSH** : la plus récente, celle qui compte. Voir [Ce qui fonctionne](Ce-qui-fonctionne).

Sur une vraie installation, les actions existent, mais elles sont dispersées, le suivi est pauvre et le parcours le plus attendu, déplacer une machine avec ses règles, n’existe que dans la simulation. La feuille de route recense des fonctions présentes dans le code, pas des parcours éprouvés.

## Principes

1. **Un seul modèle.** L’hôte, ses zones, ses machines, leurs accès. Un vocabulaire de gestion, pas de cartographie.
2. **Un seul chemin d’action.** Chaque opération produit un plan, s’applique étape par étape avec vérification, et revient en arrière quand c’est possible. Les boutons et l’assistant utilisent les mêmes opérations.
3. **Un seul suivi.** Un panneau Activité avec ce qui est en cours et ce qui a été fait, conservé d’une session à l’autre, avec des erreurs compréhensibles.
4. **Une seule façon de confirmer.** Le plan s’affiche, tu l’appliques.
5. **La profondeur avant la largeur.** Pas de nouvelle page tant que le plan n’est pas terminé.

## Le plan

Chaque phase est livrable seule. Elle est terminée quand elle a été faite sur une vraie installation et que l’état dans Proxmox ou OPNsense correspond.

| Phase | Contenu | État |
| --- | --- | --- |
| 1 · Socle | Une couche d’opérations unique, un journal conservé sur disque, le panneau Activité, des erreurs lisibles, un inventaire complet dès la connexion, l’actualisation automatique après chaque action. | Livré en 2.5.5, à éprouver sur une installation réelle |
| 2 · Navigation | Un menu limité à ce qui agit : Vue d’ensemble, Instances, Réseau, Pare-feu, Applications, Activité, Réglages. Une seule fiche par machine. | À faire |
| 3 · Assistant avec outils | L’assistant lit librement et propose des plans que tu approuves avant exécution. | À faire |
| 4 · Zones réelles | Une zone = bridge, VLAN, sous-réseau, passerelle, interface OPNsense. Une seule page Réseau. | À faire |
| 5 · Pare-feu | Voir les règles qui concernent une machine. Créer, modifier, supprimer, activer. | À faire |
| 6 · Déplacer une machine | Changer de zone en une opération, avec la nouvelle adresse et les règles qui suivent. | À faire |
| 7 · Cycle de vie | Supprimer une machine, restaurer et supprimer un snapshot, retirer une carte, agrandir un disque. | À faire |
| 8 · Créer une zone | Bridge ou VLAN côté Proxmox, interface côté OPNsense. La phase la plus délicate. | À faire |

Les trois premières phases portent le changement de cap. Une fois les opérations et le journal en place, l’assistant peut agir sur ce qui fonctionne déjà.

## Deux parcours de référence

Toute évolution doit les garder utilisables.

**Déployer une application.** Choisir l’application, nommer le CT, choisir sa zone et qui peut y accéder. PiVErt crée le CT, installe Docker, pose les règles et démarre le service. Ce parcours existe déjà.

**Déplacer une machine vers une autre zone.** C’est l’objectif de la phase 6.

1. PiVErt lit la configuration de la machine, sa zone actuelle et la zone visée.
2. Il propose une adresse libre et la passerelle de la nouvelle zone, et liste les règles qui citent l’ancienne adresse.
3. Tu vois le plan : carte réseau, adresse, règles créées, modifiées et retirées.
4. Il applique dans l’ordre, vérifie que la machine joint sa passerelle, bascule les règles et relit le tout.
5. En cas d’échec, il remet la carte d’origine et retire ce qu’il avait préparé.

## Choix retenus pour le recentrage

Ces choix restent révisables.

- Les pages de cartographie, de parc et de simulation seront rangées derrière une entrée « Labo », sans être supprimées.
- Le mode équipe, avec ses rôles et ses connexions LDAP et OpenID Connect, reste en l’état pendant le recentrage. La priorité va à l’usage personnel sur le poste.
- L’assistant lira librement. Chaque écriture passera par un plan approuvé. La compatibilité de la connexion ChatGPT avec l’appel d’outils reste à vérifier au début de la phase 3.

Ton avis compte : [ouvre un ticket](https://github.com/tomasgosselin/pivert/issues) si l’une de ces fonctions t’est utile.
