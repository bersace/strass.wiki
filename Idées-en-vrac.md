# Fonctionnalités

- Inscrire un scout dans une troupe sans le mettre dans une patrouille.

- Ajouter une unité avec un site dédié (souvent la troupe ou le clan). Ajouter un attribut `external_url` et rediriger violemment vers le site si défini. Comment éditer l'unité si on redirige directement ?

- Faire une page d'édition globale des effectifs d'une unité, à une date. Genre un widget Vue qui permet de glisser déposer les individus dans des patrouilles, de réordonner, etc. Remplacer les assistants par une seul page plus dynamique et plus transactionnelle (tout d'un coup, à une même date).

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



# UX

- Éviter à tout prix des pages vides

- Gérer le sexe et l'âge min-max par rôle et non par type d'unité. Permettre notamment n'importe quel âge pour les aumôniers…

- Cohérence des dates d'activités. debut < fin.

- Passer l'éditeur de calendrier à `input type=datetime`

- Passer le visionneur de photo à lightbox, avec raccourcis clavier, etc.

- Gérer les documents video : insérer une vidéo YouTube (pour intégrer la vidéo) en PJ d'activité, en article de blog

- Aperçu dans l'éditeur markdown (blog, wiki, etc.)

- Assistant d'envoi de fichier lourd, avec barre de progression. Rien que pour le retour visuel.

- Appliquer la rotation des photos

- Afficher un petit insigne RS, CR, RP voire EP et scout


# Technique

- Forcer le cache des navigateurs pour les fichiers (photos, pdf, etc.) avec `?datededernierenvoi`, si possible depuis la base plutôt que depuis le fichier.

- Envoyer les logs système dans un centralisateur de logs.

- Passer à Markdown partout. Cf Parsedown et HTML purifier. Gérer Text_Wiki en compat, notamment pour les vieux articles. Aider à la migration vers Markdown.

- Documenter la création de style. Fournir un style vide de base.

- Virer Dojo et passer à VueJS.

- Expiration des URL des statiques avec webassets

- Chargement de CSS asynchrone (avec la police notamment), voir `link rel="preload"`.

- Injecter inline plus de CSS, layout ?

- Passer les icônes à font awesome

- Gérer les CSS et JS minifiés

- Pour les statics, ajouter `Expires`, gérer `If-Modified-Since`.

- Versionner la compat des styles. En cas d'incompatibilité, rebasculer sur le thème par défaut.

- Mise en page fluide du mobile à l'écran rétina avec KNACSS

- command Docker : vaccum : vaccuum de la base SQLite + tronquer le journal système.

- Gérer le type date de SQLite dans l'adapter.

- Pouser dans l'image Docker une version fixe et explicite. Genre une date. Voir ce que propose Docker Automated Builds.

- Remplacer les pages vide par de la doc en ligne, uniquement pour les ayants droits.

- Remanier radicalement la gestions des `composants` de styles. Être plus KISS : simplement injecter des `Stylesheets` : `web`, `mail`, `async`, `inline`, `fontawesome`, `knacss`. Et gérer minification, expiration d'URL, etc.

- Exécuter les tests unitaires en dév.

- Exécuter les tests fonctionnels en dév avec Docker.

- Vérifer la génération d'aperçu du site dans les navigateurs


# Scénario à implémenter/tester

- Inscrire un ancien

- Inscrire un actif (à deux postes)

- Promouvoir un actif (et clore son poste précédent)

- Monter un louveteau

- Inscrire à un poste précédent

- Prévoir une activité dans ses unités

- Enregistrer une activité passée

- Renvoyer une photo

- Un nouveau s'inscrit sur le site.

- Un scout s'inscrit sur le site

- Un ancien s'inscrit sur le site

- Un scout s'enregistre sur le site, mais il a une adresse électronique partagée avec ses frères.

- Joindre un fichier PDF à une activité

- Joindre une image à une activité

- Supprimer une pièce jointe d'une activité

- Deux troupes enregistrent un Camp HP 2014

- Un admin supprime un commentaire d'une photo

- un admin éditer un commentaire d'une photo

- Un VP s'inscrit sur le site

- Un cheftaine active s'inscrit sur le site

- Un ancien s'inscrit sur le site

- Un papa s'inscrit sur le site

- Un homonyme s'inscrit à la place d'un autre

- Un chef de clan valide une inscription sans être admin

- Inscrire un nouveau dans une unité depuis sa fiche

- Promouvoir un actif depuis sa fiche

- Clore l'inscription d'un actif depuis sa fiche

- Inscrire une Bagheera

- SUDO de soi même, d'un membre, d'un non membre

- Attacher, éditer, supprimer une nouvelle pièce jointe

- Attacher, éditer, détacher un document à une activité

- Un scout écrit dans la gazette de troupe

- Un chef valide un article d'un scout

- Un chef écrit un article dans la gazette d'une patrouille

- Une jeannette veut écrire dans la gazette de la troupe, pas de lien
