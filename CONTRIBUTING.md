# CONTRIBUTING

Résumé rapide
- Respecter `.editorconfig` fourni.
- Utiliser la convention de commit : type(scope): sujet (ex. feat(Web): ajouter endpoint de paiement).
- Branches : `feature/*`, `fix/*`, `hotfix/*`, `release/*`.
- PRs : build vert, tests unitaires verts, review d’au moins 1 pair.

Pré-requis locaux
- .NET Core SDK 2.0 (compatible avec la solution)
- Visual Studio 2026 ou `dotnet` CLI
- Node.js (LTS) et npm (pour les assets front-end)
- Utiliser `dotnet format` si disponible pour formater le code

Commandes utiles
- Restaurer : `dotnet restore`
- Build : `dotnet build -c Release`
- Tests : `dotnet test`
- Publish (dossier output) :
  - Framework-dependent : `dotnet publish ./BoutiqueDiayma.Web/BoutiqueDiayma.Web.csproj -c Release -o ./publish`
  - Self-contained Windows x64 : `dotnet publish ./BoutiqueDiayma.Web/BoutiqueDiayma.Web.csproj -c Release -r win-x64 --self-contained true -o ./publish`
- Frontend (si présent dans `wwwroot` ou sous-modules) :
  - `npm install`
  - `npx grunt dist` ou `npx grunt` (selon le dossier)
- Packaging : zipper `./publish` : `zip -r BoutiqueDiayma.Web.Release.zip ./publish`

Vérifications obligatoires avant PR
- Respect `.editorconfig`
- Build Release OK
- Tests unitaires OK
- Assets front-end générés (Grunt/npm) si modifiés

Guides de revue
- Pertinence et sécurité des changements
- Respect des conventions de nommage et de séparation des responsabilités