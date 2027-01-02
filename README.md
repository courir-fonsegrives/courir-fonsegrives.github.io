# Courir Fonsegrives

Site du club de course à pied de Quint-Fonsegrives, fabriqué avec Jekyll et publié par GitHub Pages.

[Voir le site en ligne](https://courir-fonsegrives.fr/)

---

## Modifier le site

### Se connecter

**Première fois : créez votre token**

1. Ouvrez ce lien : [github.com/settings/personal-access-tokens](https://github.com/settings/personal-access-tokens/new?name=Sveltia+CMS&contents=write&pull_requests=write&statuses=read&metadata=read)
2. Remplir chacun des champs avec les valeurs ci-dessous

| Champ GitHub | Valeur |
|---|---|
| **Token name** | `Sveltia CMS` |
| **Expiration** | **« No expiration »** |
| **Description** | Vide ou texte libre |
| **Resource owner** | **courir-fonsegrives** |
| **Repository access** | **Only select repositories** → `courir-fonsegrives/courir-fonsegrives.github.io` |
| **Permissions → Repository permissions** | |
| ↳ **Contents** | **Read and write** |
| ↳ **Pull requests** | **Read and write** |
| ↳ **Commit statuses** | **Read** |
| ↳ **Metadata** | **Read** |

3. Cliquez sur **Generate token**
4. **Copiez le token immédiatement** et gardez cette page ouverte pour l'instant
5. Allez sur [courir-fonsegrives.fr/admin/](https://courir-fonsegrives.fr/admin/)
2. Cliquez sur **« Sign In Using Access Token »**
3. Collez votre token dans le champ et cliquez sur **« Sign In »**
4. vous pouvez fermer la page GitHub avec le token 

> **Sécurité** : ne partagez jamais ce token et ne l'enregistrez jamais dans un fichier du dépôt.

### Que pouvez-vous modifier ?

Cliquez sur **« Rubriques du site »**, puis choisissez :

| Rubrique | Ce que vous pouvez changer |
|---|---|
| Accueil | Photo, titre, introduction, bouton du haut |
| Course annoncée | Affiche posée sur la photo d'accueil, petit texte dessous, lien vers le site de la course |
| Présentation | Texte de présentation du club |
| Semaine | Sorties de la semaine (jour, horaire, description) |
| Balade de la Saune | Date, affiche, texte, lien du site |
| Adhésion | Tarifs, texte, démarches |
| Bureau | Membres, photos, rôles, contact, Strava |
| Membres (trombinoscope) | Prénoms, initiales, photos |
| Partenaires | Noms, logos, descriptions, liens |
| Mentions légales | Éditeur, directeur, hébergeur |

### Modifier du contenu

**Champs texte simples** (titre, libellé, jour, prix, rôle, etc.) : cliquez dans le champ et tapez votre texte.

**Champs texte longs** (introduction, description, texte de la rubrique) : cliquez dans le champ. Vous pouvez utiliser le mode **rich text** (mise en forme visuelle) ou le mode **raw** (Markdown). Pour un lien, écrivez `[texte du lien](https://adresse)`.

**Champs image** (photo, affiche, logo) :
1. Cliquez sur le champ image
2. Cliquez sur **Choose file** ou glissez-déposez votre image
3. L'image est envoyée dans le dossier `photos/` correspondant
4. Remplissez le champ **Description** qui accompagne l'image (important pour l'accessibilité)
5. Taille maximum : **2 Mo**

**Listes** (sorties, tarifs, membres, partenaires, réseaux sociaux) :
1. Cliquez sur le bouton **+** ou **Add** pour ajouter un élément
2. Remplissez les champs de l'élément
3. Utilisez les flèches **↑↓** pour réordonner
4. Cliquez sur la **poubelle** pour supprimer un élément

**Champs groupés** (éditeur, directeur de publication, hébergeur dans Mentions légales) : dépliez le groupe en cliquant dessus, puis remplissez chaque sous-champ.

### Annoncer une course

Dans **« Course annoncée »**, remplacez l'affiche, sa description, le petit texte et l'adresse du site, puis cochez **« Afficher l'affiche sur l'accueil »**.

Rien ne disparaît tout seul après la course : décochez la case pour retirer l'affiche. Les champs restent prêts pour la course suivante.

### Enregistrer et publication

1. Cliquez sur **« Enregistrer »** en haut à droite, puis sur **« Envoyer en révision »** quand Sveltia le propose.
2. Pour voir le résultat, attendez une à deux minutes, puis cliquez sur **« Voir l'aperçu »** dans la barre de l'éditeur. Tant que l'aperçu se prépare, le bouton est grisé.
3. Un mainteneur du club relit votre modification et l'approuve. Elle passe alors au statut **« Prêt »**.
4. Cliquez sur **« Publier »**, ou laissez le mainteneur le faire. Le site est à jour quelques minutes plus tard.

> **Pas de bouton d'aperçu ?** Rouvrez la rubrique. S'il manque toujours, votre token date peut-être d'avant l'ajout de la permission **Commit statuses : Read** : ajoutez-la dans [vos tokens GitHub](https://github.com/settings/personal-access-tokens).

> **Pas de bouton « Publier », ou publication refusée ?** Votre modification n'est pas encore approuvée. Passer soi-même au statut « Prêt » ne suffit pas : GitHub exige l'accord d'une autre personne. Toute nouvelle modification demande une nouvelle approbation.

### Règles à connaître

**Photos** : 2 Mo maximum. Pour un membre du bureau ou du trombinoscope, environ 400 px de large suffisent.

**Trombinoscope (confidentialité)** : ne jamais écrire le nom de famille complet d'un membre.

- Prénom seulement dans le champ « Prénom »
- Une seule lettre dans « Initiale du nom »
- Pour la photo : nommez le fichier avec le prénom, puis la première et la dernière lettre du nom, sans accent (David Le Bouquin donne `david-ln.jpg`)
- Sans photo, les initiales s'affichent et la carte reste hors du jeu « Qui est-ce ? »
- Chaque membre peut demander la suppression ou la correction de ses informations par simple mail au club

**Liens** : dans les champs texte, écrivez un lien ainsi : `[texte du lien](https://adresse)`.

---

## Pour les mainteneurs

### Structure du dépôt

- `_rubriques/` : les textes et les listes (10 fichiers, voir tableau ci-dessous)
- `photos/` : les images, rangées par usage (`bureau/`, `courses/`, `membres/`, `partenaires/`, etc.)
- `documents/` : les PDF à télécharger
- `index.html` : mise en page et assemblage des rubriques
- `_config.yml` : configuration de Jekyll
- `.github/workflows/` : validation, aperçus et publication
- `scripts/valider_contenus.rb` : validation des contenus
- `anciennes-adresses/` : redirections depuis l'ancien site Joomla
- `CNAME` : nom de domaine pour GitHub Pages
- `images/` : ancienne copie du bulletin PDF

Ne modifiez pas `index.html`, `_config.yml`, `.github/workflows/` ou `gh-pages` pour changer un contenu.

### Les dix rubriques (fichiers)

| Fichier dans `_rubriques/` | Contenu |
|---|---|
| `accueil.md` | Photo, titre, introduction et bouton du haut |
| `course.md` | Course annoncée : affiche sur la photo d'accueil |
| `presentation.md` | Présentation du club |
| `semaine.md` | Sorties de la semaine |
| `balade.md` | Balade de la Saune |
| `adhesion.md` | Tarifs, démarche et bulletin |
| `bureau.md` | Membres du bureau, contact et Strava |
| `membres.md` | Trombinoscope et jeu « Qui est-ce ? » |
| `partenaires.md` | Partenaires, logos et liens |
| `mentions.md` | Mentions légales : éditeur, publication, hébergeur |

### Relire et publier depuis Sveltia

1. Dans [l'admin](https://courir-fonsegrives.fr/admin/), ouvrez **« Flux éditorial »**, puis la modification à relire.
2. Vérifiez l'aperçu avec **« Voir l'aperçu »**.
3. Cliquez sur **« Réviser »**, puis sur **« Approuver »** ou **« Demander des modifications »**. Approuver ici approuve aussi la PR sur GitHub.
4. Une fois la modification au statut **« Prêt »**, cliquez sur **« Publier »** : la PR est fusionnée et le site se met à jour.

### Modifier un fichier directement (sans Sveltia)

**Circuit de publication** : Modification → pull request → validation → aperçu → relecture → fusion sur `main` → site en ligne

1. Ouvrez le fichier, cliquez sur le crayon **Edit this file**, changez le texte.
2. Cliquez sur **Commit changes** en choisissant de créer une branche et une pull request (PR), sans commit direct sur `main`.
3. Attendez le contrôle **Valider les contenus** sur la PR. S'il échoue, lisez le fichier et le champ indiqués, puis corrigez.
4. Ouvrez le lien d'aperçu ajouté dans les commentaires de la PR et vérifiez le résultat. Pour une modification faite dans Sveltia, le même lien est dans l'admin.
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

### Listes, images et documents (édition de fichiers)

Pour ajouter un élément à une liste, copiez un bloc existant, collez-le au bon endroit et changez ses valeurs.

- **Sortie ou tarif** : copiez un bloc dans `semaine.md` ou `adhesion.md`.
- **Membre du bureau** : copiez un bloc dans `bureau.md`. Déposez la photo dans `photos/bureau/`.
- **Membre du trombinoscope** : voir les règles de confidentialité dans le guide Sveltia ci-dessus.
- **Partenaire** : déposez le logo dans `photos/partenaires/`, puis copiez un bloc dans `partenaires.md`. Renseignez `nom`, `logo` et `texte` ; `site` et `reseaux` sont facultatifs. N'ajoutez pas de dimensions au logo.
- **Image** : déposez-la dans le dossier `photos/` correspondant. Maximum **2 Mo** ; environ **400 px de large** suffisent pour un membre.
- **Bulletin PDF** : deux copies à maintenir (voir ci-dessous).

### Deux copies du bulletin PDF

Le bulletin d'adhésion existe en deux exemplaires à maintenir ensemble :

- `documents/bulletin-adhesion-2026-2027.pdf` : la copie liée depuis `adhesion.md` ;
- `images/Bulletin_dadhésion_2026-2027.pdf` : la copie à l'ancienne adresse, pour les liens existant déjà.

Quand le bulletin change, remplacez les deux fichiers.

### Anciennes adresses et CNAME

- `anciennes-adresses/` : chaque fichier renvoie une ancienne URL du site Joomla vers la bonne rubrique. Pour en ajouter une, créez un fichier avec `permalink:` (l'ancienne adresse) et `redirect_to:` (la rubrique visée, `/#` suivi de l'id).
- `CNAME` : donne le nom de domaine du site à GitHub Pages. Ne pas le supprimer ni le changer.
- `images/` : contient l'ancienne copie du bulletin PDF (voir ci-dessus).

### Voir le site en local avec Docker ou Podman

N'ouvrez pas `index.html` directement : le contenu est assemblé par Jekyll. Depuis la racine du dépôt :

```sh
podman run --rm -it -p 4000:4000 -v "$PWD:/srv:Z" -w /srv docker.io/library/ruby:3.3 \
  bash -c 'gem install github-pages -v 232 --no-document && jekyll serve --host 0.0.0.0'
```

Puis ouvrez [l'aperçu local](http://localhost:4000).

Lancez le même contrôle qu'en CI avec :

```sh
ruby scripts/valider_contenus.rb
```
