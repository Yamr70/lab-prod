# Architecture logique

## Contexte

Le projet repose sur un VPS KVM exécutant Proxmox VE, avec plusieurs conteneurs Debian. Le réseau privé est partagé : les zones ci-dessous sont **fonctionnelles**, pas des frontières réseau indépendantes.

| Composant | Rôle |
| --- | --- |
| Hyperviseur | Virtualisation, allocations de ressources, stockage, NAT et filtrage |
| Reverse proxy | Point d'entrée web HTTPS et répartition des demandes par nom d'hôte et chemin |
| Serveur web | Hébergement des pages et applications |
| Supervision | Zabbix Server, interface Apache et agents |
| Administration | Accès et outils d'administration |
| Messagerie | Matrix Synapse et PostgreSQL |

## Flux logiques

- Les requêtes HTTPS entrantes sont dirigées vers le reverse proxy.
- Le reverse proxy sélectionne le service interne en fonction de la configuration Nginx.
- Zabbix collecte les métriques de l'hyperviseur et de son serveur de supervision.
- Les conteneurs utilisent le réseau privé et les règles de NAT pour les sorties nécessaires.

## Limites

L'hyperviseur est le point commun de l'environnement : la perte de ce serveur peut rendre les services indisponibles. La séparation des conteneurs ne constitue pas à elle seule une isolation réseau. Le projet de segmentation future est distingué de l'existant.

Aucune adresse, règle de filtrage détaillée, route d'administration ou information d'authentification n'est publiée dans ce dépôt.
