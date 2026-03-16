Créer un projet informatique

- le besoin de garder des VERSIONS de travail => 
- 20 fichiers à la date 16 Mars
- 10 fichers en plus et 5 fichiers exsitants modifiés / supprimer de 3 => version de 17 Mars 

- GIT (VERSIONNING)
    - qui (nom et email)
    - quand (date de modification / création / suppression )
    - quoi (listes les fichiers modification / création / suppression )
    - pourquoi (la raison de la modification)

=> base de données qui va garder toutes ces informations 

1 dossier .git => dépôt / répository (local)
    
```sh
git init 
```

2 git add . / git commit -m "message"

ajouter des fichiers dans le dépôt local

- `git add .` sélectionner tous les fichiers pour qu'ils soient du dossier en cours pourqu'ils soient commitable dans le reposiroty local
- `git commit -m "..."` enregistrer dans le répository (local) le versionning

3 regarder le temps / les versions 

gitk 

logiciel qui va afficher l'ensemble des commit 
pour chaque commit 
    - qui 
    - quand 
    - id fizheizzhiz
    - les fichiers 
    - avec les modifications 