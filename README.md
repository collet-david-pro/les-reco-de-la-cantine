<div align="center">

<img src="assets/img/icon-192.png" alt="" width="96" height="96">

# Les reco de la cantine

<!-- hub:accroche -->
Un site privé où une bande d'amis se recommande films, séries, livres, jeux vidéo, vidéos et musiques.
<!-- /hub:accroche -->

![PHP 8.1+](https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white)
![MySQL / MariaDB / SQLite](https://img.shields.io/badge/base-MySQL%20%7C%20MariaDB%20%7C%20SQLite-C2410C)
![Sans build](https://img.shields.io/badge/installation-sans%20build%20ni%20composer-2B2622)
![PWA](https://img.shields.io/badge/mobile-installable%20(PWA)-15803D)

<br>

<table>
<tr>
<td><img src="docs/captures/mobile-accueil.jpg" alt="Fil « Quoi de neuf » sur téléphone" width="240"></td>
<td><img src="docs/captures/mobile-fiche.jpg" alt="Fiche d'un album" width="240"></td>
<td><img src="docs/captures/mobile-avis.jpg" alt="Statut, note et avis du groupe" width="240"></td>
</tr>
</table>

</div>

---

## Le problème

<!-- hub:probleme -->

Entre amis, on se conseille sans arrêt un film, une série, un livre ou un album, mais ces recommandations se perdent vite au fil des conversations. On ne sait plus qui a conseillé quoi, qui l'a déjà vu, ni ce que les autres en ont pensé. Les sites grand public mélangent publicité, pistage et recommandations d'algorithmes. Il manquait un endroit simple et privé, installé sur son propre serveur, où la bande garde la trace de ses conseils et en discute.

<!-- /hub:probleme -->

## Fonctionnalités

<!-- hub:fonctionnalites -->

Chacun a **son compte** et **sa liste**. Quand quelqu'un recommande un contenu, toute la bande le voit : on le coche quand on l'a vu, lu, joué ou écouté, on le note et on en discute.

| | |
|---|---|
| 🔎 **Recommander en 3 clics** | Choisissez le type, tapez un titre, sélectionnez : jaquette, année, genres, durée, auteur… tout est rempli automatiquement. Un lien YouTube collé suffit pour une vidéo. Livres, musique, vidéos et jeux PC fonctionnent **sans aucune clé**. |
| ✍️ **Ajout manuel** | Rien trouvé ? Un formulaire simple prend le relais, avec détection des doublons. |
| 📋 **Ma liste** | Quatre statuts : *À découvrir*, *En cours*, *Vu* (ou *Lu*, *Joué*, *Écouté*), *Pas pour moi*. Filtres, tris, recherche, badge « nouveau ». |
| ⭐ **Notes de 1 à 5** | Facultatives, visibles de tous, avec la moyenne du groupe. |
| 💬 **Commentaires** | Avec une option *spoiler* qui masque le texte jusqu'au clic. |
| 📺 **Où regarder ?** | Plateformes de streaming disponibles en France pour les films et séries (données JustWatch). |
| 📚 **Où trouver le livre ?** | Liens vers Amazon, la Fnac et une librairie indépendante (configurables). |
| 🎲 **Que regarder ce soir ?** | Un tirage au sort dans votre liste, par type et par genre. |
| 📰 **Quoi de neuf** | Le fil des dernières recommandations, notes et commentaires du groupe. |
| 📱 **Comme une appli** | Pensé pour le téléphone : un bouton « Installer l'appli » le place sur l'écran d'accueil (Android et iPhone). |
| 🛠️ **Administration** | Comptes des amis, réglages, sauvegarde et restauration en un clic, mode maintenance, diagnostic, données de démo. |
| 🔔 **Toujours à jour** | Le site prévient l'administrateur quand une nouvelle version sort, avec la marche à suivre. |

**Sans intelligence artificielle** et sans recommandation algorithmique : seulement les conseils des copains.
Pas de publicité, pas de pistage, vos données restent sur **votre** serveur.

<!-- /hub:fonctionnalites -->

<details>
<summary><b>Plus de captures d'écran</b></summary>
<br>

| Ajouter | Rechercher | Au hasard | Se connecter |
|---|---|---|---|
| <img src="docs/captures/mobile-ajouter.jpg" width="190" alt="Choix du type"> | <img src="docs/captures/mobile-recherche.jpg" width="190" alt="Recherche de livres"> | <img src="docs/captures/mobile-hasard.jpg" width="190" alt="Tirage au sort"> | <img src="docs/captures/mobile-connexion.jpg" width="190" alt="Connexion"> |

**Sur ordinateur**

<img src="docs/captures/bureau-liste.jpg" alt="Ma liste sur ordinateur" width="100%">
<img src="docs/captures/bureau-fiche.jpg" alt="Fiche d'un livre sur ordinateur" width="100%">

</details>

## Stack technique

<!-- hub:stack -->

- **PHP 8.1 ou plus** : le moteur côté serveur, sans framework ni dépendance (pas de Composer).
- **MySQL, MariaDB ou SQLite** : la base de données, au choix ; SQLite tient dans un simple fichier.
- **HTML, CSS et JavaScript** : l'interface, sans outil de construction ; le site reste utilisable sans JavaScript.
- **PWA (service worker)** : permet d'installer le site comme une appli sur le téléphone.
- **API publiques** : TMDB, Open Library, Deezer, Steam, IGDB ou RAWG et YouTube remplissent les fiches automatiquement.
- **Tests maison** : un lanceur en PHP, sans outil à installer, qui vérifie le site sur SQLite et MySQL.

<!-- /hub:stack -->

## Fait avec l'IA

<!-- hub:ia -->

Conçu et codé par Claude (Claude Code). David a défini le besoin, testé en conditions réelles sur son serveur et validé chaque étape. Le site lui-même n'utilise aucune intelligence artificielle : l'IA a seulement servi à le construire.

<!-- /hub:ia -->

## Installation

<!-- hub:installation -->

1. **Prérequis** : un hébergement web avec PHP 8.1 ou plus récent, un accès FTP ou SFTP, et une base MySQL/MariaDB vide (ou SQLite, sans rien à préparer). Une adresse en https:// est conseillée pour installer l'appli sur téléphone.
2. **Télécharger** le fichier `cantine-vX.Y.Z.zip` sur la [page des releases](https://github.com/collet-david-pro/les-reco-de-la-cantine/releases/latest), puis le décompresser.
3. **Envoyer** le contenu du dossier sur le serveur, à la racine du site ou dans un sous-dossier.
4. **Lancer l'installeur** en ouvrant `https://votre-site/install.php` : il vérifie le serveur, configure la base et crée le compte administrateur. Supprimer ensuite `install.php`.
5. **Protéger le dossier `data/`** : sous Apache, rien à faire ; sous nginx, ajouter la règle fournie. Vérifier dans *Administration › Diagnostic*.
6. **Brancher les recherches** (facultatif) : coller une clé TMDB pour les films et séries, et des identifiants IGDB pour les jeux console, dans *Administration › Réglages*.
7. **Inviter les amis** : créer leurs comptes dans *Administration › Membres*.

Le tutoriel détaillé, avec captures d'écran, se trouve dans le README complet du dépôt.

<!-- /hub:installation -->

## Tutoriel d'installation détaillé

Installer le site prend environ 15 minutes. Aucune connaissance en programmation n'est nécessaire : il faut juste savoir envoyer des fichiers sur un serveur.

### Étape 0 — Vérifier que vous avez tout

- ☑️ Un **hébergement web avec PHP 8.1 ou plus récent** : hébergement mutualisé (OVH, o2switch, Infomaniak…), serveur personnel, YunoHost, Raspberry Pi…
- ☑️ Un moyen d'**envoyer des fichiers** sur ce serveur : FTP ou SFTP (par exemple avec [FileZilla](https://filezilla-project.org/), gratuit).
- ☑️ **Une base de données**, au choix :
  - **MySQL ou MariaDB** (conseillé en ligne) : créez une base **vide** depuis le panneau de votre hébergeur et notez l'hôte, le nom de la base, l'utilisateur et le mot de passe ;
  - **SQLite** : rien à préparer, la base tient dans un fichier (parfait pour un petit groupe ou pour tester).
- ☑️ De préférence une adresse en **https://** : c'est indispensable pour installer l'appli sur les téléphones.

> 💡 Pas sûr que votre hébergeur convienne ? Pas de panique : la première étape de l'installation vérifie tout et vous dit précisément ce qui manque.

### Étape 1 — Télécharger le site

Sur la page [Releases du dépôt](https://github.com/collet-david-pro/les-reco-de-la-cantine/releases/latest), téléchargez le fichier **`cantine-vX.Y.Z.zip`** (et non « Source code »).
Décompressez-le : vous obtenez un dossier `les-reco-de-la-cantine/`.

### Étape 2 — Envoyer les fichiers sur le serveur

Avec FileZilla (ou votre outil habituel), envoyez **le contenu** du dossier `les-reco-de-la-cantine/` :

- **à la racine** de votre site (`https://cantine.example.org/`),
- ou **dans un sous-dossier** (`https://example.org/cantine/`) : ça marche aussi.

### Étape 3 — Lancer l'installeur

Ouvrez **`https://votre-site/install.php`** dans votre navigateur. L'assistant vous guide en 3 écrans :

<table>
<tr>
<td width="50%"><img src="docs/captures/installeur-1.jpg" alt="Étape 1 : vérification du serveur"></td>
<td width="50%"><img src="docs/captures/installeur-2.jpg" alt="Étape 2 : base de données"></td>
</tr>
<tr>
<td><b>① Vérification du serveur.</b> Une liste ✔ / ⚠ / ✘. Les ⚠ sont de simples avertissements ; un ✘ s'accompagne d'une explication, corrigez-le puis cliquez sur « Retester ».</td>
<td><b>② Base de données.</b> Choisissez MySQL/MariaDB (et saisissez les informations notées à l'étape 0) ou SQLite. « Tester la connexion » explique chaque problème en clair : mauvais mot de passe, base introuvable, droits manquants…</td>
</tr>
<tr>
<td><img src="docs/captures/installeur-3.jpg" alt="Étape 3 : compte administrateur"></td>
<td><img src="docs/captures/installeur-4.jpg" alt="Installation terminée"></td>
</tr>
<tr>
<td><b>③ Votre compte administrateur.</b> Votre prénom, un identifiant et un mot de passe d'au moins 12 caractères (une petite phrase, c'est parfait).</td>
<td><b>🎉 C'est installé !</b> L'installeur crée les tables, le dossier <code>data/</code> et la configuration, puis se verrouille.</td>
</tr>
</table>

Ensuite, **supprimez le fichier `install.php`** du serveur (il est verrouillé, mais c'est plus propre).

### Étape 4 — Protéger le dossier des données

⚠️ Le dossier `data/` contient la configuration, la base SQLite éventuelle, les journaux et les sauvegardes. Il **ne doit jamais être lisible depuis le web**.

- **Serveur Apache** (la majorité des hébergements mutualisés) : rien à faire, les fichiers `.htaccess` fournis s'en chargent.
- **Serveur nginx** (VPS, YunoHost…) : nginx ignore les `.htaccess`. Ajoutez la règle donnée plus bas dans la section « Configuration du serveur web ».

**Vérifiez dans tous les cas** : connectez-vous, allez dans **Administration › Diagnostic** et regardez la ligne *« Dossier data/ protégé du web »*. Elle doit être verte.
Vous pouvez aussi ouvrir `https://votre-site/data/.probe` : vous devez obtenir une erreur (403 ou 404), pas une page qui affiche `cantine-probe`.

### Étape 5 — Brancher les recherches automatiques

Sans rien configurer, la recherche fonctionne déjà pour :

| | Source | Clé |
|---|---|---|
| 📚 Livres | Open Library | aucune |
| 🎵 Musique | Deezer | aucune |
| ▶️ Vidéos | YouTube (lien collé) | aucune |
| 🎮 Jeux PC | Steam | aucune |
| 🎬 Films et séries | TMDB | **gratuite, à demander** |
| 🎮 Jeux console | IGDB (conseillé) ou RAWG | facultative, gratuite |

<details>
<summary><b>Obtenir la clé TMDB (films et séries) — conseillé</b></summary>

1. Créez un compte sur [themoviedb.org](https://www.themoviedb.org/signup) et confirmez votre e-mail.
2. Allez dans votre profil › **Paramètres › API**, puis demandez une clé pour un usage **personnel**.
3. Copiez la **clé d'API** (32 caractères) **ou** le **jeton d'accès en lecture** (long texte qui commence par `eyJ`) : les deux fonctionnent.
4. Sur le site : **Administration › Réglages**, collez la clé, **Enregistrer**, puis **Tester la clé TMDB** → ✔.

</details>

<details>
<summary><b>Trouver aussi les jeux console avec IGDB — facultatif</b></summary>

Par défaut, les jeux sont cherchés sur **Steam** (jeux PC). Pour les jeux Nintendo, PlayStation, Xbox…, branchez **IGDB** (la base de jeux de Twitch, gratuite) :

1. Créez un compte sur [twitch.tv](https://www.twitch.tv/) et activez la **double authentification** (*Paramètres › Sécurité et confidentialité*).
2. Sur [dev.twitch.tv/console](https://dev.twitch.tv/console), cliquez sur **Enregistrer votre application** :
   nom au choix, URL de redirection OAuth `http://localhost`, catégorie *Website Integration*, type de client *Confidentiel*.
3. Ouvrez l'application créée : copiez l'**ID client**, puis cliquez sur **Nouveau secret** et copiez le secret.
4. Collez les deux dans **Administration › Réglages › Jeux vidéo**, **Enregistrer**, puis **Tester la clé IGDB** → ✔.

Le site renouvelle lui-même le jeton d'accès Twitch : rien d'autre à faire.
Vous préférez [RAWG](https://rawg.io/apidocs) ? Sa clé se colle au même endroit. Ordre utilisé : IGDB, sinon RAWG, sinon Steam.

</details>

Sans clé, rien ne casse : la recherche de ce type est simplement remplacée par l'ajout manuel.
Les clés restent sur votre serveur : jamais envoyées aux navigateurs, jamais dans les journaux, exclues des sauvegardes par défaut.

### Étape 6 — Inviter les copains

Il n'y a pas d'inscription publique : c'est vous qui créez les comptes.

1. **Administration › Membres › Créer un compte** : nom affiché + identifiant.
2. Laissez le site **générer un mot de passe provisoire** facile à dicter (du genre `pomme-radis-tulipe-42`). Il s'affiche **une seule fois** : envoyez-le à votre ami.
3. À sa première connexion, il choisira son propre mot de passe.

> 🔑 **Mot de passe oublié ?** Pas d'e-mail automatique : l'administrateur clique sur *Réinitialiser le mot de passe* dans la fiche du membre.

### Étape 7 — Installer l'appli sur le téléphone

Sur téléphone, chacun voit un encart **« Installez l'appli »** sur l'accueil (et dans son profil) :

- **Android (Chrome)** : le bouton ouvre directement la fenêtre d'installation.
- **iPhone (Safari)** : le bouton explique les 3 gestes (Partager › *Sur l'écran d'accueil* › Ajouter).

L'icône de la cantine rejoint alors les autres applis, et le site s'ouvre en plein écran.
L'encart disparaît une fois l'appli installée (ou pendant 30 jours après « Plus tard »).

### Envie d'essayer avant d'inviter tout le monde ?

**Administration › Données de démonstration › Charger** : 4 faux membres et une vingtaine de contenus apparaissent, avec des notes et des commentaires.
Quand vous avez fini : **Supprimer les données de démo**, et vos vraies données restent intactes.

---

## Cas particulier : YunoHost

Le site s'installe très bien sur un serveur [YunoHost](https://yunohost.org/) avec l'application **My Webapp** :

1. Dans l'administration YunoHost, installez **My Webapp** sur le domaine et le chemin de votre choix, avec **PHP** et une base **MySQL** activés.
2. Récupérez l'accès SFTP et les identifiants de la base dans les informations de l'application.
3. Envoyez les fichiers dans le dossier `www/` de l'application, puis suivez le tutoriel d'installation à partir de l'étape 3 (« Lancer l'installeur »).
4. YunoHost utilise **nginx** : ne sautez pas l'étape 4 (« Protéger le dossier des données »). Ajoutez la règle nginx de la section suivante à la configuration du site (accès SSH nécessaire), puis vérifiez le *Diagnostic*.

> Les écrans et les chemins exacts peuvent varier selon la version de YunoHost et de My Webapp.

## Mettre à jour

🔔 **Pas besoin de surveiller GitHub** : quand une nouvelle version sort, un bandeau apparaît pour les administrateurs.
*Administration › Mises à jour* affiche alors les nouveautés, la marche à suivre et le lien de téléchargement.
Rien ne s'installe tout seul : c'est vous qui gardez la main.

La marche à suivre tient en 6 étapes (5 minutes) :

1. 💾 **Sauvegarde** : *Administration › Sauvegarde › Télécharger une sauvegarde*.
2. 🚧 **Maintenance** : *Administration › Activer la maintenance* (vos amis voient une page d'attente).
3. 📦 **Téléchargement** de `cantine-vX.Y.Z.zip` depuis la [dernière release](https://github.com/collet-david-pro/les-reco-de-la-cantine/releases/latest).
4. ⬆️ **Envoi des fichiers par-dessus les anciens** (choisissez « Écraser »), sans toucher au dossier `data/`. Supprimez ensuite `install.php`.
5. 🗄️ **Base de données** : si le site affiche « Mise à jour de la base nécessaire », cliquez sur **Mettre à jour la base**.
6. 🍽️ **Réouverture** : *Administration › Rouvrir le site*.

Vous avez sauté plusieurs versions ? Installez directement la dernière : les mises à jour de la base s'enchaînent dans l'ordre.
Le détail est dans [`MISE-A-JOUR.md`](MISE-A-JOUR.md) (aussi présent dans l'archive) et dans les notes de chaque release.
Le [`CHANGELOG.md`](CHANGELOG.md) indique pour chaque version si une mise à jour de la base est incluse.

> 🕵️ **Vie privée** : pour savoir si une nouvelle version existe, le serveur interroge GitHub au plus une fois par jour (seulement quand un administrateur ouvre le tableau de bord). Aucune donnée du site n'est envoyée. Pour désactiver : `'check_updates' => false` dans `data/config.php`.

## Sauvegarder et restaurer

Tout se passe dans **Administration › Sauvegarde** :

- **Télécharger une sauvegarde** : un fichier `cantine-sauvegarde-AAAA-MM-JJ.json` avec les comptes, contenus, statuts, notes, commentaires et réglages.
  Il contient les mots de passe **chiffrés** des membres : rangez-le en lieu sûr.
- **Restaurer** : le fichier est entièrement vérifié **avant** tout changement, un résumé s'affiche, puis vous confirmez avec votre mot de passe.
  La restauration se fait d'un bloc (tout ou rien), précédée d'une **sauvegarde de sécurité** automatique de l'état actuel.
- **Portable** : une sauvegarde MySQL se restaure sous SQLite et inversement ; une sauvegarde d'une ancienne version se restaure sur une version plus récente. Pratique pour déménager !

## Configuration du serveur web

Le site fonctionne même quand **tout le dossier** est servi tel quel (cas de la plupart des hébergements).
Les dossiers internes (`app/`, `migrations/`, `data/`) sont protégés de trois façons : fichiers `.htaccess`, règle nginx ci-dessous, et une garde PHP en tête de chaque fichier de code.

**Apache** : rien à faire (`AllowOverride All`, activé par défaut chez la plupart des hébergeurs).

**nginx + PHP-FPM** : ajoutez ces règles au bloc `server` :

```nginx
# Dossiers internes et fichiers sensibles : interdits
location ~ ^/(app|migrations|data|tests|tools)/ { deny all; return 404; }
location ~ /\.                                  { deny all; return 404; }
location ~ \.(md|sh|lock|sqlite|log)$           { deny all; return 404; }

index index.php;

location ~ \.php$ {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    fastcgi_pass unix:/run/php/php8.3-fpm.sock;   # à adapter à votre version de PHP
}

location = /sw.js { add_header Cache-Control "no-cache"; }
```

Site dans un sous-dossier ? Préfixez les chemins : `^/cantine/(app|migrations|data|tests|tools)/`.

<details>
<summary><b>Options avancées de <code>data/config.php</code></b></summary>
<br>

| Option | Rôle |
|---|---|
| `base_url` | Adresse du site, à remplir seulement si elle est mal détectée (ex. `'https://cantine.example.org/'`). |
| `trust_proxy` | `true` si le site est derrière un proxy inverse qui transmet `X-Forwarded-Proto` / `X-Forwarded-For`. |
| `timezone` | Fuseau d'affichage des dates (`Europe/Paris` par défaut). |
| `session_idle` | Déconnexion après inactivité, en secondes (2 h par défaut). La case « Rester connecté » garde la session 30 jours. |
| `check_updates` | `false` pour ne plus vérifier chaque jour sur GitHub si une nouvelle version existe (`true` par défaut, même si l'option est absente). |
| `debug` | `true` pour afficher le détail des erreurs. **À ne jamais laisser activé en ligne.** |

</details>

## Dépannage

| Symptôme | Solution |
|---|---|
| Page blanche ou « Erreur inattendue » | Lisez `data/logs/app.log`. En local, passez `'debug' => true` dans `data/config.php`. |
| « La base de données est injoignable » | Vérifiez les identifiants dans `data/config.php` et que MySQL tourne. |
| « Le formulaire a expiré » | La page est restée ouverte longtemps : rechargez-la. |
| La recherche de films ne donne rien | Clé TMDB absente ou refusée : *Réglages › Tester la clé TMDB*. Vérifiez aussi le réseau sortant dans *Diagnostic*. |
| Un jeu console est introuvable | Par défaut les jeux viennent de Steam (PC). Ajoutez des identifiants IGDB (étape 5 du tutoriel) ou faites un ajout manuel. |
| Pas de bouton « Installer l'appli » | Il n'apparaît que sur téléphone, si l'appli n'est pas déjà installée et si le site est en `https://`. Sinon : menu du navigateur › *Ajouter à l'écran d'accueil*. |
| Alerte rouge « data/ lisible depuis le web » | Apache : vérifiez que les `.htaccess` sont pris en compte. nginx : ajoutez les règles de la section « Configuration du serveur web ». |
| L'appli ne s'installe pas sur le téléphone | Le site doit être en `https://`. |
| « Trop de tentatives » à la connexion | Après 5 échecs en 15 minutes, l'attente augmente (jusqu'à 15 min). Patientez, ou faites réinitialiser le mot de passe. |
| Fichier de sauvegarde « trop volumineux » | Augmentez `upload_max_filesize` et `post_max_size` dans la configuration PHP (les limites actuelles sont affichées sur la page). |

<details>
<summary><b>Mot de passe administrateur perdu, ou <code>config.php</code> perdu</b></summary>
<br>

**Mot de passe admin perdu** : un autre administrateur peut le réinitialiser. Sinon, restaurez une sauvegarde, ou remplacez la colonne `password_hash` du compte en base
par le résultat de `php -r "echo password_hash('nouveau-mot-de-passe', PASSWORD_DEFAULT);"`.

**`data/config.php` perdu** : l'installeur refuse une base qui contient déjà un site (pour ne rien écraser). Recréez simplement le fichier :

```php
<?php
defined('CANTINE') || exit;
return [
    'db' => ['driver' => 'mysql', 'host' => 'localhost', 'port' => '', 'name' => 'ma_base', 'user' => 'mon_utilisateur', 'password' => '...', 'prefix' => ''],
    // ou : 'db' => ['driver' => 'sqlite', 'path' => 'cantine.sqlite', 'prefix' => ''],
    'secret' => 'une-longue-chaine-aleatoire',
    'site_name' => 'Les reco de la cantine',
    'base_url' => '',
    'trust_proxy' => false,
    'timezone' => 'Europe/Paris',
    'session_idle' => 7200,
    'debug' => false,
];
```

</details>

---

## Pour les développeurs

**Lancer le site en local** (seul PHP est nécessaire) :

```bash
git clone https://github.com/collet-david-pro/les-reco-de-la-cantine.git
cd les-reco-de-la-cantine
php -S localhost:8000 tools/dev-router.php
```

Ouvrez <http://localhost:8000/>, choisissez SQLite dans l'installeur, c'est prêt. Pour repartir de zéro : supprimez le dossier `data/`.
Le petit routeur `tools/dev-router.php` remplace les `.htaccess`, que le serveur intégré de PHP ignore.

**Organisation du code**

```text
index.php            contrôleur frontal (toutes les pages : index.php?route=…)
install.php          installeur
app/
  Controllers/       une classe par écran (Admin/ pour l'administration)
  Repositories/      requêtes SQL (compatibles MySQL et SQLite)
  Services/          connecteurs d'API (Api/), sauvegarde, démo…
  Support/           base de données, session, CSRF, vues, migrations…
  Views/             gabarits PHP
  lang/fr.php        tous les textes de l'interface
  Types.php          registre des types de contenus
migrations/          évolutions de la base (NNN_description.php)
assets/              CSS, JavaScript, images
```

- **Ajouter un type de contenu** : une entrée dans `app/Types.php` (et un connecteur dans `app/Services/Api/` si besoin). Aucune migration.
- **Changer la palette** : un seul bloc de variables en tête de `assets/css/app.css`. Trois propositions sont visibles dans `assets/palettes.html`.
- **Faire évoluer la base** : nouveau fichier `migrations/NNN_….php` (ne jamais modifier une migration publiée), et si besoin une adaptation des anciennes sauvegardes dans `Backup::upgrade()`.
- **Principes** : PHP 8.1 sans framework ni dépendance, aucun script en ligne (CSP stricte), requêtes préparées partout, échappement systématique, CSRF sur toutes les actions.
- Le document de cadrage complet est dans [`projet.md`](projet.md).

**Tests** (aucun outil à installer, aucun appel réseau) :

```bash
php tests/run.php                       # SQLite
CANTINE_TEST_MYSQL="host=127.0.0.1;name=cantine_test;user=root;password=" php tests/run.php   # SQLite + MySQL
```

**Publier une version** : mettez à jour `VERSION` et `CHANGELOG.md` (en précisant « Mise à jour de la base : oui/non »), lancez les tests sur les deux moteurs, puis :

```bash
tools/build-release.sh
gh release create vX.Y.Z dist/cantine-vX.Y.Z.zip --title "vX.Y.Z" --notes-file dist/notes-vX.Y.Z.md
```

Le script produit l'archive (sans `data/`, tests, outils ni documentation de travail) et les notes de release (section du CHANGELOG + tutoriel de mise à jour).
Les sites installés verront la nouvelle version dans les 24 heures.

**Une faille de sécurité ?** Merci de ne pas ouvrir de ticket public : utilisez l'onglet **Security › Report a vulnerability** du dépôt.

## Crédits

- Films et séries : [TMDB](https://www.themoviedb.org/). *Ce produit utilise l'API TMDB mais n'est ni approuvé ni certifié par TMDB.*
- Disponibilités « Où regarder » : [JustWatch](https://www.justwatch.com/), via TMDB.
- Livres : [Open Library](https://openlibrary.org/) · Jeux vidéo : [Steam](https://store.steampowered.com/), [IGDB](https://www.igdb.com/), [RAWG](https://rawg.io/) · Musique : [Deezer](https://www.deezer.com/) · Vidéos : YouTube (oEmbed).

## Licence

MIT — voir [LICENSE](LICENSE). Bon appétit ! 🍽️
