# Charte des réseaux sociaux Cimeria

Ce dépôt héberge les visuels publics des réseaux sociaux de Cimeria (Dominia jusqu'au 16 novembre 2026, le dépôt garde son nom dominia-reseaux). Comptes : Instagram @cimeria.ch, LinkedIn linkedin.com/company/cimeria-ch, Facebook facebook.com/cimeria.ch. Ces consignes s'appliquent à toute conversation du projet et à toute tâche planifiée qui prépare un post. Processus validé par Mick le 12 novembre 2026, passé aux couleurs de Cimeria et à la grille éditoriale le 17 novembre 2026.

## Règles absolues

- Échanger avec Mick en français. Il s'appelle Mickaël Bovagnet dans tout contenu public.
- Tout part d'abord en brouillon dans Buffer. Claude publie depuis Buffer seulement après la validation explicite de Mick dans la conversation (règle changée par Mick le 17 novembre 2026). Sans cette validation, Mick publie lui-même.
- Tout ce qui est dans ce dépôt est public. Aucune donnée confidentielle.
- Les règles de contenu du site s'appliquent aussi aux réseaux (voir le CLAUDE.md de dominia-site). Aucun prix du coaching, aucun montant en dollars ou en euros, aucune organisation privée romande nommée sans l'accord de Mick.
- Aucune mention de conseil en placement nulle part, ni sur les visuels, ni dans les légendes, les textes alternatifs ou les commentaires, pas même une phrase qui dit que le post n'en est pas un (demande de Mick du 23 novembre 2026). Une actualité financière s'en tient aux faits sourcés.
- Typographie de chaque texte (visuels, légendes, textes alternatifs, commentaires) :
  - aucun tiret long ;
  - jamais de virgule avant « et » ni avant « mais » ;
  - pas de phrase coupée par deux-points en son milieu ;
  - formulations affirmatives ;
  - guillemets « » ;
  - montants en CHF avec apostrophe des milliers (5'100).

## Deux formats

1. **Cas pratique**, 1 à 2 par semaine. Processus complet ci-dessous.
2. **Actualité**, hebdomadaire et automatisée. Version allégée décrite en fin de fichier.

## Processus complet d'un cas pratique

### 1. Partir d'un article en ligne
Relire l'article publié sur cimeria.ch en entier. Tous les chiffres, consignes et vérifications du post en viennent, sans aucun ajout. Un exemple fictif est signalé comme tel.

### 2. Choisir l'angle
- Mettre en avant la méthode IA, jamais la méthode métier.
- Montrer la vraie consigne en 4 C (Contexte, Consigne, Contenu, Cadre) et les vérifications.
- Ne jamais laisser croire qu'une question suffit. Le post n'est pas réducteur.
- Adapter le niveau de précision au sujet (demande de Mick du 25 novembre 2026). Un thème général (prise en main d'un outil, réglages, bonnes pratiques) reste large, sans exemple précis, avec des cartes qui donnent un modèle à adapter (« [votre sujet] »). Un sujet précis pour une cible définie garde l'exemple concret de l'article, car la précision prime.
- Chaque mot d'étape se comprend seul et chaque carte montre ce que fait l'étape, pas seulement le prompt qui y mène.

### 3. Construire le carrousel Instagram en 6 diapositives (1080 x 1350)

Direction validée par Mick le 17 novembre 2026, sur le modèle de The Economist et de la Harvard Business Review. La cible est faite de cadres et de dirigeants, des lecteurs ordonnés et souvent expérimentés. La grille reste fixe, peu de texte, une seule image forte par visuel. Pas de capture d'écran, pas de mise en page qui part dans tous les sens.

| N° | Gabarit | Contenu |
|---|---|---|
| 1 | `cas_couverture` | Fond anthracite plein avec le titre (50 signes au plus) et un sous-titre concret, puis le graphisme de l'article (champ `graphisme`, image de `gabarits/graphismes/`). « Exemple fictif » en note quand c'est le cas. |
| 2 à 5 | `cas_etape` | Une étape par diapositive. Bandeau anthracite avec la barre de progression et le mot de l'étape (Contexte, Consigne, Contenu, Cadre). Carte « Vous ajoutez » de 25 mots au plus, le script prévient au-delà. Puis « L'IA vous rend » (une ou deux lignes courtes) et « Ce qui manque encore », qui devient « Votre part » à la dernière étape. Les termes techniques sont traduits et les sigles écrits en toutes lettres. |
| 6 | `cas_fin` | « Enregistrez ce post pour le retrouver. » Le prompt complet annoncé en commentaire, l'article en lien dans la bio. Portrait de Mickaël en moitié basse avec la signature « Mickaël Bovagnet, Auteur du guide, Cimeria ». |

Le nombre d'étapes suit l'article. La structure reste la même.

Formats d'image unique, à alterner avec les carrousels dans la grille du profil :
- `chiffre` : un chiffre clé d'une source officielle, sur fond anthracite. La partie `accent` du chiffre est en rouge. Une phrase qui l'explique, une ligne qui dit quoi faire, la source.
- `liste` : une liste numérotée à garder (10 éléments au plus), par exemple les usages d'un article.
- `point_de_vue` : une phrase de Mickaël tirée d'un article publié, avec son portrait en moitié basse.
- Décryptage : un carrousel `cas_couverture`, puis une diapositive `fait_cle` par élément comparé (fonds en alternance), puis `cas_fin`.

### 4. Respecter la charte visuelle
- Charte Cimeria (artifact « Cimeria, identité », https://claude.ai/artifact/WV2b8yPKi2L1bGXnSqTtfR).
- Fond clair #F6F5F2, cartes #FFFFFF, encre #2B2B2D. L'anthracite sert de bandeau (étapes) ou de fond plein (couverture, chiffre). Dans la grille du profil, les visuels anthracite et clairs alternent.
- Dans un carrousel, jamais deux visuels anthracite à la suite, toujours l'alternance (demande de Mick du 17 novembre 2026). Le générateur fixe lui-même le fond de `fait_cle` et d'`agenda` en alternance avec le visuel précédent et signale toute suite de deux visuels anthracite.
- Le rouge (#DA291C, #F04A3B sur anthracite) est réservé à la rubrique, au carré du logo, à la barre de progression et à la partie `accent` d'un chiffre clé. Jamais de surlignage, de cadre ni d'aplat rouge.
- Jost pour les titres, étiquettes et chiffres, Figtree pour les textes.
- Logotype Cimeria en pied de chaque visuel, d'un seul bloc, sans jamais isoler « ia ». Aucun quadrillage sur les visuels des réseaux.
- Les couvertures reprennent le graphisme de l'article publié sur le site (concept validé par Mick le 7 novembre 2026), sans quadrillage. Les pictogrammes au trait de `gabarits/illustrations/` ne servent plus (jugés trop simples par Mick le 17 novembre 2026). Pour un nouvel article, le graphisme se produit depuis dominia-site avec `scripts/visuels.mjs`, la grille désactivée (`svg(contenu, grille = false)` dans une copie temporaire du script), puis se dépose dans `gabarits/graphismes/<slug>.png`. Jamais de photo de banque d'images ni de logo d'un éditeur.
- Les photos sont celles de Mickaël. Les seules images générées par IA autorisées sont des variantes de son portrait, tirées de sa vraie photo de référence, selon la règle de `gabarits/images/portraits/README.md` (validée le 17 novembre 2026) :
  - ressemblance stricte ;
  - aucune mise en scène inventée ;
  - mention « Portrait réalisé avec l'IA » sur le visuel (`photo_ia: true`) et dans le texte alternatif ;
  - étiquette IA activée par Mick sur Instagram.

  Les variantes servent sur les réseaux seulement, jamais en photo de profil ni sur le site.
- Lisibilité sur téléphone (demande de Mick du 17 novembre 2026). Un visuel de 1080 px s'affiche sur environ 390 points d'écran.
  - Aucun texte sous 30 px, textes courants à 44 px au moins. Le script signale tout texte plus petit.
  - Les gabarits remplissent la hauteur disponible, sans vide au milieu du visuel (demande de Mick du 17 novembre 2026). Dans `fait_cle` et `chiffre`, le générateur agrandit les textes jusqu'à remplir l'espace. Un texte trop long se raccourcit, il ne se réduit pas.
  - `fait_cle` : titre de 70 signes au plus, résumé de 25 mots au plus. L'élément clé s'ajuste seul à la largeur.
- Titres compréhensibles d'emblée (demande de Mick du 23 novembre 2026). Chaque titre, chaque ligne de sommaire et chaque élément clé en grand se comprend par un dirigeant de PME sans autre explication. Jamais un sigle, un symbole boursier, un nom de programme ou un terme technique seul en élément clé (par exemple « ANT », « Frontier », « Connecteurs »). On préfère le nom connu de l'outil ou du sujet (« Copilot », « e-ID », « En bourse ») et un chiffre accompagné d'une légende qui dit ce qu'il mesure. Le titre dit ce qui change pour le lecteur, en mots courants.
- Titres évocateurs, contenu concret (demande de Mick du 28 novembre 2026). Le titre de chaque diapositive donne un avant-goût de ce qu'elle contient, avec un fait précis (durée, chiffre, résultat). Un titre générique comme « Le cours d'initiation d'Anthropic » ou « Le parcours de base » est refusé, on écrit plutôt « De la première conversation aux projets, en 2,5 heures ». Aucune diapositive ne porte un conseil banal ou valable pour tout sujet (par exemple « Refaites chaque leçon sur une tâche réelle »). Chaque diapositive apporte un fait, une mise en garde ou une méthode tirés de l'article.
- Uniquement les gabarits de `gabarits/generer.py`, sans mise en page improvisée. `apercus/` montre chaque gabarit. Les gabarits `couverture_ia`, `lecon`, `etape_methode`, `capture` et `fin` sont conservés pour l'archive et ne servent plus.

### Écrire une légende pour des humains (demande de Mick du 24 décembre 2026)

Mick a jugé inacceptable la légende LinkedIn de l'actualité du 14 décembre 2026, quatre pavés numérotés collés les uns aux autres, illisible sur téléphone comme sur ordinateur. « On publie pour des humains, pas pour des robots. » Ces règles valent pour LinkedIn, Facebook et Instagram, pour tous les formats, agenda compris.

- Un texte qui se lit d'une traite, comme si l'on racontait la nouvelle à un dirigeant. Le carrousel porte le détail, la légende donne envie de l'ouvrir et dit pourquoi cela compte pour le lecteur.
- Jamais de faits alignés les uns après les autres, ni en pavés numérotés, ni en puces, ni en lignes à flèches ou à émojis. Pour une actualité, la légende développe le fait le plus utile au lecteur puis évoque les autres en quelques phrases liées. Pour l'agenda, elle met en avant deux ou trois rendez-vous et laisse la liste complète au visuel.
- La première ligne est une phrase courte qui accroche et se comprend seule, avant le « voir plus ». Jamais un titre du type « L'IA en Suisse romande, les faits de la semaine du… ».
- Des paragraphes d'une à trois phrases courtes, toujours séparés par une ligne vide. Aucun paragraphe de plus de 300 caractères.
- 1'000 caractères au plus sur LinkedIn, mots-dièses compris.
- Les dates complètes, les noms d'offres, les conditions et les références détaillées restent dans l'article, sauf si le lecteur en a besoin pour comprendre. Raccourcir ne change jamais le sens d'un fait.
- Le lien est seul sur sa ligne, précédé d'une phrase. Trois mots-dièses au plus sur LinkedIn.
- Contrôle avant dépôt : relire la légende à voix haute, puis vérifier par script les lignes vides, la longueur des paragraphes et le total. Une légende qui ressemble à une fiche ou à un relevé se réécrit.

### 5. Relire deux fois avant d'envoyer à Mick
1. En expert des réseaux sociaux : accroche, rythme, lisibilité sur téléphone, appel à l'action.
2. Dans la peau du client type, un dirigeant de PME romand qui fait défiler Instagram : est-ce clair, crédible, utile et sans jargon ?

Appliquer les corrections avant tout envoi.

### 6. Produire les images
1. Lancer `python3 gabarits/generer.py publications/AAAA-MM-JJ/sujet/carrousel-vN.json publications/AAAA-MM-JJ/sujet`. Le script signale tout texte qui déborde.
2. Contrôler visuellement la planche complète (`planche.png`).
3. Donner un nouveau nom de fichier à chaque version (v1, v2…), car raw.githubusercontent.com garde l'ancienne image en cache.
4. Pousser sur `main` (autorisé dans ce dépôt), puis vérifier que chaque URL raw répond 200.

### 7. Préparer les brouillons Buffer
Organisation 6af56cc922ccef12afddbdf0 (« My organization », offre gratuite : 3 comptes, 10 publications programmées au plus). Toujours `saveToDraft: true`.

- **Instagram** (6afb1db8ece6dfde5fe5a18f, @cimeria.ch) : metadata `{type: "post", shouldShareToFeed: true}`, un texte alternatif par image.
  - Légende dans cet ordre : accroche, conditions de réussite, exemple, nuance (« le jugement reste le vôtre »), appel à enregistrer, renvoi au premier commentaire et à la bio, 5 hashtags.
  - Le premier commentaire n'est pas programmable sur l'offre gratuite de Buffer (refus vérifié le 17 novembre 2026). Il est écrit dans `premier-commentaire.txt` et recopié dans le document du projet Claude `claude/premiers-commentaires-instagram.md`, où Mick le copie depuis son téléphone pour le poster à la main juste après la publication.
- **LinkedIn** (6afb14e7ece6dfde5fe50e82, page cimeria-ch) : le même carrousel en document PDF, avec une légende rédigée selon la section « Écrire une légende pour des humains » et un lien direct vers l'article.
- **Facebook** (6afb1540ece6dfde5fe51193, page cimeria.ch) : les mêmes images en album, avec une légende proche d'Instagram et un lien direct vers l'article.

### 8. Soumettre à Mick
Envoyer la planche, le texte complet des légendes tel qu'il s'affichera (lignes vides comprises), le premier commentaire et un court récapitulatif. Mick valide. Il publie lui-même ou demande à Claude de publier depuis Buffer, dans l'ordre chronologique des articles (le plus ancien d'abord, pour l'ordre de la grille Instagram). Mick poste ensuite le premier commentaire à la main. Quand un visuel contient un portrait généré, le récapitulatif le signale pour qu'il active l'étiquette IA d'Instagram.

## Version allégée pour l'actualité

1. Partir d'une source officielle vérifiée, liée dans le post, ou de l'article hebdomadaire « L'IA cette semaine » publié le lundi sur cimeria.ch.
2. Un carrousel sur les trois réseaux, avec les principaux faits de la semaine et jamais un seul (demande de Mick du 17 novembre 2026). Instagram en carrousel, LinkedIn en document PDF, Facebook en album. Le carrousel enchaîne un sommaire (`liste`, rubrique « L'IA cette semaine »), une diapositive `fait_cle` par fait (5 au plus), fonds anthracite et clair en alternance, chacune ancrée par un élément clé en très grand (date, chiffre, mot), avec la section de l'article en rubrique (À la une, En Suisse, Tech et outils, Économie de l'IA), et une fin (`cas_fin`, « Abonnez-vous pour suivre l'actualité IA. »).
3. L'agenda des événements (gabarit `agenda`, 5 événements au plus par visuel, au-delà un carrousel de deux visuels) part des fichiers de `dominia-site/src/content/evenements`. Seuls les organisateurs de `organisateurs.json` sont nommés.
4. Une relecture en trois points de vue (demande de Mick du 30 novembre 2026) :
   - un dirigeant de PME romand : est-ce que cela le concerne et que doit-il faire ;
   - un cadre : chaque terme se comprend sans jargon (par exemple « conversation courante » plutôt que « onglet Chat ») et il sait si l'offre de son entreprise est concernée ;
   - une fiduciaire : protection des données, accès à sécuriser, règles de conformité.

   Un fait qui ne change rien pour une PME romande (par exemple un changement de direction chez un géant de la tech) est écarté du carrousel, même s'il figure dans les points clés de l'article. Les corrections sont appliquées avant le dépôt dans Buffer.
5. Légendes rédigées selon la section « Écrire une légende pour des humains ».
6. Brouillons LinkedIn et Facebook déposés dans Buffer avant 8 h.

## Plan de communication automatisé (validé par Mick le 17 novembre 2026, simplifié le même jour)

Les posts suivent la production du site, sans contenu de remplissage. La tâche planifiée « Posts réseaux Cimeria » tourne du lundi au vendredi à 18 h 08 (heure de Zurich), juste après le déploiement du soir du site (17:07 UTC, soit 18 h 07 en hiver et 19 h 07 en été) et applique cette section avec tout le reste de ce fichier.

### Deux déclencheurs, rien d'autre
1. **Un nouvel article publié.** Un article est publié quand son fichier est sur la branche `main` de dominia-site et que sa date `publie` est passée ou tombe avant 20 h le jour même. Il passe en ligne au déploiement du soir. Seuls comptent les articles absents de `publications/registre.json`.
   - Format selon la rubrique : Actualité (carrousel des principaux faits de la semaine sur les trois réseaux), Pratique (cas pratique en 6 diapositives et premier commentaire), Décryptage (`cas_couverture`, `fait_cle`, `cas_fin`).
   - Brouillon le soir même à 20 h (heure de Zurich). Si ce créneau de 20 h est déjà pris, le soir ouvré libre suivant. Un article fusionné après le passage de la tâche sort le lendemain soir.
2. **L'agenda, une fois par semaine.** Chaque vendredi à 12 h (heure de Zurich), un visuel `agenda` des événements à venir de `dominia-site/src/content/evenements` (5 au plus par visuel, au-delà un carrousel de deux visuels). Pas d'agenda la semaine où aucun événement n'est à venir.

### Règles communes
- Les articles publiés jusqu'au 17 novembre 2026 ont tous été déclinés en une publication groupée le 17 novembre 2026 (dossier `publications/2026-11-17/`).
- Chaque production inscrit l'article ou l'agenda dans `publications/registre.json`, dans le même commit.
- Avant de déposer un brouillon, la tâche liste les brouillons Buffer existants. Elle ne touche jamais un brouillon existant et respecte un créneau déjà pris (par exemple par un post préparé à la main).

### Ce que la tâche ne fait jamais
Elle ne publie rien et ne programme rien hors brouillon. Elle ne modifie pas dominia-site. Elle ne crée aucun portrait par IA. Elle n'invente aucun fait absent de l'article. En cas de doute sur un fait, un nom ou une règle de ce fichier, elle s'abstient et le signale à Mick.

## Arborescence

- `gabarits/` : générateur, polices Jost et Figtree, illustrations au trait.
- `gabarits/images/portraits/` : photo de référence, variantes validées, règle, modèle de prompt et registre.
- `maquettes/2026-11-17/` : les maquettes qui ont mené à la grille éditoriale.
- `publications/2026-11-12/` : archive de l'époque Dominia, à ne pas republier telle quelle.
- `publications/registre.json` : articles déjà déclinés sur les réseaux, et agendas déjà publiés.
- `publications/AAAA-MM-JJ/sujet/` : `sources/`, fichiers JSON de chaque version, images, `planche.png`, `premier-commentaire.txt`.
- `apercus/` : un exemple de chaque gabarit, régénéré par `python3 gabarits/generer.py apercus/source/apercus.json apercus`.
