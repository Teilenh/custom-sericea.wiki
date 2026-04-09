# Paquets installés

Cette page liste l’ensemble des paquets installés automatiquement lors du build via le script `build_files/build.sh`.

---

## Méthode

Les paquets sont ajoutés directement dans l’image au moment du build (et non via layering côté utilisateur).  
Cela garantit que chaque déploiement utilise exactement la même base.

---

## Liste des paquets

> ⚠️ Liste générée à partir du script `build.sh`. À maintenir en cohérence avec celui-ci.

### Base

-   git
-   nemo
-   btop
-   gvfs
-   unrar
-   unzip
-   steam
-   lutris
-   discord
-   udisks2
-   gvfs-mtp
-   gvfs-smb
-   fastfetch
-   distrobox
-   cabextract
-   file-roller
-   glib2-devel
-   vulkan-tools
-   nemo-preview
-   smartmontools
-   systemd-devel
-   nemo-fileroller
-   fira-code-fonts
-   nemo-extensions
-   pocillo-gtk-theme
-   libappindicator-gtk3
-   cascadia-code-nf-fonts
-   google-noto-sans-fonts
-   google-noto-serif-fonts
-   google-noto-emoji-fonts
-   impallari-raleway-fonts
-   folder-color-switcher-nemo

### Multimédia

-   mpv

### Wayland / Sway

-   wlogout
-   SwayNotificationCenter
-   SwayNotificationCenter-zsh-completion

### Shell / console

-   zsh
-   kitty
-   zsh-syntax-highlighting

---

## Remarques

- Aucun paquet n’est installé dynamiquement après déploiement
- Toute modification passe par une reconstruction de l’image, je n'utilise pas rmp-ostree

---

## Mise à jour

Pour ajouter ou supprimer un paquet :

1. Modifier `build_files/build.sh`
2. Rebuild l’image
3. Rebase le système sur la nouvelle version