# Courir Fonsegrives

Site de Courir Fonsegrives, club de course à pied de Quint-Fonsegrives.

En ligne : https://courir-fonsegrives.fr/
coucou

## Le dépôt

```text
_rubriques/          le texte de chaque rubrique (voir ci-dessous)
photos/
├── bureau/          les photos des membres du bureau
├── membres/         les photos du trombinoscope
├── partenaires/     les logos des partenaires
├── accueil.jpg      la grande photo du haut de la page
├── affiche-balade-2026.jpg l'affiche de la Balade de la Saune
├── apercu-liens.jpg l'image de l'aperçu des liens partagés (1200 × 630 pixels, tirée du logo)
└── logo.png         le logo carré que les moteurs de recherche affichent
documents/           le bulletin d'adhésion (PDF)
anciennes-adresses/  les adresses de l'ancien site, qui renvoient vers ce site (voir ci-dessous)
images/              le bulletin d'adhésion à son ancienne adresse (voir ci-dessous)
index.html           la mise en page, les couleurs et le code ; assemble les rubriques dans l'ordre de la page
_includes/           deux morceaux de code repris par index.html (icônes des réseaux, texte pour le JSON)
_config.yml          les réglages de Jekyll, qui fabrique le site
robots.txt           pour les moteurs de recherche, avec sitemap.xml : ne pas les supprimer
sitemap.xml
CNAME                le nom de domaine du site ; ne pas le supprimer
.github/workflows/   la publication du site et les aperçus de PR
```

## Modifier un texte

| Fichier de `_rubriques/` | Rubrique |
|---|---|
| `accueil.md` | La grande photo, le titre et le bouton du haut. Le titre d'onglet et la description servent aussi à l'aperçu des liens partagés |
| `presentation.md` | « Course à pied, plaisir et convivialité… » |
| `semaine.md` | Les trois sorties de la semaine |
| `balade.md` | La Balade de la Saune |
| `adhesion.md` | Les tarifs et comment adhérer |
| `bureau.md` | Les membres du bureau, leurs photos, l'adresse mail et la page Strava du club |
| `membres.md` | Le trombinoscope : la liste des membres et leurs photos |
| `partenaires.md` | Les partenaires du club, leur logo, leur site et leurs réseaux sociaux |
| `mentions.md` | Les mentions légales : éditeur, directeur de la publication, hébergeur, données personnelles |

Sur GitHub :

1. Ouvrir le fichier, puis cliquer sur le crayon (« Edit this file »).
2. Changer le texte.
3. Cliquer sur « Commit changes ». Le site est à jour environ une minute plus tard.

Pour déposer une photo : bouton « Add file », puis « Upload files ».

Un fichier a deux parties :

- **En haut, entre les deux lignes `---`** : les titres, les listes et les petits textes. Gardez les guillemets droits (`"…"`) autour de chaque texte. Pour citer, utilisez « ».
- **En bas, après le second `---`** : les paragraphes, en Markdown. Laissez une ligne vide entre deux paragraphes. Un lien s'écrit `[texte du lien](https://adresse)`.

## Les changements courants

**Trombinoscope** (`membres.md`, photos dans `photos/membres/`) :

- Ne jamais écrire le nom de famille complet d'un membre dans le dépôt, ni dans `membres.md` ni dans le nom d'une photo : le dépôt est public. Seule l'initiale du nom va après `initiale:`.
- Ajouter un membre : copier un bloc qui commence par `- prenom:`, le coller dans l'ordre alphabétique des prénoms, puis changer ses valeurs.
- Retirer un membre : supprimer son bloc, puis sa photo.
- Corriger un nom : changer `prenom:` ou `initiale:` dans son bloc.
- Ajouter une photo : la nommer avec le prénom, puis la première et la dernière lettre du nom, sans accent (David Le Bouquin donne `david-ln.jpg`). Deux membres ont ainsi peu de chances d'avoir le même nom de fichier. La déposer, puis mettre son chemin après `photo:`.
- Changer une photo : déposer la nouvelle sous le même nom que l'ancienne, elle la remplace.
- La page recadre la photo en carré, centrée un peu au-dessus du milieu. Réduire une photo de téléphone à environ 400 pixels de large avant de la déposer garde la page rapide.

**Bureau** (`bureau.md`, photos dans `photos/bureau/`) : déposer la photo, puis mettre son chemin après `photo:`. L'adresse de la page Strava du club va après `strava:`.

**Partenaires** (`partenaires.md`) : copier un bloc qui commence par `- nom:`, puis changer ses valeurs. `logo_largeur` et `logo_hauteur` sont la taille de l'image en pixels. Sous `reseaux:`, chaque bloc `- nom:` ajoute un lien vers un réseau social. Instagram, Facebook, Telegram et Twitter ont leur icône.

Certaines lignes sont facultatives :

| Ligne absente | Ce que la page affiche |
|---|---|
| `photo:` dans `membres.md` | Les initiales du membre, qui n'est pas dans le jeu « Qui est-ce ? » |
| `photo:` dans `bureau.md` | Le membre sans photo |
| `strava:` dans `bureau.md` | Pas de lien Strava |
| `site:` dans `partenaires.md` | Le partenaire sans lien |

## Les anciennes adresses

Ce site remplace l'ancien site Joomla de courir-fonsegrives.fr. Des liens et des moteurs de recherche pointent encore vers ses pages, comme `/index.php/adhesion`. Chaque fichier de `anciennes-adresses/` renvoie une de ces adresses vers la bonne rubrique.

Pour en ajouter une, créer dans `anciennes-adresses/` un fichier nommé d'après l'ancienne page (`adhesion.html`), avec seulement ces lignes :

```yaml
---
permalink: /index.php/adhesion
redirect_to: /#adhesion
---
```

- `permalink` est l'ancienne adresse, sans `.html` à la fin.
- `redirect_to` est la rubrique visée, `/#` suivi de l'`id` de la rubrique dans `index.html`.

Un renvoi ne marche pas pour un PDF. L'ancien lien du bulletin d'adhésion reste donc valable grâce à une copie du PDF dans `images/`, sous son ancien nom.

`CNAME` donne le nom de domaine du site à GitHub Pages. Ne pas le supprimer ni le changer.

## Publier

```mermaid
flowchart LR
  main["push sur main"] --> jekyll1["Jekyll fabrique le site"] --> pages["branche gh-pages, en ligne ~1 min après"]
  pr["PR ouverte ou mise à jour"] --> jekyll2["Jekyll fabrique le site"] --> apercu["gh-pages/pr-preview/pr-N"] --> commentaire["commentaire sur la PR avec le lien"]
  fermee["PR fermée ou fusionnée"] --> supprime["aperçu supprimé"]
```

- Ne modifiez pas `gh-pages` à la main.
- Une PR ouverte depuis un fork n'a pas d'aperçu : son jeton ne peut pas écrire dans `gh-pages`.
- Une croix rouge à côté d'un commit ou d'une PR veut dire que la fabrication a échoué, souvent à cause d'une erreur dans le haut d'un fichier `_rubriques/`. La version précédente du site, ou de l'aperçu, reste en ligne.
