# Paquets installés

Cette page liste l’ensemble des logiciels intégrés à l’image via le build.

---

## Méthode

- Les paquets système sont installés au build via `build.sh`
- Les codecs sont ajoutés explicitement
- Les applications utilisateur sont installées via Flatpak

Aucune installation dynamique n’est prévue après déploiement.

---

## Paquets système (rpm)

### Base / outils

- git
- btop
- fastfetch
- distrobox
- smartmontools
- udisks2

### Archivage / utilitaires

- unzip
- unrar
- cabextract
- file-roller

### Développement (libs)

- glib2-devel
- systemd-devel

---

### Shell / terminal

- zsh
- zsh-syntax-highlighting
- kitty

---

### Gestion de fichiers (Nemo)

- nemo
- nemo-preview
- nemo-extensions
- nemo-fileroller
- folder-color-switcher-nemo

---

### Réseau / fichiers distants

- gvfs
- gvfs-mtp
- gvfs-smb

---

### Multimédia

- mpv
- vulkan-tools

---

### Jeux

- steam
- lutris

---

### Communication

- discord

---

### Wayland / Sway

- wlogout
- SwayNotificationCenter
- SwayNotificationCenter-zsh-completion

---

### Thèmes / UI / Fonts

- pocillo-gtk-theme
- libappindicator-gtk3

#### Fonts

- fira-code-fonts
- cascadia-code-nf-fonts
- google-noto-sans-fonts
- google-noto-serif-fonts
- google-noto-emoji-fonts
- impallari-raleway-fonts

---

## Codecs

Les codecs suivants sont installés pour assurer une compatibilité multimédia complète :

- gstreamer1-plugins-base
- gstreamer1-plugins-good
- gstreamer1-plugins-bad-free
- gstreamer1-plugins-bad-freeworld
- gstreamer1-plugins-ugly
- gstreamer1-libav
- mozilla-openh264
- libavcodec-freeworld
- lame

---

## Applications Flatpak

Applications installées côté utilisateur :

- Bazaar (gestion des Flatpak)
- Obsidian
- Distroshelf

---

## Remarques

- Tous les paquets sont intégrés au build → environnement reproductible
- Aucun usage de `rpm-ostree install`
- Les ajouts/suppressions passent uniquement par modification du build

---

## Mise à jour

1. Modifier `build_files/build.sh`
2. Rebuild l’image
3. Rebase sur la nouvelle version

## Inspection des dépendances

Pour inspecter les dépendances d’un paquet :

``` bash
rpm -qR <paquet>
```
#### exemple 
``` bash
rpm -qR mpv 
``` 
pour voir les dépendances du paquet `mpv`
Pour voir l'arbre complet des dépendances : 
``` bash
dnf repoquery --requires --resolve --recursive <paquet>
```
