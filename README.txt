42 TIME — VERSION 1.1

Installation Chrome (iPhone, Android, ordinateur)
1. Décompresser ce dossier. Héberger tous les fichiers ensemble sur un hébergement HTTPS (par exemple GitHub Pages : créer un dépôt, ajouter les fichiers à sa racine, activer Pages dans Settings > Pages, sélectionner la branche main et /root).
2. Ouvrir l'URL dans Chrome. Sur iPhone : menu de partage > Ajouter à l'écran d'accueil. Sur Android/ordinateur : utiliser le menu d'installation si proposé.
3. Après le premier chargement en ligne, les fichiers de l'application sont mis en cache et utilisables hors connexion.

index.html fonctionne aussi comme fichier autonome dans un navigateur qui autorise les fichiers locaux. Sur iPhone, ouvrir un fichier HTML directement depuis Fichiers ne garantit pas Chrome, l'exécution JavaScript ni la persistance du stockage. Utiliser la version HTTPS pour l'usage quotidien.

Données : stockage local, export/import JSON. Aucune synchronisation officielle avec 42. Import ICS manuel : événements non récurrents avec heures UTC ou locales ; événements récurrents et TZID ignorés et signalés. Aucun accès automatique à Apple Calendar ou Google Calendar. Les congés sont des jours entiers, les absences partielles sont des événements. Le simulateur propose un seul créneau continu par jour, dans les limites choisies, et signale les heures manquantes. Les jours/semaine sont un maximum, les jours antérieurs du même mois déjà travaillés comptent. Les objectifs planifiés restent ceux validés ; relancer et appliquer une simulation après un imprévu pour les mettre à jour.

Chronomètre : le calcul se base sur les horodatages sauvegardés, même si le navigateur suspend le JavaScript. Les alertes ne sont pas garanties si l'application est fermée/verrouillée. Vibrations uniquement si support matériel et navigateur ; iPhone : retour visuel et son facultatif. Pas de notification système en arrière-plan.

Les données ne sont pas envoyées sur un serveur. Sauvegarder régulièrement, notamment avant de supprimer l'application ou les données du navigateur.

V1.1 • Compteur et congés
Avant la mise à jour, exportez vos données dans Réglages. Gardez cette sauvegarde privée.
Le solde initial se règle par mois en heures et minutes. Saisissez seulement les heures non enregistrées. Une nouvelle saisie remplace la précédente. Le solde ne crée aucune session et ne modifie pas les jours ou semaines.
Dans Vacances, les anciennes périodes restent personnelles. Utilisez « Convertir en congé 42 » si nécessaire. Chaque date de congé 42 rapporte 5 h à minuit local, week-ends inclus. Deux périodes qui se recouvrent ne doublent pas ce crédit. Vos heures sur place s'ajoutent librement.
Les totaux quotidiens et hebdomadaires incluent les crédits acquis. Le chronomètre mesure uniquement la présence réelle. Le simulateur déduit aussi les crédits futurs et évite les dates bloquées. Après modification, appliquez à nouveau le planning souhaité.
