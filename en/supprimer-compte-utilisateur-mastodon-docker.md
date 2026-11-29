---
title: Permanently deleting a user account on Mastodon (Docker)
description: >-
  Practical guide to cleanly delete a local account on a Mastodon instance under
  Docker using tootctl and cleaning up ghost entries via the Rails console.
published: true
date: '2026-11-29T20:22:29.650Z'
tags:
  - mastodon
  - docker
  - administration
  - self-hosting
  - fediverse
  - rails
editor: markdown
dateCreated: '2026-11-29T20:22:29.650Z'
---

On a Mastodon instance, a simple suspension from the web interface keeps the account in the administration list. To completely delete a local account, you must use the command line.

⚠️ **Warning:** Never delete an account directly via SQL in the PostgreSQL database. Mastodon uses many related tables and triggers background tasks (deleting media, sending deletion notifications to other federated instances, clearing the Redis cache).

## 1. Deleting the account with `tootctl`

The official method is to use the `tootctl` tool directly inside Mastodon's web container (named `mastodon-web` in this example).

To delete a single account:

```bash
docker exec -it mastodon-web bin/tootctl accounts delete username
```

To delete multiple accounts at once using a loop:

```bash
for user in user1 user2 user3; do
  docker exec -it mastodon-web bin/tootctl accounts delete "$user"
done
```

The command passes the request to **Sidekiq**, which handles purging the messages and account data in the background.

## 2. Understanding and checking ghost entries

Once the deletion is complete, messages, email address, and IP address disappear, but the account name remains visible in the administration interface (`Moderation > Accounts`).

This is normal Mastodon behavior: it keeps a tombstone entry without an associated user to block the identifier and indicate to other federated servers that the profile no longer exists.

To verify that these accounts no longer have an active associated user, run this command:

```bash
docker exec mastodon-web bin/rails runner '
  %w[user1 user2 user3].each do |u|
    a = Account.find_local(u)
    puts "#{u}: account=#{!a.nil?}, user=#{!a&.user.nil?}"
  end
'
```

The output should display `account=true, user=false` for each deleted account.

## 3. Cleaning up the administration interface

If registrations are closed and you want to remove these lines from your dashboard, you can delete the ghost entries via the Rails console.

The `a.user.nil?` condition ensures that no active account (such as your administrator account) will be affected:

```bash
docker exec mastodon-web bin/rails runner '
  %w[user1 user2 user3].each do |u|
    a = Account.find_local(u)
    if a && a.user.nil?
      a.destroy!
      puts "Ghost entry deleted: #{u}"
    end
  end
'
```

All that's left is to refresh the `Moderation > Accounts` page of your instance to see that the accounts have completely disappeared.

> **Author**: this guide is proposed by **Amaury aka BlablaLinux**. Find all my services on [blablalinux.be/mes-services-publics/](https://blablalinux.be/mes-services-publics/).

