# État d'avancement — Migration hakchi2 CE vers .NET 8 / Avalonia

Plan complet : `/home/jeanm/.claude/plans/j-ai-pour-objectif-de-binary-bengio.md`

## Étapes

| Étape | Statut | Notes |
|---|---|---|
| -1 — Audit | ✅ Terminé | Corrections appliquées au plan (voir ci-dessous) |
| 0 — Fondations | 🔄 En cours | 2/5 actions faites |
| 1 — Moderniser les csproj | ⏳ À faire | |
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

## Étape 0 — Fondations (en cours)

- [x] Branche `migration-net8` créée (locale, non encore poussée)
- [x] `.devcontainer/devcontainer.json` créé — image `mcr.microsoft.com/devcontainers/dotnet:8.0`, initialise les sous-modules automatiquement (`postCreateCommand`)
- [X] Ouvrir le repo dans le devcontainer (VSCode → *Reopen in Container*)
- [ ] Vérifier que les sous-modules sont initialisés (`git submodule status` sans préfixe `-`)
- [ ] Pousser `migration-net8` et vérifier que le CI GitHub Actions passe au vert
- [ ] `dotnet build Scrapers/Scrapers.csproj` vert dans le devcontainer

**Remarque** : l'installation locale de .NET SDK a été remplacée par le devcontainer. `hakchi_gui` (WinForms/net48) reste validé uniquement par le CI Windows.

---

## Prochaine action immédiate

Ouvrir VSCode dans le repo → *Dev Containers: Reopen in Container*, puis :
```sh
git submodule status           # doit afficher sans '-'
dotnet build Scrapers/Scrapers.csproj
git push -u origin migration-net8
```
