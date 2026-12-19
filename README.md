# Courir Fonsegrives

Site du club de course à pied de Quint-Fonsegrives, fabriqué avec Jekyll et publié par GitHub Pages.

[Voir le site en ligne](https://courir-fonsegrives.fr/)

## Modifier le contenu

Utilisez seulement ces trois dossiers :

- `_rubriques/` : les textes et les listes ;
- `photos/` : les images, rangées par usage ;
- `documents/` : les PDF à télécharger.

Ne modifiez pas `index.html`, `_config.yml`, `.github/workflows/` ou `gh-pages` pour changer un contenu.

### Les neuf rubriques

| Fichier dans `_rubriques/` | Contenu |
|---|---|
| `accueil.md` | Photo, titre, introduction et bouton du haut |
| `presentation.md` | Présentation du club |
| `semaine.md` | Sorties de la semaine |
| `balade.md` | Balade de la Saune |
| `adhesion.md` | Tarifs, démarche et bulletin |
| `bureau.md` | Membres du bureau, contact et Strava |
| `membres.md` | Trombinoscope et jeu « Qui est-ce ? » |
| `partenaires.md` | Partenaires, logos et liens |
| `mentions.md` | Mentions légales : éditeur, publication, hébergeur |

### Circuit de publication

**Modification → pull request → validation → aperçu → relecture → fusion sur `main` → site en ligne**

1. Ouvrez le fichier, cliquez sur le crayon **Edit this file**, changez le texte.
2. Cliquez sur **Commit changes** en choisissant de créer une branche et une pull request (PR), sans commit direct sur `main`.
3. Attendez le contrôle **Valider les contenus** sur la PR. S'il échoue, lisez le fichier et le champ indiqués, puis corrigez.
4. Ouvrez le lien d'aperçu ajouté dans les commentaires de la PR et vérifiez le résultat.
5. Après relecture, fusionnez la PR. Le site est mis à jour environ une minute plus tard.

### Repères dans un fichier de rubrique

| Emplacement | Contenu |
|---|---|
| Entre les deux lignes `---` | Titres, listes et petits textes (YAML) |
| Après le second `---` | Paragraphes et liens (Markdown) |

- Gardez les lignes `---`, l'indentation, les noms des champs et les guillemets existants.
- Utilisez des guillemets français « » dans les textes.
- Laissez une ligne vide entre deux paragraphes.
- Écrivez un lien ainsi : `[texte du lien](https://adresse)`.

### Listes, images et documents

Pour ajouter un élément à une liste, copiez un bloc existant, collez-le au bon endroit et changez ses valeurs.

- **Sortie ou tarif** : copiez un bloc dans `semaine.md` ou `adhesion.md`.
- **Membre du bureau** : copiez un bloc dans `bureau.md`. Déposez la photo dans `photos/bureau/`.
- **Membre du trombinoscope** : voir les règles de confidentialité ci-dessous.
- **Partenaire** : déposez le logo dans `photos/partenaires/`, puis copiez un bloc dans `partenaires.md`. Renseignez `nom`, `logo` et `texte` ; `site` et `reseaux` sont facultatifs. N'ajoutez pas de dimensions au logo.
- **Image** : déposez-la dans le dossier `photos/` correspondant. Maximum **2 Mo** ; environ **400 px de large** suffisent pour un membre.
- **Bulletin PDF** : deux copies à maintenir (voir ci-dessous).

### Confidentialité du trombinoscope

Le dépôt est public. Ne jamais écrire le nom de famille complet d'un membre, ni dans `membres.md` ni dans le nom d'une photo.

- Seule l'initiale du nom va après `initiale:` (une seule lettre).
- La clé `nom` est interdite dans les membres du trombinoscope ; le validateur la refuse.
- Pour ajouter un membre : copiez un bloc `- prenom:`, collez-le dans l'ordre alphabétique, changez ses valeurs.
- Pour la photo : nommez-la avec le prénom, puis la première et la dernière lettre du nom, sans accent (David Le Bouquin donne `david-ln.jpg`). Déposez-la dans `photos/membres/`, puis mettez son chemin après `photo:`.
- Sans photo, les initiales s'affichent et la carte reste hors du jeu « Qui est-ce ? ».
- Pour retirer un membre : supprimez son bloc et son ancienne photo si elle n'est plus utilisée.
- Chaque membre peut demander la suppression ou la correction de ses informations par simple mail au club.

### Deux copies du bulletin PDF

Le bulletin d'adhésion existe en deux exemplaires à maintenir ensemble :

- `documents/bulletin-adhesion-2026-2027.pdf` : la copie liée depuis `adhesion.md` ;
- `images/Bulletin_dadhésion_2026-2027.pdf` : la copie à l'ancienne adresse, pour les liens existant déjà.

Quand le bulletin change, remplacez les deux fichiers.

### Anciennes adresses et CNAME

- `anciennes-adresses/` : chaque fichier renvoie une ancienne URL du site Joomla vers la bonne rubrique. Pour en ajouter une, créez un fichier avec `permalink:` (l'ancienne adresse) et `redirect_to:` (la rubrique visée, `/#` suivi de l'id).
- `CNAME` : donne le nom de domaine du site à GitHub Pages. Ne pas le supprimer ni le changer.
- `images/` : contient l'ancienne copie du bulletin PDF (voir ci-dessus).

## Pour les mainteneurs

- `index.html` : mise en page et assemblage des rubriques.
- `_config.yml` : configuration de Jekyll.
- `.github/workflows/` : validation, aperçus et publication.
- `scripts/valider_contenus.rb` : validation des contenus.

Lancez le même contrôle qu'en CI avec :

```sh
ruby scripts/valider_contenus.rb
```

<details>
<summary><strong>Voir le site en local avec Docker ou Podman</strong></summary>

N'ouvrez pas `index.html` directement : le contenu est assemblé par Jekyll. Depuis la racine du dépôt :

```sh
podman run --rm -it -p 4000:4000 -v "$PWD:/srv:Z" -w /srv docker.io/library/ruby:3.3 \
  bash -c 'gem install github-pages -v 232 --no-document && jekyll serve --host 0.0.0.0'
```

Puis ouvrez [l'aperçu local](http://localhost:4000).

</details>
