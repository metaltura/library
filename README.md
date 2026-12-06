# metaltura/node

Le vocabulaire d'un serveur Node + Express, à côté du métamodèle d'application qu'il ne change pas. Le dépôt `node-react` le relie à React.

## Ce qu'il contient

- `models/Node.yaml` — le vocabulaire d'un serveur Node + Express (PLAT-307), à côté d'Application qu'il ne change pas : un serveur Express (express.Server) réalise une Application · un routeur (express.Router) expose une ressource de l'API et sert les points d'entrée qu'il liste · un service (service.Service) utilise des modèles Mongoose · un modèle Mongoose (mongoose.Model) lit et écrit une collection Mongo. Il désigne les éléments d'Application sans les recopier · et ses listes de choix ne proposent que ceux de l'Application du serveur. Le code produit est en TypeScript. Son diagramme de classes montre aussi les classes d'Application qu'il désigne.

## Ce dont il dépend

| Dépôt | Ce qu'il en emploie | Ligne `depends` |
| --- | --- | --- |
| `metaltura/application` | `Application`, que `Node` désigne ou spécialise | `metaltura/application/Application@v2.0.1` |

`Diagram` et `Uml` sont des modèles système de Metaltura : leur nom seul suffit.

## L'utiliser depuis un autre dépôt

Écrire dans la liste `depends` du modèle :

```yaml
depends:
  - metaltura/node/Node@v2.0.1
```

Metaltura clone ce dépôt à l'étiquette `v2.0.1`, puis `metaltura/application` dont il dépend, et `metaltura/domain` que ce dernier nomme. Toute la librairie est à `v2.0.1` : Metaltura refuse qu'un même dépôt soit demandé à deux versions.

## D'où il vient

Ce dépôt vient du dépôt privé `Kogitec/simple-mda`, `main` à `96a1a75` (PLAT-1461), rangé par sujet par PLAT-1498 en un seul commit : son modèle était sous `models/applications/node-react/`. L'historique de ses fichiers reste dans `simple-mda`, archivé.
