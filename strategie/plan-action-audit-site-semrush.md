# Audit technique de patrimoinecheck.com : plan d'action

*Source : Semrush Site Audit, projet 32412330, audit terminé le 17 décembre 2026. Données lues avec le connecteur Semrush.*

---

## 1. Ce que couvre l'audit (et ce qu'il ne couvre pas)

| Élément | Valeur | Conséquence |
|---|---|---|
| Pages explorées | **100 sur une limite de 100** | La limite est atteinte : **le site n'a pas été audité en entier.** Les fiches de cabinets et les pages ville au-delà des 100 premières n'ont pas été vérifiées. |
| Rendu JavaScript | Désactivé | Si une partie du contenu ou des liens est générée en JavaScript, Semrush ne l'a pas vue. |
| Profondeur | 5 pages à 0 clic, 75 à 1 clic, 20 à 2 clics | Bonne architecture : tout est à 2 clics maximum de l'accueil. |
| Erreurs | **0** | Aucune page cassée, aucune erreur serveur, aucun lien interne cassé, HTTPS en ordre. |
| Avertissements | 85 | Détail ci-dessous. |
| Remarques | 29 | Détail ci-dessous. |
| Balisage | Open Graph et Twitter Card sur 95 pages, **Schema.org sur 0 page** | Aucune donnée structurée pour Google. |

---

## 2. Les problèmes trouvés

| Problème Semrush | Pages | Exemples |
|---|---|---|
| **Bloquées pour l'exploration** (issue 4) | **26** | 24 fiches /cabinet/… (alti-conseil-paris, bac-holding-paris, fipatex-courtage-lyon…), /mentions-legales, /confidentialite |
| Faible ratio texte / HTML (issue 112) | 61 | Presque tout le site (remarque Semrush, pas une erreur) |
| H1 identique au titre (issue 105) | 10 | 8 guides (/guides/choisir-son-conseiller, /guides/assurance-vie…), /conseillers/toulouse, /conseillers/bordeaux |
| Titre trop long (issue 102) | 6 | /outils, /guides, /cgp, /guides/pourquoi-un-conseiller, /guides/ce-que-rapporte-un-conseiller, /observatoire/indicateurs/nombre-de-cif |
| Contenu trop court (issue 117) | 5 | **/conseillers/le-havre, /conseillers/brest, /conseillers/auxerre**, /cgp/guides, /opposition |
| Méta-description absente (issue 106) | 3 | /cgu, /cgv, /opposition |
| Une seule page lien interne vers la page (issue 213) | 3 | /conseillers?projet=bourse, /conseillers?projet=prevoyance, /conseillers?rdv=ligne&page=3 |
| Redirections | 2 | |

**À noter :** deux fiches en ligne s'appellent `/cabinet/exemple-talvere-patrimoine` et `/cabinet/exemple-lisiere-conseil`. Ce sont visiblement des **cabinets de démonstration** restés en production.

---

## 3. Plan d'action

### À faire tout de suite

1. **Supprimer les fiches de démonstration** `exemple-talvere-patrimoine` et `exemple-lisiere-conseil` (réponse 410 ou 404, et retrait du sitemap). Un faux cabinet sur un site dont la promesse est « vérifier son conseiller » est un risque de crédibilité, et un risque juridique s'il ressemble à un vrai.
2. **Comprendre pourquoi 24 fiches de cabinets sont bloquées.** Semrush classe ici les pages bloquées par robots.txt, par une balise `noindex` ou par un en-tête `X-Robots-Tag`. Il faut vérifier lequel des trois.
   - Si le blocage est **voulu** (fiche non revendiquée, données pas encore vérifiées) : c'est cohérent, mais il faut alors retirer ces fiches du sitemap et décider quand elles deviennent indexables.
   - Si le blocage est **involontaire** : c'est la priorité n° 1. Les résultats du jour 2 montrent que les fiches de cabinets nommés sont un moteur de trafic chez le concurrent (« valoria capital » 1 300 recherches, « prosper conseil » 1 300…).
   - /mentions-legales et /confidentialite en `noindex` : c'est normal, rien à faire.
3. **Relancer l'audit sur tout le site** : remonter la limite de pages (au moins 1 000, ou le nombre réel de pages plus une marge) et activer le rendu JavaScript si le site est une application Next.js, React ou équivalent. Sinon, on corrige sans savoir ce qu'il y a dans les autres pages.

### Ensuite (pages qui rapportent)

4. **Étoffer les pages ville trop courtes** (Le Havre, Brest, Auxerre, puis toutes les villes dans le même cas une fois le site entier audité). Les pages ville sont la cible principale (« cgp + ville »). Ajouter : nombre de cabinets et de CIF dans la ville, frais moyens, questions fréquentes locales, liens vers les fiches et vers les villes voisines.
5. **Ajouter des données structurées** (0 page aujourd'hui) :
   - fiches cabinet : `FinancialService` (ou `LocalBusiness`) avec adresse, et `BreadcrumbList` ;
   - pages ville : `BreadcrumbList` et `ItemList` des cabinets ;
   - guides : `Article` et `FAQPage` si la page contient de vraies questions-réponses ;
   - accueil : `Organization` et `WebSite`.
   Ne jamais déclarer de notes ou d'avis (`AggregateRating`) qui ne seraient pas réels et visibles sur la page.
6. **Gérer les URL à paramètres** (`/conseillers?projet=…`, `?rdv=ligne&page=3`) : soit balise canonique vers `/conseillers`, soit vraies pages dédiées et indexables si la combinaison a un volume de recherche (par exemple « conseiller patrimoine prévoyance »). Ne pas laisser des centaines de combinaisons de filtres explorables.

### Améliorations rapides (faible impact, 1 heure de travail)

7. **Raccourcir les 6 titres trop longs** (viser 50 à 60 caractères, mot-clé principal en premier).
8. **Différencier le H1 et le titre** sur les 10 pages concernées. Ce n'est pas une erreur, mais c'est une occasion de couvrir une variante de la requête (titre : « Choisir son conseiller en gestion de patrimoine : 7 critères » ; H1 : « Comment choisir son CGP ? »).
9. **Méta-descriptions** sur /cgu, /cgv, /opposition : facultatif, ces pages n'ont pas vocation à attirer du trafic.
10. **Ratio texte / HTML faible** : à ignorer pour l'instant. C'est une remarque Semrush sans conséquence démontrée ; elle disparaîtra en partie avec les points 4 et 5.

---

## 4. Ce qui n'a pas pu être vérifié

- Le robots.txt, le sitemap et la balise exacte qui bloque les fiches : le site n'était pas accessible depuis l'environnement de Claude au moment de l'analyse.
- Les Core Web Vitals (vitesse réelle) : il faut PageSpeed Insights ou la Search Console.
- L'indexation réelle par Google : il faut la Search Console (rapport « Pages »).
- Toutes les pages au-delà des 100 premières explorées.
