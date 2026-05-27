# /commit

> Sauvegarde l'état actuel du workspace dans Git.

---

## Mission

Quand je lance `/commit`, tu dois sauvegarder l'état actuel du workspace en suivant ces étapes.

### Étape 1 : Vérifier que Git est initialisé

Lance `git status` pour voir si le dossier est un dépôt Git.

- Si ce n'est pas encore un dépôt Git, lance `git init` puis crée un premier `.gitignore` si absent.
- Si c'est déjà un dépôt, continue.

### Étape 2 : Voir ce qui a changé

Lance `git status` et `git diff --stat` pour lister les fichiers modifiés, ajoutés ou supprimés.

Présente-moi un résumé lisible de ce qui va être sauvegardé, par exemple :

```
Voici ce qui sera sauvegardé :
- MODIFIÉ  context/CONTEXT.md
- AJOUTÉ   livrables/youtube/2026-05-26_script-video.md
- AJOUTÉ   .env.example
```

### Étape 3 : Proposer un message de commit

Génère un message de commit clair en français qui résume ce qui a changé.

Format : `[date] Description courte des changements`

Exemple : `[2026-05-26] Ajout structure livrables et gestion des secrets`

Propose-moi le message et demande si je veux le modifier ou valider tel quel.

### Étape 4 : Faire le commit

Une fois validé :

```bash
git add -A
git commit -m "[message validé]"
```

Confirme que le commit est bien fait avec le nombre de fichiers et le hash court.

### Étape 5 : Proposer de pousser sur GitHub (si remote configuré)

Si un remote GitHub est configuré, propose de pousser avec `git push`.
Si aucun remote n'est configuré, signale-le et propose de configurer GitHub si je le souhaite.

---

## Règles importantes

- Ne jamais commiter `.env` (il est dans `.gitignore`, mais vérifier quand même)
- Si `.env` apparaît dans les fichiers à commiter, alerter immédiatement et l'exclure
- Toujours montrer ce qui sera sauvegardé AVANT de faire le commit
- Demander confirmation avant d'exécuter le `git push`
- Répondre en français
