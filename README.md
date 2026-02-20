# Self-Hosted Matrix Homeserver

[English](#english) | [Français](#français)

---

## English

I built my own encrypted messaging server so my wife and I could share photos of our kids without feeding them to Big Tech's data mining machine.

### Why I Did This

Got tired of wondering what Meta/Google/Apple do with our family photos. Wanted a private space where we control everything—no ads, no algorithms, no surveillance capitalism.

Also a great excuse to learn how distributed systems actually work.

### What It Does

Runs a Matrix homeserver on a VPS. We use FluffyChat on our phones. Messages are end-to-end encrypted. Photos stay on a server I control. Works like any other messaging app, except I'm the one running it.

### Architecture
```
Internet
   ↓ HTTPS (443)
Nginx (reverse proxy + SSL)
   ↓ HTTP (8008)
Synapse (Matrix homeserver)
   ↓ PostgreSQL (5432)
Database (messages, users)
```

Pretty standard reverse proxy setup. Nginx handles SSL termination with Let's Encrypt, forwards everything to Synapse running on localhost.

### Stack

- Ubuntu 24.04 on a Contabo VPS
- Synapse for the Matrix homeserver
- Nginx for SSL and reverse proxy
- PostgreSQL 16 for storage
- Let's Encrypt for certificates
- Fail2ban watching SSH

### Security Setup

- SSH keys only, password auth disabled
- PostgreSQL bound to localhost
- Synapse not directly exposed
- Let's Encrypt handles cert renewal
- Fail2ban blocks brute-force attempts

### Current Status

Running in production. Daily driver for family chat. Two users (me and my wife). Works great.

### What I Learned

- Server name vs domain configuration is subtle and important
- `.well-known` delegation for Matrix discovery
- UFW packet forwarding with VPN tunnels
- Nginx as a security layer
- PostgreSQL is rock solid
- Let's Encrypt automation is magic

### Could Be Better

- Fail2ban only covers SSH right now
- No monitoring/alerting set up yet
- Backups are manual
- Could add bridges to other platforms

But it works, it's private, and I understand every piece of it.

---

## Français

J'ai monté mon propre serveur de messagerie chiffrée pour que ma femme et moi puissions partager des photos de nos enfants sans les donner à manger aux algorithmes des GAFAM.

### Pourquoi J'ai Fait Ça

J'en avais marre de me demander ce que Meta/Google/Apple font de nos photos de famille. Je voulais un espace privé où on contrôle tout. (ceci est un prétexte, la vraie raison est juste en dessous)

Aussi une bonne excuse pour apprendre comment fonctionnent vraiment les systèmes distribués.

### Ce Que Ça Fait

Fait tourner un homeserver Matrix sur un VPS. On utilise FluffyChat sur nos téléphones. Les messages sont chiffrés de bout en bout. Les photos restent sur un serveur que je contrôle. Ça marche comme n'importe quelle app de messagerie, sauf que c'est moi qui la gère.

### Architecture
```
Internet
   ↓ HTTPS (443)
Nginx (reverse proxy + SSL)
   ↓ HTTP (8008)
Synapse (homeserver Matrix)
   ↓ PostgreSQL (5432)
Base de données (messages, utilisateurs)
```

Setup reverse proxy assez classique. Nginx gère la terminaison SSL avec Let's Encrypt, transfère tout vers Synapse qui tourne en localhost.

### Stack Technique

- Ubuntu 24.04 sur un VPS Contabo
- Synapse pour le homeserver Matrix
- Nginx pour SSL et reverse proxy
- PostgreSQL 16 pour le stockage
- Let's Encrypt pour les certificats
- Fail2ban qui surveille SSH

### Sécurité

- Clés SSH uniquement, auth par mot de passe désactivée
- PostgreSQL lié à localhost
- Synapse pas directement exposé
- Let's Encrypt gère le renouvellement auto des certificats
- Fail2ban bloque les tentatives de brute-force

### État Actuel

En production. Utilisation quotidienne pour le chat familial. Deux utilisateurs (ma femme et moi). Ça marche nickel.

### Ce Que J'ai Appris

- La différence entre server name et domaine est subtile et importante
- La délégation `.well-known` pour la découverte Matrix
- Le forwarding de paquets UFW avec tunnels VPN
- Nginx comme couche de sécurité
- PostgreSQL est ultra stable
- L'automation Let's Encrypt c'est magique

### Améliorations Possibles

- Fail2ban couvre juste SSH pour l'instant
- Pas de monitoring/alerting configuré
- Les backups sont manuels
- Pourrait ajouter des bridges vers d'autres plateformes

Mais ça marche, c'est privé, et je comprends chaque pièce du système.
