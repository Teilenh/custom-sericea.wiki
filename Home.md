# custom-sericea — Wiki

> Image OCI Fedora immutable basée sur `fedora-sway-atomic`.  
> Stack : Sway · Waybar · Rofi · Kitty · Nemo

---

## Table des matières

1. [Structure du projet](#1-structure-du-projet)
2. [Ajouter / supprimer des paquets](#2-ajouter--supprimer-des-paquets)
3. [Ajouter des fichiers de config](#3-ajouter-des-fichiers-de-config)
4. [CI/CD](#4-cicd)
5. [Signer l'image (Cosign)](#5-signer-limage-cosign)
6. [Générer une ISO](#6-générer-une-iso)
7. [Rebaser sur cette image](#7-rebaser-sur-cette-image)
8. [Pièges connus](#8-pièges-connus)

---

## 1. Structure du projet

```
custom-sericea/
├── Containerfile          # Point d'entrée, orchestre le build
├── build_files/
│   ├── build.sh           # Installation des paquets RPM + repos + assets
│   ├── systemd-service.sh # Active les services systemd au build
│   ├── finalize.sh        # Nettoyage final (non appelé actuellement)
│   └── files/             # Configs copiées dans l'image
│       ├── sway/          # Config Sway fragmentée (10-*.conf … 96-*.conf)
│       ├── waybar/        # config.jsonc + style.css
│       ├── rofi/          # Thèmes et powermenu
│       ├── kitty/         # kitty.conf + thème
│       ├── gtk/           # settings.ini GTK3 + GTK4
│       ├── sysctl/        # 99-custom.conf
│       ├── zram/          # zram-generator.conf
│       └── systemd-service/
├── disk_config/           # Configs pour générer une ISO (anaconda)
├── .github/
│   ├── workflows/
│   │   ├── build.yml      # Build + push GHCR (déclenché daily + push main)
│   │   └── build-disk.yml # Génération ISO (workflow_dispatch)
│   ├── dependabot.yml     # MAJ hebdo des GitHub Actions
│   └── renovate.json5     # Automerge des pin/pinDigest
└── cosign.pub             # Clé publique de vérification
```

---

## 2. Ajouter / supprimer des paquets

Tout se passe dans `build_files/build.sh`.

```bash
PACKAGES=(
  # Ajouter ici les paquets Fedora/RPM Fusion
  mon-paquet
)

RM_PACKAGES=(
  # Ajouter ici les paquets à retirer de la base
  paquet-inutile
)
```

**Règles :**
- Un paquet disponible sur Flathub → préférer `flatpak install` dans le bloc FLATHUB.
- Un paquet de build uniquement (compilateur, header) → le mettre dans `BUILD_PACKAGES` **et** le supprimer après usage pour ne pas gonfler l'image.
- Vérifier la dispo du paquet avant : `dnf5 search <nom>` sur une fedora existante.

---

## 3. Ajouter des fichiers de config

1. Déposer le fichier dans `build_files/files/<categorie>/`.
2. Ajouter la ligne `COPY` correspondante dans le `Containerfile` :

```dockerfile
COPY --chmod=644 build_files/files/<categorie>/mon-fichier /chemin/destination/dans/image
```

3. Vérifier les permissions : `644` pour les configs, `755` pour les scripts exécutables.

---

## 4. CI/CD

### `build.yml` (principal)

| Déclencheur | Comportement |
|---|---|
| `push` sur `main` | Build + push GHCR + signature Cosign |
| `pull_request` sur `main` | Build uniquement (pas de push, pas de signature) |
| `schedule` (10h05 UTC daily) | Build + push (pour catcher les mises à jour upstream) |
| `workflow_dispatch` | Manuel |

**Tags produits :** `latest`, `latest.YYYYMMDD`, `YYYYMMDD`

### `build-disk.yml` (ISO)

Déclenché manuellement (`workflow_dispatch`).  
Produit une ISO anaconda (`anaconda-iso`) uploadée en artifact GitHub ou S3.

**Secrets requis pour S3 :**  
`S3_PROVIDER`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_REGION`, `S3_ENDPOINT`, `S3_BUCKET_NAME`

---

## 5. Signer l'image (Cosign)

### Générer une paire de clés

```bash
cosign generate-key-pair
# → cosign.key (privée, à garder secrète)
# → cosign.pub (publique, committée dans le repo)
```

Ajouter `cosign.key` en secret GitHub sous le nom **`SIGNING_SECRET`**.

### Vérifier une image signée

```bash
cosign verify \
  --key cosign.pub \
  ghcr.io/<owner>/custom-sericea:latest
```

---

## 6. Générer une ISO

```bash
# Via GitHub Actions → onglet Actions → "Build disk images" → Run workflow
# Choisir la platform : amd64 ou arm64
```

Ou localement avec `bootc-image-builder` :

```bash
podman run --rm \
  --privileged \
  --pull newer \
  -v ./disk_config:/config \
  quay.io/centos-bootc/bootc-image-builder:latest \
  --type anaconda-iso \
  --config /config/iso.toml \
  ghcr.io/<owner>/custom-sericea:latest
```

---

## 7. Rebaser sur cette image

Depuis un système Fedora Atomic existant :

```bash
# Vérifier la signature avant de rebaser
cosign verify --key https://raw.githubusercontent.com/teilenh/custom-sericea/main/cosign.pub \
  ghcr.io/teilenh/custom-sericea:latest

# Rebaser
sudo bootc switch ghcr.io/teilenh/custom-sericea:latest
sudo systemctl reboot 
```

---

## 8. Pièges connus

| Problème | Cause | Fix |
|---|---|---|
| `BUILD_PACKAGES` restent dans l'image | Ligne de suppression commentée dans `build.sh` | Décommenter `dnf5 remove -y "${BUILD_PACKAGES[@]}"` |
| Flatpaks au build | Anti-pattern bootc | Les gérer via un manifest post-déploiement ou `ujust` |
