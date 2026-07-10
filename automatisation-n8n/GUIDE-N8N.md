# Guide — Publier automatiquement depuis Notion avec n8n

Ce guide branche votre calendrier Notion à vos réseaux sociaux : **vous programmez dans Notion, n8n publie tout seul.**

> Fichier à importer : [`workflow-notion-vers-reseaux.json`](./workflow-notion-vers-reseaux.json)

---

## 🧠 Le principe

```
Notion (Statut = Programmé, Date = aujourd'hui)
        │   n8n lit la base chaque matin à 08:00
        ▼
   Aiguillage par réseau  →  LinkedIn · Facebook · Instagram · TikTok
        ▼
   Notion : Statut → « Publié »
```

## 1) Installer n8n (gratuit, self-hosted)

Option la plus simple — **n8n Cloud** (essai gratuit) : créez un compte sur n8n.io, rien à installer.

Option gratuite auto-hébergée (Docker) :
```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```
Ouvrez ensuite `http://localhost:5678`.

## 2) Importer le workflow

Dans n8n : **menu ⋯ → Import from File →** sélectionnez `workflow-notion-vers-reseaux.json`.

## 3) Connecter Notion

1. Créez une intégration Notion : https://www.notion.so/my-integrations → **New integration** → copiez le **Internal Integration Secret**.
2. Dans Notion, ouvrez la base **📅 Calendrier de contenu — 30 jours** → menu ⋯ → **Connections → Ajouter votre intégration** (sinon n8n ne verra pas la base).
3. Dans n8n, sur les 2 nœuds Notion, créez un **credential Notion API** avec ce secret.
4. La base est déjà pré-remplie dans le workflow (ID `78405de2-8c0a-454e-b737-782f1d3fcd28`). Vérifiez qu'elle apparaît bien dans la liste.

## 4) Ajouter une propriété « URL du visuel » dans Notion

Facebook, Instagram et TikTok ont besoin d'une **image/vidéo accessible par URL publique**.
- Ajoutez à la base une propriété **URL** nommée par ex. `Visuel URL`.
- Collez-y le lien direct de l'image (export Canva, ou un lien Google Drive/Cloudinary public).
- Dans le workflow, l'expression `{{ $json.property_visuel_url }}` pointe vers cette valeur (ajustez le nom exact si besoin — voir §7).

## 5) Connecter chaque réseau

| Réseau | Ce qu'il faut | Où l'obtenir |
| --- | --- | --- |
| **LinkedIn** | OAuth2 (LinkedIn) + ID de page/organisation | https://www.linkedin.com/developers/ |
| **Facebook** | Page Access Token + ID de la Page | https://developers.facebook.com/ (Graph API) |
| **Instagram** | Compte **Pro** lié à la Page FB + même token + ID du compte IG | Même app Meta que Facebook |
| **TikTok** | Content Posting API (token OAuth) | https://developers.tiktok.com/ |

> Remplacez dans le workflow les placeholders : `VOTRE_ID_PAGE`, `VOTRE_ID_PAGE_FB`, `VOTRE_ID_COMPTE_IG`, `VOTRE_PAGE_ACCESS_TOKEN`, `VOTRE_TOKEN_TIKTOK`.
>
> ⚠️ **Ne stockez jamais les tokens en clair.** Utilisez les **Credentials** n8n (chiffrés) plutôt que de les coller dans les URLs. Les placeholders dans le JSON sont là pour montrer la structure — déplacez-les dans un credential dès que possible.

### Précisions par réseau
- **Instagram** se publie en **2 étapes** (déjà câblées) : créer le conteneur média, puis `media_publish`.
- **TikTok** : l'API envoie la vidéo dans la **boîte de réception** de l'app TikTok ; selon votre niveau d'accès API, la publication directe peut nécessiter une validation TikTok. Commencez en mode « brouillon/inbox ».
- **LinkedIn** : ici en texte seul (`shareMediaCategory: NONE`). Pour publier une image, il faut d'abord l'enregistrer via l'API Assets puis référencer l'URN — étape avancée.

## 6) Passer un post en « Programmé »

Dans Notion : ouvrez un post → mettez **Statut = Programmé** et vérifiez la **Date**. Le lendemain matin (ou à l'heure du trigger), il part tout seul.

Pour tester tout de suite : ouvrez le workflow dans n8n et cliquez **Execute Workflow** (mettez un post en `Programmé` avec la date du jour d'abord).

## 7) Vérifier les noms de propriétés

Le nœud Notion renvoie les propriétés sous des clés du type `property_nom_de_la_propriete` (minuscules, accents retirés, espaces → `_`). Après un premier **Execute**, regardez la sortie du nœud *« Notion — posts du jour »* et ajustez les expressions (`property_legende`, `property_cta`, `property_hashtags`, `property_reseau_principal`, `property_visuel_url`) pour qu'elles collent exactement.

## 8) Bonnes pratiques

- **Commencez par 1 seul réseau** (ex. Facebook), validez, puis activez les autres.
- Gardez une **validation humaine** : ne passez en `Programmé` que les posts dont le visuel est prêt.
- Activez les **notifications d'erreur** n8n (Settings → onError) pour être prévenu si une publication échoue.
- Sauvegardez vos credentials ; ne committez jamais de token dans Git.

---

### Alternative sans code
Si n8n vous semble trop technique au départ, vous pouvez démarrer avec **Buffer**, **Metricool** ou **Meta Business Suite** (programmation manuelle), puis basculer sur n8n une fois le rythme pris. La stratégie et le calendrier Notion restent les mêmes.
