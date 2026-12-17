# Plan : l'accès pour agents (MCP) sous Windows

Rédigé le 2026-12-16 sur `develop` 22c25ba8 (future 0.9.9).

## 0. Fait le 2026-12-16 : branche `contrib/win-mcp`, [jpzk/opensidian#558](https://github.com/jpzk/opensidian/pull/558)

**Fusionnée dans `develop` le 2026-12-16** (`7d412a48`, sans changement de code ; #557 aussi, `7afbafc7`). Depuis, #595 (2026-12-17) remplace l'interrupteur général par un interrupteur par coffre (« MCP for this vault ») ; l'amont a adapté nos tests Windows du pont.

Commits 862fff8c (le transport) et 3a550b0e (le chemin du coffre sans `\\?\` dans les questions). Le découpage en PR 1-4 du §5 a été fait en une seule branche : le transport seul ne servait à rien sans le branchement, et le diff reste petit (server.rs et bridge.rs changent de quelques lignes).

- `mcp/pipe_win.rs` (neuf) : `Stream` et `Listener` aux méthodes de `UnixStream` / `UnixListener` ; E/S « overlapped » (délais, `shutdown` qui débloque une lecture d'un autre fil). Nom : `\\.\pipe\opensidian-<SID>\mcp[-<coffre>].sock`. DACL du seul SID de l'utilisateur, `PIPE_REJECT_REMOTE_CLIENTS`, `FILE_FLAG_FIRST_PIPE_INSTANCE`, SID du client contrôlé à chaque connexion, SID du serveur contrôlé par le pont et `claim`, niveau `SecurityIdentification`.
- `mcp/sock.rs` : un module `imp` Windows aux mêmes fonctions que l'Unix ; `exists`, `list`, `unlink`, `create_private` communs (ouvrir le chemin d'un tube, même pour ses métadonnées, est une connexion).
- Réutilisé, pas copié : `Sddl` et `sid_string` de `vaultfs/windows.rs`, `plain` de `desk_proc/windows.rs`. Aucune crate ni fonctionnalité `windows-sys` ajoutée (déclarations `extern` comme dans `vaultfs` et `desk_proc`).
- Windows reprend le code macOS pour la question d'un appel refusé (2 boutons) et la marque « Agent connected » du titre. La page propose « Windows » et nomme l'exe par son chemin.
- Tests sous Windows : 1027 verts, 0 échec (967 sur `develop`) : les tests du serveur tournent maintenant aussi sous Windows, plus 9 tests du tube et 4 du pont. Linux : CI de contrôle (voir README).
- Vérifié dans l'app (version release, coffre de test) : activation par la fenêtre native, tubes servis, question de connexion avec « Started by: claude.exe », session MCP par le pont (initialize, tools/list, note_read), puis **Claude Code** (`claude -p --mcp-config`) lit une note par `mcp__opensidian__note_read`. Les sorties de la version GUI (stdout, stderr, code de retour) passent.
- Différences assumées : un tube n'a pas de demi-fermeture, donc à la fin de stdin le pont ferme la session (un client MCP ferme stdin pour arrêter le serveur) ; une connexion TCP refusée faute de place peut arriver au client comme une remise à zéro au lieu d'un 503 (Windows jette ce que le pair n'a pas lu).
- Non vérifié : les écritures d'agent en mode Edit, le TCP avec un vrai client, le crochet `claim` de Claude Code (il demande `jq` et un shell POSIX), Codex et Gemini CLI.
- Vu en passant (pas de cette branche) : les fenêtres de consentement citent les chemins sous forme Debug, donc `C:\\cargo-target\\…` avec les `\` doublés, sous Windows dans toutes les questions.

## 1. Où on en est

- L'accès pour agents (#527 et suivantes) n'existe que sous Unix. Sous Windows :
  - `mcp::server` et `mcp::http` sont `#[cfg(unix)]` ;
  - `agent_sync` est une fonction vide (`main.rs`, `#[cfg(not(unix))]`) ;
  - la page « Agent access » n'apparaît pas dans les réglages (vu dans l'app le 2026-12-15) ;
  - non vérifié : si « Agent access » est proposé dans la liste des modules principaux, l'activer ne fait rien, sans message.
- `design/mcp-design.md` (§8, §9) écarte Windows « pour l'instant » et nomme déjà la piste : un tube nommé (*named pipe*).
- Ce qui marche déjà sous Windows :
  - la crate `mcp-core` (protocole, politique, les 24 outils, provenance, propositions) : **384 tests verts sous Windows** (2026-12-16) ;
  - `mcp::cfg`, `mcp::host`, `mcp::denied` compilent, et leurs tests non Unix passent dans les 967 tests de l'app.
- Il reste donc tout le transport : le socket, le pont `opensidian --mcp`, `opensidian claim`, et le port TCP optionnel.

## 2. Prérequis trouvé en lisant le code : File recovery sous Windows

- `hist_locate` (`main.rs`) lit `HOME` : `std::env::var_os("HOME")?`. Sous Windows, `HOME` n'existe pas en temps normal (ni variable utilisateur ni variable machine sur ce poste). File recovery ne trouve donc jamais son dossier et n'enregistre rien. Ailleurs, l'app utilise `user_home()`, qui prend `USERPROFILE` sous Windows.
- Lu dans le code, **non vérifié dans l'app**. Ce problème existe sans doute depuis la 0.9.8.
- Il bloque le MCP : depuis a939eeef, « agent edits need File recovery ».
- Vérifié dans l'app le 2026-12-16 (aucune version enregistrée) et corrigé : [jpzk/opensidian#557](https://github.com/jpzk/opensidian/pull/557), `hist_locate` passe par `vaultlock::win_profile()` sous Windows.

## 3. Choix du transport local

| Option | Pour | Contre |
|---|---|---|
| **Tube nommé** `\\.\pipe\…` (recommandé) | natif, c'est la piste du document de conception ; ACL réservée à l'utilisateur ; on peut identifier le client (`GetNamedPipeClientProcessId` + jeton) ; `windows-sys` déjà en dépendance | pas de type std : il faut une petite enveloppe (lecture avec délai, clonage, fermeture) ; espace de noms global, donc risque d'usurpation du nom à traiter |
| Socket AF_UNIX de Windows (depuis 1803) | même modèle de chemin que Unix | pas de `UnixStream` dans std sous Windows ; pas d'équivalent de `SO_PEERCRED` (seulement le pid) ; peu utilisé |
| TCP en boucle locale seulement (`http.rs`) | std seulement, déjà écrit, jeton porteur + consentement | pas de pont stdio, alors que c'est le mode que tous les clients savent lancer ; un jeton à copier : moins simple et moins sûr que le socket |

Recommandation :
- un tube nommé pour le chemin par défaut (pont stdio et `claim`) ;
- le port TCP ouvert sous Windows **en plus**, comme sous Unix, car il ne dépend que de std.

### Sécurité du tube : l'équivalent de « dossier 0700 + socket 0600 + uid du pair »

- **Nom** : `\\.\pipe\opensidian-mcp-<hash du SID utilisateur>-<id du coffre>`.
- **Création** :
  - DACL qui n'accorde l'accès qu'au SID de l'utilisateur (SDDL `D:P(A;;GA;;;<SID>)`, sans héritage) ;
  - `FILE_FLAG_FIRST_PIPE_INSTANCE`, pour que la création échoue si quelqu'un a déjà pris le nom (usurpation) ;
  - `PIPE_REJECT_REMOTE_CLIENTS`.
- **À chaque connexion, côté app** : `GetNamedPipeClientProcessId`, puis `OpenProcess` + `OpenProcessToken`, puis comparaison du SID avec le nôtre ; refus sinon. C'est l'équivalent de `peer_check` (uid).
- **Côté pont et `claim`** : `GetNamedPipeServerProcessId`, puis même contrôle du SID du serveur. Le pont refuse de parler à un tube qui n'appartient pas à l'utilisateur, ce qui remplace `check_owner` sur le chemin du socket.
- **Découverte par le pont** : énumérer `\\.\pipe\` (`FindFirstFileW`) et filtrer sur le préfixe `opensidian-mcp-<hash du SID>-`. C'est l'équivalent du parcours du dossier de sockets ; aucun chemin n'est saisi à la main.
- **Nom du client pour la fenêtre de consentement** (`parent_hint`, qui lit `/proc` sous Linux) : `QueryFullProcessImageNameW` sur le pid du client, plus son parent via `CreateToolhelp32Snapshot`.
- **Fonctions `windows-sys`** à ajouter aux `features` de la version déjà épinglée (=0.61.2) : `Win32_System_Pipes`, `Win32_Storage_FileSystem`, `Win32_System_IO`, `Win32_System_Threading`, `Win32_Security`, `Win32_Security_Authorization`, `Win32_System_Diagnostics_ToolHelp`. Aucun paquet de plus dans `Cargo.lock` (à vérifier en comptant les `name = `).

## 4. Ce que le serveur demande au transport

Relevé dans `server.rs` et `bridge.rs`. L'enveloppe Windows doit fournir :

- `Read`, `Write` et `BufReader` ;
- `set_read_timeout`, dont dépend `read_line(…, within)` : lecture en mode *overlapped* avec attente bornée (`GetOverlappedResultEx`, ou `WaitForSingleObject` puis `CancelIoEx`) ;
- `set_write_timeout` (1 s et 30 s) : même mécanisme ;
- `try_clone` (lecteur et écrivain sur la même connexion) : `DuplicateHandle` ;
- `shutdown(Both | Write)`, qui sert à couper un worker bloqué : `CancelIoEx`, puis `DisconnectNamedPipe` côté serveur ou `CloseHandle` ;
- le réveil de la boucle d'acceptation (`UnixStream::connect` sur son propre socket) : se connecter à son propre tube marche de la même façon.

## 5. Découpage en PR

Chaque PR part de `develop` et garde Linux et macOS identiques.

0. **File recovery sous Windows** (§2) : petite PR, utile même sans MCP.
1. **Abstraction du transport, sans changement de comportement.** Dans `mcp::sock`, des types `Listener` et `Stream` ; sous Unix ce sont des alias de `UnixListener` et `UnixStream`. `server.rs` et `bridge.rs` n'utilisent plus que ces types. Pur remaniement : la CI Linux et macOS doit rester verte, mêmes tests.
2. **Tube nommé Windows** (`mcp/pipe_win.rs`) : `Listener` et `Stream` avec délais, clonage et fermeture ; création sécurisée ; contrôle du SID du pair ; découverte ; `parent_hint`.
   - Tests Windows : un client du même utilisateur est accepté ; le nom déjà pris est refusé (`FIRST_PIPE_INSTANCE`) ; le délai de lecture expire ; `shutdown` débloque une lecture en cours ; le pont refuse un serveur au SID étranger (au moins la fonction de comparaison).
3. **Brancher le tout sous Windows** :
   - retirer `#[cfg(unix)]` de `server`, `http` et `agent_sync` ;
   - `opensidian --mcp` et `claim` sous Windows ;
   - la page des réglages et la commande affichée pour les clients (`ui/agent.js`, chemin de l'exe installé) ;
   - les tests de `server.rs` (environ 1 200 lignes de tests sur de vrais sockets) passent par `Stream` et tournent sous Windows.
4. **Documentation** : §9 de `design/mcp-design.md` (une sous-section Windows) et `docs/agent-access.md` (commandes `claude mcp add` pour Windows).

## 6. Points propres à Windows à vérifier

- **Le pont dans un exe « GUI »** : en release, `main.rs` a `windows_subsystem = "windows"`, donc pas de console.
  - Quand un client MCP lance `opensidian.exe --mcp` avec des tubes en entrée et en sortie, les poignées héritées devraient marcher ; non vérifié.
  - Lancé à la main depuis un terminal, il n'affiche rien.
  - À tester tôt avec Claude Code sous Windows : `claude mcp add opensidian -- "%LOCALAPPDATA%\Programs\Opensidian\opensidian.exe" --mcp`.
  - Si ça ne passe pas : `AttachConsole` au démarrage de `--mcp`, ou un petit exe console à côté, ce qui demanderait de toucher à l'installateur.
- **`--mcp` doit sortir avant toute initialisation de WebView2 et de Tauri**, et avant les verrous de coffre (comme sous macOS). Il passe aussi avant `migrate::run_home` ? À vérifier, à cause de #509.
- **Fenêtres de consentement** : `consent_dialog_win.rs` existe déjà pour les plugins ; il faut vérifier qu'il couvre les questions MCP (`consent::Kind`) et la file d'attente (`place_for`).
- **« Fenêtre cachée »**, qui met en attente les actions d'interface de l'agent : GTK et NSWindow dans la conception. Sous Windows : `IsIconic` ou l'état de la fenêtre Tauri. Je n'ai pas encore lu l'implémentation.
- **TCP** : une adresse en boucle locale ne déclenche pas le pare-feu Windows ; une adresse réseau (option « reachable from the network »), si. Il faut le dire dans la fenêtre ou la doc.
- **Antivirus (McAfee ici)** : surveiller s'il bloque un exe qui ouvre un tube nommé ; non vérifié.
- **Données** : `state_dir`, `spool_dir` et les verrous sont sous `user_home()` ou `LocalAppData`. Rien à changer a priori, mais même piège qu'en #509 : les tests y écrivent pour de vrai.

## 7. Ordre de travail proposé

1. Demander d'abord à jpzk s'il veut Windows pour le MCP et s'il accepte le tube nommé. C'est du code sensible, et sa conception dit « hors périmètre ». Ce serait un ticket ou un commentaire, à publier seulement avec ton accord.
2. PR 0 (File recovery) tout de suite : elle ne dépend pas du MCP.
3. Un prototype jetable du pont stdio dans un exe GUI avec Claude Code, pour lever le plus gros risque (§6) avant d'écrire la PR 2.
4. PR 1, puis 2, puis 3, puis 4. Tests Windows chez nous, CI Linux de contrôle à chaque fois. La CI macOS de l'amont couvre la PR 1.

Taille estimée, à la louche :
- PR 1 : quelques centaines de lignes déplacées ;
- PR 2 : environ 500 à 800 lignes, avec les tests ;
- PR 3 : environ 200 lignes, plus l'adaptation des tests du serveur.
