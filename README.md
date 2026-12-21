# MiniDrive

**Cloud privé auto-hébergé, multiplateforme et sécurisé (Architecture Unifiée v2)**

MiniDrive est une plateforme personnelle de stockage, de partage et de collaboration auto-hébergée, développée en **Go**, **React / TypeScript / Tailwind CSS** et **SQLite**, accompagnée de clients natifs **Windows**, **Linux** (Wails v2), **Android** et d'une application Web **PWA** pour **macOS / iOS**.

> Ce dépôt distribue la présentation du projet, les **Releases officielles** ainsi que les **mises à jour automatiques vérifiées par empreinte SHA-256**.

---

## Architecture générale

```mermaid
flowchart TD
    Clients["Clients natifs (Windows, Linux, Android) & Web / PWA (macOS, iOS)"] --> Proxy["Reverse Proxy HTTPS / TLS"]
    Proxy --> Core["Serveur MiniDrive (Go + SQLite)"]
    Core --> Private["Espaces Privés & Partages Privés (Chiffrement automatique AES-256-GCM)"]
    Core --> Shared["Espace Commun collaboratif"]
    Core --> Modules["Modules intégrés : Bureautique locale (WOPI), Streaming Média, Impression & Numérisation"]
    Clients -. "Mises à jour auto (HTTPS + SHA-256)" .-> GH["GitHub Releases (Ky672/MiniDrive)"]
```

---

## Fonctionnalités principales

- **Stockage & Partages collaboratifs** :
  - Espace personnel privé, espace commun collaboratif et partages nominatifs inter-utilisateurs (lecture seule ou écriture) avec raccourcis intégrés.
  - Prévisualisation multimédia intégrée (images, PDF, vidéos avec support HTTP Range 206 et transcodage à la volée, éditeur texte/code).
- **Chiffrement au repos transparent (AES-256-GCM)** :
  - Chiffrement automatique par blocs AEAD de 1 Mio sur les dossiers privés utilisateurs et les partages privés entre utilisateurs, avec déchiffrement transparent à la volée en mémoire (zéro fichier temporaire en clair sur disque).
  - Mécanisme de **Double des clés Administrateur** (enveloppement cryptographique des clés, chaque accès administratif étant journalisé).
  - Conservation de l'espace commun en clair pour une compatibilité immédiate avec les accès réseau partagés.
- **Transferts haute performance** :
  - Téléversement parallèle par blocs avec reprise automatique en cas de coupure réseau et finalisation atomique.
  - Mode hors-ligne (image locale du Drive), file *Transferts & Sync* et miroirs bidirectionnels dans les clients natifs.
- **Écosystème intégré** :
  - Édition bureautique locale compatible WOPI (Collabora Online).
  - Portail de streaming multimédia privé avec studio de configuration dédié (Auteurs/Artistes, Catégories de contenu, Groupes de tags préétablis, file de catégorisation à chaque indexation et filtrage multi-tags) et gestion d'impression / numérisation réseau avec contrôle d'accès par utilisateur.
  - Profils de déploiement adaptés (**Particulier**, **Établissement Scolaire**, **Professionnel**, **Personnalisé**), **Configuration Serveur** graphique, catégories et groupes d'utilisateurs personnalisables par glisser-déposer (droits appliqués immédiatement, dossiers partagés dédiés et synchronisation Samba automatique), export/import de profils complets (`.zip`) et transfert inter-instances pair-à-pair.
- **Sécurité & Mises à jour automatiques** :
  - Authentification renforcée (Argon2id / bcrypt, **Passkeys FIDO2 / WebAuthn** avec vérification biométrique locale, profils rapides sans cookie persistant, sessions navigateur éphémères, 2FA TOTP optionnelle post-Passkey administrable par utilisateur, protection anti-brute-force, protection anti-CSRF, journal d'audit).
  - Mises à jour automatiques des clients Desktop et Android distribuées via **GitHub Releases** en HTTPS avec vérification cryptographique **SHA-256 en temps constant** et liste blanche stricte des sources.

---

## Télécharger MiniDrive (v2.10.0)

Les installateurs officiels sont disponibles dans la section **[GitHub Releases](https://github.com/Ky672/MiniDrive/releases/latest)** :

| Plateforme | Paquets disponibles | Recommandation |
| :--- | :--- | :--- |
| **Windows 10/11** | `MiniDrive-Setup-v2.10.0-Windows.exe` · `MiniDrive-Portable-Windows-x64.exe` · `MiniDrive-Portable-Windows-arm64.exe` | Installateur natif WebView2 (`.exe`) |
| **Linux** | `minidrive-desktop_2.10.0_amd64.deb` · `minidrive-desktop_2.10.0_arm64.deb` · `MiniDrive-Linux-x64.tar.gz` · `MiniDrive-Linux-arm64.tar.gz` | Paquet `.deb` (Debian / Ubuntu / Mint) ou archive portable |
| **Android** | `MiniDrive-Android-arm64-v2.10.0.apk` · `MiniDrive-Android-Universal-v2.10.0.apk` | `arm64` pour smartphones récents, `Universal` pour compatibilité maximale |
| **macOS & iOS** | Application Web Progressive (**PWA**) | Installer directement depuis Safari / Chrome (*Ajouter au Dock* / *Sur l'écran d'accueil*) |

### Vérification d'intégrité (SHA-256)

Chaque release publie un fichier `SHA256SUMS.txt` et un `manifest.json` permettant de contrôler l'authenticité des binaires téléchargés :

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## À propos

MiniDrive est un projet personnel de cloud privé auto-hébergé, conçu dans une démarche d'apprentissage, d'administration système et de développement applicatif multiplateforme.
