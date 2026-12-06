+++
title = "Notes de cours"
weight = 2
+++

# LOVE
## Introduction
Love est un **framework open-source multi platformes** qui permet d'exécuter du code en Lua. Parmis ses fonctionnalités, on peut:
- Faire jouer du son
- Utiliser une fenêtre et des éléments graphiques
- Gérer des fichiers
- Gérer des inputs divers (ex: souris, clavier, mannettes, etc)
- Timers
- Etc.

## Premier projet (HellowWorld)

### Installer LOVE
Linux:
```bash
sudo add-apt-repository ppa:bartbes/love-stable
sudo apt update
```

Windows:
Installer le wizard sur https://love2d.org/ (64-bit installer)

### Fichier main.lua
1. Créer un fichier main.lua à la racine du projet.
> [!warning]
> Sans un fichier nommé EXACTEMENT "main.lua", votre jeu ne s'exécutera pas.
2. Dans le fichier ```main.lua```, écrire le code suivant:
```lua
function love.draw()
    love.graphics.print("Hello World", 400, 300)
end
```
> [!info]
>- love.draw() : Dessine les graphismes à l'écran
>- love.update() : Met à jour les informations à l'écran (équivalent d'un tick)
>- love.load() : Fonction init du projet (pour l'initialization)

3. Dans un invite de commande, depuis le fichier où se trouve le projet, exécuter:
(Linux)
```bash
cd ~/420-5G4-projet-A26/projet
love .
```

(Windows)
```powershell
& "C:\Program Files\LOVE\love.exe" "C:\Program Files\LOVE\projet" #À remplacer par votre propre chemin si il est différent (improbable)
```

4. Tada!
![alt text](hello-world.png)
