<html><head></head><body><h1><span>custom-sericea — Wiki</span></h1><blockquote><p><span>Image OCI Fedora Atomic personnalisée, basée sur </span><code><span>fedora-sway-atomic</span></code><span>.</span><br><span>Environnement : Sway · Waybar · Rofi · Kitty · Nemo</span><br><span>Cible principale : desktop AMD, gaming et usage quotidien sur ext4.</span></p></blockquote><div><hr></div><h2><span>Table des matières</span></h2><ol start="1"><li><p><a href="app://-/index.html#1-pr%C3%A9sentation"><span>Présentation</span></a></p></li><li><p><a href="app://-/index.html#2-structure-du-projet"><span>Structure du projet</span></a></p></li><li><p><a href="app://-/index.html#3-ajouter-ou-supprimer-des-paquets"><span>Ajouter ou supprimer des paquets</span></a></p></li><li><p><a href="app://-/index.html#4-ajouter-des-fichiers-de-configuration"><span>Ajouter des fichiers de configuration</span></a></p></li><li><p><a href="app://-/index.html#5-services-et-flatpaks"><span>Services et Flatpaks</span></a></p></li><li><p><a href="app://-/index.html#6-branches-et-exp%C3%A9rimentations"><span>Branches et expérimentations</span></a></p></li><li><p><a href="app://-/index.html#7-build-local"><span>Build local</span></a></p></li><li><p><a href="app://-/index.html#8-cicd"><span>CI/CD</span></a></p></li><li><p><a href="app://-/index.html#9-signature-cosign"><span>Signature Cosign</span></a></p></li><li><p><a href="app://-/index.html#10-g%C3%A9n%C3%A9rer-une-iso"><span>Générer une ISO</span></a></p></li><li><p><a href="app://-/index.html#11-installer-ou-mettre-%C3%A0-jour-limage"><span>Installer ou mettre à jour l’image</span></a></p></li><li><p><a href="app://-/index.html#12-v%C3%A9rifications-et-diagnostic"><span>Vérifications et diagnostic</span></a></p></li><li><p><a href="app://-/index.html#13-points-dattention"><span>Points d’attention</span></a></p></li></ol><div><hr></div><h2><span>1. Présentation</span></h2><p><code><span>custom-sericea</span></code><span> construit une image Fedora Atomic Sway personnalisée, destinée à être déployée avec </span><code><span>bootc</span></code><span>.</span></p><p><span>L’image conserve les propriétés principales de Fedora Atomic :</span></p><ul><li><p><span>système de base fourni sous forme d’image OCI ;</span></p></li><li><p><span>mises à jour atomiques ;</span></p></li><li><p><span>possibilité de revenir au déploiement précédent ;</span></p></li><li><p><span>SELinux actif ;</span></p></li><li><p><span>applications graphiques additionnelles installées avec Flatpak ;</span></p></li><li><p><span>environnements de développement isolés avec Distrobox et Podman.</span></p></li></ul><p><span>L’image ajoute notamment :</span></p><ul><li><p><span>une configuration complète de Sway, Waybar et Rofi ;</span></p></li><li><p><span>Steam, Discord, MPV, VSCodium et plusieurs outils desktop ;</span></p></li><li><p><span>RPM Fusion et Terra ;</span></p></li><li><p><span>les codecs multimédias ;</span></p></li><li><p><span>LACT et les outils Vulkan ;</span></p></li><li><p><span>une configuration ZRAM personnalisée ;</span></p></li><li><p><span>des réglages sysctl ;</span></p></li><li><p><span>une mise à jour </span><code><span>bootc</span></code><span> hebdomadaire ;</span></p></li><li><p><span>un outil de diagnostic </span><code><span>sericea-health</span></code><span>.</span></p></li></ul><div><hr></div><h2><span>2. Structure du projet</span></h2><pre><code><span>custom-sericea/
├── Containerfile
├── Justfile
├── cosign.pub
│
├── build_files/
│   ├── build.sh
│   ├── systemd-service.sh
│   ├── finalize.sh
│   ├── image-info.sh
│   │
│   ├── rootfs/
│   │   ├── etc/
│   │   │   ├── sway/
│   │   │   ├── sysctl.d/
│   │   │   ├── systemd/system/
│   │   │   ├── xdg/waybar/
│   │   │   ├── gtk-3.0/
│   │   │   └── gtk-4.0/
│   │   │
│   │   └── usr/
│   │       ├── bin/
│   │       ├── lib/
│   │       ├── libexec/
│   │       └── share/
│   │           ├── sway/
│   │           ├── kitty/
│   │           └── rofi/
│   │
│   └── files/
│       ├── gtk/
│       └── kitty/
│
├── disk_config/
│   ├── disk.toml
│   ├── iso.toml
│   └── iso-gnome.toml
│
└── .github/
    ├── workflows/
    │   ├── build.yml
    │   ├── build-disk.yml
    │   └── clean.yml
    ├── dependabot.yml
    └── renovate.json5</span></code></pre><h3><span>Rôle des fichiers principaux</span></h3>
Fichier | Rôle
-- | --
Containerfile | Orchestre la construction de l’image
build_files/build.sh | Configure les dépôts, installe et supprime les RPM
build_files/systemd-service.sh | Active les services systemd de l’image
build_files/finalize.sh | Nettoie les caches et paquets devenus inutiles
build_files/rootfs/ | Reproduit directement l’arborescence finale /etc et /usr
Justfile | Build local, génération d’images disque et lancement en VM
disk_config/ | Configuration de bootc-image-builder et Anaconda
.github/workflows/ | Build OCI, ISO, publication, signature et nettoyage GHCR

</body></html># custom-sericea — Wiki

> Image OCI Fedora Atomic personnalisée, basée sur `fedora-sway-atomic`.  
> Environnement : Sway · Waybar · Rofi · Kitty · Nemo  
> Cible principale : desktop AMD, gaming et usage quotidien sur ext4.

---

## Table des matières

1. [[Présentation](app://-/index.html#1-pr%C3%A9sentation)](#1-présentation)
2. [[Structure du projet](app://-/index.html#2-structure-du-projet)](#2-structure-du-projet)
3. [[Ajouter ou supprimer des paquets](app://-/index.html#3-ajouter-ou-supprimer-des-paquets)](#3-ajouter-ou-supprimer-des-paquets)
4. [[Ajouter des fichiers de configuration](app://-/index.html#4-ajouter-des-fichiers-de-configuration)](#4-ajouter-des-fichiers-de-configuration)
5. [[Services et Flatpaks](app://-/index.html#5-services-et-flatpaks)](#5-services-et-flatpaks)
6. [[Branches et expérimentations](app://-/index.html#6-branches-et-exp%C3%A9rimentations)](#6-branches-et-expérimentations)
7. [[Build local](app://-/index.html#7-build-local)](#7-build-local)
8. [[CI/CD](app://-/index.html#8-cicd)](#8-cicd)
9. [[Signature Cosign](app://-/index.html#9-signature-cosign)](#9-signature-cosign)
10. [[Générer une ISO](app://-/index.html#10-g%C3%A9n%C3%A9rer-une-iso)](#10-générer-une-iso)
11. [[Installer ou mettre à jour l’image](app://-/index.html#11-installer-ou-mettre-%C3%A0-jour-limage)](#11-installer-ou-mettre-à-jour-limage)
12. [[Vérifications et diagnostic](app://-/index.html#12-v%C3%A9rifications-et-diagnostic)](#12-vérifications-et-diagnostic)
13. [[Points d’attention](app://-/index.html#13-points-dattention)](#13-points-dattention)

---

## 1. Présentation

`custom-sericea` construit une image Fedora Atomic Sway personnalisée, destinée à être déployée avec `bootc`.

L’image conserve les propriétés principales de Fedora Atomic :

- système de base fourni sous forme d’image OCI ;
- mises à jour atomiques ;
- possibilité de revenir au déploiement précédent ;
- SELinux actif ;
- applications graphiques additionnelles installées avec Flatpak ;
- environnements de développement isolés avec Distrobox et Podman.

L’image ajoute notamment :

- une configuration complète de Sway, Waybar et Rofi ;
- Steam, Discord, MPV, VSCodium et plusieurs outils desktop ;
- RPM Fusion et Terra ;
- les codecs multimédias ;
- LACT et les outils Vulkan ;
- une configuration ZRAM personnalisée ;
- des réglages sysctl ;
- une mise à jour `bootc` hebdomadaire ;
- un outil de diagnostic `sericea-health`.

---

## 2. Structure du projet

```text
custom-sericea/
├── Containerfile
├── Justfile
├── cosign.pub
│
├── build_files/
│   ├── build.sh
│   ├── systemd-service.sh
│   ├── finalize.sh
│   ├── image-info.sh
│   │
│   ├── rootfs/
│   │   ├── etc/
│   │   │   ├── sway/
│   │   │   ├── sysctl.d/
│   │   │   ├── systemd/system/
│   │   │   ├── xdg/waybar/
│   │   │   ├── gtk-3.0/
│   │   │   └── gtk-4.0/
│   │   │
│   │   └── usr/
│   │       ├── bin/
│   │       ├── lib/
│   │       ├── libexec/
│   │       └── share/
│   │           ├── sway/
│   │           ├── kitty/
│   │           └── rofi/
│   │
│   └── files/
│       ├── gtk/
│       └── kitty/
│
├── disk_config/
│   ├── disk.toml
│   ├── iso.toml
│   └── iso-gnome.toml
│
└── .github/
    ├── workflows/
    │   ├── build.yml
    │   ├── build-disk.yml
    │   └── clean.yml
    ├── dependabot.yml
    └── renovate.json5
```

### Rôle des fichiers principaux

| Fichier | Rôle |
|---|---|
| `Containerfile` | Orchestre la construction de l’image |
| `build_files/build.sh` | Configure les dépôts, installe et supprime les RPM |
| `build_files/systemd-service.sh` | Active les services systemd de l’image |
| `build_files/finalize.sh` | Nettoie les caches et paquets devenus inutiles |
| `build_files/rootfs/` | Reproduit directement l’arborescence finale `/etc` et `/usr` |
| `Justfile` | Build local, génération d’images disque et lancement en VM |
| `disk_config/` | Configuration de `bootc-image-builder` et Anaconda |
| `.github/workflows/` | Build OCI, ISO, publication, signature et nettoyage GHCR |

`finalize.sh` est bien appelé par le `Containerfile`.

Le dossier `build_files/files/` est actuellement résiduel : son contenu n’est pas copié automatiquement. Les nouvelles configurations doivent être placées dans `build_files/rootfs/`.

---

## 3. Ajouter ou supprimer des paquets

Les opérations RPM doivent rester dans :

```text
build_files/build.sh
```

### Paquets permanents

```bash
PACKAGES=(
  mon-paquet
)
```

### Paquets à retirer de l’image Fedora

```bash
RM_PACKAGES=(
  paquet-inutile
)
```

### Paquets nécessaires uniquement pendant le build

```bash
BUILD_PACKAGES=(
  gcc
  make
  meson
)
```

Ils doivent être supprimés après utilisation :

```bash
dnf5 remove -y "${BUILD_PACKAGES[@]}"
```

### Paquets gaming multilib

Pour Wine et Proton, certains composants doivent être installés en x86_64 et i686 :

```bash
GAMING_PACKAGES=(
  vkBasalt.x86_64
  vkBasalt.i686
  libFAudio.x86_64
  libFAudio.i686
  lm_sensors
  kernel-tools
  amdsmi
  libinput-utils
  vulkan-low-latency-layer
)
```

Les schedulers `sched_ext` peuvent rester séparés :

```bash
SCHED_EXT_PACKAGES=(
  scx-scheds
  scx-tools
)
```

Installation recommandée :

```bash
dnf5 install \
  --setopt=install_weak_deps=False \
  -y \
  "${GAMING_PACKAGES[@]}"

dnf5 install \
  --setopt=install_weak_deps=False \
  -y \
  "${SCHED_EXT_PACKAGES[@]}"
```

Ne pas utiliser `--skip-unavailable` pour les paquets indispensables : le build doit échouer clairement si une dépendance disparaît.

### Vérifier un paquet

```bash
rpm -q nom-du-paquet
dnf5 repoquery --available nom-du-paquet
```

Règles générales :

- préférer Fedora pour les composants système ;
- utiliser RPM Fusion pour Steam et les codecs ;
- utiliser Terra seulement pour les paquets absents de Fedora ou pour une expérimentation volontaire ;
- installer les applications utilisateur depuis Flathub lorsqu’elles n’ont pas besoin d’une intégration système ;
- ne pas ajouter de module noyau pour un périphérique déjà correctement pris en charge.

---

## 4. Ajouter des fichiers de configuration

Le dossier `rootfs` reproduit directement l’arborescence finale de l’image.

Exemples :

```text
build_files/rootfs/etc/sysctl.d/99-custom.conf
→ /etc/sysctl.d/99-custom.conf

build_files/rootfs/usr/share/sway/config.d/40-keybinds.conf
→ /usr/share/sway/config.d/40-keybinds.conf

build_files/rootfs/usr/bin/sericea-health
→ /usr/bin/sericea-health
```

Il n’est pas nécessaire d’ajouter une instruction `COPY` pour chaque fichier situé sous `/etc` ou `/usr`. Le `Containerfile` copie déjà ces arborescences :

```dockerfile
COPY build_files/rootfs/etc/ /etc/
COPY build_files/rootfs/usr/bin/ /usr/bin/
COPY build_files/rootfs/usr/lib/ /usr/lib/
COPY build_files/rootfs/usr/libexec/ /usr/libexec/
COPY build_files/rootfs/usr/share/ /usr/share/
```

Permissions recommandées :

- `0644` pour les configurations ;
- `0755` pour les scripts exécutables ;
- `0644` pour les unités systemd.

Pour rendre un script exécutable dans Git :

```bash
chmod +x build_files/rootfs/usr/bin/mon-script
git add --chmod=+x build_files/rootfs/usr/bin/mon-script
```

---

## 5. Services et Flatpaks

Les services activés pendant le build sont déclarés dans :

```text
build_files/systemd-service.sh
```

Services actuellement activés :

```bash
systemctl enable podman.socket
systemctl enable flatpak-setup.service
systemctl enable custom-sericea-update.timer
```

### Installation Flatpak au premier démarrage

Le service :

```text
/usr/lib/systemd/system/flatpak-setup.service
```

exécute :

```text
/usr/libexec/flatpak-setup.sh
```

Ce script :

- ajoute Flathub au niveau système ;
- installe les applications prédéfinies ;
- crée `/var/lib/.flatpak-setup-done` après réussite.

Pour ajouter une application :

```bash
flatpak install --system --noninteractive flathub \
  identifiant.application
```

Ajouter l’identifiant dans :

```text
build_files/rootfs/usr/libexec/flatpak-setup.sh
```

Ne pas installer les Flatpaks directement pendant la construction OCI.

### Mise à jour automatique

Le timer système lance chaque semaine :

```bash
bootc upgrade
```

Le délai aléatoire maximal est de deux heures afin d’éviter que toutes les machines interrogent le registre simultanément.

---

## 6. Branches et expérimentations

### `main`

Branche stable prévue pour :

- noyau Fedora ;
- Mesa Fedora ;
- configuration Sway validée ;
- paquets et services considérés fiables.

### `unstable`

Branche destinée aux tests :

- Mesa Terra ;
- schedulers SCX ;
- nouveaux réglages système ;
- futurs essais de noyau ;
- paquets gaming encore non validés.

Les différences doivent rester directement visibles dans Git. Éviter les conditions complexes basées sur le nom de branche à l’intérieur de `build.sh`.

### Mesa Terra

Mesa Terra doit rester limité à `unstable` avant validation.

Le dépôt général Terra ne suffit pas : il faut installer `terra-release-mesa`, puis remplacer toute la pile Mesa de manière cohérente.

```bash
dnf5 install -y \
  --nogpgcheck \
  --repofrompath 'terra,https://repos.fyralabs.com/terra$releasever' \
  terra-release \
  terra-release-mesa

dnf5 config-manager setopt terra-mesa.enabled=false
```

Migration initiale :

```bash
dnf5 swap -y \
  --from-repo=terra-mesa \
  mesa-filesystem \
  mesa-filesystem
```

Installer explicitement les variantes x86_64 et i686, puis verrouiller ensemble :

```bash
dnf5 versionlock add \
  mesa-filesystem \
  mesa-dri-drivers \
  mesa-libEGL \
  mesa-libGL \
  mesa-libgbm \
  mesa-vulkan-drivers
```

Ne jamais mélanger volontairement les bibliothèques Mesa Fedora, RPM Fusion et Terra dans la même image.

---

## 7. Build local

### Construire l’image OCI

```bash
just build
```

Ou directement :

```bash
podman build \
  --pull=newer \
  --tag custom-sericea:unstable \
  .
```

Le build effectue notamment :

1. l’installation des dépôts et paquets ;
2. la suppression des paquets inutiles ;
3. la copie de `rootfs` ;
4. l’activation des services ;
5. le nettoyage final ;
6. la validation avec :

```bash
bootc container lint
```

### Tester la syntaxe du Justfile

```bash
just check
```

### Nettoyer les artefacts locaux

```bash
just clean
```

---

## 8. CI/CD

### Build OCI : `build.yml`

| Déclencheur | Comportement prévu |
|---|---|
| Push sur `main` | Build et publication dans GHCR |
| Pull request vers `main` | Build sans publication |
| Tous les jours à 10:05 UTC | Reconstruction avec les mises à jour de la base |
| `workflow_dispatch` | Lancement manuel |

Tags produits :

```text
latest
latest.YYYYMMDD
YYYYMMDD
```

Les pull requests reçoivent également des tags temporaires basés sur leur référence ou leur SHA.

### Build disque : `build-disk.yml`

Déclencheurs :

- lancement manuel ;
- pull request modifiant la configuration disque ou le workflow.

Le workflow produit actuellement :

```text
anaconda-iso
```

Plateformes proposées :

```text
amd64
arm64
```

La sortie peut être :

- conservée comme artifact GitHub ;
- envoyée vers un stockage S3 compatible.

Secrets S3 attendus :

```text
S3_PROVIDER
S3_ACCESS_KEY_ID
S3_SECRET_ACCESS_KEY
S3_REGION
S3_ENDPOINT
S3_BUCKET_NAME
```

### Nettoyage GHCR : `clean.yml`

Le workflow mensuel :

- conserve les dix images taguées les plus récentes ;
- conserve leurs signatures Cosign ;
- supprime les images non taguées et les anciennes versions ;
- supprime les anciennes signatures associées.

### Maintenance des Actions

- Dependabot vérifie les mises à jour GitHub Actions ;
- Renovate maintient les références et digests épinglés.

---

## 9. Signature Cosign

### Générer une paire de clés

```bash
cosign generate-key-pair
```

Fichiers produits :

```text
cosign.key  # clé privée
cosign.pub  # clé publique
```

Ne jamais committer `cosign.key`.

Ajouter le contenu de `cosign.key` dans le secret GitHub :

```text
SIGNING_SECRET
```

Si la clé est protégée par un mot de passe, ajouter également :

```text
COSIGN_PASSWORD
```

et l’exposer dans l’environnement de l’étape de signature.

### Vérifier une image

```bash
cosign verify \
  --key cosign.pub \
  ghcr.io/teilenh/custom-sericea:latest
```

Pour vérifier précisément l’image publiée, préférer son digest :

```bash
cosign verify \
  --key cosign.pub \
  ghcr.io/teilenh/custom-sericea@sha256:<digest>
```

---

## 10. Générer une ISO

### Depuis GitHub Actions

Dans GitHub :

```text
Actions
→ Build disk images
→ Run workflow
→ choisir amd64 ou arm64
```

L’ISO utilise `disk_config/iso.toml` et installe :

```text
ghcr.io/teilenh/custom-sericea:latest
```

Le système de fichiers final n’est pas imposé par `iso.toml`. Choisir ext4 dans Anaconda lors du partitionnement.

### En local

Après correction du paramètre rootfs du `Justfile` :

```bash
just rebuild-iso
```

Sortie attendue :

```text
output/bootiso/install.iso
```

Pour les images RAW ou QCOW2 :

```bash
just rebuild-raw
just rebuild-qcow2
```

Important : le `Justfile` force actuellement :

```text
--rootfs=btrfs
```

Pour ce projet, le remplacer par :

```text
--rootfs=ext4
```

Ne pas ajouter `bees`, `btrfs-assistant`, `compsize` ou des automatisations de snapshots Btrfs.

Le montage Btrfs utilisé par GitHub Actions pour `/var/lib/containers` concerne uniquement le stockage temporaire du runner. Il n’impose pas Btrfs au système installé.

---

## 11. Installer ou mettre à jour l’image

### Vérifier la signature

```bash
cosign verify \
  --key https://raw.githubusercontent.com/teilenh/custom-sericea/main/cosign.pub \
  ghcr.io/teilenh/custom-sericea:latest
```

### Passer sur l’image

Depuis Fedora Atomic ou un autre système compatible bootc :

```bash
sudo bootc switch ghcr.io/teilenh/custom-sericea:latest
sudo systemctl reboot
```

### Vérifier le déploiement

```bash
bootc status
rpm-ostree status
```

### Mettre à jour manuellement

```bash
sudo bootc upgrade
sudo systemctl reboot
```

### Revenir au déploiement précédent

```bash
sudo bootc rollback
sudo systemctl reboot
```

---

## 12. Vérifications et diagnostic

### État général de l’image

```bash
sericea-health
```

### Vulkan

```bash
vulkaninfo --summary
```

### Mesa

```bash
rpm -q \
  mesa-filesystem \
  mesa-dri-drivers \
  mesa-libEGL \
  mesa-libGL \
  mesa-libgbm \
  mesa-vulkan-drivers
```

Pour vérifier l’origine des paquets :

```bash
rpm -q \
  --queryformat '%{NAME}.%{ARCH} %{VERSION}-%{RELEASE} | %{VENDOR}\n' \
  mesa-vulkan-drivers.x86_64 \
  mesa-vulkan-drivers.i686
```

### Support `sched_ext`

```bash
if [[ -e /sys/kernel/sched_ext/state ]]; then
    printf 'sched_ext : '
    cat /sys/kernel/sched_ext/state
else
    echo "sched_ext non disponible"
fi
```

### ZRAM

```bash
zramctl
swapon --show
sysctl vm.swappiness
```

### Services en échec

```bash
systemctl --failed
```

### Journaux du démarrage courant

```bash
journalctl -b -p warning
```

---

## 13. Points d’attention

| Point | État ou recommandation |
|---|---|
| `build.yml` | L’étape de signature possède actuellement une erreur d’indentation YAML à corriger |
| Script Cosign | Une ligne `COSIGN_PRIVATE_KEY:` se trouve accidentellement dans le bloc shell |
| Build local | Le `Justfile` force encore `--rootfs=btrfs` au lieu d’ext4 |
| `build_files/files/` | Dossier résiduel non copié automatiquement |
| `image-info.sh` | Présent mais non appelé par le `Containerfile` |
| Timers d’update | Des unités système et utilisateur coexistent ; conserver une seule implémentation |
| Image de base | `fedora-sway-atomic:latest` évolue dans le temps et réduit la reproductibilité stricte |
| Thème Arashi | Cloné depuis une branche Git non épinglée |
| Terra | Utiliser `dnf5` de façon uniforme à la place de l’ancien appel `dnf` |
| `BUILD_PACKAGES` | Installation et suppression actuellement commentées |
| Mesa Terra | Réservé à `unstable` jusqu’à validation des jeux, codecs et variantes i686 |
| Btrfs | Aucun outil Btrfs n’est nécessaire pour les installations ext4 |