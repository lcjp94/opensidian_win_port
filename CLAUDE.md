# CLAUDE.md — Opensidian sous Windows 11

> **Lire aussi `AGENTS.md` (règles de l'amont) avant toute modification.** En cas de conflit, ce fichier prime uniquement pour ce qui concerne Windows.

## 1. Base de travail (depuis le 2026-12-04)

- **Base : `develop` de l'amont** (`jpzk/opensidian`). Le portage Windows y est fusionné : commit `da2c0bb` (squash de la branche Windows, #34 et nos contributions, plus les correctifs d'audit de jpzk), co-auteurs Morglaf et lai-cheong (`89df36f`). #34 est fermée. La prochaine version après 0.9.7 doit être la première pour Windows.
- **Branche de travail : `windows`** (ce dépôt, `lcjp94/opensidian_win_port`) = `upstream/develop` + nos PR encore ouvertes, fusionnées + ce fichier et `windows-port/`. Suivi (PR, version installée, limites) : `windows-port/README.md`.
- **Version installée sur le poste** : branche locale `local/win-dev` (non poussée), copie de travail `C:\cargo-target\wt\local-dev`.
- **Historique** : la branche `platform-windows` de Morglaf (base du 2026-11-24 au 2026-12-04, contenue dans `develop`) ; l'ancien portage v0.9.2, archivé sous le tag `port-windows-v0.9.2` (audit : `git show port-windows-v0.9.2:windows-port/AUDIT.md`). On ne travaille plus sur l'un ni l'autre.
- Application de notes Markdown compatible coffres Obsidian. Rust + **Tauri v2**, frontend **JS pur** dans `ui/` (**pas de npm, pas de bundler**). Crate unique `src-tauri/`. Toolchain **Rust 1.98.0** (`rust-toolchain.toml`). Licence GPL-3.0-or-later.

## 2. Dépôts et remotes

| Remote | Dépôt | Rôle |
|---|---|---|
| `upstream` | `jpzk/opensidian` | l'amont et la base : `develop` (contributions), `main` (versions) |
| `fork` | `lcjp94/opensidian` | fork de jpzk : têtes des PR (`contrib/*`) |
| `origin` | `lcjp94/opensidian_win_port` | ce dépôt : branche `windows`, CI de contrôle `ci/*`, tag d'archive |
| `morglaf` | `Morglaf/opensidian` | historique seulement (`platform-windows`, contenue dans `develop`) |

## 3. Flux de travail

1. **Une contribution = une branche `contrib/<sujet>` partant de `upstream/develop`** (pas de `windows`), petite et indépendante. Commits explicatifs (le *pourquoi*). Avant de commencer : `git fetch upstream`.
2. Tester sous Windows (§5), puis sous Linux via la CI de contrôle : pousser la branche + `windows-port/contrib-ci.yml` sous `.github/workflows/` sur `origin` en `ci/<sujet>` (branche jetable, jamais dans une PR ; la supprimer ensuite). La CI Windows de l'amont (`windows.yml`) ne tourne pas sur les PR (déclenchement manuel seulement) : le test sous Windows est le nôtre.
3. Pousser `contrib/<sujet>` sur `fork`, ouvrir la PR vers `jpzk/opensidian:develop` (`gh pr create --repo jpzk/opensidian --base develop --head lcjp94:contrib/<sujet>`). Description : pourquoi, ce qui change, ce qui est vérifié et ce qui ne l'est pas, mention « written with Claude Code and reviewed and tested by me ». Ajouter la PR au tableau de `windows-port/README.md`.
4. Fusionner la branche dans `windows` (`git merge --no-ff`) pour continuer à travailler avec.
5. **Quand `develop` avance** : `git fetch upstream` puis `git merge upstream/develop` dans `windows`. Une PR en conflit se met à jour par **fusion** de `upstream/develop` dans sa branche (pas de rebase : les relectures en cours gardent leurs repères), puis tests Windows + CI Linux avant de pousser. Une PR fusionnée chez l'amont est déjà dans `develop` : la retirer du tableau.
6. Après une fusion de `develop`, compiler et tester aussitôt sous Windows : `develop` ajoute du code Unix qui fusionne sans conflit textuel, et l'audit des lectures de #250 (`read250_tests`, Unix seulement) refuse tout accès au coffre hors `vaultfs` : la CI Linux le vérifie.
7. Ne rien publier (commentaire, PR, ticket) au nom de l'utilisateur sans son accord explicite.

## 4. Règles (issues d'AGENTS.md, à respecter)

1. **Clean room** : jamais de code/CSS/valeurs/assets d'Obsidian.
2. **En-tête SPDX** `SPDX-License-Identifier: GPL-3.0-or-later` dans tout nouveau `.rs .js .html .css .sh` (exempt : `src-tauri/themes/`). Thèmes embarqués **byte-exact**, épinglés par sha256 (`builtins.rs`).
3. **Dépendances** : aucune nouvelle crate sauf nécessité. Épingler avec `=`, préférer les crates déjà dans `Cargo.lock`, jamais de release < 6 semaines. Vérifier que `Cargo.lock` ne gagne aucun paquet (comparer le nombre de `name = ` avant/après). Tout ajout : justifié dans le commentaire `Cargo.toml` et proposé à l'utilisateur **avant**.
4. **Toujours `--locked`**. Pas de npm, pas de Python.
5. **Sécurité du coffre** : ne jamais écrire hors du coffre lié et de la config utilisateur ; les clés inconnues de `.obsidian/*.json` sont préservées à l'identique.
6. **Commits** : petits, explicatifs, jamais sur `main`. **Aucun trailer `Co-Authored-By` ni « Generated with »** dans les commits. Ne pas modifier `git config` ; utiliser l'identité déjà configurée. Ne jamais committer `target/`, `progress.md`, `.goalenv`, des captures. Sous `scripts/ docs/ notes/ bin/` : ne toucher qu'aux fichiers que l'amont suit déjà (le reste y est privé, voir AGENTS.md).
7. **Linux et macOS intacts** : tout code spécifique via `#[cfg(windows)]`, `#[cfg(unix)]`, `#[cfg(target_os = "…")]` ou `[target.'cfg(...)'.dependencies]`. Après chaque changement, Linux doit rester vert (CI de contrôle).
8. **Pas d'invention** : un comportement non vérifié est noté « non vérifié ». Petit changement + test qui échoue avant / passe après. En cas de doute, poser **une** question ciblée.

## 5. Environnement Windows

- Windows 11, PowerShell. Rust **1.98.0** MSVC, Visual Studio Build Tools, WebView2 (préinstallé). Tauri CLI v2 seulement pour un installateur. **Pas de Node.**
- Dépôt sous **OneDrive** : compiler hors OneDrive avec `CARGO_TARGET_DIR=C:\cargo-target\opensidian`. Les copies de travail annexes vont dans `C:\cargo-target\wt\`.
- Git for Windows met `core.autocrlf=true` : le `.gitattributes` de la base garde LF. Après un changement de `.gitattributes`, recharger : `git rm -r --cached . ; git reset --hard`.
- L'antivirus (McAfee) verrouille parfois l'exécutable au lien : erreur `LNK1104`. Relancer la commande.
- Pour lancer l'app sur un coffre de test : `VAULT_DIR=<coffre>`, `WEBVIEW2_USER_DATA_FOLDER=<profil jetable>` ; la config est lue dans `%USERPROFILE%\.opensidian.json` (la sauvegarder avant un essai et la restaurer après).

```powershell
cd src-tauri
$env:CARGO_TARGET_DIR = "C:\cargo-target\opensidian"
cargo build --release --locked
cargo test --locked
```

## 6. Pièges connus

- WebView2 sert les schémas personnalisés en `http://<schéma>.localhost/` : CSP et URL côté `ui/` en tiennent compte.
- `cargo clippy --all-targets` s'arrêtait sous Windows sur la boucle `while !state.done` du dialogue de confirmation (signalé à Morglaf, sa PR #2). Elle est maintenant dans `consent_dialog_win.rs` ; état sur `develop` non revérifié.
- Les tests `listtoggle` / `procstdio` utilisent JavaScriptCore : Linux seulement.
- Accès au coffre : passer par `vaultfs` (`Vault::read`, `open_read`, `walk_tree`, `rel_slash` pour un chemin en `/`), jamais `fs::read_dir` / `fs::read` sur un chemin du coffre (audit #250).
- Une copie de travail ancienne peut avoir ses fichiers en CRLF (tests « byte-wise » en échec) : `git ls-files --eol` pour le voir, puis recharger comme au §5 (après avoir committé).
