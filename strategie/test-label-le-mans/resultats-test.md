# Test de la grille du label sur 20 cabinets du Mans

*Test du 16 décembre 2026. Données : répertoire des entreprises (recherche-entreprises.api.gouv.fr), annonces du BODACC, annuaire de la CNCGP. Le détail par cabinet est dans `grille-20-cabinets.csv`. Document interne : les notes sont partielles et ne doivent pas être publiées en l'état.*

## 1. Ce qui a été testé

- **Échantillon** : 20 cabinets du Mans et de sa périphérie (Saint-Pavace, Allonnes, La Suze-sur-Sarthe, Le Bailleul, Saint-Georges-du-Bois).
  - 7 adhérents de la CNCGP, tirés de son annuaire (8 cabinets dans la Sarthe ; le 8e, Partners Patrimoine, a cessé son activité en octobre 2025 : voir leçon 9).
  - 13 sociétés repérées dans le répertoire des entreprises par leur activité (conseil, courtage) et leur nom (« patrimoine », « finance », « CGP »).
- **Critères notés automatiquement** : 3 (association, seulement pour la CNCGP), 6 (procédure collective), 7 (ancienneté), 8 (stabilité des dirigeants), 9 (comptes déposés), 10 (santé financière), soit **13 points sur 100**.
- **Critères non notés** : tous les autres, faute d'accès automatique (voir section 3).

## 2. Résultats sur les 13 points automatiques

| Points | Cabinets |
|---|---|
| 13 / 13 | ABF Conseil, Finances Sélection, JSC Conseils, Panthère |
| 12 / 13 | FICOMA, L'Office du Patrimoine |
| 11 / 13 | Hestia Conseil |
| 7 à 9 / 13 | HBBH, Long Terme Finance, K. Merand, O.S.H. Patrimoine, Atlas Conseils, Carantic et Patrimoine, FD Patrimoine, Proxiconseil Patrimoine |
| 6 / 13 | Cardot Conseil Finance, Guillaume Andreani Patrimoine, MA CGP, Pacte Patrimonial (créés en 2025 ou 2026) |
| À exclure | Match Patrimoine |

Les sept premiers sont les sept adhérents de la CNCGP : c'est le seul cas où le critère 3 a pu être vérifié, d'où l'écart de 4 points. Ce classement ne dit donc rien de la qualité des autres cabinets.

## 3. Ce que le test apprend

**1. Le registre ORIAS ne peut pas être interrogé automatiquement.** Sa recherche est protégée contre les robots. Les critères 1, 2 et 4 (inscription, statuts, carte immobilière), dont deux éliminatoires, demandent une vérification à la main, cabinet par cabinet. Pour la suite : demander à l'ORIAS un accès aux données, ou prévoir 3 à 5 minutes par cabinet.

**2. Le répertoire Sirene ne suffit pas pour savoir si un cabinet existe encore.** Match Patrimoine y figure comme active, alors que le BODACC publie sa dissolution en 2012 et sa radiation en 2016. Règle à ajouter : croiser systématiquement avec les radiations du BODACC, et en faire une condition éliminatoire (« société en activité »).

**3. Les annuaires en ligne sont en retard.** Deux cabinets cités par des annuaires pour Le Mans sont fermés selon le répertoire des entreprises (Demetis Conseil, le siège d'Opti Finance). C'est un argument direct pour PatrimoineCheck : l'épargnant ne peut pas se fier aux listes actuelles.

**4. Seule la CNCGP publie un annuaire exploitable.** 1 740 cabinets adhérents, avec ville et conseillers. Les annuaires de l'Anacofi et de la CNCEF ne se lisent pas automatiquement ; celui de la Compagnie des CGP n'a pas répondu. Le critère 3 est donc à vérifier à la main pour les non-adhérents CNCGP, sinon la grille avantage mécaniquement les adhérents d'une seule association.

**5. Beaucoup de petits cabinets n'ont pas de site trouvable.** Sur les 12 cabinets recherchés en ligne, aucun site officiel n'est apparu dans les résultats : les premières places sur « gestion de patrimoine Le Mans » sont tenues par des annuaires et des comparateurs (Perlib, Cleerly, Rivaria Capital, Hagnéré Patrimoine). Deux conséquences :
- **pour le label** : les critères 12 à 25 lus sur le site pèsent 40 points. Un cabinet sans site plafonne à 60 / 100 et ne peut pas atteindre le seuil de 70. Proposition : accepter comme preuve les documents envoyés après l'appel mystère (document d'entrée en relation avec les honoraires, plaquette), pour ne pas exclure d'office les petits cabinets ;
- **pour PatrimoineCheck** : la recherche locale est occupée par des annuaires, ce qui confirme l'intérêt des pages ville.

**6. Les règles « non concerné » ont fonctionné.** Quatre cabinets créés en 2025 ou 2026 n'ont pas encore de comptes à déposer : ils n'ont pas été pénalisés sur ce critère, seulement sur l'ancienneté, ce qui est voulu.

**7. Quelques signaux à vérifier avant toute publication** : un cabinet sans annonce de dépôt des comptes au BODACC depuis 2010 (FICOMA), un autre avec trois changements dans son administration en trois ans et une perte importante en 2024 (Jean Claude Briant Finances, retiré depuis de l'échantillon : voir leçon 8). Ce sont des alertes, pas des conclusions : à vérifier au greffe avant de noter.

**8. Aucun des 20 cabinets n'a de site officiel trouvable par recherche web** (recherche nominative du 16 décembre 2026). Les résultats ne renvoient qu'à des annuaires et comparateurs (Perlib, Cleerly, Finalib, Pages Jaunes, Mappy) ou à des pages de concurrents qui citent les cabinets pour se positionner sur « CGP Le Mans » (Rivaria Capital, Hagnéré Patrimoine). Conséquences :
- les critères 11 à 25 (40 points) ne peuvent être notés que par les documents demandés pendant l'appel mystère : la règle « S ou M » ajoutée après le test devient le cas général, pas l'exception ;
- un cabinet absent du web n'est pas forcément un mauvais cabinet : il faudra vérifier les fiches Google Maps (qui affichent parfois un site) avant de conclure ;
- c'est aussi un argument commercial pour PatrimoineCheck : ces cabinets sont invisibles en ligne, une fiche vérifiée leur apporte une présence qu'ils n'ont pas.

Jean Claude Briant Finances apparaît dans la presse comme un groupe d'investissement immobilier (enseigne Etoile du Maine, financement de la reprise des Nouvelles Galeries), pas comme un cabinet de conseil aux particuliers : **retiré de l'échantillon** et remplacé par **ABF Conseil** (SIREN 451775019, Le Mans, créé en 2004, adhérent CNCGP, comptes déposés chaque année au BODACC, dernier dépôt en juillet 2026) : 13 / 13 sur les points automatiques.

**9. L'annuaire de la CNCGP n'est pas toujours à jour.** Partners Patrimoine y figure encore à Le Mans et à Laval, alors que la société (siège à Rennes, SIREN 414703561) a cessé son activité le 15 octobre 2025 selon le répertoire des entreprises, et ses établissements du Mans sont fermés. Comme pour les annuaires de la leçon 3, l'adhésion affichée doit être recoupée avec le registre avant d'accorder les 4 points du critère 3.

## 4. Ce qu'il reste à faire pour noter ces 20 cabinets en entier

| Étape | Critères | Temps estimé | Qui |
|---|---|---|---|
| ORIAS, AMF, associations | 1, 2, 3, 4, 5 | 5 à 10 min par cabinet | À la main |
| Lecture des sites, ou des documents reçus après l'appel | 11 à 25 | 15 à 20 min par cabinet (aucun site trouvé sur les 20 : vérifier Google Maps) | À la main |
| Avis Google | 26 | 2 min par cabinet | À la main |
| Appel mystère | 27 à 30 | 30 à 45 min par contact | Enquêteur, à partir du 6 janvier |

Soit environ **8 à 10 heures** pour finir les critères sur données et sites, avant les appels.

**Les seuils (70 / 100 et 18 / 30) ne peuvent pas encore être calibrés** : 13 points sur 100 ne suffisent pas. Il faut au moins les critères sur données et sites complets sur ces 20 cabinets.

## 5. Modifications proposées pour la grille

1. **Ajouter une condition éliminatoire « société en activité »**, vérifiée par les radiations du BODACC et non par Sirene seul.
2. **Critère 3** : vérifier toutes les associations à la main tant que seule la CNCGP est exploitable automatiquement.
3. **Critères 12 à 17 (transparence)** : accepter les documents remis après l'appel comme preuve quand le cabinet n'a pas de site.
4. **Critère 9** : « non concerné » pour les sociétés de moins de 18 mois et les entreprises individuelles (appliqué dans ce test).
5. **Constitution de l'échantillon** : partir de la liste ORIAS des conseillers en investissements financiers de la ville, plutôt que d'une recherche par nom dans le répertoire des entreprises, qui ramène beaucoup de sociétés civiles et de courtiers en assurance.
