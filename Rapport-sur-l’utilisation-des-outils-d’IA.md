### Rapport sur l’utilisation des outils d’IA

#### Utilisation des outils

Pour ce projet, j'ai choisi de ne pas utiliser d'IA pour la rédaction du code principal du programme. En effet, ce type de projet repose sur des concepts fondamentaux de manipulation de fichiers CSV, qui sont bien documentés dans les ressources officielles de Python et faciles à appréhender avec des forums comme Stack Overflow. Rédiger le code directement m'a permis de gagner du temps en évitant des heures de débogage potentiel causées par des suggestions incomplètes ou mal adaptées d'une IA.

En revanche, j'ai utilisé **ChatGPT** pour générer les **tests unitaires**, car cette partie peut être plus répétitive et sujette à des oublis. ChatGPT m'a permis :
1. D'identifier les cas de test pertinents : gestion des erreurs, vérification des formats, tri, etc.
2. De rédiger des tests de manière modulaire et systématique, tout en respectant les bonnes pratiques de la bibliothèque `unittest`.

#### Expérience avec l'IA

- **Ce qui a bien fonctionné** :
  - La génération des tests était rapide et directement fonctionnelle.
  - ChatGPT a permis de couvrir des cas que j'aurais pu négliger, comme la gestion des fichiers inexistants ou mal formattés.
  - Les explications données par l'IA étaient claires, ce qui m'a permis de bien comprendre et adapter les suggestions.

- **Pourquoi éviter l'IA pour le code principal** :
  - Le programme est simple et basé sur des concepts fondamentaux bien documentés.
  - Écrire le code manuellement m'a permis de mieux maîtriser les fonctionnalités et de personnaliser le comportement en fonction des besoins exacts.
  - Utiliser l'IA aurait pu générer un code trop générique ou inadapté, nécessitant un temps supplémentaire de débogage.

En résumé, l'IA a été un excellent outil pour optimiser la création des tests unitaires, mais je l'ai délibérément écartée pour le développement du code principal afin de rester efficace et éviter les complications inutiles pour un projet de cette ampleur.