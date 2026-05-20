# BEVIGUEN × AI Deployment

Repository centralisant les briques de **déploiement IA** pour Beviguen Investissements.  
Premier module opérationnel : **Beviguen Weekly**, la newsletter hebdomadaire des marchés.

---

## 🌐 Site en ligne

Le repo est publié via **GitHub Pages** :  
**https://adjellalil.github.io/BEVIGUEN-x-AI_Deployment/**

La page d'accueil liste l'ensemble des éditions publiées et donne accès à chaque newsletter dans son rendu HTML complet, au format A4 imprimable, brandé charte Beviguen.

---

## 📁 Architecture

```
BEVIGUEN-x-AI_Deployment/
├── README.md                          ← ce fichier
├── index.html                         ← page d'accueil (GitHub Pages)
├── prompt.md                          ← prompt système autoporteur (HTML inline)
└── semaines/
    └── 2026/
        ├── s18-2026-04-27.html        ← newsletters publiées
        ├── s19-2026-05-04.html
        └── s20-2026-05-11.html
```

**Convention de nommage** : `sNN-AAAA-MM-JJ.html` où `MM-JJ` est le **lundi ISO** de la semaine couverte.

---

## ⚙️ Activer GitHub Pages

Une fois le repo poussé :

1. Ouvrir le repo sur GitHub
2. **Settings → Pages**
3. **Source** : `Deploy from a branch`
4. **Branch** : `main` / `/ (root)` → **Save**
5. Attendre ~30 secondes
6. URL en ligne : `https://adjellalil.github.io/BEVIGUEN-x-AI_Deployment/`

---

## ✍️ Publier une nouvelle édition

### Avec Claude

1. Ouvrir une conversation Claude
2. Coller le contenu de [`prompt.md`](./prompt.md) comme instruction
3. Demander : *« Génère la newsletter Beviguen Weekly de la semaine en cours »*
4. Claude produit un HTML complet conforme à la charte
5. Sauvegarder le HTML dans `semaines/AAAA/sNN-AAAA-MM-JJ.html`
6. Ajouter une nouvelle entrée en tête de la liste dans `index.html`
7. Commit + push

### Sans Claude

1. Dupliquer une newsletter existante de `semaines/2026/`
2. Modifier le contenu en respectant les règles éditoriales (voir `prompt.md`)
3. Renommer selon la convention `sNN-AAAA-MM-JJ.html`
4. Ajouter l'entrée dans `index.html`
5. Commit + push

---

## 🎨 Charte graphique Beviguen

| Variable | Hex | Usage |
|---|---|---|
| `--bleu-signature` | `#6096C9` | Accents, éléments clés |
| `--bleu-profond` | `#1F3A5F` | Titres forts, fonds institutionnels |
| `--bleu-clair` | `#B8D1E6` | Fonds doux, encadrés |
| `--encre` | `#1A2332` | Texte courant |
| `--gris-ardoise` | `#5A6878` | Métadonnées |
| `--gris-doux` | `#C8D2DC` | Séparateurs |
| `--fond-neutre` | `#F5F7FA` | Fonds alternatifs |
| `--vert` | `#6BA368` | Indicateurs positifs |
| `--rouge` | `#C25450` | Indicateurs négatifs |
| `--ambre` | `#D4A24C` | Indicateurs de vigilance |

**Polices** : Georgia (serif) pour titres et corps, Helvetica/Arial (sans) pour UI et métadonnées.

---

## 📋 Règles éditoriales clés

- **Périmètre temporel** : semaine ISO en cours uniquement, jamais d'actualité hors semaine.
- **Volume** : 12 à 14 actualités par semaine complète, proportionnel si semaine partielle.
- **Format article** : titre 6-13 mots, corps 150-175 mots, justifié, factuel, sans opinion.
- **Sources autorisées** : Reuters, AFP, Bloomberg, Les Échos, L'Agefi, Boursorama, Zonebourse, Coindesk.
- **Tags thématiques** : `tag-macro`, `tag-geopol`, `tag-banque-centrale`, `tag-valeurs`, `tag-regul`, `tag-crypto`.

Détails complets dans [`prompt.md`](./prompt.md).

---

## 🖨 Format

Chaque newsletter est conçue en **A4 portrait** (210 × 297 mm), imprimable directement depuis le navigateur (Ctrl+P). Une couverture, des sections de jour, des fiches d'actualité avec tags colorés et indicateurs chiffrés.

---

## 📊 Éditions publiées

| Semaine | Période | Articles | Lien |
|---|---|---|---|
| 20 | 11–15 mai 2026 | 13 | [s20-2026-05-11.html](./semaines/2026/s20-2026-05-11.html) |
| 19 | 4–10 mai 2026 | 12 | [s19-2026-05-04.html](./semaines/2026/s19-2026-05-04.html) |
| 18 | 27 avril–3 mai 2026 | 12 | [s18-2026-04-27.html](./semaines/2026/s18-2026-04-27.html) |

---

*Maintenu par l'équipe Beviguen Investissements · Confidentiel — Usage interne.*
