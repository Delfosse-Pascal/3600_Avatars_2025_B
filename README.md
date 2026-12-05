# 3600 Avatars 2025 B — Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 3600_Avatars_2025_B »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/3600_Avatars_2025_B/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 2 · sous-dossiers (non versionnés) : 59 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web statique, en français, généré pour la collection **3600 Avatars 2025 B**. Toute la navigation et toutes les fonctionnalités d'interface fonctionnent hors-ligne, directement depuis le système de fichiers (protocole `file://`).

---

## 1. Ouverture locale

Double-cliquer sur **`index.html`** à la racine. Aucun serveur web, aucune compilation, aucune dépendance Internet bloquante. Navigateurs cibles : Chrome, Firefox, Edge (versions ≤ 2 ans).

---

## 2. Arborescence

```
3600_Avatars_2025_B/
├── index.html                       ← Accueil racine (tuiles vers Galerie et Musique)
├── README.md                        ← Ce fichier
├── _menu_targets.json               ← Mapping vérifié du menu principal (hors livrable, préfixe « _ »)
├── renomage_des_tiroirs.bat         ← Utilitaire d'origine (conservé tel quel)
│
├── image/
│   ├── index.html                   ← Hub des 59 collections (page 1, 50 entrées)
│   ├── page-2.html                  ← Hub des 59 collections (page 2, 9 entrées)
│   ├── Avatar_001/
│   │   ├── index.html               ← Galerie Avatar_001 (page 1, 50 visuels)
│   │   ├── page-2.html              ← Galerie Avatar_001 (page 2, 10 visuels)
│   │   └── 01.png … 60.png          ← 60 visuels PNG
│   ├── Avatar_002/  …  Avatar_059/  ← Même structure (2 pages × 60 visuels chacune)
│
└── musique/
    ├── index.html                   ← Lecteur HTML5 des 7 pistes d'ambiance
    └── Musique (1).mp3 … (7).mp3
```

**Totaux :** 122 pages HTML, 3 547 médias indexés (3 540 PNG + 7 MP3), 60 collections.

---

## 3. Fonctionnalités

### 3.1 Trois menus présents sur chaque page (ordre fixe, centrés)

1. **Menu principal** (`nav.main-menu`) — 11 liens vers le site Pascal Delfosse (`filedn.eu/llN3kr5vmyEBPIWCwFj3O6h`). Voir tableau §4.
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) — quatre boutons :
   - **Musique** : ouvre `musique/index.html` dans une fenêtre flottante (480 × 380, redimensionnable). Persistance audio entre navigations grâce au nom de fenêtre fixe `lecteurMusique`.
   - **Police** : cycle entre 5 polices (Calligraphique → Courier → Georgia → Trebuchet → Verdana). Le bouton affiche la police courante. Sauvegarde dans `localStorage["font-idx"]`.
   - **Accueil** : retour à `index.html` racine en chemin relatif.
   - **Clair/Sombre** : bascule l'attribut `data-theme` sur `<html>`. Sauvegarde dans `localStorage["theme"]`.

### 3.2 Galeries média

- Grille adaptative `auto-fill / minmax(180px, 1fr)`.
- Sous chaque vignette : nom du fichier et taille (Ko ou Mo).
- Clic sur image → lightbox plein écran (touche **Échap** ferme, flèches gauche/droite naviguent).
- Lecteurs audio HTML5 natifs avec `preload="none"` (économie de ressources).

### 3.3 Pagination

Strictement plus de 50 médias dans un dossier déclenche la pagination par tranches de 50. Navigation **« ← Précédent · 1 · 2 · … · Suivant → »**. La page courante est mise en évidence et non-cliquable.

### 3.4 Variation visuelle entre pages

Chaque page possède une empreinte distincte : forme des tuiles (hexagone, rond, losange, trapèze, rectangle, carré arrondi), gradient d'en-tête (teinte dérivée du nom de la page), motifs de fond. Aucune page n'est un clone exact d'une autre.

---

## 4. Menu principal — table de mapping (traçabilité)

Vérifié le **2026-05-31** par fetch HTTP de chaque cible et confrontation à `index_links.js` distant. Aucune URL n'est construite par concaténation `label.replace(' ','_')` ; chaque entrée est issue d'une recherche dirigée dans le catalogue réel.

| # | Étiquette | URL retenue | Statut HTTP | Source du mapping |
|---|-----------|-------------|-------------|-------------------|
| 1 | Accueil | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 | racine |
| 2 | Menu Rapide | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 | fallback racine (pas d'équivalent réel) |
| 3 | Aleatoire | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/sitealeatoire/index.html` | 200 | `index_links.js` |
| 4 | Mes Bannieres | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html` | 200 | `index_links.js` |
| 5 | Musique Pascal | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/La_Musique_Libre/index.html` | 200 | `index_links.js` |
| 6 | Menu Sociaux | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html` | 200 | `index_links.js` |
| 7 | Mon Arts | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Toiles_De_Pascal/index.html` | 200 | `index_links.js` |
| 8 | Video en ligne | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html` | 200 | `index_links.js` |
| 9 | Clips Video | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html` | 200 | `index_links.js` |
| 10 | Folie De Pascal | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html` | 200 | `index_links.js` |
| 11 | Illution Optique | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/300_illusions_Optiques/index.html` | 200 | `index_links.js` |

La table source vit dans `_menu_targets.json` (préfixe `_` → hors livrable, conservée pour audit cross-build). Régénérer le site nécessite de revalider chaque ligne (catalogue distant susceptible d'évoluer).

---

## 5. Ressources externes (échec silencieux)

Quatre ressources sont injectées dans `<head>` à titre d'enrichissement uniquement. Chacune porte `onerror="this.remove()"` ; la défaillance d'une, plusieurs ou toutes ces ressources **ne casse jamais** le rendu, car tout le CSS et tout le JavaScript critique sont inlinés dans chaque page.

| Ressource | Rôle | Statut |
|-----------|------|--------|
| `Site_Web/style.css` | Embellit la barre sociale (icônes SVG) | optionnelle |
| `Site_Web/basedusite.css` | Variables de base | optionnelle |
| `Site_Web/script.js` | Icônes de réseaux dans `.social-menu` | optionnelle |
| `Site_Web/favicondepascal.png|ico` | Favicon | optionnelle |

**`Site_Web/menu.js` est explicitement exclu** : il écrasait `header.innerHTML`, détruisant la barre d'outils. Le menu principal est reproduit en HTML inline (voir §3.1).

---

## 6. Architecture JavaScript (règles dures)

Un **unique** gestionnaire `click` est attaché à `document` et utilise la délégation d'événements. Cela rend le site résistant à toute mutation DOM ultérieure par un script externe. Le code respecte les interdictions du cahier des charges :

- pas de `MutationObserver` ;
- pas de `element.style.cssText +=` ;
- pas de chaînes de `setTimeout` palliatives ;
- pas de `document.write` ;
- pas de `setInterval` ;
- accès `localStorage` toujours dans `try/catch` (protocole `file://` peut bloquer).

Le centrage des trois menus est verrouillé par **trois couches indépendantes** : règles CSS `!important`, attributs `style=""` sur les `<nav>`/`<header>`, et application JS via `element.style.setProperty(prop, val, 'important')` au `DOMContentLoaded`.

---

## 7. Récapitulatif chiffré

- **122** pages HTML produites
- **3 547** médias indexés (3 540 PNG + 7 MP3)
- **60** collections (59 dossiers d'avatars + 1 dossier musique)
- **11/11** entrées du menu principal raccordées avec statut HTTP 200 vérifié
- **0** lien interne cassé
- **0** page orpheline (graphe d'atteignabilité complet depuis `/index.html`)

---

## 8. Note sur les curseurs

Aucun dossier de curseurs (`*.cur`, `*.ani`) n'a été détecté dans cette arborescence. Si un dossier de ce type est ajouté ultérieurement et que le générateur est relancé, une page dédiée listera les fichiers téléchargeables, avec mention « Clic droit → Enregistrer sous » et instructions d'installation Windows (Paramètres → Périphériques → Souris → Options de souris supplémentaires → Pointeurs → Parcourir).
