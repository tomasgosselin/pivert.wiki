État au 13 décembre 2026, version 2.5.5. Cette page est établie à partir du code. Les essais sur de vraies installations sont en cours : une ligne « agit réellement » veut dire que PiVErt envoie la commande à l’hôte et relit le résultat, pas que chaque cas a été éprouvé sur le terrain. Les retours sont les bienvenus dans [les tickets](https://github.com/tomasgosselin/pivert/issues).

Quatre niveaux, pour ne pas confondre.

| Niveau | Ce que ça veut dire |
| --- | --- |
| **Agit** | Écrit sur le nœud Proxmox, dans un invité ou sur OPNsense, puis relit le résultat. |
| **Lit** | Affiche des données lues sur l’hôte. Rien n’est modifié. |
| **Local** | Dessin, projet ou export conservé sur ton poste. Aucun effet sur l’hôte. |
| **Simulation** | Bac à sable dans le navigateur, sans aucun hôte. |

## Agit réellement

Il faut un nœud connecté en SSH avec un profil mémorisé. Depuis la 2.5.5, chaque modification affiche un plan avant de s’exécuter : tu le relis, puis tu cliques sur **Appliquer**.

| Domaine | Ce que tu peux faire | Où |
| --- | --- | --- |
| Alimentation | Démarrer, arrêter proprement, redémarrer un CT ou une VM. | Instances → Gérer |
| Ressources | Cœurs, mémoire, swap des CT, démarrage automatique, agent QEMU. | Gérer → Ressources |
| Cartes réseau | Changer le bridge, le VLAN et le filtrage d’une carte, ajouter une carte. IPv4 et passerelle pour les CT. | Gérer → Réseau |
| Copies | Créer un snapshot, faire un clone complet. | Gérer → Snapshots et clone |
| Clés SSH | Ajouter une clé publique à un compte, dans un CT depuis l’hôte ou dans une VM par l’agent QEMU, sans écraser les clés existantes. Tester la connexion depuis ton poste. | Gérer → Clé SSH |
| Création | Créer un CT ou une VM à partir des médias du nœud. | Catalogue |
| Déploiement | Créer un CT, installer Docker, lancer une application et limiter qui peut y accéder. Pare-feu du CT, filtre dans le CT, règles OPNsense. Suivi étape par étape, reprise après échec. | Catalogue → Déployer une application |
| Docker | Conteneurs, images, journaux, projets Compose. Éditer, valider et appliquer le YAML. | CT et Docker |
| Consoles | Shell du nœud et des CT dans PiVErt. Les VM s’ouvrent dans la console Proxmox. | Shell et consoles |
| OPNsense | Enregistrer l’accès API dans le coffre chiffré. Créer une règle entrante TCP ou UDP sur un port, d’abord désactivée, puis l’activer. | Règles OPNsense |
| Suivi | Voir les opérations en cours et l’historique, avec leurs étapes et leurs erreurs. Le journal est conservé sur ton poste d’une session à l’autre. | Activité |
| Mises à jour | Détecter, vérifier et installer la nouvelle version Windows. | Mises à jour |

Le code de ces actions se trouve surtout dans [server/guests.mjs](https://github.com/tomasgosselin/pivert/blob/main/server/guests.mjs), [server/service-deploy.mjs](https://github.com/tomasgosselin/pivert/blob/main/server/service-deploy.mjs), [server/containers.mjs](https://github.com/tomasgosselin/pivert/blob/main/server/containers.mjs) et [server/opnsense.mjs](https://github.com/tomasgosselin/pivert/blob/main/server/opnsense.mjs).

## Lit seulement

- **Vue d’ensemble** et **Instances** : état, CPU, mémoire, cartes réseau, disques.
- **Topologie** et **Zones réseau** : les machines regroupées par bridge et VLAN.
- **Stockages** et **Pare-feu hôte** : options, compteurs de règles, politiques par défaut.

## Local, sans effet sur l’hôte

- **Exploration** : dessiner des zones et des cibles, comparer avec ce qui est observé.
- **Mon parc** : projets, versions, plan d’adressage, audit, rapports et exports.
- **Assistant** : il explique et conseille à partir de ce que tu partages. Il n’exécute aucune action pour l’instant.

## Simulation

**Ouvrir la simulation** propose un hôte fictif avec ses zones, un catalogue, le déplacement d’une machine entre zones et le plan de règles qui en découle. C’est la maquette de ce que PiVErt veut faire sur un vrai hôte. Voir [le périmètre du simulateur](https://github.com/tomasgosselin/pivert#périmètre-du-simulateur-de-déploiement).

## Pas encore

Ce que tu pourrais attendre et qui n’existe pas encore en réel. C’est le programme de [Cap et plan](Cap-et-plan).

- Déplacer une machine d’une zone à l’autre avec sa nouvelle adresse et ses règles de pare-feu.
- De vraies zones réseau, avec sous-réseau, passerelle et interface OPNsense. Aujourd’hui une zone se résume à un bridge et un VLAN.
- Créer ou modifier un bridge, un VLAN ou une interface OPNsense.
- Voir les règles qui concernent une machine, modifier ou supprimer une règle, utiliser des alias.
- Supprimer une machine, restaurer ou supprimer un snapshot, retirer une carte réseau, régler l’adresse d’une VM.
- Un assistant qui exécute les actions après approbation.

## Limites connues

- Une seule opération à la fois par machine. Les autres machines restent disponibles.
- Les erreurs sont classées par type, mais la sortie brute des commandes n’est pas affichée.
- Après un rechargement, le même onglet retrouve le profil actif. Après un arrêt de PiVErt, il faut reconnecter le nœud.
- Les plans, le journal Activité et l’inventaire complet de la 2.5.5 ont été vérifiés sur des hôtes simulés, pas encore sur une installation réelle.
- Les essais automatisés utilisent des hôtes et des pare-feu simulés.
