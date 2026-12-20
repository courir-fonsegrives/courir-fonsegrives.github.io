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

### Sveltia CMS : les rubriques du site

Sveltia CMS couvre les neuf rubriques du site (déclarées dans `admin/config.yml`). L'admin est disponible sur [courir-fonsegrives.fr/admin/](https://courir-fonsegrives.fr/admin/) et sur chaque preview (ajoutez `admin/` à l'URL de l'aperçu).

**OAuth est désactivé volontairement** (`auth_methods: [token]`) : pas de Worker Cloudflare, seule la connexion par **token personnel (PAT)** est possible — bouton **« Sign In with Token »** sur l'écran de login (voir « Entretenir le pilote Sveltia » plus bas).

**Conditions d'accès** :

- Un compte GitHub.
- Ce compte doit être **membre de l'organisation** [courir-fonsegrives](https://github.com/courir-fonsegrives) avec un **accès en écriture** au dépôt (rôle Write, Maintain ou Admin, directement ou via une équipe). Sinon, demandez à un mainteneur de vous l'accorder.

Mode d'emploi :

1. Ouvrez [l'admin](https://courir-fonsegrives.fr/admin/) (ou `admin/` sur une preview).
2. Cliquez sur **« Sign In with Token »**, puis sur le **lien de création de token** dans la boîte de dialogue : la page GitHub s'ouvre avec les champs **pré-remplis**.
3. Vérifiez les champs pré-remplis, puis générez le token :
   - **Resource owner** : `courir-fonsegrives` ;
   - **Repository access** : *Only select repositories* → `courir-fonsegrives/courir-fonsegrives.github.io` ;
   - **Permissions** (*Repository permissions*, bouton **Add permissions** si besoin) :
     - **Contents** : Read and write ;
     - **Pull requests** : Read and write (sans elle, l'enregistrement échoue à la création de la PR) ;
     - **Metadata** : Read-only (ajoutée automatiquement, obligatoire).
4. Copiez le token et collez-le dans la boîte de dialogue de l'admin. Ne le partagez jamais et ne le commitez pas.
5. Ouvrez **Rubriques du site**, puis la rubrique voulue.
6. Modifiez les champs. Pour une image, ajoutez ou remplacez le fichier dans `photos/` via le champ image, puis vérifiez sa description. Taille maximum : **2 Mio**.
7. Cliquez sur **Enregistrer** : Sveltia crée une branche et une PR, sans commit direct sur `main`.
8. Dans la PR, attendez les contrôles verts et ouvrez l'aperçu ajouté dans les commentaires. Vérifiez le rendu sur mobile et ordinateur portable.
9. Un mainteneur relit puis fusionne la PR sur GitHub. Ne fusionnez pas vous-même.

Les boutons de publication sont masqués dans Sveltia (`publish: false`, `direct_publish: false`), y compris sur une preview. **Masquer ces boutons ne remplace ni la protection de `main` ni une relecture humaine** — `main` est protégée par le ruleset `protect-main` (PR obligatoire, 1 review, squash uniquement) ; ces masquages s'y ajoutent sans s'y substituer.

Limites : images limitées à 2 Mio et aux dossiers `photos/`, médiathèque autonome en lecture seule, aucun accès aux workflows GitHub. Seules les rubriques déclarées dans `admin/config.yml` sont éditables via Sveltia.

**Formatage** : Sveltia réécrit le frontmatter **sans les guillemets YAML** et ajoute une ligne vide après le second `---`. Le validateur et Jekyll l'acceptent, mais cela s'écarte de la convention « gardez les guillemets » ci-dessous : à accepter (et ajuster la convention) ou à contraindre.

#### Checklist du pilote (état au 2026-12-19)

- [x] Connexion à l'admin déployé par PAT (« Sign In with Token »).
- [x] OAuth désactivé volontairement (`auth_methods: [token]`) : aucun Worker Cloudflare, seul l'accès par token est possible.
- [x] Création automatique d'une PR par Sveltia, sans commit direct sur `main` (constaté : PR #40/#41 sur branches `cms/pilot_content/...`, `main` intact ; PR de test fermées depuis).
- [ ] Ajout et remplacement d'une image à distance.
- [ ] Absence de publication depuis l'admin d'une preview (boutons masqués à vérifier visuellement).
- [x] Protection de `main` et relecture humaine — **en place** (ruleset `protect-main` : PR obligatoire, 1 review approbatrice, approbation du dernier push, squash uniquement) ; constat du 2026-12-19.
- [x] Diff d'une PR de contenu limité à sa rubrique (`#40` → `accueil.md` seul, `#41` → `balade.md` seul) ; volet « médias attendus » non testé (aucune image ajoutée).
- [ ] Premier enregistrement PAT sur chaque rubrique couverte par l'extension (présentation, mentions légales, semaine, adhésion, bureau, partenaires, membres) : champs chargés, PR créée, diff limité à la rubrique et à ses médias.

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
- Dans l'admin Sveltia (rubrique « Membres (trombinoscope) »), seuls prénom, initiale et photo sont éditables : aucun champ `nom` n'existe, et les aides des champs rappellent ces règles.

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

### Entretenir le pilote Sveltia

- `admin/index.html` charge le CDN officiel **sans version épinglée** (`https://unpkg.com/@sveltia/cms/dist/sveltia-cms.js`). Seule la dernière version de Sveltia est maintenue : surveillez les [versions](https://github.com/sveltia/sveltia-cms/releases) et la [politique de sécurité](https://github.com/sveltia/sveltia-cms/blob/main/SECURITY.md), et testez le pilote après chaque changement majeur. L'URL du CDN peut être épinglée à une version si un gel devient nécessaire.
- `admin/config.yml` déclare les neuf rubriques éditables via Sveltia. Toute extension supplémentaire (autres contenus du site) demande une PR séparée, avec validation, aperçus et tests mobile et ordinateur portable.
- **OAuth désactivé volontairement** (`backend.auth_methods: [token]`) : aucun Worker Cloudflare n'est nécessaire ni souhaité, ni GitHub App OAuth. L'accès se fait uniquement par PAT *fine-grained* limité à ce dépôt (Contents + Pull requests en lecture/écriture), via le bouton « Sign In with Token ». Ne réintroduisez pas `base_url` ni `auth_methods: [oauth]` sans décision inverse.
- Les chemins `./photos` des champs image sont intentionnels : relatifs, ils fonctionnent sur le domaine principal et dans les previews en sous-dossier. Ne les remplacez pas par `/photos` — chemin absolu, refusé par `scripts/valider_contenus.rb` — sans tester les deux rendus.
- `publish: false` et `direct_publish: false` retirent les commandes de publication de l'interface ; ce ne sont **pas** des protections GitHub. `main` doit refuser les pushes directs et exiger les contrôles ainsi qu'une relecture humaine. La médiathèque autonome (`asset_library.readonly: true`) est en lecture seule ; une image jointe à une rubrique via son champ suit la PR de cette rubrique.
- **`main` est protégée** par le ruleset `protect-main` (actif depuis le 2026-11-29) : PR obligatoire, 1 review approbatrice, approbation du dernier push, merges squash uniquement, historique linéaire, pas de force-push ni de suppression sur `main`. Les boutons masqués dans Sveltia ne s'y substituent pas. Note : l'API « branch protection » classique ne voit pas les rulesets (réponse 404 trompeuse).

<details>
<summary><strong>Voir le site en local avec Docker ou Podman</strong></summary>

N'ouvrez pas `index.html` directement : le contenu est assemblé par Jekyll. Depuis la racine du dépôt :

```sh
podman run --rm -it -p 4000:4000 -v "$PWD:/srv:Z" -w /srv docker.io/library/ruby:3.3 \
  bash -c 'gem install github-pages -v 232 --no-document && jekyll serve --host 0.0.0.0'
```

Puis ouvrez [l'aperçu local](http://localhost:4000).

</details>
