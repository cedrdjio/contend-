# SwitchPoint — Studio de contenu réseaux sociaux 🚀

Système complet de production et de publication de contenu pour **SwitchPoint Immigration Agency** (Douala, Cameroun) — agence qui accompagne les Africains francophones vers le Canada, la France, l'Europe et l'Océanie.

Objectif : **transformer l'audience en rendez-vous d'évaluation gratuits** via LinkedIn, Facebook, Instagram et TikTok.

---

## 📦 Ce que contient ce dépôt

| Fichier | Contenu |
| --- | --- |
| [`STRATEGIE-CONTENU.md`](./STRATEGIE-CONTENU.md) | Analyse du site, cible, 6 piliers de contenu, ligne éditoriale par réseau, tunnel de vente. |
| [`CALENDRIER-30-JOURS.md`](./CALENDRIER-30-JOURS.md) | Le calendrier éditorial complet sur 30 jours (hook, réseau, format, CTA par jour). |
| [`CHARTE-VISUELLE-CARROUSELS.md`](./CHARTE-VISUELLE-CARROUSELS.md) | Charte de marque + gabarit slide par slide des carrousels. |
| [`automatisation-n8n/`](./automatisation-n8n/) | Workflow n8n prêt à importer + guide d'installation pour publier automatiquement depuis Notion. |

## 🧭 Le hub central est dans Notion

Le calendrier vivant (où l'on travaille au quotidien) est une **base de données Notion** :
**« SwitchPoint — Studio de contenu réseaux sociaux »** contenant :

- La stratégie sur 1 page.
- La base **📅 Calendrier de contenu — 30 jours** (30 posts, légendes complètes, hashtags, CTA, briefs visuels).
- 4 vues : Table · 📆 Calendrier · 🗂️ Production (par statut) · 📱 Par réseau.

Les fichiers Markdown de ce dépôt sont la **sauvegarde versionnée** de ce hub.

## 🔁 Le flux de travail

```
1. PLANIFIER   → Notion (calendrier, légendes, briefs)
2. PRODUIRE    → Canva (carrousels, à partir des briefs visuels)  → Statut « Prêt »
3. PROGRAMMER  → date + Statut « Programmé »
4. PUBLIER     → n8n lit Notion et publie sur les 4 réseaux       → Statut « Publié »
5. MESURER     → reporter les résultats, ajuster les piliers gagnants
```

## ⚡ Démarrage rapide

1. Ouvrez le hub Notion et parcourez le **📆 Calendrier**.
2. Produisez les 3 premiers carrousels dans Canva (briefs déjà écrits).
3. Suivez [`automatisation-n8n/GUIDE-N8N.md`](./automatisation-n8n/GUIDE-N8N.md) pour brancher la publication automatique.

---

*Contact agence : +237 688 715 318 · contact@switchpoint-immigration.com · Tradex Logpom, Douala.*
