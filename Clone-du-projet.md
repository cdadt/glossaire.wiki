# Cloner un projet avec des sous-modules
Quand vous récupérez un tel projet, vous obtenez les différents répertoires qui contiennent les sous-modules, mais encore aucun des fichiers.<br>
Vous devez exécuter deux commandes :  ``git submodule init`` pour initialiser votre fichier local de configuration, et ``git submodule update`` pour tirer toutes les données de ce projet et récupérer le commit approprié tel que listé dans votre super-projet .<br>
Il existe une autre manière plus simple d’arriver au même résultat. Si vous passez l’option ``--recurse-submodules`` à la commande ``git clone``, celle-ci initialisera et mettra à jour automatiquement chaque sous-module du dépôt.<br>
Exemple:<br>
``$ git clone --recurse-submodules https://github.com/chaconinc/MainProject``