# 🎨 Comment activer ton profil GitHub design

Ton nouveau profil est prêt ! Pour qu'il s'affiche sur ta page **github.com/cedrdjio**, GitHub exige que le README soit dans un dépôt **portant exactement ton nom d'utilisateur**. Voici les étapes :

## Étape 1 — Créer le dépôt spécial

1. Va sur [github.com/new](https://github.com/new)
2. Nomme le dépôt exactement : **`cedrdjio`** (comme ton nom d'utilisateur)
3. Mets-le en **Public**
4. GitHub affichera un message spécial : *"You found a secret! cedrdjio/cedrdjio is a special repository..."* ✨
5. Crée le dépôt **sans** cocher "Add a README"

## Étape 2 — Copier les fichiers

Copie ces fichiers de ce dépôt vers le dépôt `cedrdjio/cedrdjio` en gardant la même structure :

```
cedrdjio/
├── README.md                      ← le profil design
├── assets/
│   ├── header.svg                 ← bannière animée à ton nom
│   └── footer.svg                 ← vague animée de fin
└── .github/
    └── workflows/
        └── snake.yml              ← génère le serpent 🐍
```

En ligne de commande :

```bash
git clone https://github.com/cedrdjio/cedrdjio.git
cd cedrdjio
# copie README.md, assets/ et .github/ depuis ce dépôt (branche claude/stoic-darwin-0rvq1s)
git add .
git commit -m "✨ Nouveau profil design"
git push
```

## Étape 3 — Lancer le serpent 🐍

L'animation du serpent est générée par une GitHub Action :

1. Dans le dépôt `cedrdjio/cedrdjio`, va dans l'onglet **Actions**
2. Active les workflows si demandé
3. Clique sur **"Générer le serpent de contributions"** → **Run workflow**
4. Après ~1 minute, le serpent apparaît dans ton README (il se met à jour tout seul chaque nuit)

## ✏️ Personnaliser

- **Ton nom** : il est écrit "CÉDRIC DJIO" dans `assets/header.svg` (ligne du grand texte) — modifie-le si tu préfères une autre orthographe.
- **Les couleurs** : le thème utilise `#00d4ff` (cyan), `#7c3aed` (violet) et `#ff2e97` (rose). Cherche-remplace ces codes dans les 2 SVG et le README pour changer toute la palette d'un coup.
- **La bio et les textes** : tout est dans `README.md`, en français, facile à modifier.

Amuse-toi bien ! 🚀
