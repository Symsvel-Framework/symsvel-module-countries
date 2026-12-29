# Countries : fonctionnement (chantier draft)

Le module fournit le référentiel natif des 249 pays et territoires de XCore :
code ISO 3166 alpha-2, nom natif, devise, langues officielles et état actif.
Le seed est installé **même en site monolingue**. Sa migration de structure
utilise Doctrine Schema ; la migration suivante contient uniquement les
insertions de référence. Ces sources appartiennent à Countries, pas au Core.

Les noms affichés sont résolus dans la locale demandée par `Symfony Intl`,
avec repli sur le nom natif. Le module ne recopie pas les très nombreuses
traductions historiques de XCore : le contrat linguistique reste celui de
Languages et de `LanguageLocaleResolver`. Aucun téléchargement de données
n'est effectué à l'exécution. Les ISO et métadonnées de référence ne sont
pas modifiables depuis le BO.

## Interfaces

- `GET /apiopen/countries` (Front) et `GET /api/countries` (App) :
  pays actifs, y compris lorsque le multilinguisme est désactivé.
- `GET /apibo/countries` : liste complète, ACL `countries:list`.
- `PATCH /apibo/countries/{code}` : booléen `active` uniquement,
  ACL `countries:manage`.
- Les endpoints BO retournent 404 lorsque `languages.multilingual`
  n'est pas `1`. Ainsi, la sonde de navigation BO existante masque
  automatiquement Countries. Aucune condition d'installation ne dépend
  de la valeur de ce paramètre.
- L'interface BO utilise `DataTable`, `Pagination` et les jetons
  graphiques existants, sans copie de composants.

## Intégration et validations restantes (19/11/2026)

Countries est désormais déclaré **natif** dans
`symsvel-back/config/symsvel-native-modules.json`, immédiatement après
Languages. La recette Flex publiée dans `symsvel-recipes/main` déclare
`CountriesBundle` et importe le dossier réel
`back/src/Controller/`. Le fichier `recipe/recipe.json` reste son modèle
dans le module : c'est la recette du catalogue qui est consommée par Flex.

**La publication de la recipe ne valide pas son exécution.**
Avant de passer la PR Countries de draft à prête pour revue, vérifier sur
XT, en installation neuve `--dev` :
- la résolution Composer et l'application de la recipe (bundle + routes) ;
- l'ordre et l'exécution des migrations et des seeds des 249 pays ;
- les quatre moteurs PostgreSQL, MySQL, MariaDB et SQLite ;
- l'accès `/apiopen/countries` sans multilinguisme, les ACL et
  la visibilité conditionnelle du menu BO ;
- la navigation après activation du multilinguisme et les tests E2E.

La CI du module est verte au 19/11/2026, mais le crash-test utilisateur
et la validation du workflow distribué restent nécessaires. La PR
reste **draft** jusqu'à ces vérifications.

### Couverture d'intégration HTTP / SQLite (19/11/2026)

`CountryCatalogHttpTest` utilise une véritable connexion DBAL SQLite en
mémoire et un `SettingManager` connecté à Doctrine ORM. Les contrôleurs
publics et BO réels sont appelés avec `Request` Symfony, tandis que seule
la frontière d'autorisation `BoAccessGate` est simulée. Le test vérifie
l'exposition publique des seuls pays actifs en projet monolingue, le
masquage BO (404), puis l'apparition de la liste après activation de
`languages.multilingual`, le contrôle `countries:list/manage`, le refus
des charges JSON incorrectes, l'activation/désactivation et la conservation
des métadonnées. Les états booléens de la fixture sont insérés avec le type
DBAL explicite, comme en base réelle. Le test ne valide ni la compilation
ni le seed des 249 pays sur PostgreSQL, MySQL ou MariaDB : les CT sur les
quatre SGBD sont requis avant clôture.

Le contrôleur vérifie toujours l'ACL **avant** d'évaluer le mode
multilingue : une modification par un compte sans `countries:manage`
renvoie `403`, tandis qu'un compte autorisé reçoit `404` si le mode
monolingue masque l'administration. La fixture teste explicitement
ces deux réponses sans affaiblir l'autorisation serveur.


### Compatibilité de la vue BO avec DataTable (22/11/2026)

Le premier workflow CD du projet crash-test Choralys a identifié une erreur
`DataColumn<BoCountry>` : la colonne `active` déclarait une propriété
`variant`, pourtant réservée aux `DataAction`. La vue BO Countries utilise
désormais uniquement `key`, `label` et `format` pour cette colonne ;
l'action d'activation/désactivation conserve son `variant` dynamique.
Ce correctif évite les deux erreurs TypeScript associées lors de `npm run check`.
Validation attendue : CI Countries puis compilation intégrée du BO Choralys,
suivie du crash-test sur VPS. Cette modification ne change ni l'API ni les ACL.

## Branding et sécurité

Les écrans du module lisent le nom public via `getProjectBrand()` du BO et affichent `$brandName`. Le layout effectue la requête ; le module ne crée ni état ni requête indépendante. L'intégration est vérifiée par la QA ; le CT doit vérifier les titres avec un nom de projet personnalisé. La QA PHP exécute également `composer audit --locked` après installation, sans exclusion d'avis.

## English interface fallback (2026-11-29)

Native French and English copy follows the requested normalized language, with English for unsupported locales. Module-owned dictionary keys and generated project overrides retain their priority. Existing stored catalog and project values are not translated or overwritten. No API contract changes. Local CT is required.

## Design System BO (2026-12-29)

FR : L'écran Countries utilise les classes natives de panneau et d'en-tête. Un job BO d'assemblage sur dev vérifie désormais typage, format, lint, build et tests, dont le contrat de composition. Aucun changement d'API, d'autorisations ni de libellés. Utiliser le BO natif mis à jour avant la synchronisation du module (`symsvel update bo`, puis `symsvel update`). CT visuel clair/sombre et responsive requis.

EN: Countries uses native panel and heading classes. A BO dev assembly job now checks types, formatting, lint, build and tests, including the composition contract. No API, permission or UI text changes. Update the native BO before synchronizing the module (`symsvel update bo`, then `symsvel update`). Light/dark and responsive visual crash tests are required.

## Design System BO — hiérarchie des pages / page hierarchy (29/12/2026)

FR : Les pages BO utilisent `bo-page`, `bo-page-heading`, `bo-page-title` et `bo-page-description` du BO natif. Les contrôles et la disposition métier restent inchangés. Mettre à jour le BO `dev` avant la synchronisation du module. Aucun changement de chaînes FR/EN, d’API ou d’ACL. CT visuel clair/sombre et responsive requis.

EN: BO pages use native BO `bo-page`, `bo-page-heading`, `bo-page-title` and `bo-page-description`. Business controls and layout are unchanged. Update the BO `dev` host before synchronizing the module. No FR/EN copy, API or ACL changes. Light/dark and responsive visual crash tests are required.
