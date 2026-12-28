# LAB PROD

> Infrastructure Linux virtualisée | Publication HTTPS | Exploitation et supervision

**Projet personnel** · Novembre 2026 – en cours · Proxmox VE, Debian, Nginx, Zabbix

## Contexte

J'ai mis en place une plateforme personnelle afin d'héberger plusieurs services et de les exploiter dans des conditions proches d'un environnement de production. L'objectif est de centraliser l'administration, les accès web sécurisés et la supervision tout en séparant les services par fonction.

## Architecture réalisée

L'infrastructure repose sur un VPS KVM (8 vCPU, 32 Go de RAM, 250 Go SSD) exécutant Proxmox VE. Les services sont répartis dans des conteneurs LXC Debian. Un réseau privé commun permet les échanges internes et un NAT assure la connectivité nécessaire.

```mermaid
flowchart TB
    U["Utilisateurs / Internet"] --> HTTPS["Accès HTTPS"]
    subgraph LAB["LAB PROD · Proxmox VE"]
        direction TB
        FW["Pare-feu et NAT de l'hyperviseur"] --> RP["Reverse proxy Nginx · TLS"]
        subgraph LAN["Réseau privé commun"]
            RP --> WEB["Services web / portfolio"]
            RP --> MATRIX["Messagerie Matrix"]
            RP --> MON["Interface de supervision"]
            ADM["Administration"]
            MON["Zabbix Server"] -. "Collecte agents" .-> H["Hyperviseur"]
            MON -. "Collecte locale" .-> MON
        end
    end
    HTTPS --> FW
```

Le réseau représenté est le réseau logique existant, non une DMZ isolée ou une segmentation VLAN déployée. Les adresses, noms internes et règles exactes sont volontairement omis.

## Services et réalisations

| Brique | Mise en œuvre |
| :--- | :--- |
| Virtualisation | Proxmox VE, conteneurs LXC Debian, gestion des ressources et des stockages |
| Publication | Nginx en reverse proxy, DNS, certificats Let's Encrypt, HTTPS |
| Accès | Administration SSH par clé, comptes d'administration, filtrage réseau |
| Supervision | Zabbix Server et interface web, agents Linux, templates, métriques système et interfaces réseau |
| Applications | Hébergement du portfolio et services personnels dont Matrix Synapse |

## Exploitation

- Diagnostic des incidents de collecte Zabbix : service, port d'écoute, connectivité TCP, filtrage réseau.
- Lecture des journaux SSH et vérification des authentifications ; distinction entre échec public et connexion réussie.
- Analyse des redirections HTTPS et des virtual hosts du reverse proxy pour identifier la provenance d'une réponse par défaut.
- Suivi de l'état des services et des ressources Linux.

[Consulter le cahier d'exploitation](docs/exploitation.md) · [Consulter l'architecture et ses limites](docs/architecture.md)

## État et pistes d'évolution

| État | Périmètre |
| :--- | :--- |
| Réalisé | Hyperviseur, réseau privé, reverse proxy, TLS, services web, serveur Zabbix et intégration de l'hyperviseur et du serveur de supervision |
| Expérimenté | Métriques personnalisées LXC et diagnostic de collecte |
| À consolider | Supervision avancée du stockage, intégration complète des métriques LXC, tests de notification |
| Évolution envisagée | Segmentation réseau, déploiement automatisé des agents, sauvegarde externe vérifiée et restauration testée |

Les évolutions envisagées ne sont pas présentées comme déjà déployées. Les éléments de ce dépôt documentent l'environnement observé en décembre 2026 ; le fonctionnement courant peut évoluer.

## Documentation

- [Architecture logique et responsabilités](docs/architecture.md)
- [Cahier d'exploitation et procédures de diagnostic](docs/exploitation.md)
- [Validation et limites](docs/validation.md)

Dépôt public documentaire. Les exemples sont adaptés pour la lecture et ne sont pas un export intégral de l'infrastructure active.
