# Livrables

Ce dossier contient tous les outputs produits par Claude pour Noah.

## Règle d'or

| Type | Dossier |
|------|---------|
| **Inputs** (documents fournis par Noah : PDFs, exports, notes brutes) | `context/import/` |
| **Outputs** (tout ce que Claude produit : sites, scripts, briefs, analyses) | `livrables/` |

## Organisation

```
livrables/
├── sites-web/       Sites internet (landing pages, sites vitrines, etc.)
├── applications/    Outils, scripts, automatisations
├── youtube/         Contenus vidéo (briefs, scripts, hooks, calendrier éditorial)
├── cabinet/         Livrables pour le cabinet de conseil Chatflow
└── ecole/           Livrables pour l'Apreneur Académie
```

## Convention de nommage

Format : `AAAA-MM-DD_nom-du-projet_version`

Exemples :
- `2026-05-26_landing-chatflow-v1/`
- `2026-05-26_script-youtube-automatisation-ia.md`
- `2026-06-01_workflow-notion-clients_v2.json`

Règles :
- Tout en minuscules
- Tirets à la place des espaces
- Date en préfixe (format ISO : AAAA-MM-DD)
- Version en suffixe si le livrable est amené à évoluer (`_v1`, `_v2`)
- Pour les projets multi-fichiers, créer un sous-dossier plutôt que d'empiler les fichiers
