# Custom Sericea – Image OCI basée sur uBlue

## Présentation

Custom Sericea est une image OCI personnalisée basée sur Fedora Sericea et construite à l’aide du template uBlue.

L’objectif est simple : proposer une base utilisable immédiatement, avec certains choix techniques et paquets intégrés directement au build.

---

## Positionnement

Cette image reste basée sur Fedora Atomic (rpm-ostree), en particulier sur l'image Sway ( anciennement Sericea ) 

- Certaines modifications système sont assumées (ex : cassé l'immutabilité de `/opt`)
- D’autres éléments restent volontairement similaire à l’existant (ex : [configuration Sway de Fedora](https://docs.fedoraproject.org/en-US/atomic-desktops/sway-configuration-guide/))

L’approche est donc pragmatique : conserver ce qui fonctionne bien, ordonné la configuration comme décrit dans les [documentation](https://docs.fedoraproject.org/en-US/atomic-desktops/sway-configuration-guide/), ajuster le reste si nécessaire.

---

## Base technique

- Fedora Sericea (Sway)
- Template uBlue

---

## Contenu

L’image inclut :

- Des paquets ajoutés au build (voir `[Package supplémentaire](https://github.com/Teilenh/custom-sericea/wiki/Package-suppl%C3%A9mentaire)`)
- Une construction définie via le `Containerfile`
- Des ajustements système spécifiques au projet

Pas de surcouche complexe : les modifications restent lisibles dans le dépôt.

---

## Objectif

- Réduire les actions post-installation
- Garder un système cohérent avec Fedora Sericea mais adapté a mon usage
- Centraliser les modifications dans l’image plutôt que côté utilisateur

---

## Structure du dépôt
```
.
├── build_files/
| ├── files/ # contient globalement les fichiers de configuration
| | ├── gtk
| | ├── kitty 
| | ├── rofi
| | ├── sway
| | ├── sysctl
| | ├── waybar
| | └── zram
│ └── build.sh
├── Containerfile
├── README.md
└── .github/
```


---

## Remarque

Ce projet n’est pas une image générique ni une distribution complète.  
C’est une base personnalisée, avec des choix assumés, destinée à être utilisée telle quelle ou adaptée.