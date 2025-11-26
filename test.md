# BoutiqueDiayma2025

## 1. Liste des projets dans la solution
- Diayma

## 2. Version SDK / TargetFramework
- netcoreapp2.0

## 3. Comment exécuter
- Installer .NET SDK correspondant.
- Ouvrir la solution dans Visual Studio ou:
  dotnet run --project ./BoutiqueDiayma.Web/BoutiqueDiayma.Web.csproj

## 4. Points d'arrêt placés
- CartSummaryViewComponent : ligne 12
- ProductController : ligne 15
- OrderController : ligne 17
- CartController : ligne 15
- Startup/Program : ligne 20

## 5. Trace détaillée (namespaces, classes, méthodes) avant affichage de la page produits
- Mode: [Choisir par ligne: Pas à pas principal / détaillé / sortant]

Remplir la séquence observée en debug, par exemple :
1) Namespace.Project.Startup -> Class: Program -> Méthode: Main() — Mode: Pas à pas principal  
2) Namespace.Project.Middlewares -> Class: ErrorHandlingMiddleware -> Invoke() — Mode: Pas à pas détaillé  
3) Namespace.Project.Controllers -> Class: ProductController -> Méthode: Index() — Mode: Pas à pas détaillé  
4) Namespace.Project.Data -> Class: ProductRepository -> Méthode: GetAll() — Mode: Pas à pas sortant  
5) Views/Product/Index.cshtml render — Mode: Pas à pas principal

(Compléter exactement après trace.)

## 6. Bugs trouvés
- Bug 1 : [Titre / étapes / logs]
- Bug 2 : [Titre / étapes / logs]

## 7. Publication Windows
- Commande utilisée:
  dotnet publish ... (voir script above)
- Lien vers l’exécutable : [coller lien Drive/OneDrive]

## 8. Localisation
- Ajouté : Français + Wolof (wo-SN)
- Fichiers resx : Resources/...