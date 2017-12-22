# Technique

- Chargement de CSS asynchrone (avec la police notamment), voir `link rel="preload"`.

- Injecter dans inline plus de CSS, layout ?

- Passer les icônes à font `awesome`

- Gérer les CSS et JS minifiés

- Mise en page fluide du mobile à l'écran rétina avec KNACSS

- Passer à Markdown partout. Cf Parsedown et HTML purifier. Gérer Text_Wiki en compat, notamment pour les vieux articles. Aider à la migration vers Markdown.

- Virer Dojo et passer à VueJS.

- command Docker : vaccum : vaccuum de la base SQLite + tronquer le journal système.

- Passer les tests fonctionnels à pytest

- Gérer le type date de SQLite dans l'adapter.

- Pousser dans l'image Docker une version fixe et explicite. Genre une date. Voir ce que propose Docker Automated Builds.

- Envoyer les logs système dans un centralisateur de logs.

- Vérifer la génération d'aperçu du site dans les navigateurs

- statics: Gérer les requêtes byterange pour récupérer la fin d'une photo


# UX

- Passer les champs date à `input type=datetime`

- Prédéfinir des activités : WE, WEP, Camp, Sortie, etc. Éviter des WET nommés « Week-end de patrouille ».

- Faire une page d'édition globale des effectifs d'une unité, à une date. Genre un widget Vue qui permet de glisser déposer les individus dans des patrouilles, de réordonner, etc. Remplacer les assistants par une seul page plus dynamique et plus transactionnelle (tout d'un coup, à une même date).

- Dans les photos, ajoute link="next" pour précharger la page suivante ?

- Passer le visionneur de photo à lightbox, avec raccourcis clavier, etc.

- Placer les liens d'administrations avec un menu ⚙️ contextuel.

- Masquer les liens vers les pages inadaptées dans la version mobile ?

- Aperçu dans l'éditeur markdown (blog, wiki, etc.)

- Formulaire de connexion sur les 403

- Repenser les pages pour ne jamais avoir de page vides.

- Remplacer les pages vide par de la doc en ligne, uniquement pour les ayants droits.

- Gérer le sexe et l'âge min-max par rôle et non par type d'unité. Permettre notamment n'importe quel âge pour les aumôniers…

- Cohérence des dates d'activités. debut < fin.

- Gérer les documents video : insérer une vidéo YouTube (pour intégrer la vidéo) en PJ d'activité, en article de blog

- Assistant d'envoi de fichier lourd, avec barre de progression. Rien que pour le retour visuel.

- Afficher un petit insigne RS, CR, RP voire EP et scout

- Prévoir une activité : masquer le champs Intitulé avec un dérouleur.


# Fonctionnalités

- Ajouter une unité avec un site dédié (souvent la troupe ou le clan). Ajouter un attribut `external_url` et rediriger violemment vers le site si défini. Comment éditer l'unité si on redirige directement ?

- Inscrire un scout dans une troupe sans le mettre dans une patrouille.

- Intégrer avec un système de liste de diffusion : maintenir des listes maitrise, hp, troupe, patrouille, aines, etc.

- Associer une description à une édition de gazette PDF.

- Créer un WEP pour chaque patrouille. Passer le select en mode case à cocher pour bien distinguer. Ajouter une bascule "Créer une activité groupée" si plusieurs unités sont sélectionnée. Bascule à non par défaut.

- Ajouter un lien arbitraire dans le menu d'unité, dans le menu en bas. (ex: pointer vers un article de la gazette)

- Gérer le cas d'unités libres, genre un groupe avec un CG et une PL, sans troupe.

- Page d'accueil d'unité : bloc article ? bloc édito ?

- Penser les scénarios d'un site de patrouille, mono unité. Après tout, un strass est toujours d'abord le site d'une seule unité (un groupe, une troupe, un clan, une patrouille) et ensuite de ses sous-unités (troupe/cie du groupe, équipe du clan, etc.)

- Préinscription (cf. http://www.groupe-st-louis.com/inscription-au-groupe-saint-louis/) : C'est en fait une simple page de comm avec un formulaire de préinscription + notifications au chefs d'unité.

- Intégration Céphée, NEXT. Via l'import CSV. Récupérer le fichier, présenter un aperçu des effectifs, demander une date d'effet et valider.

- Personnaliser le calendrier d'une année (genre thème pirate, avec un texte et une illustration). Ça peut plus simplement être associer un article de gazette en tête de calendrier.

- Statistique de stockage : présenter une barre façon smartphone avec données, photos, documents.

- Proposer un mur (dashboard) pour le chef ou le scout qui se connecte : mes prochaines activités, les dernières photos envoyée, les articles de ma gazette, etc.

- Carte des lieux de camps avec OpenStreetMap. Mais faudrait passer à PostGIS pour ça non ?