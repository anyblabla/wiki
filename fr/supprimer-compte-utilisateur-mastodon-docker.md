---
title: Supprimer définitivement un compte utilisateur sur Mastodon (Docker)
description: >-
  Guide pratique pour supprimer proprement un compte local sur une instance
  Mastodon sous Docker avec tootctl et nettoyer les entrées fantômes via la
  console Rails.
published: true
date: '2026-11-29T18:37:41.374Z'
tags:
  - mastodon
  - docker
  - administration
  - auto hébergement
  - fediverse
  - rails
editor: markdown
dateCreated: '2026-11-29T18:37:41.374Z'
---

# Supprimer définitivement un compte utilisateur sur Mastodon (Docker)

Sur une instance Mastodon, une simple suspension depuis l'interface web conserve le compte dans la liste d'administration. Pour supprimer complètement un compte local, il faut passer par la ligne de commande.

⚠️ **Attention :** Il ne faut jamais supprimer un compte directement en SQL dans la base de données PostgreSQL. Mastodon utilise de nombreuses tables liées et déclenche des tâches en arrière-plan (suppression des médias, envoi des notifications de suppression aux autres instances fédérées, nettoyage du cache Redis).

## 1. Supprimer le compte avec `tootctl`

La méthode officielle consiste à utiliser l'outil `tootctl` directement dans le conteneur web de Mastodon (nommé `mastodon-web` dans cet exemple).

Pour supprimer un seul compte :

```bash
docker exec -it mastodon-web bin/tootctl accounts delete nom_utilisateur
```

Pour supprimer plusieurs comptes d'un coup avec une boucle :

```bash
for user in utilisateur1 utilisateur2 utilisateur3; do
  docker exec -it mastodon-web bin/tootctl accounts delete "$user"
done
```

La commande transmet la demande à **Sidekiq**, qui se charge de purger les messages et les données du compte en arrière-plan.

## 2. Comprendre et vérifier les entrées fantômes

Une fois la suppression terminée, les messages, l'adresse e-mail et l'adresse IP disparaissent, mais le nom du compte reste visible dans l'interface d'administration (`Modération > Comptes`).

C'est un comportement normal de Mastodon : il conserve une entrée fantôme (*tombstone*) sans utilisateur associé pour bloquer l'identifiant et indiquer aux autres serveurs fédérés que le profil n'existe plus.

Pour vérifier que ces comptes n'ont plus d'utilisateur actif associé, lance cette commande :

```bash
docker exec mastodon-web bin/rails runner '
  %w[utilisateur1 utilisateur2 utilisateur3].each do |u|
    a = Account.find_local(u)
    puts "#{u}: account=#{!a.nil?}, user=#{!a&.user.nil?}"
  end
'
```

Le résultat doit afficher `account=true, user=false` pour chaque compte supprimé.

## 3. Nettoyer l'interface d'administration

Si tes inscriptions sont fermées et que tu souhaites retirer ces lignes de ton tableau de bord, tu peux supprimer les entrées fantômes via la console Rails.

La condition `a.user.nil?` garantit qu'aucun compte actif (comme ton compte administrateur) ne sera touché :

```bash
docker exec mastodon-web bin/rails runner '
  %w[utilisateur1 utilisateur2 utilisateur3].each do |u|
    a = Account.find_local(u)
    if a && a.user.nil?
      a.destroy!
      puts "Entrée fantôme supprimée : #{u}"
    end
  end
'
```

Il ne reste plus qu'à rafraîchir la page `Modération > Comptes` de ton instance pour constater que les comptes ont totalement disparu.

> **Auteur** : ce guide est proposé par **Amaury aka BlablaLinux**. Retrouvez tous mes services sur [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).
