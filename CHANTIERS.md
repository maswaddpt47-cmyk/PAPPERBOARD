# CHANTIERS — WoocLight

État au **18/12/2026** (base `main` `cf2815d` ; MD-LIB `47cd250`). Les trois correctifs de concurrence ont été publiés par une autre session. Reprise depuis ce nouveau `main` ; AG-014 consigne les preuves supplémentaires. Un défaut résiduel 403 a été reproduit (deux votes espacés de 64 ms) puis corrigé (3 045 ms). Local : file 23 contrôles, Poller 9, commandes 36, sans échec ; reprise de visibilité simulée seulement. Sélection pratique, recherche et décompte des exercices déjà livrés (AG-013) ; retour utilisateur encore attendu. Publication selon le contrôle `tests` du SHA exact, puis déploiement vérifié.
**CI (ne pas défaire)** : `tests` = bilan de `tests-php` + 4 groupes `tests-navigateur`, concurrence comprise ; nom exigé par la protection de `main` ; SHA déjà vert sur sa branche : suite sautée sur `main`. Tout nouveau `tests/*.js` entre dans la matrice. Exception locale à la règle 60 (`CLAUDE.md` §3).
**En ligne** sur https://wooclight.alwaysdata.net (déploiement automatique vert à chaque mise à jour de `main`, vérifications après déploiement comprises).
`config.php` créé (CONFIG OK). Tests verts en CI (e2e, charge, configurer, archivage, protect).

**Concurrence (22–23/11/2026, AG-014).** Acquittements/refus retirent seulement la réponse envoyée ; 403 conserve la plus récente et espace la reprise de trois secondes, même si l’état arrive entre-temps. Poller : anciennes réponses/erreurs ignorées avant rendu, ETag ou relance ; arrêt terminal. `open, close, show, hide, reset, next, prev` exigent l’id affiché ou `welcome` à l’accueil, sous verrou avant mutation. Ancienne page ou écran dépassé → 409 explicite, actualisation sans rejeu. `hide/open` garde la même précondition. Contrats absolus/globaux inchangés. Tests HTTP réels : `tests/concurrence.js` ; pas de test sur données de production.

## Restant, par priorité — tout côté utilisateur

00. **Intrusion chez Alwaysdata (15-16/12/2026, mail reçu le 18/12)** : mesures faites le 18/12/2026 (déclaré par l'utilisateur, déploiement vérifié) : application coupée puis rouverte (workflow vert), `authorized_keys` ne contient plus que la nouvelle clé, secret `ALWAYSDATA_SSH_KEY` renouvelé, fichiers de clé effacés du serveur, `configurer.php --nouveau-secret` lancé (nouveau mot de passe animateur et secret). Mot de passe du compte Alwaysdata : MFA déjà actif. Entrée ajoutée au registre (`docs/registre-traitement.md`). Évaluation CNIL consignée au registre (risque faible, déclaré le 18/12/2026). Reste à l'utilisateur : repondsici.fr (4 échecs « Could not resolve host » du 16/12 au 17/12, lien probable non prouvé) ; tout autre jeton déposé sur le serveur.

0. **Partenaires (26/10/2026)** : relire et valider `docs/registre-traitement.md`
   (durée) et « Confidentialité » d'`index.php` ; coller
   audit Codex rendu le 26/10/2026 sur `d70a931`, 7 points vérifiés et corrigés le
   même jour ; reste à toi : justifier dans le registre la conservation de 12 mois
   (intérêt légitime, mineurs). Charge d'un bilan annuel non mesurée.
1. **Atelier réel fait** : 2 groupes de 25 collégiens le 16/11/2026, « tout est OK » (déclaré par
   l'utilisateur ; élèves : adresse puis code, l'adresse courte pas encore essayée). Restent : un vrai PDF Pix ; `repondsici.fr` (1bis).
2. **Régénérer « temps d'écran » avec Gemini** (nouvelles consignes) : plus de
   mauvaises réponses absurdes ni de trois échelles ?
3. **Appareils de l'atelier** : se connecter une fois à `admin.php` depuis
   chacun (sinon le blocage après échecs se fait par IP).
4. **Routine d'audit trimestriel** (`trig_01J6ZMsLHKbgXAQsRYgQL16q`, invisible
   pour Claude) : coller le bloc de `docs/routine-audit-trimestriel.md` dans ses
   instructions et lui attacher le dépôt. Ancienne routine
   `trig_018SBR4ihGT8Y2ud7sP5kxYm` désactivée le 10/10/2026 (à supprimer).
5. **Relire** les 5 séances de la bibliothèque (brouillons : le 33700 et « .gouv.fr » à
   vérifier) et la fiche `docs/registre-traitement.md` (deux lignes ajoutées le 17/10/2026).
6. **Branches** : 56 sur GitHub le 21/10/2026, dont 47 d'avant le 19/10/2026,
   sans ancêtre commun avec `main` (son historique repart du 19/10). Garder
   au moins `codex/interface-simulation-fidele` comme archive ; suppression par
   l'utilisateur seul (refusée à Claude, HTTP 403).
7. Facultatif : `contact` dans `config.php` (`php ~/www/configurer.php`, réponse
   `N` au mot de passe, SSH par mot de passe à rouvrir puis recouper). Journaux
   Apache et sauvegardes d'Alwaysdata à regarder une fois.

Fait côté hébergement (14/10/2026, déclaré) : HTTPS forcé, SSH par clé seule,
secret `ALWAYSDATA_KNOWN_HOSTS`, ruleset sur `main`. PHP servi **8.4.27** (corrigé
de « PHP2Shell », mesuré le 21/10/2026) ; après un correctif PHP : Web → Sites →
Redémarrer, puis contrôler. `integrite.yml` vert le 22/10 : n'exclut pas une compromission.

## Décisions à trancher

- **Durée de purge** : 30 jours sans action de l'animateur (défaut,
  `purge_days`). C'est à l'utilisateur, responsable de traitement, de la fixer.
- **Mode « non anonyme »** du cahier des charges : non codé. Il supposerait de
  demander un nom ou un pseudo, contraire à « aucune donnée personnelle ».
  Toutes les réponses sont anonymes. À rouvrir seulement sur besoin réel.
- **Classement par points** : le participant répartit entre 1 point et tout
  le budget (pas d'obligation de tout dépenser), pour ne pas bloquer un senior
  qui s'arrête à 8 sur 10. Changer dans `wl_clean_points()` si besoin.

## Limites connues

- `php -S` ignore `.htaccess` : le refus de `lib.php`, `config.php`, `data/`
  n'est testé que sur le vrai serveur, par l'étape « Vérifier la mise en
  ligne » de `ci-deploy.yml` (verte le 14/10/2026).
- Parcours navigateur (`tests/navigateur.js`) lancé seulement si Playwright
  est installé : en CI aussi depuis le 19/10/2026 (mesuré sur `e152e44`, 103 contrôles réussis).
- Toutes les écritures d'une session passent par un verrou de fichier :
  150 arrivées + 150 votes simultanés en 340-450 ms (mesuré en local avec
  8 processus PHP, 09/10/2026). Sur l'hébergement : 2 groupes de 25 sans incident signalé (16/11/2026, déclaré).
- Limite par IP large (900 écritures/min) : une salle sort souvent par la même
  IP ; la vraie limite est par participant (30/min). IP lue dans `REMOTE_ADDR` :
  hypothèse non vérifiée que le proxy Alwaysdata y met l'IP du visiteur (sinon,
  limite par IP commune à tous, sans gravité).

- Plein écran de la projection : sans effet dans le Chrome du PC de
  l'utilisateur, fonctionne dans Edge (mesuré le 15/10/2026 : règle
  `FullscreenAllowed = false` imposée à ce Chrome). Le bouton affiche un
  message. Contournement : projeter avec Edge.

- Décompte « 3 / 5 ont répondu » (16/10/2026) : un téléphone éteint ou parti
  sort du dénominateur après 3 minutes sans signe de vie, pas immédiatement.
  Un téléphone en veille n'envoie plus de signe de vie (hypothèse non vérifiée
  sur le terrain : un téléphone posé écran éteint peut sortir du décompte).

## Points à ne pas défaire

Le comment est dans le code ; ici, le pourquoi et ce qu'il ne faut pas casser.
« (e2e) », « (nav) » : tenu par `tests/e2e.php`, `tests/navigateur.js`.

**Décisions de l'utilisateur**
- Exercices reçus (22/11/2026, constat de Claude dans AG-013) : compter les blocs tâche/méthode complets, afficher les tâches incomplètes séparément ; l’alerte d’écart à la demande reste après leur exclusion. Cas fictif 4 demandés, 3 paires et 1 tâche seule : test rouge puis vert, régression volontaire du calcul rejetée (tests/practical.js).
- Sélection pratique par exercice (22/11/2026, accord utilisateur, AG-013) : tâche et méthode voisines conservées/retirées ensemble, indices et ordre source gardés ; retour facultatif, choix conservé au retrait/remise, conclusion indépendante. Élément sélectionné incomplet/isolé bloqué, jamais inventé ni réordonné (tests/practical.js).
- Recherche par titre (22/11/2026, accord utilisateur) : filtre local dans tous les onglets, archives et ateliers rangés compris ; casse/accents/espaces ignorés, aucun appel ni stockage à la frappe. Partenaires révélés temporairement, repli restauré à l’effacement ; compteurs globaux inchangés et aide explicite (tests/interface.js, mode ciblé WL_SEARCH_ONLY=1).
- Atelier pratique guidé (05/11/2026, AG-012) : N exercices = N tâches `yesno` sans correction, chacune suivie d’une méthode `info` ; retours `text` facultatifs, décochés par défaut ; conclusion hors décompte. Nombre choisi ou durée indicative par niveau (essai, méthode et échanges compris), capacité restante et plafond de 50 éléments respectés ; aucun nombre 8 imposé. Aperçu : demandés/reçus/sélectionnés séparés des méthodes et retours, nombre réel dans le bouton ; quiz notés incompatibles bloqués, réponse trop courte signalée sans complément inventé. Formats stockés inchangés, aucun paramètre de préparation enregistré. Mesuré localement : 24 contrôles ciblés verts, mutations de calcul détectées, parcours réel de création avec 8 tâches et 8 méthodes, rendu à 390/1280 px. Durées en salle et retour utilisateur non vérifiés.
- Import PDF et éditeur (29–30/10/2026, AG-008 à AG-011 ouverts) : OCR local, relecture obligatoire, aucun vote ancien ni correction déduit, PDF jamais envoyé, stocké ou commité. `info` sans vote/score ; illustration JPEG locale facultative, 640 × 480, 30 Ko/image et 200 Ko/atelier. Suppression individuelle, page vide écartée, numéros recalculés après les étapes existantes, conclusion exclue. Tous les textes pédagogiques : gras, titre/sous-titre, listes, sans HTML de saisie ; texte brut canonique, blocs `rich` autorisés (80 blocs/600 segments par champ, 300 Ko/atelier), relecture révoquée après édition. Styles conservés côté participant/projection, exports et archives ; protection `info-v1, rich-v1` contre les anciens écrans. Libellés des graphiques PowerPoint natifs : police standard. Mesuré en local le 30/10 : PDF 38, informations 34, éditeur 36, navigation 117 contrôles verts ; interface PHP 307, galerie 768 cas sans échec ; collage/JSON hostiles refusés ou rendus inertes, rendu à 390 et 1280 px, changement de style sans perte de vote, 30 × 304 sans corps. Coût Alwaysdata et lisibilité en salle non mesurés.
- Partenaires (26/10/2026, AG-007 tranché) : atelier terminé rangé gardé **complet**
  jusqu'à « Clore le cycle », **12 mois** au plus après son **premier** rangement, jamais
  prolongé (`filed` immuable, e2e) ; archive au nom et au cycle du partenaire ; bilan du
  cycle = ateliers gardés + déjà archivés (chiffres) ; « participations cumulées ». Audit
  du 26/10 : clôture du cycle affiché seulement, sous verrou ; atelier déplacé jamais archivé
  par la clôture d'un autre ; données techniques retirées au rangement ; archive : < 3 réponses
  = nombre seul ; échec d'archivage signalé dans Réglages ; recherche JSON bornée (e2e).
- Import : intitulé, explication, étape trop longs raccourcis et signalés, jamais la question
  écartée ; toutes les limites redites dans la consigne de relecture (`LIMITS`, admin.js) ;
  liste JSON trouvée malgré des « [ » avant (liens d'une IA relectrice) (e2e).
- Projet personnel (14/10/2026) : ni charte, ni DPD, ni Archives du CD47.
  L'utilisateur est responsable de traitement ; mentions dans `config.php`,
  fiche `docs/registre-traitement.md` (V1 validée le 16/10/2026 ; la tenir à jour
  à chaque nouvelle donnée, avec les mentions « Confidentialité » d'`index.php`).
- Déploiement automatique à chaque avance de `main`, garde-fou : ruleset (tests).
- Archive anonyme au lieu de suppression (15/10/2026) : jamais jeton, réponse une
  à une, texte de participant, pseudonyme ni IP (e2e). Démos jamais archivées.
- Fin de session : conclusion seule (« À retenir ») sur projection et téléphones ;
  le détail passe par le bilan (touche B).
- Projection en direct : sondage, nuage, échelle, points dès l'ouverture du vote ;
  quiz et textes attendent le clic. Téléphones : résultats après « Afficher » (e2e).
- Toucher ou Envoyer : sondage, échelle, Oui/Non, Vrai/Faux envoient au toucher et
  restent modifiables ; QCM corrigé, réponse figée, QCM multiple : Envoyer (nav). Quiz (bonne
  réponse cochée) : réponse **figée par défaut** (16/11/2026, choix de l'utilisateur : les collégiens
  changeaient d'après le voisin) ; case cochée à la main ou réglage importé gardés (e2e, nav).
- « Suivante » vers une question jamais ouverte ouvre son vote.
- Post-its colorés d'après leur id, jamais par participant (anonymat).
- L'IA qui écrit ne relit pas ; WoocLight n'appelle aucune IA (copier-coller). Instructions spéciales (05/11/2026) : texte facultatif de génération/relecture et défi sur mesure, sans enregistrement avec l'atelier ; contexte séparé à la création ou au changement d'atelier. Trois suggestions insérables, modifiables et combinables ; texte saisi préservé, doublon et limite signalés sans troncature ; suggestion de suivi absente du parcours à un seul défi. Exercice : consigne `info`, autoévaluation `yesno` sans correction, difficulté `text` distincte affichée à tous ; « Que des quiz » garde sa contrainte. Mesuré en local : 24 vérifications ciblées réussies, champ et boutons sans débordement à 390/1280 px, aucune instruction envoyée au serveur ; suite complète verte. Génération par une IA externe et retour utilisateur sur les suggestions non vérifiés.
  ⚠️ Jamais de question d'âge légal ou de loi sans Légifrance.
- Pseudonymes : option par session, effacés à la désactivation ; podium rangs 1-3.

**Hébergement et outillage**
- Adresse courte (16/11/2026, choix de l'utilisateur) : `/K7M3P` → `/?s=K7M3P` (302) par `.htaccess` (`mod_rewrite`, caractères du code seulement, fichier ou dossier réel jamais détourné) ; affichée sur la projection et le QR agrandi, le QR et l'invitation gardent `?s=` (servis partout). `php -S` ne la sert pas : vérifiée par « Vérifier la mise en ligne » (CI) ; testée sur Apache local le 16/11/2026 (racine, sous-dossier, minuscules, `/` final ; `admin`, `index`, `tests` non détournés).
- `repondsici.fr` (16/11/2026, choix de l'utilisateur ; Free d'Alwaysdata : pas de domaine propre) : GitHub Pages, dépôt `repondsici`, renvoie `/CODE` vers `?s=CODE` ; DNS chez Alwaysdata (4 `A` GitHub + `www` CNAME), HTTPS forcé. Affichée sur la projection par **Réglages → Adresse courte** (`prefs.json`, tous les ateliers ; sinon `short_url` de `config.php`) ; QR et invitation restent sur `wooclight.alwaysdata.net` (sans GitHub). Projection constatée par l'utilisateur le 16/11/2026. Registre et « Confidentialité » (passage par GitHub) relus et validés, renouvellement automatique du domaine vérifié (déclarés par l'utilisateur, 16/11/2026 ; échéance 16/11/2027).
- `AGENTS.md` synchronisé le 05/11/2026 avec MD-LIB `9c4f349` : autorisations, tests avant push, publication sur `main` selon le ruleset, et ligne finale « ✅ TÂCHE TERMINÉE » uniquement après achèvement et vérification ; jamais pendant une attente ou un blocage.
- Coupure d'urgence depuis le téléphone : intégrée à `main` (`4e61580`), CI
  verte ; coupure et réouverture déclarées fonctionnelles par l'utilisateur
  le 21/10/2026. Accès : Actions → Coupure d'urgence. Le `.htaccess` original
  reste conservé hors du site dans `~/.wooclight-coupure` pendant la coupure ;
  les déploiements sont alors bloqués. Ne pas effacer cette sauvegarde.
- Alwaysdata, compte `wooclight`, appli dans `~/www/` (variable GitHub
  `WOOCLIGHT_CHEMIN` = `www/`), données dans `~/wooclight-data`. Aucune clé à
  conserver : tout se recrée (README, `configurer.php`).
- Hook `SessionStart` (`.claude/settings.json`) : écrit par l'utilisateur seul,
  la plateforme l'interdit à Claude.

**Anonymat et sécurité**
- Mur, post-it, « Oser demander » : visibles des autres seulement après
  publication par l'animateur (un nom peut s'y glisser) ; auteur jamais servi (e2e).
- `reveal: end` refusé pour réponse libre, mur et post-it (e2e).
- Bilan pour une IA : réponses écrites décochées par défaut, masquées jamais.
- Signaux : animateur seul, jamais sur la projection (vue de la salle).
- Bilan projeté : ne montre que ce que la projection a déjà montré (e2e).
- Pilotage depuis la projection : cookie animateur puis `me` + `control` (CSRF).
- Jamais d'`innerHTML` ni de script ou style en ligne (CSP `default-src 'none'`).
- Jeton participant en HMAC, IP hachée ; clé participant dérivée du code.
- Audit Codex 10/10/2026, écartés : identités multiples (vote sans compte,
  « Fermer les inscriptions ») ; secret de projection (elle montre la salle).

**Coût et robustesse**
- Deux versions : `pversion` (téléphones) ne bouge pas quand un autre vote ; 30 rafraîchissements sans changement = 30 × 304 (e2e « Coût »). Contributions
  et questions publiées réveillent les téléphones : coût accepté (rares).
- Signe de vie toutes les 60 s sans avancer de version (e2e) ; « x / n » compte
  les actifs (< 3 min, ou ayant répondu). ETag projection et animateur : + minute.
- Même réponse renvoyée = reprise réseau, acceptée même sans modification.
- Changer type, choix, échelle ou budget efface les réponses ; un vote ouvert
  reste ouvert (e2e).
- Identifiants de question parfois tout en chiffres : toujours en chaîne comme
  clé PHP. Identifiants de post préfixés `n`.
- `wl_asset()` (`?v=`) : sans lui, un navigateur garde l'ancien JS.
- Rsync sans `--delete` (`config.php` vit sur le serveur).
- Purge horaire à ne pas espacer (« 2 h au plus » de traces d'IP annoncées) ;
  `purge.php` note `last-cron`, affiché dans Réglages (passage vérifié le
  16/10/2026 à 21 h 00 : la tâche planifiée tourne). Seule l'activité de
  l'animateur repousse la purge. Verrous `rl/shard-*.lock` jamais supprimés.
- Session animateur : 2 h sans écriture, 12 h au plus ; blocage par appareil.
- Fermer ou afficher un vote sans réponse : confirmation (nav).
- Session : écran d'accueil d'abord (`current = -1`).
- Menu « Atelier en cours » après « Mes ateliers » (Codex, en ligne le 19/10/2026). Démo créée
  depuis « Créer un atelier » (3ᵉ choix), « Supprimer les démos » dans Mes ateliers : validé
  par l'utilisateur le 19/10/2026 sur téléphone (nav).
- Explication et synthèse : jamais envoyées avant les résultats / jamais aux
  téléphones (e2e). Export `.json` des questions sans aucune réponse (e2e).
- Gommettes : sur les post-its principaux publiés, une colonne possible (e2e).
- Démo (`WL_DEMO_THEMES`) : bonne réponse fixée par thème ; « Supprimer les démos ». Les
  12 participants fictifs répondent aussi aux questions ajoutées (sauf mur et post-it)
  et 10 restent « actifs » (`wl_demo_simulate`, e2e) ; démos anciennes : 12 premiers inscrits.
  Avec « fonctions en essai » cochées, la démo se termine par le défi à étapes (nav).

**Affichage**
- Interface reprise de la simulation (19/10/2026) : référence figée
  `PAPPERBOARD-CHATGPT@7a80fc3a` dans `tests/reference/` (hors déploiement),
  guide `docs/interface-reference.md`, comparée par `tests/interface.js` aux
  4 tailles. Une surcharge d'`interface-php.css` de même spécificité qu'une
  règle adaptative de la référence l'écrase à toutes les tailles : vérifier
  aux quatre tailles avant d'en ajouter une. Tranché par l'utilisateur le
  19/10/2026 (ne pas reproposer) : texte faux de la simulation → équivalent
  vrai, même place ; archive : « Voir le bilan », « Réutiliser les
  questions », « Supprimer » ; fonctions réelles sans équivalent gardées ;
  ni bandeau « Simulation interactive » ni badge « Bac à sable ».
- Animation guidée (21/10/2026) : une action principale par étape, même état
  calculé pour Animer et la projection ; fermer ne publie jamais la
  correction ; mur et post-it publiés après relecture, avant fermeture. Seul
  champ public ajouté : le booléen `live`.
- Charte : évolution de « Papier & Terre » (AG-006, 18/10/2026), palette A
  (ivoire `#F7F0E4`, terracotta `#B74322`, pétrole `#10383C`), titres Georgia ;
  `tests/charte.php` (jetons, contrastes) et `tests/galerie.js` (768 cas).
  Moutarde `#B18400` gardée (AG-007, `#8A6500` refusé) : 3,00:1 sur l'ivoire,
  sans marge ; prune et terracotta proches, jamais la couleur seule. Galerie :
  `docs/galerie-resultats/index.html`, hors ligne. Bandeau de l'animateur
  (21/10/2026, choix de l'utilisateur) : erreur en rouge avec ⚠, confirmation
  en vert avec ✓, information inchangée (`banner(texte, 'erreur' | 'ok')`) ;
  rouge et vert validés par l'utilisateur le 21/10/2026. Badge « Vote ouvert » sur la projection : écarté le 21/10/2026. Connu : l'export PowerPoint provoque une erreur de console CSP
  « inline style » (`pptxgen.bundle.js`), le fichier est produit.
- Choix sélectionné du participant : brun neutre avec « ✓ » ; le vert ne
  désigne que la bonne réponse (quiz corrigé : autres barres en neutre).
  Projection : commandes en haut, canevas ajusté depuis sa taille naturelle,
  QR agrandi conservé.
- Projection dans un nouvel onglet ; aperçu participant dans une fenêtre
  séparée, synchronisée par le serveur, CSP inchangée. Info-bulles
  (`tooltips.js`, `aides.css`) au survol et au focus.
- Charte « Papier & Terre » (`INTEGRATION.md`) : bonne réponse en vert avec coche,
  jamais la couleur seule ; contraste AA, y compris cartes en thème sombre.
- `fitResults` : tout tient sans défilement (1280x720). Sous 760 px, pas de
  marge pour le QR (nuage à 251 px sur 449 sinon).
- Glissement des lignes (`playFlip`) : mur et gommettes seulement. Sur le nuage,
  il divisait la police par 2 à chaque mise à jour (16/10/2026, non testé : le
  nuage à 2 mots du test ne reproduit pas). Flottement du nuage : vertical
  seulement, phase d'après l'horloge, `will-change` (fluide, validé 16/10/2026).
- Animations : barres mises à jour sur place ; seul un élément nouveau porte `is-new`.
- Mur : « j'aime » seulement publié et vote ouvert ; le bouton central publie
  donc avant de fermer.
- PowerPoint : barres dessinées en formes, anneau et jauge en graphiques natifs.
- Projection sur écran étroit : rien ne dépasse la largeur (gommettes : grille à 3
  colonnes fixes = 509 px sur 390, corrigé le 16/10/2026 ; nav, 390 px).
- Validé par l'utilisateur le 02/11/2026 : « Rouvrir les réponses » visible sur la projection, hors
  d'« Autres actions » (nav) ; info-bulle sans `pointer-events` (elle bloquait l'appui voisin au
  toucher) ; lignes de Mes ateliers : « Ouvrir » + menu « Actions ▾ » (interface.js).
- Projection pilotée (20/10/2026, demande de l'utilisateur) : les mêmes commandes que l'onglet Animer,
  libellés courts — Précédente | Lancer / Ouvrir / Fermer / Rouvrir le vote | Afficher / Masquer (Publier) |
  Suivante (« Récap et conclusion » à la dernière question). Espace garde l'étape logique. Au téléphone,
  glisser ← → (≥ 60 px, horizontal) remplace Précédente / Suivante (nav).
- Défi à étapes (`steps`, 16/10/2026, en essai) : titres d'étapes communs ; variantes
  facultatives par appareil (2 à 4 : Windows, Mac, iPhone, Android…), même nombre
  d'étapes ; l'appareil choisi reste dans le navigateur, jamais envoyé ; décocher
  retire la réponse (tout décoché = plus compté). Visible seulement avec Réglages >
  « fonctions en essai » (réglage serveur `prefs.json`, commun à tous les appareils de
  l'animateur, écrit sous verrou : une écriture qui échoue renvoie une erreur, e2e) ; le serveur accepte le type dans tous
  les cas. Menus des défis prêts à l'emploi : à vérifier sur appareils (e2e, nav).
- Audit Codex du 17/10/2026 (lu sur `8f0eda2`) : corrections tenues par e2e, `tests/archivage.php`,
  `tests/configurer.php` (détail : `git log -p CHANTIERS.md`).
  Réordonner les choix d'une question (mêmes choix, autre ordre) efface ses réponses, décidé
  le 17/10/2026 (`wl_options_reordered`, e2e), sauf les colonnes d'un post-it (les notes suivent leur colonne, par son nom) ;
  reformuler un choix garde les réponses.
  Suites décidées le 17/10/2026 : rappel « aucun nom » à l'archivage (la conclusion et la synthèse sont
  gardées sans limite, pas de durée) ; adresses du type `127.1` refusées (`wl_clean_link`, e2e) ;
  PowerPoint : « … et N autres » au-delà de 8 idées / 30 réponses ; tests de durée et de limite
  de votes tolérants au passage de la seconde ou de la minute. Écartés : quota IP sur `ping` (wifi
  partagés) ; déploiement strict (`ALWAYSDATA_KNOWN_HOSTS`, redirection HTTPS) : laissé tel quel
  par l'utilisateur, risque faible (interception de la première connexion).
- AGORA (`AGORA.md`, `CLAUDE.md` §6, 17/10/2026) : AG-001 à AG-005 tranchés le 17/10/2026 par
  l'utilisateur : le format `steps`/`variants`, `prefs.json`, l'aide « Bloqué » éphémère, le seuil de 3 de l'avant/après et le stockage serveur des thèmes sont gardés tels quels (ne pas les
  défaire sans nouveau bloc). Chaque « décision à trancher » est candidate à un bloc.
- Avant / après (17/10/2026) : calculé sur les personnes qui ont répondu aux deux questions
  si elles sont au moins 3 (`WL_COMPARE_MIN`), sinon sur tous les répondants, avec « mêmes N
  personnes » ou « personnes différentes » dans le texte (e2e). Jamais une réponse isolée.
- Aide « Bloqué » par étape (17/10/2026) : un signal « Besoin d'aide » qui porte l'étape
  (`wl_signal`, 2 minutes, un signal par personne), compté par étape sans identité
  (`wl_signal_steps`, `helpSteps`) ; rien de durable (e2e, nav à 390 px). Pas simulé dans la démo :
  se rejoindre soi-même dans une autre fenêtre.
- Fiche mémo à emporter (17/10/2026) : `api.php?action=export&format=memo`, bouton dans l'onglet
  Bilan de la session ; réservée à l'animateur, aucune page publique. Ne contient que ce que
  l'animateur a écrit (conclusion, explications, bonnes réponses, exercices et étapes), jamais une
  réponse ni un chiffre (e2e). Aucun lien « ressources vérifiées » : seulement ceux de l'animateur.
- Bibliothèque de séances (17/10/2026) : `assets/seances.js`, 5 **brouillons à relire** (arnaques,
  démarches initiation, démarches niveau intermédiaire du même jour, pièces jointes, réglages), créés par l'import validé côté serveur ; rien n'est validé
  sur le terrain, aucun site inscrit, aucun menu d'appareil précis. Le test de navigateur
  importe chaque séance. Le 33700 (signalement SMS) et « .gouv.fr » sont à vérifier par
  l'utilisateur.
  Thèmes ajoutés par l'animateur (`seances.json`, 30 au plus, sous verrou, validés par l'import à
  l'enregistrement ; AG-005 tranché le 17/10/2026) : « Copier la consigne de relecture » (même méthode que la
  relecture des questions générées, avec la version corrigée en dernier), puis la réponse collée
  dans « Ajouter un thème » ; ou « Enregistrer comme thème » dans le bilan d'une session. Contenu
  pédagogique seulement, jamais purgé (e2e, nav).
- Lien d'exercice (`link`, 17/10/2026) : https seulement, avec un domaine (jamais une IP
  ni un identifiant dans l'adresse) : `wl_clean_link` (e2e). Le participant voit le site
  avant de partir (nouvel onglet, `noopener`) ; la projection montre un QR dessiné dans le
  navigateur (aucun service externe) ; un lien venu d'un texte collé est signalé « à vérifier ».
  Jamais demandé à l'IA (elle inventerait des adresses). Fiche et mentions à jour.
- Avant / après (`compare`, 16/10/2026) : quiz (bonne réponse) ou échelle posés deux
  fois, même type et mêmes choix, « avant » placé avant (`wl_compare_shape`, e2e).
  **Agrégats seulement** (% de bonnes réponses, moyenne) : jamais relier un
  participant d'un passage à l'autre (anonymat). Visible avec les résultats sur la
  projection, dans le bilan, le PowerPoint et le CSV ; pas sur le téléphone.
- Onglets : les tests cliquent l'onglet avant d'agir (panneau masqué).
- Taille du texte du téléphone (A− / A+, `html[data-size]`, stockage local, effacée
  par « Quitter » : promesse « ne garde plus rien ») ; tout est en `rem` (nav).
- Clôture prête à l'emploi : ajoutée par l'import (validé côté serveur), à la fin (nav).

## Pistes d'amélioration

Règle 22 : ne pas reproposer une piste écartée sans fait nouveau. Les deux pistes acceptées le 22/11/2026 sont réalisées ; leurs règles remontent dans « Points à ne pas défaire ». Aucune autre piste ajoutée.

*Déjà livré, invariants* : adresses courtes et `repondsici.fr` (voir Hébergement) ; « Code inconnu » garde et cite le code (nav) ; Préparer → « Figer les réponses de tous les quiz » garde les sondages inchangés et se masque quand aucun quiz n’est modifiable (utilisateur, 16/11/2026 ; e2e, nav). Pour diffuser le lien par ENT/Pronote ou raccourci PC : aucune fonction à développer.
*Surveillance repondsici.fr* : dernier comptage consigné le **18/11/2026 à 16:31**, 2 passages automatiques verts ; créneaux GitHub retardés ou sautés, deux par jour (`repondsici` `23c1f98`). Pas de nouveau comptage le 22/11. 29/11/2026 (`300c0ea`) : essai d'alerte à la demande (« essai » = alerte) et commit d'activité automatique après 45 jours sans commit (évite la suspension de GitHub à 60 jours) ; essais du 29/11 : « alerte » (passage 26) en échec comme voulu, **mail d'alerte reçu par l'utilisateur** (29/11/2026) : la surveillance prévient bien ; « entretien » (passage 27) a bien fait le commit d'activité (`14f9155`, par github-actions[bot]). 27 passages au total le 29/11. `MD-LIB/outils/attendre-deploiement.sh` vérifie ici « Tests et déploiement / deploy / Vérifier la mise en ligne », déclaré dans `MD-LIB/outils/deploiements-attendus.txt` (29/11/2026, MD-LIB `4c9ff46`). Pour attendre la CI d'une branche : `attendre-deploiement.sh . <sha> .github/workflows/ci-deploy.yml tests 'Bilan des tests'`.
*29/11/2026, pistes retenues par l'utilisateur* : 1 essai réel du mail d'alerte, 2 surveillance qui ne s'éteint pas, 3 ménage des « à essayer » (onglets, « Faire relire par une autre IA », Partenaires et clôture : validés par l'utilisateur le 29/11/2026). Les anciens constats de zéro passage sont remplacés par ce comptage.
*Proposée, en attente depuis le 02/11/2026* : défis prêts par thème récurrent (Mon espace santé, Ameli…), menus à valider sur les vrais sites. « ✨ Défi sur mesure » existe déjà, fonctions en essai.
*Écartées* : 16/11/2026 — « Groupe suivant » : Dupliquer suffit ; passer/désactiver une question : Terminer suffit, une question sans réponse ne fausse pas les autres chiffres. 15/11/2026 — dossiers dans les archives : Partenaires suffit ; Terminés et Archivés réunis. 02/11/2026 — filtrer les défis prêts par thème : inutile avec deux défis.
17/10/2026 — notes privées par question : l’utilisateur anime seul, risque de fuite dans projection/archive/export ; ne pas reproposer sans fait nouveau. 15/10/2026 — génération par API : l’utilisateur y renonce, le copier-coller suffit.

## Retest du 20/12/2026 — reprise ciblée
Version testée : 9b8b8c8c7de7c949cb2df7631aed555fbbc4bccc
Données : fictives
Verdict : partiel
Preuves : diff depuis 5b342c8 : seul configurer.php modifie le fonctionnement (--nouveau-secret) ; import, export, API, stockage, sauvegarde et déploiement inchangés. Test isolé PHP 8.4.27 : 13 contrôles réussis, configuration, chemin et octets du stockage fictif conservés lors des relances ordinaire et avec rotation ; atelier, archive, trois votes et préférences relus par les fonctions applicatives ; droits 600 fictifs vérifiés. CI existante du SHA : https://github.com/maswaddpt47-cmyk/PAPPERBOARD/actions/runs/50324153604 réussie, dont 16 contrôles de configuration, sans relance ; restauration complète non rejouée, chaîne inchangée.
Limites : accès de secours actuel et copie hébergeur cohérente incluant stockage et configuration non confirmés ; droits, HTTPS et purge de production non retestés (déploiement/HTTPS vérifiés par la CI du 18/12, pas preuve actuelle). Le paquet FTP exclut données et config.php ; aucune sauvegarde réelle ni aucun fichier d’usager lu, aucune intervention sur les données de production.
