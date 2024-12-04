## Fonctionnalités (SMART)

Le programme **CSV-Nexus** offre une solution en ligne de commande pour consolider, analyser et gérer des fichiers CSV contenant des informations sur les stocks d'une entreprise. Voici les fonctionnalités clés, définies selon les critères SMART (Spécifiques, Mesurables, Atteignables, Réalistes, Temporelles) :

### 1. Chargement de fichiers CSV
- **Spécifique** : Importer des fichiers CSV contenant des informations sur les stocks (nom, quantité, prix, catégorie, etc.).
- **Mesurable** : Gestion d’un ou plusieurs fichiers CSV en une seule commande.
- **Atteignable** : Vérification de l'existence des fichiers dans le répertoire.
- **Réaliste** : Gestion d'erreurs pour les fichiers inexistants ou mal formatés.
- **Temporel** : Effectué à l’exécution du programme.

### 2. Fusion de fichiers CSV
- **Spécifique** : Consolider plusieurs fichiers CSV en une base de données unique.
- **Mesurable** : Associer les données en validant que les en-têtes sont identiques.
- **Atteignable** : Ajout automatique d'une colonne indiquant le département d'origine.
- **Réaliste** : Validation des en-têtes pour éviter les incohérences.
- **Temporel** : Réalisé immédiatement après le chargement des fichiers.

### 3. Tri des données
- **Spécifique** : Trier les données consolidées par colonne (quantité, prix, catégorie, etc.).
- **Mesurable** : Permettre le tri en fonction d’un critère fourni via l'argument `--sort`.
- **Atteignable** : Utilisation d’un tri basé sur les index des colonnes.
- **Réaliste** : Gestion des erreurs pour des colonnes inexistantes.
- **Temporel** : Réalisé après la consolidation des fichiers et avant la sortie des résultats.

### 4. Export des données consolidées
- **Spécifique** : Sauvegarder les données consolidées et triées dans un fichier CSV.
- **Mesurable** : Génération d’un fichier avec l’option `-o` ou `--output`.
- **Atteignable** : Ajout d’une option `--force-overwrite` pour écraser un fichier existant.
- **Réaliste** : Vérification du format CSV pour les fichiers de sortie.
- **Temporel** : Réalisé avant la fin de l’exécution.

### 5. Affichage des résultats
- **Spécifique** : Afficher les données consolidées et triées dans la console si aucune sortie n’est spécifiée.
- **Mesurable** : Formatage clair des résultats dans la sortie standard.
- **Atteignable** : Gestion de grands ensembles de données en mémoire.
- **Réaliste** : Utilisation efficace des structures de données Python.
- **Temporel** : Effectué si aucune option d’exportation n’est utilisée.