# Guide d’intégration — étape 01.01
1. Extraire cette archive dans un dossier temporaire, hors du dépôt AFRICA_PLAY.
2. Ne pas écraser les fichiers existants. Demander à Claude Code de comparer et fusionner les fichiers un à un.
3. Le package.json fourni est un modèle minimal, pas un remplacement du manifeste existant. Préserver scripts, dépendances, versions et workspaces actuels.
4. package-lock.json n’est pas fourni : npm doit le générer à partir du manifeste réel lors de l’étape dédiée aux outils. Conserver le lockfile existant.
5. .env.example ne contient aucun secret ; les noms proposés doivent être rapprochés du code réel. Ne pas créer de .env réel maintenant.
6. .gitignore ne protège pas les secrets déjà suivis par Git : vérifier sans afficher leur contenu, signaler toute exposition et prévoir rotation autorisée.
7. Les règles documentaires ne sont pas des protections techniques exécutables. Aucun test de l’application locale n’a été effectué ici.

## Prompt à transmettre
Compare les fichiers de ce dossier temporaire à ceux de mon projet AFRICA_PLAY. Fais un inventaire en lecture seule, propose les fusions fichier par fichier et attends mon accord avant toute modification. Préserve tous les scripts, dépendances, migrations, tests et documents. Ne lance aucune installation ni opération distante. Ne révèle aucun secret. Reste exclusivement à l’étape 01.01.
