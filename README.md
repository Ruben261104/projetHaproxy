Présentation

Ce projet consiste à déployer automatiquement une infrastructure web simple à l’aide d’Ansible.
L’architecture comprend :

deux serveurs web Nginx,

un serveur HAProxy servant de load balancer.

L’objectif est d’automatiser entièrement le déploiement, sans configuration manuelle, en respectant les bonnes pratiques DevOps (idempotence, rôles, templates).

Architecture
Client → HAProxy → web1 / web2


HAProxy reçoit les requêtes HTTP

Il répartit la charge entre les deux serveurs web

Chaque serveur web répond avec son propre contenu

Arborescence du projet
ProjetHAProxy/
│
├── ansible.cfg
│   └── Configuration globale d’Ansible (chemins, inventaire, options)
│
├── inventories/
│   └── production/
│       └── hosts
│           └── Inventaire Ansible (groupes webservers / loadbalancers)
│
├── group_vars/
│   └── all.yml
│       └── Variables globales du projet (ports, nom de l’application)
│
├── playbooks/
│   ├── common.yml
│   │   └── Playbook commun à toutes les machines
│   │
│   ├── web.yml
│   │   └── Playbook pour les serveurs web
│   │
│   └── lb.yml
│       └── Playbook pour le serveur HAProxy
│
├── site.yml
│   └── Playbook principal lançant tout le déploiement
│
├── roles/
│   ├── common/
│   │   └── Installation des paquets de base
│   │
│   ├── webserver/
│   │   ├── tasks/
│   │   │   └── Installation et configuration de Nginx
│   │   ├── handlers/
│   │   │   └── Redémarrage de Nginx si nécessaire
│   │   ├── templates/
│   │   │   ├── nginx.conf.j2
│   │   │   └── index.html.j2
│   │   └── defaults/
│   │
│   └── haproxy/
│       ├── tasks/
│       │   └── Installation et configuration de HAProxy
│       ├── handlers/
│       │   └── Redémarrage de HAProxy
│       ├── templates/
│       │   └── haproxy.cfg.j2
│       └── defaults/
│
├── .gitignore
│   └── Exclusion des fichiers sensibles (clés, environnements)
│
└── README.md

Description des rôles
Rôle common

Mise à jour du système

Installation des paquets de base (vim, curl, git…)

Rôle webserver

Installation de Nginx

Déploiement de la configuration via template

Déploiement d’une page HTML personnalisée

Démarrage automatique du service

Chaque serveur affiche son nom pour visualiser le load balancing.

Rôle haproxy

Installation de HAProxy

Configuration du frontend HTTP

Configuration du backend vers web1 et web2

Mise en place de health checks

Démarrage automatique du service

Déploiement

Le déploiement complet se fait avec une seule commande :

ansible-playbook site.yml


Cette commande :

configure toutes les machines,

installe les services,

rend l’infrastructure immédiatement fonctionnelle.

Tests

Accès HTTP via l’IP du serveur HAProxy

Rafraîchissement de la page → alternance web1 / web2

Arrêt d’un serveur web → le service reste disponible
