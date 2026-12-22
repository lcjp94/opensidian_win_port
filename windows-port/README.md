# windows-port — suivi du travail Windows

Base : `develop` de l'amont (`jpzk/opensidian`), où le portage Windows est fusionné depuis le 2026-12-04 (`da2c0bb`). Avant : le portage de Morglaf ([jpzk/opensidian#34](https://github.com/jpzk/opensidian/pull/34), `Morglaf/opensidian:platform-windows`). Flux de travail et règles : `CLAUDE.md` à la racine.

## Lead du portage

- 2026-11-27 : nous prenons le lead proposé par Morglaf (réponse publiée sur #34). jpzk : remettre à jour sur `develop`, la prochaine version ; il validera la PR Windows juste après cette sortie. Morglaf : accès en écriture accordé à lcjp94 sur Morglaf/opensidian, il propose de tester sous Windows.
- 2026-11-28 : Morglaf/opensidian#1 à #12 fusionnées dans `platform-windows` (avance rapide, sans réécriture). Puis `develop` de l'amont fusionné dedans (pas de rebase, choix validé), plus un commit d'adaptations Windows :
  - l'API `vaultfs` de #250 (`read`, `read_fd`, `rel_of`, `CFG_MAX`/`CSS_MAX`, `WalkEntry.rel/len`) ;
  - les tickets de dépôt #280 (aléa via `vaultfs::os_random` au lieu de `/dev/urandom`, sans quoi aucun dépôt n'était enregistré sous Windows) ;
  - la clé de cache PDF, et les nouvelles questions de la fenêtre de confirmation (micro, périphérique, pièce jointe, plugin) ;
  - l'audit des lectures de #250.

  Windows : 627 + 34 tests. Linux : 736 tests, CI verte.
- 2026-11-28 : point d'étape publié sur #34. La CI Windows (#5) a construit, testé (627 + 34) et empaqueté cette pointe ; l'installateur est l'artefact `opensidian-windows-x86_64-unsigned` du run 46120610624 de `lcjp94/opensidian_win_port`. Demandé à Morglaf : faire viser `develop` à #34, et tester avec cet installateur. En attente.
- 2026-12-01 : #34 vise `develop`. jpzk annonce qu'il testera lui-même la branche sous Windows 11 ; la 0.9.7 sort, la version Windows suit.
- 2026-12-02 : `develop` (19 commits de plus) fusionné à nouveau dans `platform-windows` (`5726360a`), un seul conflit (liste `invoke_handler` de `main.rs` : `pick_folder` et `boot_progress` gardés). Windows : 637 + 34 tests ; Linux : 746 tests, CI verte. #34 n'est plus en conflit.
- 2026-12-04 : **le portage est dans l'amont.** jpzk a fusionné la branche Windows dans `develop` en un seul commit (`da2c0bb`, avec ses correctifs d'audit `wfix-*` ; crédit co-auteurs Morglaf et lai-cheong dans `89df36f`) et fermé #34 comme remplacée. `develop` contient tout `platform-windows` (vérifié : aucun fichier propre à `platform-windows`). La CI Windows de l'amont est verte (#443). 0.9.7 est sortie le 2026-12-02 sans Windows.
- 2026-12-06 : [#446](https://github.com/jpzk/opensidian/pull/446) (coffre sur exFAT/FAT32 : erreur 87 de `reparse_of`, régression de `da2c0bb`) approuvée et fusionnée par jpzk.
- 2026-12-07 : **0.9.8, première version avec Windows** (installateur `opensidian-0.9.8-windows-x86_64-unsigned-setup.exe`, section Windows dans le README de l'amont) ; elle contient #446. jpzk demande sur #446 si `develop` fonctionne chez nous.
- 2026-12-08 : `develop` (`5f2d5b0`, même code d'app que 0.9.8) compilé et testé ici : 776 + 45 tests verts, dont le test exFAT réel sur D: ; l'app ouvre le coffre de D: (liste, notes, graphe), aucune erreur dans la trace OTEL.
- 2026-12-08 : lancement mesuré sur le coffre de D: (trace OTEL, 3 lancements alternés de chaque build, sans interaction). `develop` réécrit `workspace.json` à chaque lancement (1 écriture vers 1,1 s, 2,5 ms) ; `develop` + #361 n'écrit rien. Première note affichée : 0,63 à 0,76 s (`develop`), 0,64 à 0,70 s (#361), soit pas de différence de durée. L'attente de 17 s de novembre ne s'est pas reproduite, même avec l'écriture de `develop`.
- 2026-12-10 : `develop` testé sous Windows (déplacement de fichiers #486, surveillant #482) : fonctionne. Deux bugs toutes plateformes : l'explorateur garde un déplacement de retard (cause publiée en commentaire sur [#497](https://github.com/jpzk/opensidian/issues/497)) et un test i18n en échec (corrigé depuis par l'amont).
- 2026-12-12 : migration de l'identifiant d'app (`dev.koto.opensidian` → `com.madewithtea.opensidian`) testée sous Windows : le profil WebView2 est bien copié. Mais `cargo test` crée le nouveau dossier, ce qui fait sauter la copie sans message : [#509](https://github.com/jpzk/opensidian/issues/509) ouvert. Avant d'installer la 0.9.9 sur ce poste, supprimer `%LOCALAPPDATA%\com.madewithtea.opensidian` s'il a été créé par des tests.
- 2026-12-15 : `develop` 22c25ba8 (future 0.9.9) testé sous Windows : 967 tests verts, exFAT compris ; vérification des mises à jour au démarrage et langues OK. L'accès pour agents (MCP) n'est compilé que pour Unix : la page n'apparaît pas sous Windows. Plan de portage : `MCP-WINDOWS.md`.
- 2026-12-16 : accès pour agents écrit pour Windows (tube nommé), branche `contrib/win-mcp`, ouverte comme [#558](https://github.com/jpzk/opensidian/pull/558) : 1027 tests verts sous Windows ; Claude Code lit une note du coffre de test par le pont `opensidian.exe --mcp`. Détail, limites et non vérifié : `MCP-WINDOWS.md` §0.
- 2026-12-16 : #558 fusionnée dans `windows`, qui reçoit du même coup `develop` 22c25ba8 (63 commits, sans conflit). `windows` compilé et testé sous Windows : 1027 tests verts, 0 échec. `windows` ne contient aucune autre PR ouverte (#263, #359, #360, #361, #371, #557 ne sont que dans `local/win-dev`).
- 2026-12-16 : **#557 et #558 fusionnées par jpzk dans `develop`** (`7afbafc7`, `7d412a48`), sans changement de code. L'accès pour agents existe donc sous Windows chez l'amont.
- 2026-12-17 : `develop` 0755cdd4 fusionné dans `windows` (20 commits, dont #595 : interrupteur MCP par coffre, plus d'interrupteur général). Deux conflits dans nos tests Windows du pont (`bridge.rs`, `server.rs`), déjà adaptés par l'amont : sa version gardée ; le code de `windows` est alors identique à `develop`. Un test neuf de #591 échouait sous Windows (`intro_drop_takes_one_folder_only` attendait la forme `\\?\` de `canonicalize` ; le code rend à raison la forme courante) : corrigé dans `contrib/win-intro-drop-test` (`b560a00b`), fusionnée dans `windows` et ouverte comme [#596](https://github.com/jpzk/opensidian/pull/596) (CI Linux verte). Windows : 1057 tests verts, 0 échec.
- 2026-12-17 : **0.9.9 sortie**, avec l'accès pour agents sous Windows (#557, #558).
- 2026-12-19 : #596 fermée par jpzk sans fusion : l'amont avait corrigé le même test de son côté (`shown_vault_path` aussi). Il demande d'autres PR.
- 2026-12-20 : `develop` 7fcd7423 (146 commits) fusionné dans `windows` : un conflit, `main.rs` (notre correctif de #596 contre celui de l'amont), version de l'amont gardée ; le code de `windows` est de nouveau identique à `develop`. Windows : 1551 tests verts, 0 échec. #359 mise à jour (conflit dans `canvas-menus.js`, voir le tableau). **Piège des fins de ligne** : 888 fichiers de test (`*.out`, `*.err`, `*.base`, `*.meta`… de `src-tauri/src/tpl/golden/` et `src-tauri/tests/bases_corpus/`) n'ont pas de règle dans `.gitattributes` ; avec `core.autocrlf=true` (Git for Windows par défaut) ils sortent en CRLF et `golden_date_matrix` échoue (910 écarts). La CI Windows de l'amont ne le voit pas : elle force `core.autocrlf false` (`windows.yml`). Contournement local, sans toucher à la config : supprimer les fichiers que `git ls-files --eol` montre en `w/crlf`, puis `git -c core.autocrlf=false checkout -- .`.
- 2026-12-20 : correctif du piège : branche `contrib/win-fixture-eol` (`47eed5db`), trois dossiers de corpus marqués `-text` dans `.gitattributes`. Clone Windows par défaut : 2 échecs avant (`golden_date_matrix`, `bases_src_sha256_list` ; et `tiny.pdf` du corpus abîmé), 1551 tests verts après ; CI Linux verte (run 50644956730). Fusionnée dans `windows` ; PR #640 ouverte le jour même.
- 2026-12-21 : `develop` b1863e7a (91 commits : Bases P4/P5, #643 thème qui suit le système) fusionné dans `windows`, sans conflit ; le code de `windows` est identique à `develop`. Les tests ne compilaient plus sous Windows (deux tests de Bases créent des liens Unix sans `cfg`), et quatre échouaient ensuite (nom de fichier avec `|` et `"`, numérotation des pages PDF réservée à Linux). Correctif : branche `contrib/win-bases-symlink-tests` (`be08f76d`), tests seulement ; CI Linux verte (run 50776259316), PR #658 ; 1636 tests verts sous Windows, sur la branche et sur `windows`. #643 : sous Windows, le module `oscolor` ne fait rien et le thème « Adapt to system » repose sur `prefers-color-scheme` de WebView2 (non vérifié dans l'app). Les six PR ouvertes fusionnent proprement avec ce `develop`.
- 2026-12-21 : **#640 fusionnée par jpzk dans `develop`** (`bdc39232`), sans changement : un clone Windows par défaut extrait désormais les corpus de test octet pour octet. #658 ouverte (compilation des tests sous Windows).
- 2026-12-22 : `develop` f4808183 (95 commits, surtout Bases P5a : vues Kanban) fusionné dans `windows`, sans conflit ; le code de `windows` = `develop` + #658. 1785 tests verts sous Windows, 0 échec. Le seul nouveau lien symbolique de test (`bases_kanban_drop_move_confined`) est déjà `#[cfg(unix)]`. #658 fusionne toujours proprement.

Non couvert sous Windows : les tests de #250 qui créent des liens vers `/dev/zero`, des tubes nommés ou jouent sur les droits Unix (`read250_tests` et quelques autres) sont réservés à Unix. Le renforcement #250 n'a pas encore de test Windows à lui.

## PR en cours

| PR | Sujet | État |
|---|---|---|
| [jpzk/opensidian#34](https://github.com/jpzk/opensidian/pull/34) | Le portage Windows (branche de Morglaf, que nous menons) | fermée le 2026-12-04 : fusionnée dans `develop` (`da2c0bb`) |
| [jpzk/opensidian#263](https://github.com/jpzk/opensidian/pull/263) | PDF 3D : avis + lien vers le plan 2D | à jour sur `develop` (2026-12-04, fusion + chemin du plan 2D en `/` sous Windows + liste du dossier via `vaultfs` pour l'audit #250) ; fusionnable |
| [jpzk/opensidian#359](https://github.com/jpzk/opensidian/pull/359) | canevas : « Back to previous view » après « Zoom to selection » | à jour sur `develop` (2026-12-20, fusion : les icônes du menu passent par le registre `ui/icons.js`, la ligne prend la clé `backPreviousView` → `arrow-left` de Lucide, déjà dans la table) ; tests Windows (1551) et CI Linux (run 50643130923) verts ; fusionnable |
| [jpzk/opensidian#360](https://github.com/jpzk/opensidian/pull/360) | canevas : glisser sur le fond déplace la vue, Maj+glisser sélectionne | ouverte |
| [jpzk/opensidian#361](https://github.com/jpzk/opensidian/pull/361) | `workspace.json` n'est plus réécrit à l'ouverture d'un coffre (attente de 17 s mesurée sous Windows) | à jour sur `develop` (2026-12-08, garde la « boot hold » R28.7 de l'amont + `wsUnchanged`) ; fusionnable |
| [jpzk/opensidian#371](https://github.com/jpzk/opensidian/pull/371) | plugins : la fenêtre d'Omnisearch (`.prompt` sans `.modal`) a un fond et ne se ferme plus au clic | ouverte |
| [jpzk/opensidian#658](https://github.com/jpzk/opensidian/pull/658) | tests : les tests de Bases (liens Unix, nom avec `|` et `"`) et de numérotation des pages PDF (Linux seulement) compilent et passent sous Windows | ouverte |

Quand une PR est fusionnée chez Morglaf ou l'amont, la retirer de ce tableau. Morglaf/opensidian#1 à #12 sont fusionnées (2026-11-28) ; #13 (icône) est fermée.

## Depuis l'ancien portage

Toutes les pièces du tag `port-windows-v0.9.2` sont reportées, sauf l'icône en 7 tailles (logo lavande), essayée puis abandonnée le 2026-11-25 : l'icône de Morglaf est préférée. L'audit commit par commit des 30 commits avait trouvé deux oublis, le cadre PDF qui scintille (#12) et cette icône.

Vérifié à la main : le visualiseur d'image (une image ouverte dans son onglet) s'affiche, bien que `main.js` y construise `opensidian-img://localhost/…` en dur, sans `__osCustomSchemeUrl`. La raison pour laquelle cela marche n'est pas vérifiée.

Reste ouvert, non traité :
- La confirmation d'un programme affiche `Program: \\?\C:\Windows\System32\cmd.exe` (forme verbatim). Texte de sécurité : à décider à part.
- Les clés internes (confiance, secrets, taille de fenêtre, id de coffre) restent en forme `\\?\` : cohérentes entre elles, donc laissées telles quelles (#11).

## Version installée sur le poste

Depuis le 2026-12-22 : **0.9.9**, branche locale `local/win-dev` (`44b18f1f`, non poussée), worktree `C:\cargo-target\wt\local-dev`, reconstruite sur `windows` (= `develop` de l'amont f4808183 + #658) + les branches des PR ouvertes, fusionnées telles qu'elles sont sur `fork` : #263, #359, #360, #361, #371, sans conflit. Windows : 1789 tests, aucun échec. Installateur `C:\cargo-target\installer-1222\` (`ISCC /Qp /DAppVersion=0.9.9 …` ; ISCC est sous `%LOCALAPPDATA%\Programs\Inno Setup 6\`), installé en `/VERYSILENT` ; l'exe installé est identique au build (sha256) ; `.opensidian.json` inchangé ; `opensidian.exe --mcp`, app fermée, répond « the app is not running » (code 3 ; l'interrupteur est maintenant par coffre, #595). Lancée le 2026-12-22 sur le coffre de test, qui a changé de lecteur (`D:\Rust_vault_test` → `X:\Rust_vault_test`, même disque exFAT) : l'historique a suivi (« vault moved »), mais pas l'accès agent ni la confiance des plugins, liés au chemin (l'ancienne entrée `D:` reste dans la config, inutilisée). Accès réactivé par l'utilisateur (Paramètres › Plugins principaux › MCP, puis Allow) ; le 2026-12-23, `opensidian.exe --mcp` : chaque nouvelle connexion demande un Allow dans l'app (sans lui, le client attend sans réponse), puis `initialize` répond, `tools/list` donne 20 outils (mode suggestion : pas de `note_edit` ni `note_create`), `vault_list` lit la racine du coffre. Pour revenir en arrière : la version du 2026-12-16 reste sous `local/win-dev-1216`, son exe copié en `C:\cargo-target\opensidian-installed-1216.exe`.

Version du 2026-12-16 (remplacée) : reconstruite sur `windows` (= `develop` de l'amont 22c25ba8 + **#558**, l'accès pour agents sous Windows) + les branches des PR ouvertes, fusionnées telles qu'elles sont sur `fork` : #263, #359, #360, #361, #371, #557, sans conflit. Windows : 1032 tests, aucun échec. Installateur `C:\cargo-target\installer-1216\` (Inno Setup, `ISCC /Qp /DAppVersion=0.9.8 …` comme dans `windows.yml` ; `Cargo.toml` dit encore 0.9.8), installé en `/VERYSILENT` ; l'exe installé est identique au build (sha256) ; `opensidian.exe --mcp` répond « Agent access is off » (code 2). Cette version contient la migration d'identifiant d'app (`dev.koto.opensidian` → `com.madewithtea.opensidian`, copie au premier lancement) : avant ce premier lancement, `%LOCALAPPDATA%\com.madewithtea.opensidian` ne doit pas exister (#509). Premier lancement fait le 2026-12-16 : profil copié en entier (seuls manquent des caches de WebView2, régénérés ; localStorage et IndexedDB présents, l'ancien journal localStorage se retrouve octet pour octet au début du nouveau), coffre de D: rouvert avec ses onglets ; `dev.koto.opensidian` laissé intact. Pour revenir en arrière : la version du 2026-12-08 reste sous `local/win-dev-1208`, son exe copié en `C:\cargo-target\opensidian-installed-1208.exe` (et celle du 2026-12-04 sous `local/win-dev-old`).

Piège : `opensidian.exe` sans option connue (par exemple `--version`, qui n'existe pas) lance l'application. Ne pas couper sa sortie (`| head`) : le 2026-12-16 cela a interrompu la copie du profil au milieu ; le dossier incomplet a été supprimé pour que le premier vrai lancement refasse la copie.

Pour la refaire : `git merge upstream/develop` dans `windows`, puis dans `C:\cargo-target\wt\local-dev` : `git switch -C local/win-dev windows`, fusionner les `fork/contrib/*` des PR ouvertes, `cargo test --locked`, `cargo build --release --locked`, puis ISCC (version lue dans `src-tauri/Cargo.toml`) et l'installateur (Opensidian fermé).

Le 2026-12-08, la plupart des worktrees de `C:\cargo-target\wt\` avaient disparu du disque (cause inconnue ; les branches sont intactes). `git worktree prune` a retiré leurs entrées, mais OneDrive bloque la suppression des dossiers vides sous `.git/worktrees/` (messages « Permission denied », sans effet).

## Limites connues (à documenter dans la PR finale)

- Pas de sandbox sous Windows (Landlock est propre à Linux).
- `fs.chmod` des plugins : sans effet sous Windows.
- Le lancement d'un programme approuvé est moins strict que sous Linux (pas d'exec par descripteur), voir l'en-tête de `desk_proc/windows.rs`.

## Outils

- `contrib-ci.yml` : workflow de contrôle Linux pour une branche de contribution. À copier sous `.github/workflows/` sur une branche jetable `ci/<sujet>` poussée sur `origin`, jamais dans une PR.
- Mise à jour d'une branche sur `develop` : compiler aussitôt sous Windows (`cargo test --no-run`), car `develop` ajoute du code Unix qui fusionne sans conflit textuel.
