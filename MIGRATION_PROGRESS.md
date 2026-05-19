# État d'avancement — Migration hakchi2 CE vers .NET 8 / Avalonia

Plan complet : `/home/jeanm/.claude/plans/j-ai-pour-objectif-de-binary-bengio.md`

## Étapes

| Étape | Statut | Notes |
|---|---|---|
| -1 — Audit | ✅ Terminé | Corrections appliquées au plan (voir ci-dessous) |
| 0 — Fondations | ✅ Terminé | devcontainer, sous-modules OK, Scrapers build vert, branche poussée |
| 1 — Moderniser les csproj | ✅ Terminé | Scrapers → net8.0, Scrapers.Test → net8.0 |
| 2 — Séparation UI/logique | ⏳ À faire | |
| 2.5 — Asyncification I/O | ⏳ À faire | |
| 3 — Migration .NET 8 | ⏳ À faire | |
| 4 — Setup Avalonia | ⏳ À faire | |
| 5 — Port UI complet | ⏳ À faire | |
| 6 — CI Linux + packaging | ⏳ À faire | |

---

## Étape -1 — Corrections au plan (audit terminé)

1. **`Microsoft.Win32.Registry` : absent** — `UsbRegistry` dans `ClovershellConnection.cs` est une classe LibUsbDotNet, pas `Microsoft.Win32`. Zéro accès registre dans le code.
2. **`async`/`await` : 5 fichiers, pas 3 occurrences** — `HTTPHelpers.cs` (3 méthodes), `ScreenshotForm.cs` (2 méthodes), et tout le projet `Scrapers/TheGamesDB/` sont déjà async. L'effort Step 2.5 se concentre sur FelLib, ClovershellConnection, et les 13 `Thread.Sleep`.
3. **`Properties.Settings.Default` : 1 fichier** (`Shared.cs`), pas 2.
4. **`System.Drawing`** : 59 fichiers au total (dont .Designer.cs), 35 hors .Designer.cs. Le plan interne mentionnait 33 (Step 5) — légère divergence.
5. Tous les autres chiffres du diagnostic sont confirmés (7 DllImport, 14 fichiers Invoke, 13 Thread.Sleep, 20 fichiers ShowDialog, 3 app.config).

---

## Étape 0 — Fondations (terminé)

- [x] Branche `migration-net8` créée et poussée sur origin
- [x] `.devcontainer/devcontainer.json` créé — image `mcr.microsoft.com/devcontainers/dotnet:8.0`
- [x] Sous-modules initialisés (tous sans préfixe `-`)
- [x] `dotnet build Scrapers/Scrapers.csproj` vert dans le devcontainer
- [x] CI GitHub Actions déclenché sur `migration-net8`

---

## Étape 1 — Moderniser les csproj (terminé)

- [x] `Scrapers/Scrapers.csproj` : `netstandard2.0` → `net8.0`
- [x] `Scrapers.Test/Scrapers.Test.csproj` : `netcoreapp3.0` → `net8.0`
- [x] `hakchi_gui/hakchi_gui.csproj` : reste `net48` (WinForms — migration à l'étape 3)
- [x] Build vert sur les deux projets Scrapers en net8.0

**Warnings notables à traiter à l'étape 2.5 :**
- `SYSLIB0014` : `WebClient` obsolète dans `TheGamesDB/API.cs` → remplacer par `HttpClient`
- `CA2021` : casts `int`/`string` incompatibles dans `TheGamesDB/API.cs` (lignes 184, 192, 240)

---

## Prochaine étape : 2 — Séparation UI/logique

Objectif : extraire la logique métier de `hakchi_gui` dans un projet `HakchiLib` (.NET Standard ou net8.0), sans dépendance WinForms.

Fichiers cibles identifiés lors de l'audit :
- `Shared.cs` (Properties.Settings.Default)
- `HakchiLib/` (si existant)
- Modules sous `hakchi_gui/` sans dépendance Form.*
