# metaltura/library

La bibliothèque metaltura : les quinze modèles de patrons qui écrivent une application depuis un modèle de domaine, puis son code, et le métamodèle d'un thème d'application (`Theme`). Ils sont dans un seul dépôt, à une seule version : un dépôt qui les emploie déclare ce dépôt une seule fois et nomme chaque modèle par son seul nom.

Il y a trois piles :

- Node + Express + React ;
- Spring Boot + Angular ;
- la plateforme Kogitec.

`metaltura/examples` montre chacune branchée sur un exemple.

## Les modèles

Tous sont à plat dans `models/`, un fichier par modèle.

| Modèle | Ce qu'il est | Modèles de la bibliothèque qu'il nomme |
| --- | --- | --- |
| `Domain` | le métamodèle de domaine | aucun |
| `Application` | le métamodèle d'application | aucun |
| `DomainToApplication` | les patrons communs du domaine vers l'application | `Application`<br>`Domain` |
| `ApplicationToCode` | les patrons de génération communs | `Application` |
| `Node` | le vocabulaire d'un serveur Node + Express | `Application` |
| `React` | le vocabulaire React | `Application` |
| `Spring` | le vocabulaire Spring Boot | `Application` |
| `Angular` | le vocabulaire Angular | `Application` |
| `DomainToNodeReact` | la pile Node + React, du domaine vers l'application | `Domain`<br>`Application`<br>`DomainToApplication`<br>`Node`<br>`React` |
| `NodeReactToCode` | la pile Node + React, le code | `Application`<br>`ApplicationToCode`<br>`Node`<br>`React` |
| `DomainToSpringAngular` | la pile Spring + Angular, du domaine vers l'application | `Domain`<br>`Application`<br>`DomainToApplication`<br>`Spring`<br>`Angular` |
| `SpringAngularToCode` | la pile Spring + Angular, le code | `Application`<br>`ApplicationToCode`<br>`Spring`<br>`Angular` |
| `PlatformPages` | les pages que partagent tous les écrans produits : la liste et le document | aucun |
| `EntitiesToPlatform` | la pile de la plateforme, depuis des entités déjà dessinées | `DomainToApplication`<br>`PlatformPages` |
| `DomainToPlatform` | la pile de la plateforme, depuis un domaine | `EntitiesToPlatform`<br>`Domain`<br>`DomainToApplication` |
| `PlatformToCode` | la pile de la plateforme, le code | `ApplicationToCode` |
| `Theme` | le métamodèle d'un thème d'application de la plateforme | aucun |

Un modèle de la bibliothèque nomme un autre modèle de la bibliothèque par son seul nom : il le trouve dans son propre dépôt. Les modèles système de Metaltura s'écrivent aussi par leur nom seul :

- `Mapping` ;
- `FileSystem` ;
- `Diagram` ;
- `Uml` ;
- `Platform` et `PlatformComponents`, pour les trois modèles de la pile de la plateforme.

Le dépôt ne déclare aucun autre dépôt : il n'a pas de `repository.yaml`.

## Le domaine

- `models/Domain.yaml` — le métamodèle de domaine (PLAT-76) : Entity · Field · EntityRelation · Invariant · Lifecycle · State · Transition · Service · Operation · Process · Step · Branch. Une Entity est un `Core:Type` · ses Field et ses EntityRelation sont des `Core:Feature` (PLAT-231) : le code d'une opération voit les champs et les relations d'une entité. Une EntityRelation nomme l'entité visée par `type`. `extends` est une relation d'héritage pour la plateforme (`supertype` · PLAT-254) : le type d'une entité reçoit aussi les champs et les relations de ses ancêtres · `commande.numero` vient de `Document`. Son diagramme de classes est `DomainClassDiagram`.

Un diagramme est un élément du modèle qu'il montre. Il est rangé à la racine du modèle, ou dans le paquet qu'il décrit quand il en décrit un seul.

## L'application et ce que les piles partagent

Les vocabulaires d'une technologie spécialisent le métamodèle d'application, et les trois piles emploient ses patrons. Il y a deux sortes de patrons :

- ceux qui écrivent une application à partir d'un modèle de domaine (`DomainTo…`) ;
- ceux qui écrivent le code d'une application, fichier par fichier, dans un dossier système (`…ToCode`).

Un patron est une classe qui étend `Mapping:Mapper` et porte son code dans sa fonction `map`. Chaque patron a une instance prête à l'emploi du même nom en minuscule (`entityToTable`). Le patron de tête d'une pile est celui qu'on branche par un Mapping : il appelle les autres.

- `models/Application.yaml` — le métamodèle d'application (PLAT-77) : un tronc abstrait (app · data) et des spécialisations par technologie de stockage (sql · mongo) · l'API HTTP (http) · l'interface (ui) · et la partie commune aux cadres d'interface web à page unique (spa · PLAT-308) : une interface de cadre (spa.Frontend) est une interface de ui qui porte en plus ses composants · ses routes et ses services. Un composant ne porte que ce qui change d'une application à l'autre et contient ses enfants : le cadre commun (Layout) · la barre de navigation (Navbar · un titre et une couleur) · le composant de page (PageComponent) · le tableau (Table) · la fiche (Detail) · le formulaire (Form). Une route (spa.Route) mène à un composant de page · un service (spa.ApiService) appelle une ressource de l'API. Ce paquet est abstrait : React et Angular le spécialisent. Un champ de page qui désigne un élément d'une autre ressource (le `clientId` d'une commande) nomme cette ressource par `resource` (ui.Field · PLAT-81) : un générateur peut en faire une liste de choix. Chacun de ses sept paquets (`app`, `data`, `sql`, `mongo`, `http`, `ui`, `spa`) porte son diagramme de classes. Une application désigne ses interfaces sans les contenir (`frontends`) : une interface est rangée à part et désigne son application par `application`.
- `models/DomainToApplication.yaml` — les patrons communs du domaine vers l'application (PLAT-79), en quatre paquets :
  - `app` : les bases communes.
    - `DomainPattern`, la base de tous les patrons, porte les fonctions utilitaires : les entités d'un modèle, les champs hérités, le nom d'un champ de référence, et le nom de l'application qu'un domaine donne (`applicationNameOf` : le nom du domaine sans le suffixe `Domain`, `BoutiqueDomain` donne `Boutique`).
    - `DomainToStack`, la base des patrons de tête, porte l'option `audit`.
    - `StackApplication` produit l'Application d'une pile sans connaître aucune pile. Chaque instance, rangée dans les patrons de sa pile, lui donne ce qui est propre à la pile : la classe de la base (`database`), le patron de l'enregistrement d'une entité (`record`), celui des tables de jointure (`joinTables`), la classe de l'interface (`frontend`), le patron de son service (`service`), et le paquet où le patron de tête range l'interface (`frontendPackage`).
  - `http` : l'API, une ressource par entité.
  - `ui` : les pages et le menu. Le patron de tête pose sur chaque champ de relation d'une page la ressource qu'il désigne (`resource`).
  - `spa` : le cadre, les composants de page et les routes.

  Son diagramme `PatternsClassDiagram` montre la hiérarchie de `Mapping:Mapper` aux bases et les patrons de ces quatre paquets.
- `models/ApplicationToCode.yaml` — les patrons de génération communs (PLAT-80, PLAT-81, PLAT-82), dans le paquet `code` :
  - `CodePattern`, la base de tous les patrons de génération, porte les fonctions partagées : les formes d'un nom (`pascalOf` · `camelOf` · `kebabOf`), le nom encodé d'un fichier (`Commande__java`), les types Java, Mongoose et TypeScript d'un champ, l'opération d'un point d'entrée, le chemin d'une ressource, le client d'API d'une interface pour une ressource et le champ qui nomme un élément dans une liste de choix.
  - `resourceToPayloadTypes` écrit les types des charges utiles d'une ressource : les interfaces React et Angular l'empruntent toutes deux.

  Un patron de génération écrit dans un dossier système du modèle FileSystem, que la plateforme écrit sur disque sous `code/<rootPath>/`. Son diagramme `CodePatternsClassDiagram` montre `CodePattern` et `resourceToPayloadTypes`.

## Les vocabulaires d'une technologie

- `models/Node.yaml` — le vocabulaire d'un serveur Node + Express (PLAT-307), à côté d'Application qu'il ne change pas : un serveur Express (express.Server) réalise une Application · un routeur (express.Router) expose une ressource de l'API et sert les points d'entrée qu'il liste · un service (service.Service) utilise des modèles Mongoose · un modèle Mongoose (mongoose.Model) lit et écrit une collection Mongo. Il désigne les éléments d'Application sans les recopier · et ses listes de choix ne proposent que ceux de l'Application du serveur. Le code produit est en TypeScript. Son diagramme de classes montre aussi les classes d'Application qu'il désigne.
- `models/React.yaml` — le vocabulaire React (PLAT-308), qui hérite du paquet spa d'Application sans le changer : une interface React (Frontend) et son client d'API (ApiClient). Une interface React ne range que des clients d'API React : un service Angular y est signalé (`reactServicesOnly`).
- `models/Spring.yaml` — le vocabulaire Spring Boot (PLAT-306), à côté d'Application qu'il ne change pas : un contexte (boot.Context) réalise une Application avec son paquet Java · un controller (web.Controller) expose une ressource de l'API · sert les points d'entrée qu'il liste et appelle un service · un service (service.Service) utilise des repositories · un repository (jpa.Repository) gère une entité JPA · une entité JPA (jpa.Entity) est liée à une table SQL et décrit chacun de ses attributs : un attribut simple (jpa.Field) désigne sa colonne · une association ManyToOne sa clé étrangère et l'entité visée · une association OneToMany la ManyToOne qui porte le lien. Rien ne se déduit d'un nom. Ses listes de choix ne proposent que les éléments de l'Application du contexte · de son contexte ou de la table de l'entité. Son diagramme de classes montre aussi les classes d'Application qu'il désigne.
- `models/Angular.yaml` — le vocabulaire Angular (PLAT-308), de la même forme que celui de React : une interface Angular (Frontend) et son service (Service). Un client d'API React y est signalé (`angularServicesOnly`). Les composants sont ceux de spa : le générateur tire du nom le sélecteur et les fichiers d'un composant Angular autonome.

Ils désignent les éléments d'`Application` ou en héritent, sans le changer.

## La pile Node + Express + React

Les patrons qui écrivent, depuis un modèle de domaine, une application avec un serveur Node et une interface React, puis son code. Un modèle qui branche ces patrons sur un domaine obtient un projet npm qui démarre par `npm install` puis `npm start`.

- `models/DomainToNodeReact.yaml` — les patrons de la pile, du domaine vers l'application, en trois paquets :
  - `mongo` : les collections, leurs champs et leurs références ;
  - `node` : les modèles Mongoose, les services, les routeurs, les deux instances de `StackApplication` de la pile (`nodeApplication` et `nodeAuditedApplication`) et le patron de tête `domainToNode`. Il produit trois racines dans la cible de son Mapping : l'Application, le paquet `node` avec le serveur Express et le paquet `react` avec l'interface React ;
  - `react` : le client d'API React.
- `models/NodeReactToCode.yaml` — les patrons de génération de la pile, en deux paquets :
  - `node` : `NodePattern`, la base des patrons qui lisent un routeur ou un service Node (ce que sert un routeur, son modèle, le nom d'une fonction de service), puis le projet TypeScript (`package.json` · `tsconfig.json` · `src/index.ts`, qui répond 400 avec la raison de chaque champ en erreur quand Mongoose refuse un enregistrement), un modèle Mongoose, un service et un routeur par élément du serveur, les types des charges utiles, et le patron de tête `nodeToCode`.
  - `react` : le projet Vite + React + TypeScript d'une interface React (`package.json` · `tsconfig.json` · `vite.config.ts` qui renvoie le chemin de base de l'API vers l'adresse du serveur · `index.html` · `src/main.tsx` · `src/App.tsx` avec une route par route de l'interface), le cadre (la barre de navigation avec le titre et la couleur de la Navbar · un lien par entrée de menu), un fichier par composant de page (un tableau, une fiche avec son bouton « Delete » ou un formulaire avec un contrôle par champ · la liste déroulante d'un champ de relation remplie par la ressource qu'il nomme), un client d'API par service (une fonction par point d'entrée servi), les types des charges utiles par `resourceToPayloadTypes` d'`ApplicationToCode`, et le patron de tête `reactToCode` (option `apiUrl` : l'adresse du serveur · `http://localhost:3000` par défaut). Une page dont le client d'API ne sert pas l'opération qu'elle demande affiche « Not available ». Le patron de tête de pile `nodeReactToCode` part d'un serveur Node et écrit un seul projet : une racine npm workspaces (`package.json` · `README.md` · `.gitignore`), le serveur sous `server/` par `nodeToCode` et le client de l'interface React de la même application sous `client/` par `reactToCode` ; `npm install` puis `npm start` à la racine démarrent les deux.

`metaltura/examples` montre la pile branchée sur le domaine d'une boutique (`BoutiqueNodeReact`).

## La pile Spring Boot + Angular

Les patrons qui écrivent, depuis un modèle de domaine, une application avec un serveur Spring et une interface Angular, puis son code. Un modèle qui branche ces patrons sur un domaine obtient un projet Maven et un projet Angular qui se lancent comme des projets ordinaires de leur pile.

- `models/DomainToSpringAngular.yaml` — les patrons de la pile, du domaine vers l'application, en trois paquets :
  - `sql` : les tables, leurs colonnes, leurs clés étrangères et les tables de jointure ;
  - `spring` : les entités JPA, les repositories, les services, les controllers, les deux instances de `StackApplication` de la pile (`springApplication` et `springAuditedApplication`) et le patron de tête `domainToSpring`. Il produit trois racines dans la cible de son Mapping : l'Application, le paquet `spring` avec le contexte Spring et le paquet `angular` avec l'interface Angular ;
  - `angular` : le service Angular.
- `models/SpringAngularToCode.yaml` — les patrons de génération de la pile, en deux paquets :
  - `spring` : `SpringPattern`, la base des patrons qui lisent un controller, un service ou un repository Spring (ce que sert un controller, son repository, le nom d'une méthode de service, le type de la clé), puis le projet Maven (`pom.xml` · `application.properties` · la classe d'application), une entité JPA, un repository, un service et un controller par bean, un record par charge utile, le schéma de la base (`schema.sql` par `contextToSchema` : une table par table du modèle SQL dans l'ordre des clés étrangères, que Spring joue au démarrage et qu'Hibernate vérifie), le gestionnaire d'erreurs (`config/ApiExceptionHandler.java` : 400 avec la raison de chaque champ en erreur comme le serveur Node, 409 quand la base refuse une suppression), le JSON écrit comme celui du serveur Node (`config/JsonConfig.java` : dates ISO avec leurs millisecondes, valeur absente omise, nombre entier sans décimale), et le patron de tête `springToCode`.
  - `angular` : le projet Angular 22 d'une interface Angular (`package.json` · `angular.json` · `tsconfig.json` · `proxy.conf.json` qui renvoie le chemin de base de l'API vers l'adresse du serveur · `src/index.html` · `src/main.ts` · `src/app/app.config.ts` · `src/app/app.routes.ts` avec une route par route de l'interface), le composant racine (la barre de navigation avec le titre et la couleur de la Navbar · un lien par entrée de menu), un composant autonome par composant de page (un tableau, une fiche avec son bouton « Delete » ou un formulaire piloté par le gabarit · la liste déroulante d'un champ de relation remplie par la ressource qu'il nomme), un service injectable par service (une méthode par point d'entrée servi), les types des charges utiles par `resourceToPayloadTypes` d'`ApplicationToCode`, et le patron de tête `angularToCode` (option `apiUrl` : l'adresse du serveur · `http://localhost:8080` par défaut). Une page dont le service ne sert pas l'opération qu'elle demande affiche « Not available ». Le patron de tête de pile `springAngularToCode` part d'un contexte Spring et écrit un seul projet : une racine (`README.md` · `.gitignore` · `docker-compose.yml` de MariaDB), le serveur sous `server/` par `springToCode` et le client de l'interface Angular de la même application sous `client/` par `angularToCode` ; chaque projet se lance comme un projet ordinaire de sa pile.

`metaltura/examples` montre la pile branchée sur le domaine d'une boutique (`BoutiqueSpringAngular`).

## La pile de la plateforme Kogitec

Les patrons qui écrivent, depuis un modèle de domaine ou un modèle d'entités déjà dessinées, une application de la plateforme, puis son projet npm sur les paquets `@kogitec/*` publiés. Contrairement aux deux autres piles, elle écrit directement dans le modèle `Platform` sans passer par une Application.

- `models/DomainToPlatform.yaml` — la pile depuis un domaine (PLAT-720), dans le paquet `platform`. Le patron de tête `domainToPlatform` produit une entité modélisée par entité du domaine (`Platform:Entity`, qui hérite de `Platform:Doc` : un document rangé dans Mongo, avec une copie des champs de ses parents et ses relations, dont l'opposée est recopiée). Une entité qu'une composition du domaine vise et qu'aucun lien simple ne vise n'est pas un document mais une partie (PLAT-919) : `LigneDeCommande` est rangée dans `Commande.lignes`, sans page, ni route, ni entrée du menu, et sans le lien de retour vers sa commande. Une entité visée aussi par un lien simple reste un document, car un lien ne peut viser qu'un document ; le journal du serveur le dit (« `<chemin>` : visée par un lien, reste un document »). Il produit ensuite le module du domaine, son menu et son application (PLAT-1324). Le module porte deux routes par entité qui a un écran : la route de sa liste (`Clients`, à l'adresse `/boutique/clients`) et la route d'un document (`Client`, à l'adresse `/boutique/client/<clé>`), écrites par `entityToScreen`. Le menu a une entrée par entité (`ClientMenu`) qui ouvre sa liste ; une entité rangée sous une autre n'a ni l'une ni l'autre (voir `EntitiesToPlatform`). L'application (`BoutiqueApplication`) nomme le module, sans route d'accueil. Chaque entité qui a un écran reçoit aussi, à la racine du modèle produit, sa liste, son écran et sa publication (PLAT-1046). La route de la liste pose `<Entité>List`, une page pleine largeur : le titre au pluriel, le bouton « Nouveau » et le tableau des documents (PLAT-919). Un clic sur une ligne ouvre la route de ce document ; « Nouveau » ouvre la même route avec la clé `nouveau` (`/boutique/client/nouveau`), qui donne un document vide. La page de la route d'un document tient le document de l'adresse et pose une carte de `<Entité>Screen`, la page où le document entier se modifie, ses parties comprises, en un seul enregistrement. Le modèle produit dépend de `PlatformComponents`, le catalogue des composantes que ces écrans posent. Le patron de tête est la classe `DomainToPlatformStack`, et son instance `domainToPlatform`. Le module, ses routes, son menu, l'application et l'écran de chaque entité sont écrits par les fonctions de `EntitiesToPlatform:platform.ScreenPattern` (PLAT-1459) : une correction de l'écran vaut pour les deux patrons.
- `models/PlatformPages.yaml` — les deux pages que partagent tous les écrans produits (PLAT-919). Les modifier change toutes les listes ou tous les documents :
  - `PageListe` : le titre, les boutons, le contenu et les phrases d'une liste vide ou coupée à 100 documents ;
  - `PageDocument` : le titre, le retour à la liste ou au parent, « Annuler », « Enregistrer », le contenu et « Supprimer ». Elle vit dans le formulaire d'un document quelconque (`formEntity: Platform:Doc`).
- `models/EntitiesToPlatform.yaml` — le patron d'un modèle d'entités déjà dessinées (PLAT-1459), dans le paquet `platform`. Le patron de tête `entitiesToPlatform` se branche sur un modèle ou un package dont les éléments sont des entités de la plateforme (`Platform:Entity`). Il n'écrit aucune entité : il écrit dans la cible de son Mapping le module de la source et son application (`BibliothequeApplication`), et rien d'autre.
  - Le module porte le nom de la source en minuscules (`bibliotheque`) et son titre est ce nom mis en mots.
  - Chaque document de la source, packages compris et dans l'ordre de lecture, a la route de sa liste (`Livres`, à l'adresse `/bibliotheque/livres`), la route d'un document (`Livre`, à l'adresse `/bibliotheque/livre/<clé>`) et une entrée du menu (`LivreMenu`). Sa liste, son écran et sa publication sont écrits dans la cible comme pour un domaine, la page de la route de la liste est la liste elle-même, et celle de la route d'un document pose l'écran. Ils nomment l'entité là où elle est dessinée (`Bibliotheque:Livre`).
  - Un document est une entité dont la chaîne `extends` atteint `Platform:Doc`. Une entité qui n'en est pas un n'a ni route ni écran, et le journal du serveur le dit avec son chemin (« Bibliotheque:Adresse: not a document, no screen »). Une seconde entité du même nom est sautée, et une source sans document n'écrit rien : le journal le dit aussi.
  - Un document que le modèle range sous un autre n'a ni entrée du menu, ni liste (PLAT-919). Son parent est l'entité dont une relation marquée `owning` le vise. La route du document porte la clé de chaque parent (`/match2ride/user-settings/<utilisateur>/<réglages>`), sa publication n'envoie que les documents de ce parent, du plus récent au plus ancien, et sa page revient à celle du parent. Quand l'adresse nomme un autre parent que le sien, la page dit « Document introuvable. ».
  - Un tel document garde pourtant sa liste et son entrée du menu quand on ne peut pas le trouver depuis un seul parent. Le journal du serveur dit pourquoi, avec son chemin (« Bibliotheque:Tome: it lives under itself, it keeps its list and its menu entry »). Les cinq cas :
    - deux relations `owning` le visent, même depuis un seul parent ;
    - une autre entité étend son parent ;
    - son parent n'a pas d'écran ;
    - il ne garde pas la clé de son parent : la relation `owning` n'a pas d'`opposite` ;
    - de parent en parent, on revient à lui, comme un dossier qui contient des dossiers.
  - Dans un modèle où aucune entité n'est marquée `root`, chaque document garde sa liste et son entrée du menu.
  - Une entité dont la liste, l'écran ou la publication prendrait un nom déjà pris n'a ni écran, ni route, ni entrée du menu, et le journal du serveur le dit (« Bibliotheque:Auteur: the name AuteurScreen is already taken, no screen »). De même pour ses deux routes et son entrée du menu, quand une entité qui la précède a déjà pris l'un de ces noms : une entité `Clients` après `Client` n'a pas d'écran.
  - Le modèle cible dépend du modèle source et de `PlatformComponents` : sans ces dépendances, l'onglet « Erreurs » signale l'écran qui nomme une entité ou une composante introuvable.

  La classe abstraite `ScreenPattern` porte les fonctions que les deux patrons partagent :

  - `isDocument` ;
  - `screenOf` : la route de la liste d'une entité, sans adresse écrite, dont la page est `<Entité>List` ;
  - `paramOf` : le nom du paramètre de la route d'un document (`ligneDeCommande`) ;
  - `documentRouteOf` : la route d'un document, un paramètre par parent puis le sien, et le document de la clé. Pour la clé `nouveau`, le document est vide, et porte la clé de son parent quand il en a un ;
  - `rootsOf` : les entités marquées `root`, ou tous les documents quand aucune ne l'est ;
  - `holderOf` : le document sous lequel un autre est rangé, et le lien qui garde sa clé ;
  - `holdersOf` : les documents qui ont un écran, chacun avec la chaîne de ses parents, du plus haut au plus bas, et les documents rangés juste sous lui. Les deux patrons l'appellent une fois. Ils donnent la chaîne à `documentRouteOf`, `screenCompositionsOf` et `publicationOf`, et les documents rangés sous lui à `screenCompositionsOf` ;
  - `moduleOf` : le module, ses routes et son menu, une entrée par document sans parent ;
  - `applicationOf` : l'application qui nomme le module ;
  - `targetOf` : le document au bout d'un lien, l'entité elle-même ou celle de ce nom parmi les entités gardées ;
  - `labelFieldOf` : le champ qui nomme un document, par la règle de la plateforme (le premier texte simple, sinon `_id`) ;
  - `screenCompositionsOf` : les compositions d'un document, depuis PLAT-919. Chacune s'ouvre et se modifie seule dans l'éditeur d'écran. Elle reçoit le nom du module, pour nommer les deux routes de l'entité :

    ```
    CommandeList
    └ PageListe
    CommandeScreen
    └ Formulaire
      └ PageDocument
        ├ CommandeIdentite
        └ Onglets
          ├ CommandeGeneral
          └ CommandeLignes
    ```

    - `<Entité>List`, absente pour un document rangé sous un autre : le champ qui nomme le document et les champs obligatoires se voient toujours, les autres à partir d'un écran moyen, les dates techniques à partir d'un grand écran. « Nouveau » manque quand un champ obligatoire garde un secret : aucun formulaire ne pourrait le remplir ;
    - `<Entité>Identite` : de un à six champs qui disent de quel document il s'agit ;
    - `<Entité>General` : les autres champs, puis une section par composition d'une seule partie, puis une section par relation vers un seul document rangé sous lui (« Ouvrir », ou « Créer » quand il n'existe pas), puis les dates techniques sous « Suivi » ;
    - `<Entité><Lien>` : un onglet par composition de plusieurs parties, un tableau modifiable pour un élément court, une liste et un formulaire sinon. La propriété `presentation` de son `SubForm` se change à la main, et la passe suivante du Mapping garde ce choix ;
    - `<Entité><Relation>` : un onglet par relation vers plusieurs documents rangés sous lui, titré avec leur nombre (« Subscriptions (2) »). Il porte un tableau en lecture, du plus récent au plus ancien, et « Nouveau ». Un clic ouvre la page du document. Ces documents s'enregistrent sur leur propre page, pas avec leur parent. La page s'y abonne et les donne à la composition par ses propriétés : `attached`, `parent`, `ready` et la clé de chaque parent plus haut ;
    - sans composition de plusieurs parties, la page n'a pas d'onglets ;
    - un nom déjà pris par une entité reçoit le suffixe `Partie` ;
  - `featuresOf` : ce que le document d'une entité contient, le champ qui le nomme d'abord, puis dans l'ordre : ses champs, ses liens vers un document et ses compositions, ceux des entités qu'elle étend compris ;
  - `isSecret` : si le nom d'un champ dit qu'il garde un secret (`passwordHash`, `token`, `otp`). Aucun écran ne le montre, mais la publication envoie encore le document entier au navigateur ;
  - `isTechnical` : si le nom d'un champ dit que le système l'écrit (`createdAt`, `updatedAt`) ;
  - `createdOf` : la date de création d'un document, quand l'entité en a une ;
  - `identityFieldsOf` : les champs de la bande, le champ qui nomme le document d'abord, puis les champs obligatoires ;
  - `isShort` : si un élément est court, c'est-à-dire sans composition, sans champ à plusieurs valeurs et avec six champs au plus ;
  - `publicationOf` : la publication (`<Entité>Publication`) que l'écran demande, avec le document de chaque lien vers un seul document. Pour un document rangé sous un autre, elle prend la clé du parent en paramètre obligatoire ;
  - `screenedOf` : les entités qui ont un écran, les documents dont aucun de ces trois noms, ni ceux de leurs deux routes et de leur entrée du menu, n'est déjà pris.

  `isDocument` prend une entité ; `screenOf`, `documentRouteOf`, `moduleOf` et `applicationOf` prennent des noms et des chemins. `DomainToPlatform` s'en sert pour un domaine. Son diagramme `PatternsClassDiagram` montre `ScreenPattern` et les deux patrons du paquet.
- `models/PlatformToCode.yaml` — le patron de génération de la pile, dans le paquet `platform` : le projet npm d'une application plateforme (PLAT-721), sur les paquets `@kogitec/*` publiés. Le patron de tête `platformToCode` part du modèle ou du package qu'écrit `domainToPlatform` ou `entitiesToPlatform` et rend un seul projet, de la forme de l'app minimale de la plateforme : sa configuration (`package.json` · `tsconfig.json` · `vite.config.ts` · `.npmrc` · `index.html` · `README.md`), un schéma `docSchema` par entité que l'application emploie (`src/common/entities.ts`) : celles du modèle, puis celles que les écrans nomment dans un autre modèle, puis celles que visent leurs relations, celles qu'elles héritent des entités qu'elles étendent comprises (PLAT-1459), les textes traduits du modèle en français et en anglais (`src/common/i18n.ts`), un fichier par module et la page de chaque route qui tient le document choisi et pose l'écran de son entité, un fichier par composition que ses pages posent, directement ou par une autre composition (`src/client/ClientList.tsx` et `src/client/ClientScreen.tsx` pour la Boutique) : une zone de la composition y est une propriété, remplie par la composition qui la pose, et l'état que nomme `ready` d'un abonnement passe à vrai quand ses premiers documents sont arrivés (PLAT-2660), ce que ces fichiers partagent (`src/client/values.tsx`), le formulaire d'un document (`src/client/forms.tsx`, PLAT-2663) : une barre à gauche d'un champ dont la valeur n'est pas celle qui est enregistrée (`FormField`, PLAT-2675), le nombre de modifications non enregistrées, « Annuler » et « Enregistrer » grisés quand ils ne feraient rien, la confirmation avant d'abandonner un brouillon ou de quitter sa page, les onglets de la fiche avec leur nombre d'éléments et d'erreurs, dont le premier en erreur s'ouvre à un enregistrement refusé, et les parties d'un document : plusieurs, en tableau modifiable ou en liste à côté du formulaire de celle qu'on choisit, comme le dit la `presentation` du `SubForm` (`table`, PLAT-2668, ou `masterDetail`, PLAT-2669), ou une seule, en section ; celles d'un élément s'ouvrent à la place de son formulaire, sous un fil d'Ariane, et le serveur de la plateforme, qui sert l'interface, les documents de chaque schéma et chaque publication que les écrans demandent (`src/server/publications.ts`). Une publication y garde ses conditions, ses paramètres et son tri (PLAT-2662) : celle d'un document rangé sous un autre n'envoie que les documents de son parent, du plus récent au plus ancien, et le serveur refuse l'abonnement sans la clé du parent. Une publication dont une condition ne peut pas s'écrire, comme celle qui compare un `LocalDate` ou un `Decimal`, n'est pas servie, et le journal du serveur le dit. Côté écran, l'abonnement à une publication qui a des paramètres est la composante `Subscribe` de `values.tsx` : elle ne s'ouvre que lorsque chaque paramètre obligatoire a une valeur, donc pas pour un parent qui n'est pas encore enregistré. Le code est écrit sur les composantes publiées de la plateforme : `Page`, `Row`, `Table`, `SchemaForm`, `DocFieldControl`.

  Un module de la nouvelle forme, avec des routes et un menu (PLAT-1322), suit le contrat des routes de `@kogitec/core` (PLAT-1156, PLAT-1324) :

  - chaque route est une constante exportée par `defineRoute` : son nom, son titre traduit, ses paramètres typés (`'string'`, `'number'`, ou `{ type, optional: true }`) et sa page. Une route enfant se déclare sous sa parente. Aucune adresse n'est écrite, sauf le `path` qu'une personne a écrit sur une route dessinée à la main ;
  - les routes d'une application vivent toutes dans `src/client/routes.ts`, et chaque page dans son fichier (`src/client/pages/<Route>Page.tsx`), chargé au moment où la route s'ouvre. Un écran peut donc importer la route qu'il ouvre sans que les fichiers s'importent en boucle (PLAT-2661) ;
  - la page d'une route est une composante `<Route>Page` qui reçoit les paramètres de sa route et de ses parentes, et ses expressions les lisent par leur nom ;
  - l'action `Navigate` ouvre sa route par `useNavigateTo` : une clé écrite, une clé lue dans une valeur, ou celle du document que donne l'événement (la ligne cliquée, le document enregistré). Sans une clé obligatoire, le clic n'ouvre rien. Une action vers une route qui n'est pas dans l'application n'est pas écrite, et le journal du serveur le dit (PLAT-2661) ;
  - le module est écrit par `defineModule`, et chaque entrée du menu par `menuItem`, avec son titre, son icône et ses arguments. Une entrée vers une route à paramètre obligatoire sans ses arguments ne compile pas ;
  - un état calculé qu'une action écrit aussi garde la valeur de l'action jusqu'à ce que le calcul rende un autre contenu, comme dans Metaltura ;
  - quand le modèle porte une application (`Platform:Application`), `src/client/main.tsx` prend son titre, son logo, ses modules dans son ordre et sa route d'accueil.

  Un module encore dessiné avec des boutons et une seule route s'écrit comme avant (`ModuleProps`). Un élément qu'il ne sait pas écrire est sauté, et le journal du serveur le dit avec son chemin. Chaque projet porte un `Dockerfile` et un `.dockerignore` qui le construisent en image Docker (PLAT-1461).

  Le schéma d'une entité est celui que la plateforme construit au vol pour la même entité (PLAT-1460) :

  - un document qui nomme sa table (`table`) est gardé dans PostgreSQL : son schéma porte `storage: 'postgres'`, la table, la colonne de sa clé (`keyColumn`) quand il la nomme, et la colonne de chaque champ et de chaque lien dès qu'elle diffère de la clé du champ dans le schéma (`date_depart` est gardé sous `dateDepart` et lu dans la colonne `date_depart`). La table ne s'hérite pas, une colonne si ;
  - un document sans table reste dans MongoDB : son schéma ne change pas ;
  - les six sortes d'une base existante deviennent `long()`, `decimal({ scale })`, `localDate()`, `dateTime()`, `time()` et `json()` ;
  - les droits que l'entité déclare (`readRoles`… `deleteRoles`), ou la première de ses ancêtres qui en déclare, deviennent son `access`.

  Quand une entité nomme sa table, le `README.md` du projet produit gagne la section « An existing PostgreSQL base » : les tables, `POSTGRES_URL` et `POSTGRES_PUBLICATION`, les droits du compte de la base et le réglage qui fait voir en direct ce que d'autres applications écrivent.

`metaltura/examples` montre la pile sur le domaine d'une boutique (`BoutiquePlatform`), sur un modèle d'entités déjà dessinées (`BibliothequePlatform`) et sur une table PostgreSQL existante (`TrajetsPlatform`).

### Passer à la nouvelle forme

Un modèle produit par `v2.0.1` porte un module de l'ancienne forme : des boutons et une seule route. Le passage à `v2.1.0`, qui écrit les routes et le menu, se fait en deux gestes, par le serveur MCP de Metaltura, avant de pousser la branche :

1. changer la ligne `depends` du modèle. Ce changement remappe déjà, mais le moteur reconnaît les éléments produits par leur seul nom : la route `Client` du document reprend l'enregistrement de l'ancien bouton `Client`. Le module reste mixte, l'onglet « Erreurs » montre `mixedForms`, et le journal du serveur des erreurs « apply failed » ;
2. retirer **seulement** l'enregistrement du module dans `mappedElements` du mapping (`BoutiquePlatform:application.versPlateforme.boutique`). Dans la même passe, le moteur remplace le module par un module neuf de la nouvelle forme, et l'onglet « Erreurs » se vide.

Ne retirez jamais le module lui-même ensuite : ce second geste viserait le module neuf, et le modèle produit n'aurait plus de module. Les retouches faites à la main dans l'ancien module sont perdues, comme toute retouche d'un élément produit.

## Le thème

- `models/Theme.yaml` — le métamodèle d'un thème d'application (PLAT-1601), dans le paquet `theme`. Un thème (`Theme`) se dessine dans un modèle qui dépend de `Theme`, à côté de l'application qu'il habille. Il ne dépend d'aucun autre modèle de la bibliothèque ni d'aucun modèle système.

Un thème porte :

- son nom, en minuscules, chiffres et tirets (`match2ride-backoffice`), son libellé et sa description en français et en anglais (`Text`), son mode (`dark` ou `light`) et sa case « par défaut » (`default`) ;
- ses jetons, les valeurs nommées que les autres valeurs citent :
  - `ColorToken` : `#rgb`, `#rrggbb`, `#rrggbbaa` ou `rgba(r, g, b, a)` ;
  - `NumberToken` : un nombre ;
  - `FontToken` : la famille, la police de repli (`sans-serif`, `serif` ou `monospace`) et les graisses servies ;
- les cinq parties du format des thèmes de la plateforme :
  - le thème MUI : `palette`, `typography`, `shape` et `transitions`, chacune un bloc (`Block`) d'entrées (`Entry`) et de blocs imbriqués, aux noms de clés de MUI ;
  - les surcharges de composants (`Override`, nommée d'après le composant, `MuiButton`) : ses parties (`slots`, des blocs), ses propriétés par défaut (`defaultProps`, des entrées) et un texte CSS libre (`css`) ;
  - l'éditeur de code (`Editor`) : la base, hériter ou non, les règles de coloration (`EditorRule`) et les couleurs (`colors`, des entrées à clé plate comme `editor.background`) ;
  - le diagramme (`DiagramPalette`) : ses douze valeurs, toutes obligatoires ;
  - l'aperçu de la page Paramètres (`Preview`) : ses cinq valeurs, toutes obligatoires ;
- un logo facultatif, le texte d'une image SVG (`logo`).

La clé écrite d'une entrée ou d'un bloc est sa `key`, sinon son nom : un nom Metaltura ne peut porter ni le point de `editor.background` ni le `&:hover` d'un sélecteur, la clé les porte. Une clé s'écrit telle quelle : `primary.main` de MUI est le bloc `primary`, puis son entrée `main`.

### Une valeur

Une valeur est un texte qui cite des jetons par leur nom entre accolades :

- `1px solid {divider}` ;
- `{radius}px {radius}px 0 0` ;
- `0 2px 8px {alpha(neon, 0.3)}` : la seule dérivation, la transparence d'un jeton couleur, le facteur entre 0 et 1, comme `alpha` de MUI.

Une valeur qui n'est qu'un nombre est un nombre, `true` et `false` des booléens, et une valeur qui n'est qu'un jeton prend le jeton tel qu'il est. Le texte CSS libre d'une surcharge, le libellé, la description et le logo s'écrivent tels quels : les accolades d'un `@keyframes` n'y citent rien.

La fonction `partsOf(value)` d'un thème découpe une valeur en morceaux (`{ text }`, `{ token }`, `{ token, alpha }`) ou rend l'erreur ; `errorsOf(value)` y ajoute les jetons absents et les `alpha` mal visés ; `kindOf(value)` dit ce que la valeur donne dans le fichier (`number`, `boolean`, `color`, `font` ou `text`) ; `isRuleColor(value)` dit si une règle de coloration de l'éditeur sait la lire, et `isEditorColor(value)` si une couleur de l'éditeur sait la lire ; `constantOf(name)` donne la constante d'un jeton dans le fichier, et `exportName()` celle que le fichier du thème exporte (`match2rideBackofficeTheme`). Les validations et le mapper qui écrit le fichier du thème appellent les mêmes fonctions : ce que l'onglet « Erreurs » accepte est ce que le fichier sait écrire.

### Les erreurs

Chaque défaut laisse une ligne dans l'onglet « Erreurs », sur l'élément qui le porte, en français :

- « La valeur cite le jeton « neonn », que le thème n'a pas. » ;
- « alpha vise le jeton « radius », qui n'est pas une couleur. » ;
- « Le facteur de alpha doit être entre 0 et 1 : 1.5. » ;
- « La valeur ouvre une accolade sans la fermer. » ;
- « Entre accolades, « 1px » n'est ni un jeton ni alpha(<jeton couleur>, <facteur>). » ;
- « La couleur « #27ffbx » n'est pas une couleur lisible : #rgb, #rrggbb, #rrggbbaa ou rgba(r, g, b, a). » ;
- « La valeur « canvasBg » du diagramme est obligatoire. » (et « … de l'aperçu ») ;
- « La valeur « bodyShade » du diagramme doit être un nombre ou un jeton nombre. » (et « borderShade ») : le format de la plateforme les veut en nombres, comme `-45` ou `{radius}` quand `radius` est un jeton nombre ;
- « La valeur « bg » de l'aperçu doit être une couleur : #27ffba, un jeton couleur ou alpha(…). » (et les dix couleurs du diagramme) : un nombre, `true`, `false`, un jeton nombre ou un jeton police n'y est pas une couleur ;
- « La couleur « editor.background » de l'éditeur doit être un hexadécimal comme #27ffba ou un jeton couleur. » : l'éditeur de code ne lit qu'un jeton couleur seul, `#` suivi de 3, 4, 6 ou 8 chiffres hexadécimaux, ou un jeton couleur suivi des deux chiffres de son opacité (`{bg}60`) ; `rgba(…)`, `red`, `transparent` et `alpha(…)`, qui donne `rgba(…)`, y sont refusés ;
- « La couleur « #808080 » d'une règle de l'éditeur doit être un jeton couleur ou des chiffres hexadécimaux sans # : 808080, par exemple. » : six ou huit chiffres, sans espace autour ; `alpha(…)` et un jeton nombre y sont refusés aussi ;
- « Le mode de la palette est celui du thème : retirez la valeur « mode » de la palette. » : le fichier écrit le mode du thème en tête de la palette, et une valeur ou un bloc de clé `mode` l'écrirait deux fois ; le mapper ne l'écrit pas ;
- « Deux valeurs de ce bloc ont la clé « main ». » (et « … de defaultProps », « Deux parties de cette surcharge … », « Deux couleurs de l'éditeur … ») : la clé écrite est la clé quand elle est remplie, sinon le nom ;
- « Le nom du jeton « _ » doit avoir au moins une lettre ou un chiffre. » ;
- « Le thème « create » donne la constante createTheme, que le fichier du thème importe déjà de MUI. » ;
- « Les jetons « neon-light » et « neonLight » donnent la même constante NEON_LIGHT dans le fichier. » : le fichier la déclarerait deux fois ;
- « Les thèmes « sombre2 » et « sombre-2 » donnent la même constante sombre2Theme dans l'application. », sur chacun : `main.tsx` l'importerait deux fois ;
- « Le thème n'a pas de diagramme : ses douze valeurs sont obligatoires. » (et « … d'aperçu : ses cinq valeurs … ») ;
- « Le nom du thème ne prend que des minuscules, des chiffres et des tirets. » ;
- « Deux thèmes de cette application sont marqués « par défaut » : match2ride-backoffice et essai. », sur chacun des thèmes cochés.

Un jeton renommé laisse en erreur chaque valeur qui citait l'ancien nom, jusqu'à ce qu'on la corrige. Une clé MUI mal orthographiée n'est pas signalée.

Une couleur de l'éditeur de code s'écrit en hexadécimal : un jeton cité dans une règle de coloration ou dans `{neon}30` doit être en `#rrggbb`, sans quoi l'éditeur refuse la couleur sans que l'onglet « Erreurs » le dise.

### Le fichier écrit

`PlatformToCode` écrit un fichier par thème rangé dans le paquet que son mapping lit, à côté de l'application : `src/client/themes/<nom>.ts`, au format des thèmes de la plateforme (`ThemeDefinition` de `@kogitec/core/client`). Le dossier `themes` ne paraît qu'avec au moins un thème : une application sans thème garde, à l'octet, le `main.tsx` d'avant. Avec ou sans thème, le `package.json` demande les cinq paquets `@kogitec/*` de la même version de la plateforme (PLAT-2660).

- Chaque jeton devient une constante en tête du fichier (`neonLight` donne `const NEON_LIGHT = '#…'`), et chaque valeur qui cite un jeton cite sa constante : `` `1px solid ${DIVIDER}` ``, `alpha(NEON, 0.18)`. Changer un jeton change, au remappage suivant, chaque valeur qui en dérive.
- Le thème MUI est écrit par `createTheme(…, frFR, coreFrFR)`, avec les textes français de MUI et des sélecteurs de date, comme les thèmes de la plateforme.
- Une couleur de règle de coloration de l'éditeur s'écrit sans `#` (`NEON.slice(1)`). Elle reste un texte même quand elle n'a que des chiffres : `808080` s'écrit `'808080'`, et non le nombre.
- Le logo est embarqué en ligne, en `data:image/svg+xml`, dans un `createElement('img', …)` : aucun fichier `.svg` n'est importé.
- Une police servie par la plateforme (Rubik, Nunito, Space Grotesk, JetBrains Mono) n'ajoute rien. Une autre famille fait importer au fichier chacune de ses graisses depuis son paquet fontsource (`import '@fontsource/inter/600.css'`), et le `package.json` produit reçoit ce paquet à `^5.3.0`. L'application ne nomme jamais `fonts.googleapis.com`. Une famille que fontsource ne publie pas n'est pas signalée dans l'onglet « Erreurs » : `npm install` du projet produit échoue en la nommant.
- Avec au moins un thème, le `package.json` produit demande aussi `@mui/material` et `@mui/x-date-pickers`, que le fichier importe.
- Avec au moins un thème, `main.tsx` importe chaque thème depuis son fichier et le passe à `Application` par `themes={[…]}`, avec le nom du thème qui s'ouvre par défaut dans `defaultTheme` : le seul thème du paquet, sinon celui que sa case « par défaut » marque, sinon le premier dans l'ordre du paquet. Une personne qui a déjà choisi un thème garde le sien.
- Ces deux props viennent avec `@kogitec/workbench` 0.1.7. Avec ou sans thème, le `package.json` produit demande les cinq paquets `@kogitec` d'une même version de la plateforme : `core ^4.0.0`, `schema ^2.0.0`, `security ^2.0.0`, `socket ^2.0.0` et `workbench ^0.2.0`, et `react-router ^8.3.0`, que `core` et `workbench` demandent (PLAT-2663).
- Une valeur que l'onglet « Erreurs » refuse n'est pas écrite, et le journal du serveur le dit avec le chemin du thème : un jeton absent, renommé par exemple, ne laisse donc dans le fichier aucune constante qu'il ne déclare pas. Une valeur de l'aperçu ou du diagramme refusée s'écrit `''`, sauf `bodyShade` et `borderShade` qui s'écrivent `0` ; une couleur de l'éditeur refusée n'est pas écrite, et une règle de coloration refusée est écrite sans `foreground`.

Le fichier suit l'ordre du modèle et rien d'autre : rejouer le mapper sans changement n'écrit aucun commit.

## L'utiliser depuis un autre dépôt

1. Déclarer la bibliothèque une seule fois, dans le `repository.yaml` à la racine du dépôt, à l'étiquette voulue :

   ```yaml
   name: <le nom du dépôt>
   instanceOf: Core:Repository
   dependencies:
     - name: library
       instanceOf: Core:Dependency
       provider: github
       owner: metaltura
       repository: library
       version: v3.3.0
   ```

2. Nommer dans la liste `depends` de chaque modèle les modèles de la bibliothèque qu'il emploie, par leur seul nom. Exemple : `BoutiqueNodeReact` de `metaltura/examples` branche la pile Node + React sur le domaine d'une boutique :

   ```yaml
   depends:
     - Mapping
     - BoutiqueDomain
     - FileSystem
     - Application
     - Node
     - React
     - DomainToApplication
     - DomainToNodeReact
     - NodeReactToCode
   ```

   Un modèle qui branche la pile de la plateforme sur des entités déjà dessinées nomme `EntitiesToPlatform` et `PlatformToCode`, avec `Platform` et `PlatformComponents`, comme `BibliothequePlatform`. Depuis un domaine il nomme `DomainToPlatform` à la place d'`EntitiesToPlatform`, et `DomainToApplication` en plus, comme `BoutiquePlatform`.

Metaltura clone ce dépôt à l'étiquette déclarée à l'ouverture de l'espace de travail. Seuls les modèles qu'un modèle de l'espace atteint par sa liste `depends` sont chargés : un modèle qui ne nomme que `EntitiesToPlatform` et `PlatformToCode` charge sept modèles de la bibliothèque, pas dix-sept.

Changer de version, c'est changer la ligne `version` du `repository.yaml` : aucune liste `depends` ne nomme la version.

## D'où il vient

Ce dépôt réunit les neuf dépôts de la bibliothèque, archivés depuis, avec leur historique :

- `metaltura/domain` ;
- `metaltura/application` ;
- `metaltura/node` ;
- `metaltura/react` ;
- `metaltura/spring` ;
- `metaltura/angular` ;
- `metaltura/node-react` ;
- `metaltura/spring-angular` ;
- `metaltura/platform`.

Leurs quinze modèles sont ceux de leur étiquette `v2.1.0`, à leurs lignes de dépendance près, devenues des noms (PLAT-1780). Un dépôt qui nomme encore un ancien dépôt à une de ses étiquettes, `v1.0.0` à `v2.1.0`, continue de s'ouvrir : un dépôt archivé reste public et se clone.

Les neuf dépôts venaient du dépôt privé `Kogitec/simple-mda`, `main` à `96a1a75` (PLAT-1461), rangé par sujet par PLAT-1498. L'historique d'avant le 9 novembre 2026 reste dans `simple-mda`, archivé.
