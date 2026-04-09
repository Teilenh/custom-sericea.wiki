# Paquets installés

Cette page liste l’ensemble des paquets installés automatiquement lors du build via le script `build_files/build.sh`.

---

## Méthode

Les paquets sont ajoutés directement dans l’image au moment du build (et non via layering côté utilisateur).  
Cela garantit que chaque déploiement utilise exactement la même base.

---

## Liste des paquets

### Jeux

- steam
- lutris

### Communication

- discord

### Gestion de fichiers

- nemo
- nemo-preview
- nemo-extensions
- nemo-fileroller
- folder-color-switcher-nemo

### Système / outils

- btop
- fastfetch
- smartmontools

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