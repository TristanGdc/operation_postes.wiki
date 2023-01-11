# Cahier des charges :

## Spécifications fonctionnelles
- ~SPEC_1 Avoir une page d’accueil pour afficher des actualités et autres informations.~ **[Done]**
- SPEC_2 Avoir une page « outils pratiques » pour afficher des informations pratiques.
  - SPEC_2.1 Pouvoir s’inscrire à une liste de diffusion (Koi 2 9 ?).
- SPEC_3 Pouvoir s’authentifier.
  - SPEC_3.1 Pouvoir attribuer les rôles « contact » ou « admin » à certains utilisateurs.
- SPEC_4 Pouvoir accéder aux menus d’administration.
  - SPEC_4.1 Pouvoir accéder à la page « liens utiles » (Git, etc).
  - SPEC_4.2 Pouvoir accéder à la liste des contacts pour pouvoir en ajouter ou en supprimer.
  - SPEC_4.3 Pouvoir accéder à la liste des postes pour gérer la mise à jour automatique des postes.
  - SPEC_4.4 Pouvoir accéder à la liste des utilisateurs masqués (stars).
- SPEC_5 Avoir une vue « liste des profils » (dans les catégories « MCF/PR », « CR/DR », « EC/ECC »).
  - SPEC_5.1 Pouvoir filtrer les profils par « Section », « Nature », « Session », « Publication ».
  - SPEC_5.2 Pouvoir trier les profils par date de « mise à jour », « fin de candidature », « prise de fonction » et « publication ».
  - SPEC_5.3 Pouvoir modifier ou ajouter un profil à l’aide de formulaires dédiés.
- SPEC_6 Avoir une vue « Calendrier » pour afficher et saisir les dates des différentes commissions et auditions (dans les catégories « MCF/PR », « CR/DR », « EC/ECC »).
  - SPEC_6.1 Pouvoir accéder au poste correspondant avec un lien à chaque ligne.
- SPEC_7 Avoir une vue « Résultats » (dans les catégories « MCF/PR », « CR/DR », « EC/ECC »).
  - SPEC_7.1 Pouvoir filtrer les résultats par « Nature » et par « auditions » ou « classements ».
  - SPEC_7.2 Pouvoir accéder au poste correspondant avec un lien à chaque ligne.
- SPEC_8 Avoir une vue « liste des postes » (dans les catégories « MCF/PR », « CR/DR », « EC/ECC »).
  - SPEC_8.1 Pouvoir accéder au poste correspondant avec un lien à chaque ligne.
  - SPEC_8.2 Pouvoir afficher et saisir les « dates CSE », la composition du « comité de sélection », les « auditionnés », le « classement ».
  - SPEC_8.3 Permettre au conseil d’administration ou au comité d’admission de confirmer ou modifier le classement (via authentification « contact »).
- SPEC_9 Récupérer automatiquement la liste des postes depuis GALAXIE (https://www.galaxie.enseignementsup-recherche.gouv.fr/ensu/cand_postes_GALAXIE.html)

## Spécifications secondaires
- SPEC_SEC_1 Pouvoir accéder à d’autres pages web
  - SPEC_SEC_1.1 Pouvoir accéder à « Après »
  - SPEC_SEC_1.2 Pouvoir accéder aux archives « Opération Postes » des autres années »
  - SPEC_SEC_1.3 Pouvoir accéder à « autres emplois »

# Travail effectué :

La page d'accueil existe (pour l'instant elle contient seulement le début du contenu de l'ancienne page d'accueil dans un but de démonstration).

Le système d'authentification est créé. La SPEC_3 n'est néanmoins pas terminée car il n'éxiste pas encore d'interface administrateur permettant d'attribuer des rôles aux utilisateurs.