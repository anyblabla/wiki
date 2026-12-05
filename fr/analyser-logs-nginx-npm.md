---
title: Analyser les journaux Nginx et Nginx Proxy Manager en ligne de commande
description: >-
  Mettre en place un format de log étendu et utiliser un script Bash interactif
  pour repérer les bots, les scans et les anomalies HTTP.
published: true
date: '2026-12-05T20:33:52.889Z'
tags:
  - nginx
  - npm
  - logs
  - sécurité
  - bash
  - fail2ban
editor: markdown
dateCreated: '2026-12-05T15:44:26.931Z'
---

Les journaux d'accès par défaut de Nginx ou Nginx Proxy Manager (NPM) manquent souvent d'informations utiles pour trier rapidement le trafic : nom de domaine appelé (vhost), code pays GeoIP ou temps de réponse amont.

Ce guide explique comment configurer un format de journal personnalisé et utiliser un script Bash interactif pour analyser un fichier de logs en une passe, repérer les robots de scraping et vérifier les erreurs HTTP.

---

## Prérequis : le format de journal `proxy_geo`

Le script d'analyse s'appuie sur des marqueurs précis (`[Client ...]`, `[yes/no XX]`, `[vhost]`). Il ne fonctionnera pas sur un fichier `access.log` standard non modifié.

Dans le contexte `http` de Nginx (par exemple via `/data/nginx/custom/http_top.conf` sur Nginx Proxy Manager), déclare le format suivant :

```nginx
log_format proxy_geo '[$time_local] [Client $remote_addr] '
                     '[$allowed_country $geoip2_data_country_code] '
                     '[$host] "$request" $status '
                     '$request_time $upstream_response_time '
                     '"$http_referer" $server_protocol '
                     '$body_bytes_sent "$http_user_agent"';

access_log /data/logs_geo/global_access_geo.log proxy_geo;
```

> **Note :** Si tu n'utilises pas de module GeoIP2, tu peux remplacer la variable `[$allowed_country $geoip2_data_country_code]` par une valeur fixe comme `[yes --]` afin de conserver la structure attendue par les expressions régulières du script.

---

## Installation du script d'analyse

Le code complet est hébergé sur le [dépôt Opengist analyse-logs-npm](https://opengist.blablalinux.be/BlablaLinux/analyse-logs-npm).

> **Note :** Par mesure de sécurité contre le scraping, les requêtes directes via `curl` ou `wget` sont bloquées sur cette instance Opengist. Récupère le script via `git` ou depuis ton navigateur.

### Option 1 — Via Git

```bash
git clone [https://opengist.blablalinux.be/BlablaLinux/analyse-logs-npm.git](https://opengist.blablalinux.be/BlablaLinux/analyse-logs-npm.git)
sudo cp analyse-logs-npm/analyse-logs-npm.sh /usr/local/bin/analyse-logs-npm.sh
sudo chmod +x /usr/local/bin/analyse-logs-npm.sh
```

### Option 2 — Téléchargement depuis le navigateur

1. Récupère le fichier via le [lien de téléchargement direct de analyse-logs-npm.sh](https://opengist.blablalinux.be/BlablaLinux/analyse-logs-npm/download/HEAD/analyse-logs-npm.sh).
2. Déplace-le vers `/usr/local/bin/analyse-logs-npm.sh` et rends-le exécutable :

```bash
sudo mv ~/Téléchargements/analyse-logs-npm.sh /usr/local/bin/analyse-logs-npm.sh
sudo chmod +x /usr/local/bin/analyse-logs-npm.sh
```

### Personnalisation

Ouvre `/usr/local/bin/analyse-logs-npm.sh` pour adapter les trois variables en haut du fichier selon ton infrastructure :

* `DEFAULT_LOG` : chemin par défaut vers ton journal global (ex. `/root/npm/data/logs_geo/global_access_geo.log`).
* `BANNED_PREFIXES` : préfixes IPv4 (expressions régulières PCRE) que tu bloques déjà et dont tu veux mesurer le volume.
* `LEGIT_IGNORE_REGEX` : motifs d'URL ou de User-Agents légitimes à masquer dans le classement des requêtes `200` (fédération Fediverse/Matrix, sondes de monitoring, moteurs de recherche autorisés).

---

## Utilisation

Lance le script sans argument pour lire le fichier par défaut, ou passe le chemin d'un extrait de journal en paramètre :

```bash
analyse-logs-npm.sh /chemin/vers/extrait_logs.txt
```

Le menu interactif propose 9 vues ciblées :

1. **Analyse complète en une passe :** affiche toutes les statistiques d'un coup (utile pour exporter un rapport).
2. **Volume, plage horaire, IPv6 & codes HTTP :** donne la taille du fichier, la part d'IPv6 et la répartition des statuts (`200`, `403`, `404`, `429`, `499`, `502`...).
3. **Top 15 Vhosts :** identifie les sous-domaines les plus sollicités.
4. **Top 15 IP :** liste les adresses les plus actives avec le vhost ciblé et un exemple de requête.
5. **Blocages actifs :** sépare les `403` issus de règles applicatives/User-Agents des blocages purement géographiques (`[no XX]`).
6. **Top 30 User-Agents sur les `200` :** fait ressortir les aspirateurs qui passent encore entre les mailles du filet.
7. **Erreurs HTTP (`400`, `401`, `429`, `499`, `502`) :** regroupe les anomalies par sous-domaine et affiche les premières lignes en erreur.
8. **Inspecter une IP précise :** détaille les URL et User-Agents d'une adresse suspecte repérée dans le Top 15.
9. **Inspecter un sous-domaine précis :** isole le trafic d'un seul service.

---

## Limites et garde-fous

Avant de bloquer une adresse IP ou un User-Agent repéré par le script, vérifie toujours le contexte :

* **Beaucoup de requêtes ne signifie pas forcément un bot :** le visionnage d'une vidéo en streaming (segments HLS en HTTP `206`), la synchronisation d'un client mobile ou le chargement d'une application web en mode développement génèrent plusieurs centaines de requêtes légitimes en quelques minutes.
* **Trafic fédéré :** si tu héberges Mastodon, PeerTube, Pixelfed ou Matrix, les serveurs distants effectuent des requêtes fréquentes sur `/inbox`, `/_matrix/federation` ou les flux RSS/API. Ne bloque jamais leurs User-Agents.
* **Un code `200` sur une URL sensible n'est pas toujours une fuite :** de nombreuses applications web modernes (SPA) renvoient leur page d'accueil avec un code `200` et une taille d'octet identique pour toute URL inconnue. Vérifie la colonne `body_bytes_sent` avant de conclure à un accès non autorisé.
* **Attention aux plages IP partagées :** évite de bannir des sous-réseaux `/16` entiers d'opérateurs grand public ou de fournisseurs cloud hébergeant des instances fédérées légitimes sans preuve d'abus massif.

---

> **Auteur** : ce guide est proposé par **Amaury aka BlablaLinux**. Retrouvez tous mes services sur [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
