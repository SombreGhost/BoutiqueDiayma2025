# Boutique Diayma — Livrables et mode opératoire

## 1) Projets dans la solution
- Diayma

## 2) Version SDK / TargetFramework
- TargetFramework détecté : `netcoreapp2.0`. 

## 6) Bugs trouvés (2)
- Bug 1 — Calcul total panier incorrect  
  - Fichier : `P2FixAnAppDotNetCode\Models\Cart.cs`  
  - Cause : `GetTotalValue()` additionne seulement `Product.Price` et ignore `Quantity`.  
  - Correction : `GetTotalValue()` doit retourner `Sum(x => x.Product.Price * x.Quantity)`.
  
- Bug 2 — Risque de NullReferenceException  
  - Fichier : `P2FixAnAppDotNetCode\Models\Cart.cs`  
  - Cause : `FindProductInCartLines(int)` fait `FirstOrDefault().Product` sans null-check.  
  - Correction : utiliser `var line = FirstOrDefault(...); return line?.Product;`.
  
## 8) Trace détaillée avant affichage de la page produits (Mode: Pas à pas détaillé)
1. `P2FixAnAppDotNetCode.Program.Main()` — point d'entrée (Mode: Pas à pas principal)  
2. `Program.BuildWebHost(...)` — construit l'IWebHost (Mode: Pas à pas détaillé)  
3. `Startup.ConfigureServices(IServiceCollection)` — enregistrement des services (localization, DI, session, MVC) (Mode: Pas à pas détaillé)  
4. `Startup.Configure(IApplicationBuilder, IHostingEnvironment)` — pipeline : `UseStaticFiles`, `UseRequestLocalization`, `UseSession`, `UseMvc` (Mode: Pas à pas détaillé)  
5. Routage: requête `/` ? `ProductController.Index()` (Mode: Pas à pas détaillé)  
6. `ProductController.Index()` appelle `_productService.GetAllProducts()` (Mode: Pas à pas détaillé)  
7. `ProductService.GetAllProducts()` ? `_productRepository.GetAllProducts()` (Mode: Pas à pas sortant)  
8. `ProductRepository.GetAllProducts()` retourne les produits filtrés/triés (Mode: Pas à pas sortant)  
9. Rendu `Views/Product/Index.cshtml` inclus dans `_Layout.cshtml` — `CartSummary` et `LanguageSelector` sont invoqués (Mode: Pas à pas détaillé)  
10. HTML final envoyé au navigateur (Mode: Pas à pas principal)

