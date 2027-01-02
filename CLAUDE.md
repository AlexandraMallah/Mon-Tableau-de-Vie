# CLAUDE.md — Mon Tableau de Vie

Fichier de contexte complet pour reprendre le projet sans aucune explication supplémentaire.

---

## 🚨 RÈGLE ABSOLUE — CONSOLE D'ABORD, CODE ENSUITE

**Quand quelque chose ne fonctionne pas, demander la console DevTools AVANT de toucher au code.**

- ❌ Ne jamais "fixer à l'aveugle" avec plusieurs commits successifs sans diagnostic
- ❌ Ne jamais supposer la cause d'un bug sans preuve
- ✅ Dès le premier "ça ne marche pas" → demander : **"Ouvre DevTools (⌥+⌘+I) → Console → copie le premier message rouge"**
- ✅ Le message d'erreur donne la cause exacte en 30 secondes
- ✅ Une fois la cause identifiée → UN seul fix ciblé

**Exemple de ce qu'il ne faut PAS faire :** déployer 10 commits de fixes différents pour un bug qui était un `RangeError: Maximum call stack size exceeded` visible immédiatement dans la console.

Cette règle existe parce que fixer à l'aveugle a causé des heures de perte de temps à l'utilisatrice.

---

## 📝 RÈGLE ABSOLUE — METTRE À JOUR CE FICHIER APRÈS CHAQUE MODIF

**Chaque modification de l'appli (nouvelle fonction, correction, changement de comportement) se termine par une mise à jour de `CLAUDE.md`, dans le MÊME commit que le code.** Alexandra travaille depuis plusieurs ordinateurs et plusieurs sessions Claude : ce fichier est la seule mémoire commune. Sans lui, la prochaine session recasse ce qui vient d'être réparé.

- ✅ Nouvelle fonctionnalité → la décrire dans « Fonctionnalités importantes » (nom des fonctions clés, où elle vit, ce qu'elle ne doit pas casser)
- ✅ Bug corrigé → une ligne dans « Problèmes résolus — ne pas recasser » : symptôme | cause + solution
- ✅ Règle qui s'impose pour la suite (couleurs, dates, tailles, pièges…) → la noter dans la bonne section
- ✅ Décision d'Alexandra (« on veut que… ») → la noter avec la date
- ✅ Information devenue fausse → la corriger ou la supprimer (ne jamais laisser deux versions contradictoires)
- ❌ Pas de journal de bord ni de liste de commits : seulement ce qu'une future session doit savoir pour bien travailler
- ❌ Ne pas gonfler le fichier : une ligne vaut mieux qu'un paragraphe

---

## ⚠️ RÈGLE ABSOLUE — MOBILE FIRST

**Toute nouvelle fonctionnalité doit être adaptée à l'interface téléphone (Samsung, iOS).**

- ❌ Pas de scroll horizontal sur mobile
- ❌ Pas de grilles fixes qui débordent (ex: `grid-template-columns: 260px 1fr` sans breakpoint)
- ✅ Utiliser `flex-wrap: wrap`, `minmax()`, `@media (max-width: 640px)`
- ✅ Tester mentalement : "Est-ce que ça tient sur 390px de large ?"
- ✅ Les modales : `max-width: 95vw`, scroll interne si contenu long
- ✅ Les grilles 2 colonnes : passer en 1 colonne sous 640px

Si tu ajoutes un nouveau panneau avec layout côte-à-côte → **obligatoirement** prévoir la version mobile empilée.

---

## Qui est Alexandra

Alexandra Mallah, postdoctorante en géographie (UPHF), française. Ce dashboard est son outil de vie quotidien personnel. Elle n'est pas développeuse — elle ne connaît pas Git, ne lit pas le code, et communique en français. Toutes les réponses doivent être **en français**, concises, et sans jargon technique inutile.

---

## Le projet

**Un dashboard de vie personnel** — fichier HTML unique, auto-hébergé sur GitHub Pages.

- **URL live** : https://alexandramallah.github.io/Mon-Tableau-de-Vie/
- **Repo GitHub** : https://github.com/AlexandraMllh/Mon-Tableau-de-Vie
- **Fichier de travail** : `/Users/alexandramallah/Documents/Mon-Tableau-de-Vie/index.html`
- **Version actuelle** : voir le `<title>` — incrémentée automatiquement à chaque commit (hook pre-commit)
- **Taille** : ~12000 lignes

---

## Stack technique

- **HTML/CSS/JS pur** — zéro framework, zéro build tool, zéro dépendance locale
- **Chart.js 4.4.1** (CDN) — graphiques
- **Firebase 10.7.1** (CDN) — authentification Google + sync Firestore cross-device
- **Persistence locale** : `localStorage` clé `tableauDeVie_v3`
- **Sync cloud** : Firebase Firestore, résolution de conflits par `lastModified` timestamp
- **Google Calendar** : import ICS via proxies CORS (`allorigins.win`, `corsproxy.io`, `thingproxy.freeboard.io`)

### Firebase config (déjà dans le fichier)
```
apiKey: "AIzaSyDPnPO3IQd3puR4qkx0nWFHLHSDAPuAGcM"
authDomain: "mon-tableau-de-vie.firebaseapp.com"
projectId: "mon-tableau-de-vie"
```

---

## Workflow Git — IMPORTANT

Le repo est configuré et les credentials GitHub sont dans le trousseau macOS. Après chaque modification :

```bash
cd /Users/alexandramallah/Documents/Mon-Tableau-de-Vie
git add index.html CLAUDE.md
git commit -m "description du changement"
git push origin main
```

(Toujours `CLAUDE.md` avec `index.html` : voir la règle « mettre à jour ce fichier après chaque modif » en haut.)

GitHub Pages se met à jour en ~2 minutes. **Ne jamais dire à Alexandra d'uploader manuellement** — tout se fait via git push désormais.

**Incrémenter le numéro de version dans `<title>` à chaque push** (v32 → v33 → v34…) pour vérifier que la bonne version est chargée.

---

## Architecture du fichier

Le fichier `index.html` est organisé en 4 blocs :
1. `<head>` — meta, CDN scripts, tout le CSS (~1000 lignes)
2. `<body>` — HTML de toutes les vues (~800 lignes)
3. Modals — fenêtres modales (~400 lignes)
4. `<script>` — tout le JS (~5000 lignes)

---

## Vues (onglets de navigation)

| data-view | Nom affiché | Contenu |
|-----------|-------------|---------|
| `today` | Aujourd'hui | Rings résumé, habitudes, bien-être, skincare |
| `work` | Travail | Tâches, temps, postdoc, candidatures, valorisation, enseignement |
| `activities` | Activités | Log des activités physiques/loisirs |
| `health` | Santé | Métriques corporelles, chart sommeil/énergie/humeur |
| `money` | Argent | Transactions, abonnements, comptes |
| `domestic` | Domestique | Courses, tâches ménagères, plantes |
| `calendar` | Calendrier | Vue mensuelle + événements ICS |
| `pillars` | Piliers | Objectifs de vie par domaine |
| `journal` | Journal | Notes quotidiennes avec analyse émotionnelle |

### Sous-vues Travail (`data-sub`)
`tasks` · `time` · `postdoc` · `candidatures` · `valorisation` · `teaching`

### Sous-vues Domestique
`todo` · `domtasks` · `meals` · `groceries` · `plants`
(L'onglet `chores` a été supprimé)

---

## Patterns JS clés

### État global
```javascript
let state = loadState(); // chargé au démarrage
function saveState() { /* localStorage + Firebase debounce 2500ms */ }
```

### Navigation par jour (onglet Aujourd'hui)
```javascript
let _selectedDayKey = null; // null = aujourd'hui
function getSelectedDayKey() { return _selectedDayKey || todayKey(); }
function getToday() { /* retourne state.history[getSelectedDayKey()] */ }
// NE PAS utiliser todayKey() directement pour lire les données du jour
// Toujours passer par getToday() et getSelectedDayKey()
```

### Clé de date
```javascript
function todayKey(d = new Date()) { /* heure LOCALE (getFullYear/getMonth/getDate) */ } // "2026-05-28"
// ⚠️ Ne jamais faire d.toISOString().slice(0,10) pour une date du jour : c'est l'heure UTC → la veille entre 0 h et 2 h en France
```

### Structure `state.history[dateKey]`
```javascript
{
  habits: {},      // { habitId: value }
  activities: {},  // { activityId: true/false }
  mood: null,      // 1-5
  sleep: null,     // heures (0-24, step 0.5)
  energy: null,    // 1-5
  weight: null,    // kg
  water: 0,        // verres (rétrocompat, utiliser habits["h-eau"])
  journal: "",
  bedtime: null,   // "23:30"
  wakeTime: null,  // "07:15"
}
```

### Rendu de la vue Aujourd'hui
```javascript
function renderTodayView() {
  renderTodayNav(); renderRings(); renderHabits();
  renderWellbeing(); renderSkincare(); renderJournal();
}
```

### Habitudes numériques vs booléennes
- `type: "numeric"` → input nombre, `isHabitDone` vérifie `value >= target`
- `type: "boolean"` → checkbox toggle
- L'eau (`h-eau`) : target=4 verres, step=1 (pas 100 !)
- Les pas (`h-pas`) : target=9000, step=100

---

## CSS — Conventions

### Variables couleurs principales
```css
--bg-1: #fdf6f0  /* fond chaud */
--bg-2: #f3ecff  /* fond lavande */
--card: #ffffff
--ink: #4a4458   /* texte principal */
--ink-soft: #8a8499
--lavender: #c9b6f0
--mint: #aee0c8
--line: #efeaf5  /* bordures */
--shadow: 0 6px 20px rgba(120,100,160,0.08)
```

### Composants récurrents
- `.card` — carte blanche avec shadow et border-radius
- `.modal-bg` + `.modal` — overlay modal
- `.work-header` — flex row titre + actions
- `.task-row` — ligne de tâche avec priorité
- `.ring-card` — carte avec anneau SVG
- `.habit` / `.habit-numeric` — ligne d'habitude
- `.btn-icon` — bouton pill dans le header

### Couleurs à utiliser (depuis v1350)
- Texte sur un bouton lavande / lilas : `color: var(--on-accent)` (jamais `white` : 1,8:1, illisible)
- Encre d'accent (montants épargne, liens) : `var(--accent-ink)` (jamais `#6b4d99` en dur)
- Arrondis : `var(--radius-card)` (cartes) / `var(--radius-card-lg)` (anneaux, fenêtres) — Sérieux = 8px
- Ne pas remettre `maximum-scale` / `user-scalable=no` dans le viewport (zoom à deux doigts)
- Un bouton qui a juste le style `.sub-tab` sans `data-sub` est ignoré par `setupTabs`
- Haut de page téléphone (≤ 640 px, v1351) : titre + bouton `#hdrMenuBtn` « ☰ Menu » ; `.header-actions` (`#headerActions`) n'apparaît que si `body.hdr-menu-open` (`toggleHeaderMenu()`), Aide / Assistant IA y sont (`.hdr-mobile-only`), `#mobileHelpBtn` masqué. Le point `#hdrMenuDot` reflète l'état de synchro. Tout nouveau bouton d'outil va dans `.header-actions`.

### Design system
Style pastel féminin, doux. Arrondis généreux (12-16px). Pas de couleurs criardes. Palette : lavande, mint, peach, rose, sky, butter.

---

## Fonctionnalités importantes à connaître

### Tâches (section Travail → Tâches)
- Triées par urgence puis deadline
- **Recherche par nom** (29/12/2026, demande d'Alexandra pour retrouver une tâche déjà validée) : champ `#taskSearch` au-dessus de la liste, lu par `renderTasks` ; porte sur toutes les tâches, faites comprises, tous les mots doivent être dans le nom, sans accents ni majuscules (`_normName`). Il prime sur les filtres date / bilan, qui le vident quand on les utilise.
- Priorités : `urgent` 🚨 / `high` 🔴 / `medium` 🟠 / `low` ⚪
- **Jalons** : `t.milestones = [{ name, done }]` — auto-calcule le % d'avancement
- **Progression manuelle** : `t.progress` (0-100) si pas de jalons
- `taskProgress(t)` → retourne le % effectif
- **Barre de couleur** : rouge (0%) → orange → jaune → vert (100%) via `hsl(pct*1.2, 72%, 52%)`
- **Mini calendrier deadlines** à droite de la liste (30 jours, points colorés par priorité)
- Filtre par deadline en cliquant sur un jour du calendrier
- **⏳ En attente** (25/11/2026, demande d'Alexandra : tâche à faire mais bloquée par le retour de quelqu'un) : `t.waiting` + `t.waitingFor` (texte facultatif), bouton ⏳ sur la ligne (`toggleTaskWaiting`) ou case dans la fenêtre « Modifier la tâche ». Test unique `_isWaiting(t)` (jamais pour une tâche faite), étiquette `_waitingBadge(t)`, classe `.waiting` (grisé + pointillés) dans toutes les listes de tâches Travail ; triées après les tâches faisables (liste principale et « À placer »), barres hachurées sur le planning, compteur « à faire · en attente ». La deadline reste visible.
- **🗓️ Planning de mes tâches = une frise** (29/12/2026, Alexandra trouvait la grille mensuelle « vraiment moche » ; ne pas y revenir) : carte pleine largeur au-dessus de « Toutes mes tâches » (`renderTaskPlanner`, `plannerNav`, `_plannerStart`). **Une ligne par tâche**, 9 semaines à partir de la semaine en cours (◀ ▶ = 4 semaines). Période de travail `t.workStart` / `t.workEnd` (`"AAAA-MM-JJ"`, `""` = non planifiée, saisie « Du / Au » dans « Modifier la tâche ») = barre ; deadline ou événement = losange daté (couleur = priorité) ; partie de la barre après l'échéance en rouge ; « en attente » = barre en pointillés ; lignes triées par échéance ; échéance dépassée écrite en rouge ; tâches sans date à venir listées dessous. Toucher une ligne ouvre la fiche. **Jours ouvrés seulement** (date de week-end posée sur le vendredi) ; fériés (`_isHoliday`) et congés déclarés (`_isDayConge`) en fond gris. Tâches faites = absentes. Le calendrier général reçoit une entrée par jour de période (`getAllCalEvents`, type `task-work`, 🛠️). Pas de glisser-déposer (dates dans la fiche).

### Piliers : Loisirs & Social (23/11/2026, demandes d'Alexandra)
- Les indicateurs « agenda » (`cal-keywords-count`) comptent les événements dont le TITRE contient un mot-clé, sur les 7 derniers jours (futurs exclus) : source unique `_calKwEvents(keywords)`, utilisée par le score ET par le détail (avant, le détail listait aussi les événements futurs). Les mots-clés sont joints par `|` dans une RegExp : on peut y mettre des motifs (`"\\bbar\\b"` = le mot « bar » entier, pas « barbecue »).
- **Social** (choix d'Alexandra) : « west coast », « danse », « bar » (mot entier), « resto/restau », « cinéma », « expo… avec/avec… expo » (une expo ne compte que si elle est faite avec quelqu'un) + les mots d'avant (déjeuner, dîner, apéro…). **Prénoms d'amis (précision d'Alexandra, 23/11/2026)** : un prénom d'ami dans le titre COMPTE (`state.friendNames = [{id,name}]`, liste de départ tirée de son agenda dans `migrate`, éditable dans le détail de « Moments avec des amis » : `_friendNamesEditorHtml`, `addFriendName`, `removeFriendName`) — SAUF si le titre contient un mot de travail (`_WORK_TITLE_RE` : visio, réunion, rdv, cours, séminaire, point, labo…) : « Visio Lorraine » = ambigu → pas compté. Comparaison sans accents ni majuscules (`_normName`), mot entier. Métrique marquée `useFriends: true`. « ami(e)(s) » = mot entier (avant, « Samir » ou « Damien » comptaient).
- **Activités plaisir** lit aussi l'agenda (`calKeywords` + `_pleasureSessions`) : au plus une séance par jour (activité cochée ET événement le même jour = 1).
- **Synchro agenda → piliers** : `syncGoogleCal` redessine les piliers après chaque synchro ; ouvrir l'onglet Piliers relance une synchro silencieuse si la dernière a plus de 2 min (`_syncCalForPillars`). Limite : l'agenda Google passe par un lien iCal + proxies, pas d'API temps réel.

### Analyse émotionnelle du journal
- `analyzeJournal(text)` → détecte 8 émotions (Joie, Gratitude, Motivation, Sérénité, Stress, Fatigue, Tristesse, Irritation)
- `JOURNAL_EMOTIONS` — dictionnaire de mots-clés français
- Badges affichés en temps réel sous la textarea journal
- Badges sur les entrées passées
- Reflet dans "Aujourd'hui" → "Comment je me sens" si journal a du contenu

### Google Calendar
- Import ICS via 3 proxies CORS en cascade
- `parseICS()` retourne `{ events, name, color }` — **pas un array** !
- Toujours utiliser `parsed.events.map(...)` et `parsed.events.length`
- Couleurs individuelles des événements : `ev.color || src?.color || "#aee0c8"`
- `GCAL_COLORS` — map nom couleur → hex (tomato, flamingo, peacock, etc.)

### Firebase sync (fusion à 3 voies depuis v1346)
- `onAuthStateChanged` gère tout — ne jamais montrer le bouton sign-in avant que ça fire
- 4 documents : `state` (cœur + `calManualEvents`), `work`, `transactions`, `domestique`
- **Base** = dernière version du cloud connue de l'appareil (`_cloudBase`, copie compressée dans `localStorage["tableauDeVie_v3_cloudBase"]`). `_merge3(base, local, cloud)` : ce qui n'a changé que d'un côté est pris de ce côté (suppressions comprises), listes fusionnées par `id`, listes de noms tous différents (`recipeCategories`, catégories…) fusionnées nom par nom (`_merge3Names`), objets clé par clé, conflit réel → l'appareil local gagne
- `_fbLoad()` fusionne ; `_fbSaveNow()` relit l'horodatage du doc `state` avant d'écrire et fusionne d'abord si un autre appareil a écrit ; `_applyRemoteSnaps()` fusionne (et se reprogramme pendant une saisie au lieu d'ignorer)
- Aucune écriture tant que `_fbLoaded` est faux (1er chargement pas fini) ; arrière-plan = envoi seulement si une sauvegarde est en attente (`_fbSaveTimer`)
- Événements de calendrier **manuels** (`sourceId:"manual"`) synchronisés ; les importés (ICS/Google) restent locaux
- Import d'une sauvegarde → drapeau `tableauDeVie_v3_importPending` → au chargement suivant, envoi forcé (le fichier remplace le cloud)
- Bouton « ⬆️ Envoyer » = `_fbSaveNow({ force: true })` (remplace le cloud sans fusion)
- ⚠️ Ne jamais revenir à « le plus récent / le plus gros gagne » : c'est ce qui faisait revenir les suppressions et écrasait les saisies d'un autre appareil
- Debounce 800ms sur saveState avant d'écrire dans Firebase
- **Envoi raté ou interrompu = retenté tout seul** (10/11/2026) : `_fbDirty` (vrai dès `_fbQueueSave`, remis à faux seulement quand un envoi complet réussit sans nouvelle modif, via `_fbDirtySeq`) ; échec → nouvel essai après 5 s, 10 s, 20 s… jusqu'à 2 min (`_fbRetryTimer`/`_fbRetryDelay`, toast au 1er échec seulement) ; `_fbFlushPending` (appli en arrière-plan) et le retour au premier plan renvoient si `_fbDirty`. Avant : un envoi coupé (téléphone mis en veille juste après une saisie, réseau instable) n'était jamais retenté → la valeur restait sur le téléphone sans monter au cloud. Ces variables sont déclarées dans le bloc `let` du début (TDZ : `saveState` peut tourner avant la suite du script).

### Jours fériés et temps de travail (13/11/2026)
- Source unique pour le temps de travail : `_isHoliday(dk)` = fériés français auto (`_joursFeriesFR`, dont le 11 novembre) + jours ajoutés à la main (`state.customHolidays`, carte « Jours fériés » de la vue Temps). Utilisée par la moyenne h/j de « Cette semaine » (`renderTimeStatsWeek`) ET par l'objectif hebdo des Piliers (`countHolidaysInWeek` → `worktime-sum`, −8 h par férié en jour ouvré). Avant, les Piliers ignoraient les jours ajoutés à la main (`getFrenchHolidays`). Ne pas y réintroduire une 2e liste.
- Le module Congés (`_congesHolidays`, `state.admin.congesConfig.customHolidays` avec drapeau `deleted`) garde sa propre liste pour l'affichage du calendrier de congés : elle n'alimente PAS le temps de travail.

### Navigation jours précédents
- Flèches ◀ ▶ dans l'onglet Aujourd'hui
- `navDay(delta)` — change `_selectedDayKey`
- Impossible d'aller dans le futur

### Navigation semaine dans Activités
- `let _actWeekOffset = 0` — 0 = semaine courante, -1 = semaine précédente, etc.
- `navActWeek(delta)` — change `_actWeekOffset`, appelle `renderActivities()`
- `currentWeekDates(offset)` — retourne les 7 jours (lun→dim) de la semaine ciblée
- Boutons ◀ ▶ + label de la semaine au-dessus de la liste d'activités
- Le bouton ▶ est `disabled` quand on est sur la semaine courante

### Navigation mois dans la carte Pas (Santé)
- `let _stepsMonthOffset = 0` — 0 = mois courant, -1 = mois précédent, etc.
- `navStepsMonth(delta)` — change `_stepsMonthOffset`, met à jour label + chart + stats
- `_stepsMonthDates()` — retourne tous les jours du mois ciblé
- `_renderStepsMonthLabel()` — met à jour `#stepsMonthLabel`
- `renderStepsStats()` — utilise `_stepsMonthDates()` pour les stats (moyenne, meilleur jour, etc.)
- Boutons ◀ stepsMonthLabel ▶ affichés au-dessus du graphique Pas dans Santé
- **Indépendant** de `_healthMonthOffset` (navigation calories)

### Détail kcal dépensées (Aujourd'hui)
- Sous la carte habitude `h-cal-dep`, 3 petites pastilles : 🛋️ Repos / 🚶 Pas / 🏃 Sport
- `_getKcalBreakdown(steps)` calcule les 3 valeurs :
  - `bmr` : Mifflin-St Jeor (cherche le poids dans l'historique si pas dispo aujourd'hui)
  - `stepKcal` : foulée (taille × 0.00415) × distance × 1.036 kcal/kg/km
  - `sportKcal` : MET × poids × heures (via `_calcSportKcal`)
- S'affiche seulement si hauteur ET poids sont connus ; `null` sinon

### 🍷 Mes verres (01/01/2027, demande d'Alexandra : noter ce qu'elle boit et la dose d'alcool)
- Bloc `#drinksSection` dans la carte « Mes habitudes » d'Aujourd'hui (`renderDrinks`, jour affiché) : la case « Sans alcool » (`#soberHabit`) puis les verres. **Le bloc n'existe que si une habitude « Sans alcool » est là** (`_syncSober`), pour tout utilisateur : bouton en mode édition (`_toggleSober`) ou « + Habitude ». Retirée, elle est gardée dans `state.soberHabit` pour retrouver le même identifiant (jours cochés). Un toucher sur une boisson = un verre ; `day.drinks = [{id, name, emoji, cl, deg}]` (chaque verre garde sa taille et son degré). Boissons de base `_DRINKS`, boissons perso `state.customDrinks` (« ＋ Autre »).
- Grammes d'alcool pur = cl × degré × 0,08 ; **1 verre standard = 10 g**. Affiche le jour et les 7 derniers jours, avec le repère Santé publique France (2/jour, 10/semaine).
- Noter un verre **décoche « Sans alcool »** ce jour-là (habitude oui/non dont le nom contient « sans alcool »).
- **Santé → Mes habitudes, « Sans alcool »** (`_alcoholHtml`, remplace les colonnes de jours pour cette habitude) : jours d'affilée, une médaille par semaine entière (`_weekMedalSvg` : bronze, argent, or, violette), record, puis **verres standard par semaine** avec le repère 10 (✓ = semaine sans boisson notée et avec au moins un jour coché). Version « simple » choisie par Alexandra : collines, courbe, jardin, escalier et rangée de médailles refusés. Un verre noté coupe la série, même aujourd'hui.
- Streak et record de toutes les habitudes : `_habitRuns` (jours de calendrier ; un jour sans saisie coupe la série).

### Santé : « 🔗 Liens entre mes données » — des phrases, rien d'autre (29/12/2026)
- Alexandra « ne comprenait rien » aux barres, menus et courbe → carte `#healthCorrCard` (`renderCorrelations`) : des **sujets à cocher, plusieurs à la fois** (`state.corrSubjects`, défaut `["sleep"]`, `_corrToggleSubject`), la période 30/60/90/Tout, et pour chaque sujet **3 phrases au maximum** (« Quand tu te couches après minuit, tu dors 1 h 22 de moins. »). Ne pas remettre de menus, barres, courbe ni étiquettes.
- Seules les tendances « nettes » puis « petites » (`_corrLevel`) sont dites, sinon « Rien de net pour l'instant » ; moins de 15 jours d'un côté → « à confirmer (n jours) » ; moins de 10 jours notés → message.
- Sujets (`_corrOutcomes`) : durée et qualité du sommeil, symptômes, énergie, humeur ; sous « + Autres sujets », chaque facteur (part de jours où il est présent). Phrases : début dans `_CORR_WHEN` (tout nouveau facteur doit y entrer), fin dans `_corrSentence`.
- **Jamais de formulation causale** (choix d'Alexandra : tendances observées seulement). Comparaison le même jour (sommeil : voir ci-dessous).
- Facteurs (`_corrFactors`) : congés (`_isDayConge`), deadline dans les 3 jours (`state.work.postdocTasks`, hors événements ; inconnue avant la création de la 1re tâche), **émotions par blocs** (`_EMO_BLOCKS`, reconnues par le LIBELLÉ sans accents → les émotions ajoutées plus tard sont classées toutes seules : Joie et sérénité / Motivation / Colère / Stress et anxiété / Tristesse / Fatigue et flemme ; un jour sans émotion notée = inconnu, pas « absent »), humeur basse, couché après minuit, nuit courte, sport (toute activité faite hors méditation), méditation (activité dont le nom correspond à `_MEDIT_RE`), règles et 3 jours avant (`cycleFlow`, jours de flux espacés de ≤ 2 j = même période), météo (pluie, peu de soleil, froid, chaud). Un facteur n'apparaît que s'il a ≥ 3 jours avec ET sans, sinon il est listé dans « Pas encore assez de jours pour ». Un facteur ne se compare pas à lui-même (`excl`).
- ⚠️ **Sommeil** : une nuit est enregistrée le jour du RÉVEIL (`bedtime` du jour D = coucher de la nuit D-1→D). Pour l'observation « sommeil », les facteurs « de la journée » sont donc lus la veille (`back = 1`), ceux de la nuit (coucher, durée) le même jour.
- **Météo des jours passés** : Open-Meteo archive (gratuit, sans clé), une fois par jour au plus (`_wxEnsure`), stockée sur l'APPAREIL seulement (`localStorage["tableauDeVie_v3_meteoHist"]` = `{pos, days, fetchedOn}`, jamais dans le cloud). La position vient de la météo du jour (`_wxSavePos` appelée dans `fetchWeather` et `fetchWeatherByCity`) ou, à défaut, de `state.weatherCity` géocodée. Changer de lieu (> 0,05°) efface l'historique mémorisé. Sans position : message qui invite à ouvrir « Aujourd'hui ».
- **Qualité du sommeil** = liste de mots `sleepQuality`, pas une échelle → « % de nuits paisibles » (0 si agité, réveils, insomnie ou cauchemar).

### Santé : une colonne par semaine + plaquettes de pilule (29/12/2026, demandes d'Alexandra)
- « Des cases colorées, ce n'est pas dynamique » → **Mes habitudes** : une habitude par ligne sur toute la largeur (deux côte à côte = hauteurs forcées, grand vide), une barre par semaine = nombre de jours réussis (numériques ET booléennes). Semaine en cours pâle, semaine incomplète notée « 2/2 ». `_habitNb = 0` = « Tout » (`_habitAllDays()`).
- Le % et les colonnes partent de la **1re saisie de l'habitude** (`firstDk`), jamais du début de l'historique (une habitude de 4 jours affichait « 2 % sur 218 j »).
- **Suivi symptômes** (échelle, oui/non, étoiles) : une colonne par semaine empilée par niveau (meilleur en bas), pastille rouge = semaine avec règles, « X % de jours bien » pour les échelles. Colonne plus courte = jours non renseignés. Les symptômes de type nombre gardent leur courbe.
- Outils communs : `_weeksFor(nb, firstDk)`, `_weekChartHtml(weeks, hauteur, column)`, classes `.wk-*`.
- **Suivi pilule** avec plaquette réglée : `_pillPacksHtml` (plaquette en cours en grand et numérotée, précédentes en petit selon 30/60/90/Tout, cercle rouge = oubli). Les plaquettes d'avant la date réglée sont déduites de cycle en cycle. Sans réglage : ancienne grille de cases.
- **Routines : on garde les pastilles** (choix d'Alexandra ; couronne, soleils/lunes, fil, miroir, colonnes et « étape par étape » refusés). Parcours à paliers et blocs « 1 jour = 1 carré » non retenus.

### Balance énergétique — grisage après 5 jours sans repas
- `renderEnergyBalance()` compte `consecutiveNoFood` : jours consécutifs (en partant d'aujourd'hui) sans `foodLog` dans l'historique
- Si `consecutiveNoFood >= 5` → `foodStale = true`
- **Dépensées/j** reste toujours visible et calculée normalement
- **Ingérées/j** et **Déficit/j** : opacity réduite + texte grisé si `foodStale`

### Cache GitHub Pages
- Script en `<head>` qui ajoute `?_cb=TIMESTAMP` à l'URL sur `github.io`
- Force le CDN à toujours servir la version fraîche
- Plus besoin de Cmd+Shift+R

---

## Thèmes CSS

**Seuls 2 thèmes restent** : 🌸 Smooth (défaut) et 💼 Sérieux.
Le thème Minimal a été **entièrement supprimé** (CSS, boutons JS, toutes les variables).
- ⚠️ Ne jamais réintroduire de références à `_hbM`, `_isM`, `t-minimal`, ou au thème minimal
- Si tu cherches un thème 3e → il n'existe pas, c'était Minimal, il a été supprimé

---

## Migrations de données

Les migrations tournent à chaque `loadState()` dans `migrate(s)`. Migrations existantes :
1. Événements ICS sans sourceId → source par défaut
2. Skincare (h-skincare unique → matin + soir séparés)
3. Habitude h-eau : type numeric, target 4, unit verres
4. `today.water` → `today.habits["h-eau"]`
5. **Valeurs eau > 20** → diviser par 100 (correction step=100 → step=1)
6. Noms d'activités
7. Noms de projets Travail
8. Lier tâches MSCA au projet Candidatures

---

## Projets de travail (seeds)

IDs fixes : `p-seed-postdoc` · `p-seed-candidatures` · `p-seed-valo` · `p-seed-enseignement`

---

## Fonctionnalités ajoutées récemment (v1000→v1112)

### Finances
- **🏠 Charge fixe** : `tx.fixedCharge = true` — exclue de la jauge budget, du donut dépenses, du graphique flux 6 mois
- **💼 Frais pro** : `tx.reimbursable = true` — exclus du donut dépenses, du flux 6 mois, des objectifs par catégorie
- **Jauge budget** : couleur basée sur `dailyActual / dailyIdeal` (pas sur le % consommé)
- **Évolution du solde** : courbe 90 jours (`balanceEvolutionChart`)
- **Comparaison N vs N-1** : carte `⚖️ Mois en mois`
- Cycle financier : du 26 du mois précédent au 25 du mois courant (`currentMonthRange()`)
- **Épargne du mois** = seulement ce qui est vraiment mis de côté (courant → épargne, moins épargne → courant) : `_savFlow(txs)` → `{in, out, net, gains}`. Les ajustements de placement (`isAdjustment` : « Intérêts / Valorisation », « Frais / Moins-value ») vont dans `gains`, affichés à part ; les virements entre deux comptes épargne (`virementId` avec les deux jambes) sont ignorés. Les soldes comptent tout. Tout nouveau calcul « épargne du mois » doit passer par `_savFlow`.
- Formulaire "Nouvelle transaction" remonté en haut de page

### Santé
- **💊 Suivi pilule** : `state.history[dk].pillTaken` — checkbox dans Aujourd'hui, calendrier 90j + streak dans Santé
- Fonctions : `togglePill()`, `renderPill()`, `renderPillSante()`, `_pillStreak()`, `_pillBestStreak()`

### Météo
- Widget en haut de l'onglet Aujourd'hui
- API Open-Meteo (gratuit, sans clé) + Nominatim pour la ville
- `fetchWeather()`, `maybeLoadWeather()`
- Codes météo WMO : `WMO_ICONS`, `WMO_DESC`

### Notes Travail
- Éditeur WYSIWYG `contenteditable` + `document.execCommand`
- `_noteFlushToLocalStorage()` : sauvegarde immédiate localStorage à chaque frappe
- `window.addEventListener('pagehide', _noteFlushToLocalStorage)` : protection avant reload
- Interface mobile responsive : navigation panneau (sidebar ↔ éditeur)
- `state.work.workNotes = [{ id, name, emoji, notes: [{id, title, content, createdAt, updatedAt}] }]`

### Domestique
- Onglet **🗒️ Tâches** (`domtasks`) : `state.domestique.tasks = [{id, name, category, priority, deadline, done}]`
- Fonctions : `renderDomesticTasks()`, `addDomesticTask()`, `toggleDomesticTask()`, `deleteDomesticTask()`
- Onglet Ménage supprimé
- **Kcal aliments : recherche automatique** (19/11/2026, demande d'Alexandra ; choix : les deux sources + pré-remplissage, jamais d'enregistrement direct). Dans le formulaire (`#foodKcalAddForm`), « 🔍 Trouver les kcal (Open Food Facts) » (`fkSearchOff`, `_offSearch`) liste jusqu'à 6 produits à choisir (`_fkPick`) ; « ✨ Estimer avec l'IA » (`fkEstimateAI`, `_aiOneShot` : question unique au fournisseur de `state.aiAssistant`, groq/openai/anthropic/gemini, JSON `{nom, kcal_100g}`, refus si hors 0-1000) sert de secours. Les deux pré-remplissent Nom/Marque/Kcal et Portion = `100g` (`_fkFill`) ; Alexandra vérifie puis enregistre. ⚠️ Open Food Facts (`world.openfoodfacts.org/cgi/search.pl`) renvoie souvent **503** (surchargé) SANS en-tête CORS : le navigateur l'affiche comme « blocked by CORS » alors que ce n'est qu'une panne passagère → `_offSearch` réessaie 4 fois (8 s max chacune). `search.openfoodfacts.org` n'envoie JAMAIS d'en-tête CORS (inutilisable depuis le navigateur). Google « mode IA » : pas d'API, ne pas essayer. La recherche d'ingrédients du journal alimentaire (`searchIngCalories`) utilise la même adresse sans réessai.

- **Recettes : tri et protéines** (02/01/2027, demande d'Alexandra : trier par type, kcal, protéines). Type = catégories perso existantes (cartes « + Catégorie ») ; filtre kcal existant ; ajoutés : filtre et tri protéines, et liste `#recipeSortSelect`. **Protéines = toujours rapportées aux calories** (g pour 100 kcal, `recipeDensity` ; paliers 5 / 8 / 10) : son choix, des grammes par portion favorisaient les grosses portions (pizza à 1200 kcal). Même filtre dans le livre de recettes des Repas (`_mealProtMin`).
- **Repas de la semaine : 3 créneaux** (02/01/2027, sa demande) matin, midi, soir, définis par `_MEAL_SLOTS` (grille, courses, repas nommés) ; sur téléphone le jour passe au-dessus des trois cases.
- **Composer un repas** (02/01/2027, sa demande) : un créneau contient plusieurs éléments — recettes, aliments de « Kcal aliments » (avec grammes) ou texte libre — dans `day[slot+"Items"]` ; `day[slot]` (noms réunis) et `day[slot+"RecipeId"]` restent remplis par `_setMealItems` ; lire avec `_mealItems`. La fenêtre (`pickRecipeForMeal`) reste ouverte pour ajouter plusieurs choses. **Liste de courses** (`generateMealGroceries`) : la semaine affichée (7 jours), un événement « Courses semaine du … » par semaine, recette de N portions = 1 préparation pour N fois au menu, grammes et pièces additionnés par nom (`_groceryQty` : le champ `unit` = nombre de pièces), articles devenus inutiles et non cochés retirés. Pièces arrondies au-dessus (on achète des entiers). Lait de coco (normal et léger) = briques de 200 ml. Protéines **estimées** d'après les ingrédients (elle n'a pas à les saisir) : `recipeProtein` → `_ingProtein` → `_PROT_TABLE` (regex ordonnées, g/100 g, poids d'une pièce) et `_ingGrams` (formats « 200 », « 500g », « 2 c. à soupe », « ½ »…) ; « au moins » si un ingrédient qui compte n'est pas reconnu. Un aliment de « Kcal aliments » avec le champ facultatif `protein` (g pour sa portion, pré-rempli par Open Food Facts / l'IA) passe avant le tableau.

- **Barre des recettes qui reste à l'écran** (02/01/2027, demande d'Alexandra) : `.rec-sticky` (recherche, `#recipeCatFilterSelect`, tri, filtres kcal/protéines) collée sous le bandeau pendant le défilement ; les cartes de catégories défilent. ⚠️ Un parent en `overflow-x:hidden` l'empêche de coller : la sous-vue Alimentation est en `overflow-x:clip`, et une règle `:has` fait de même pour les parents que le téléphone met en `hidden`. Ordinateur : puces (`.rec-chips`) ; téléphone : listes déroulantes (`.rec-selects`, sinon la barre prendrait tout l'écran). Les deux sont rendues par `renderRecipeKcalChips`.

- **Aliments de base des recettes** (02/01/2027, demande d'Alexandra) : ajoutés une fois par `migrate` à `state.domestique.foodKcal` (drapeau `domestique.foodsAdded2027`, ids `fk-base-<nom>`) ; elle les modifie ou supprime librement. 2e passage (`domestique.foodsNamed2027`) = ses choix pour les aliments à variantes, appliqués aussi aux ingrédients des recettes. **Ses noms : au singulier et sans précision** (« Oignon jaune » ou « Oignon rouge » 40 kcal/100 g, « Échalote », « Gousse d'ail » sauf « Ail écrasé », « Tomate », « Tomate cerise », « Tomate pelée entière », « Crème fraîche » 293, « Fromage frais », « Pousses d'épinard », « Poivron » sans couleur, « Persil », « Sucre roux », « Chocolat pâtissier », « Moutarde », « Vinaigre de velours » 112 kcal/100 g pour tout balsamique). Devant de nouvelles variantes : les lui lister et la laisser choisir. Son lait de coco : boîtes de 200 ml, 182 kcal/100 ml (1 unité = 1 boîte) ; le « Lait de coco léger » du programme est un autre aliment. À l'ouverture d'une recette, une ligne sans kcal est calculée d'après la liste, par les grammes ou, à défaut, par le nombre de pièces (aliment avec `unitLabel`).

- **Programme alimentaire de janvier 2027** (objectif d'Alexandra : perdre du poids, prendre un peu de muscle, beaucoup de protéines ; recettes proposées par un autre Claude, dans un fichier Excel). **Elle veut décider recette par recette : n'en ajouter aucune sans son accord.** Ajout dans `migrate` (bloc `domestique.programAdded`, id fixe `rec-prog-…`), **chaque recette ajoutée est rangée dans une catégorie par type de plat** (« Petit-déj », Salade, Plat en sauce…, sa demande), avec les aliments manquants (et leurs protéines). **Une recette = UN seul plat** (son choix) : ne pas y mettre les accompagnements (pain, tomates, salade à côté…), elle les ajoute elle-même. Validées : bol de skyr et fruits rouges (sans avoine ni amandes), œufs brouillés (sans tartine ni tomates, avec 30 ml de lait), omelette champignons-feta (sans salade ni pain ; « Plat »), tartines ricotta-miel (sans fruit ni skyr), poulet au citron, riz et brocoli, saumon poireaux pommes de terre, wrap poulet skyr crudités (emmental à la place du skyr et de la feta, sa demande), crevettes coco-curry et riz (sans légumes : ni poivron ni courgette), pâtes complètes thon-tomate, tacos de crevettes à l'avocat, bowl de bœuf (sa sauce Maggi miel sésame gingembre, pas de sauce soja), tartine ricotta-jambon (pas de soupe de potiron) ; ses recettes « Burger » et « Croque monsieur » rangées dans « Programme janvier » à la place de celles du fichier, comme son « Poulet au curry » (pas le curry coco-épinards) ; steak, pommes de terre et haricots verts ; poulet et légumes rôtis (carottes, poivron, oignon, butternut, sans pommes de terre). Aucun des plats suivants ne lui a plu : wrap saumon, soupe miso, chili, pâtes ricotta, wrap jambon. Derniers validés : saumon brocoli, avocado toast au saumon fumé (guacamole + 1 œuf, sans crudités), tartines thon-St Môret avec tomates et salade ; son poulet basquaise et son risotto rangés dans « Programme janvier » ; cordon bleu = aliment seulement. **Le fichier a été passé en entier le 02/01/2027.** Ajouté à part : « Poulet pané de maman » (catégorie « Plat », quantités estimées). Refusés aussi : shakshuka, poulet quinoa, salade pois chiches thon. Elle préfère valider par lots de 5 (une seule mise en ligne) (catégorie « Plat »). Refusée : salade lentilles-œuf-feta. Les collations 4 à 6 (assemblages) : aliments seulement, pas de recette. Pour le poulet, utiliser son aliment « Poulet » (pas de variante « Filet de poulet »), pour le riz « Riz (cru) ».

- **Glisser une recette dans une catégorie** (02/01/2027, demande d'Alexandra) : souris = toute la ligne, doigt = la poignée `⠿` ; bac `#recDropTray` en bas pendant le glissement (`_recDragStart`…). **Une recette peut avoir plusieurs catégories** (`r.categories`, lire avec `_recCats(r)` ; `r.category` = la première) ; glisser AJOUTE la catégorie, on la retire dans la fiche (pastilles). Filtre « Sans catégorie » (`_NO_CAT`, carte + liste) ; `_recCats` ignore les catégories supprimées. Les recettes du programme vont dans leur type de plat ET « Programme janvier ». Le nom d'une carte de catégorie passe à la ligne (`data-noglue` = pas d'espaces insécables sur ce texte). Elle crée elle-même ses catégories (« + Catégorie »).

### Service Worker (mises à jour critiques)
- `{ updateViaCache: 'none' }` sur l'enregistrement + `reg.update()` au démarrage
- `controllerchange` → `window.location.href = '/Mon-Tableau-de-Vie/?_r=' + Date.now()` (PAS `location.reload()` — ne marche pas en PWA Samsung)
- Cache avec `ignoreSearch: true` au fallback (gère `?_cb=timestamp`)
- `_noteFlushToLocalStorage()` appelé avant tout reload
- **`index.html` exclu du précache** (`ASSETS` dans `sw.js`) — sinon le SW stocke une version périmée pendant l'install et la sert même après activation. `index.html` est toujours fetché avec `cache: 'no-cache'` dans le handler fetch.

### Icônes PWA
- `apple-touch-icon` dans `<head>` pour iOS (pas le manifest)
- Nommer les nouveaux fichiers icône avec un nouveau suffixe à chaque changement (ex: v3, v4…) pour forcer le re-téléchargement

### Nouvelles fonctionnalités (v1000→v1112)
- **Détail kcal** : 3 pastilles 🛋️ Repos / 🚶 Pas / 🏃 Sport sous la carte `h-cal-dep` dans Aujourd'hui (`_getKcalBreakdown`)
- **Navigation semaine Activités** : boutons ◀ ▶ + label semaine au-dessus de la liste (`_actWeekOffset`, `navActWeek`, `currentWeekDates`)
- **Navigation mois Pas (Santé)** : boutons ◀ ▶ + label mois, indépendant de `_healthMonthOffset` (`_stepsMonthOffset`, `navStepsMonth`, `_stepsMonthDates`, `_renderStepsMonthLabel`)
- **Bouton "Tout" habitudes** : scanne l'historique réel via `_habitAllDays()` ; `_habitNb=0` active ce mode
- **Balance énergétique grisée** : si 5+ jours consécutifs sans `foodLog`, Ingérées+Déficit sont grisés, Dépensées reste visible
- **Fix poids composition corporelle** : `fillBodyCompForm` appelé à chaque `renderHealth()` (plus de disparition du champ)
- **Fix emoji modal émotion** : `_pickEmSuggest(i)` met à jour emoji ET label (plus d'apostrophe qui casse l'`onclick`)
- **Thème Minimal supprimé** : variables `_hbM` et `_isM` entièrement retirées, 2 thèmes restants : 🌸 Smooth et 💼 Sérieux

### Missions postdoc : catégories de frais modifiables + solde réel en banque (21/11/2026, demandes d'Alexandra)
- **Toutes** les catégories sont modifiables : ✎ renommer, ✕ retirer, y compris Train/Repas/Taxi/Km/Essence/Péage (`ADM_BASE_CATS`, réglages dans `state.admin.missionBase = { train:{label,hidden} }`, jamais supprimer la clé : mettre `hidden:false`, sinon la fusion cloud ne propage pas). Retirer EFFACE les montants de la catégorie dans toutes les missions (confirmation avec le nombre de missions) ; une catégorie d'origine retirée se remet via « ↩️ » (`admRestoreMissionCat`). Catégories ajoutées : `state.admin.missionCats = [{id,label}]`, montants dans `m.extras = { idCat: montant }`.
- Source unique de l'affichage : `admAllCats()` (+ `admCatValue(m,c)`). Colonnes du tableau, champs du formulaire (`_admRenderExtras`, `_admReadExtras`), total (`admMissionTotal` = 5 champs d'origine + toutes les clés de `extras`) et menu « Type de frais » des frais pro (Finances, valeur `"x:<id>"` pour une catégorie ajoutée ; `addExpenseToPostdocMission`, `_adjustTxMission`) en dépendent. Colspans des lignes Abonnements = `1 + nb de catégories`.
- ⚠️ `admSaveMission` REMPLACE l'objet mission par un nouveau : ne pas garder de référence à l'ancien.
- **Solde réel en banque** : sous « Compte courant » (Finances), ligne orange `#accountCourantPending` (`_pendingMissionAdvance`, `_renderCourantPending`) = missions non « Remboursé » : total − remboursement − frais déjà saisis dans Finances pour cette mission (`postdocMissionId`). Affiche « ⏳ X € avancés, à te faire rembourser → en banque : solde − X ». Le solde de l'appli lui-même n'est PAS modifié (choix d'Alexandra : l'afficher entre parenthèses). Pour que ce chiffre reste juste : mettre le statut « Remboursé » quand c'est reçu.

### Finances : salaire, paiements prévus, familles de dépenses, graphiques (oct. 2026)
- **Mois financier** : `state.mainSalaryCategory` (⭐ dans Gérer les catégories) ancre les périodes (`_salaryPeriods()`) ; sans lui, cycle calendaire au 26 (la période récente part du bon 26 : celui de ce mois si on l'a dépassé). Migration corrective : `loadState` fait `{...DEFAULT_STATE, ...saved}` AVANT `migrate`, donc un champ ajouté à DEFAULT_STATE vaut déjà `null`, jamais `undefined` — ne jamais garder une migration sur `=== undefined`.
- Le champ `date` d'une transaction n'a que le jour (pas d'heure). Une dépense saisie le jour du salaire tombe dans le NOUVEAU mois (décision : ne pas départager par l'heure de l'id, ça excluait le salaire de son propre mois). Pour la garder dans l'ancien mois : mettre la veille.
- **📅 Paiements prévus** : `state.plannedPayments = [{id,type,date,amount,category,note}]`, carte sous « Budget de vie » (`renderPlanned`, `addPlanned`, `editPlanned`, `validatePlanned`, `deletePlanned`). SANS effet sur jauge/graphiques/épargne/soldes tant que non validés ; « Valider » crée une vraie transaction (date prévue si passée/aujourd'hui, sinon aujourd'hui). La jauge Budget de vie les prolonge d'une partie claire (`plannedOut`) : seulement les dépenses tombant dans la période, rythme jugé à la date du DERNIER paiement prévu (`daysRef`, dépenses et revenus confondus). **Revenus prévus pris en compte depuis le 09/11/2026 (demande d'Alexandra)** : ceux qui tombent dans le mois agrandissent le budget projeté (`budget2 = dépensé + solde + revenus prévus`, comme le budget réel = dépensé + solde) ; s'il y en a, la projection s'affiche en barre fine sous la jauge (`plannedBar`) au lieu de la partie claire superposée (qui ne montrerait rien, le budget changeant d'échelle).
- **Familles de dépenses** : `state.categoryNature = {catégorie: "essentiel"|"plaisir"|"pratique"}` (pastille ⚪✅🎉🧰 dans Gérer les catégories, `_cycleCatNature`). Carte « Par catégorie » en 2 lignes de 3 : Dépenses·tout / 🍰 Répartition / Revenus, puis Essentielles / Plaisir / Pratique (`_CAT_VARIANTS`, `_renderCatExpenseChart`, `_renderCatShareChart`, `_catDonut`). Case « hors charges fixes & exceptionnelles » (localStorage `catHorsFixes`), Ronds/Barres (`catChartStyle`) dans l'en-tête à gauche de ▶. Couleurs de la Répartition = charte du thème (`_catFamilyColor`). Clic sur un rond/une barre/une légende → fenêtre `#catDetailModal` (`_showTxListPopup`).
- **Ordre** : légendes sous les graphiques = par MONTANT décroissant (choix d'Alexandra). Listes déroulantes et Gérer les catégories = ALPHABÉTIQUE via `_alpha()` (tri à l'affichage seulement : l'ordre stocké de `state.categories` donne les couleurs via `catColor`, ne jamais le trier).
- **Graphique Épargne** : 9 mois, 3 barres superposées (épargne devant à droite, dépenses au milieu jaune/brun selon le thème, revenus gagnés derrière à gauche, hors remboursements). Le décalage n'existe qu'au DESSIN (plugin `beforeDatasetDraw`/`afterDatasetDraw`) : le test de clic est refait dans `onClick`. Clic = `_showBarDetail` (épargne = mises de côté − retraits). Pourcentages dans les barres : `onComplete`.
- Migration `_natureV2` (3e famille « pratique » + poste « Vêtements ») réservée au compte d'Alexandra (reconnu à ses catégories « Investissement AirBnB », « Logistique », « Entretien vêtements »).
- **Journal alimentaire, repas tiré d'une recette** (25/11/2026, demande d'Alexandra) : la liste montre les grammes et kcal de CE QUI EST MANGÉ (recette ÷ portions de la recette × portions mangées), jamais le plat entier ; chaque ligne se modifie/supprime/remplace (ex. riz à la place des pâtes, saisi pour sa portion) et **les calories du repas = total des ingrédients**. Chaque ligne reprend aussi le **nombre d'unités de la recette** (case « unité » : 4 tranches → « × 4 u. », 29/11/2026) ; passer de 4 à 2 divise grammes et kcal (référence exacte `_basePortion/_baseKcal/_basePortions`, `_foodUnitCount`, `_updateIngByPortions`), et changer les grammes fait suivre les unités. Un champ « u. » vidé ne change rien. Œufs comptés sans grammes : unités seules, case poids vide. Anciens repas restés à « × 1 » : unités remises à la réouverture (`_foodRestoreUnits`). Le champ « Nombre de portions » multiplie TOUTES les lignes, ajouts compris, unités incluses (`_foodPortionChanged` → `_foodScaleIng`, valeurs exactes par portion dans `ing._pp`). Les deux entrées passent par `_foodLoadRecipe` ; l'entrée enregistrée porte `recipeScaled: true` (pas de re-calcul depuis la liste Kcal aliments à la réouverture). Anciens repas (ingrédients `fromRecipe`) convertis à l'ouverture (`_foodConvertLegacy`), calories enregistrées conservées tant que rien n'est modifié. Liste sans aucune calorie : pas de conversion. Sur téléphone, le nom de l'ingrédient prend toute la ligne (`.food-ing-name`). Recette sans ingrédients : ancien calcul kcal/portion × portions (`_foodPortionBase`, `_foodPortionKcal`). Choisir un aliment dans les suggestions l'ajoute comme ingrédient (nom déduit à l'enregistrement si vide) ; le poids repris automatiquement suit le nom pendant la frappe (`ing._autoPortion`). Le champ « Nombre d'unités » (`#foodEntryPortionRow`) est masqué pour un repas saisi à la main avec des ingrédients : seul le « × n u. » de chaque ligne compte (choix d'Alexandra, 02/11/2026).
- **Transactions récentes : recherche et filtre par compte** (29/11/2026, demande d'Alexandra) : champ `#txSearch` (nom, catégorie, mission, montant avec virgule ou point, sans accents ni majuscules via `_normName`), liste `#txAccountFilter` (courant, espèces, comptes secondaires, épargnes ; `_fillTxAccountFilter`), liste `#txCatFilter` (UNIQUEMENT `state.categories` puis `state.incomeCategories`, alphabétiques ; Alexandra ne veut pas y voir les catégories de frais pro ni les catégories internes ; `_fillTxCatFilter`, `_txCatKey` ; une catégorie de revenus affiche le total des revenus) et case `#txSpendOnly`. `_txAccountKeys(tx)` dit quels comptes un mouvement touche, avec les mêmes règles que les soldes : un virement ou un retrait appartient aux deux comptes. Dès qu'un filtre est actif, le compteur affiche le nombre de résultats et le total des dépenses (nettes des remboursements partiels). Tout nouveau type de transaction doit être ajouté à `_txAccountKeys`.
- La fenêtre « Modifier la transaction » (`#txModal`) a z-index 300 : elle s'ouvre devant les fenêtres de détail (100). Son « Compte débité » liste aussi les comptes secondaires (`ext:<id>`, ex. Compte Papa).

## iPhone / Safari iOS (audit v1353)
- `viewport-fit=cover` : toute la page va jusqu'aux bords → marges avec `env(safe-area-inset-*)` (body gauche/droite, `.container` et `.modal-bg` en bas, bandeau mode édition, `#bandRestorePill`, toast). Tout nouvel élément `position:fixed` en bas : `bottom: calc(env(safe-area-inset-bottom, 0px) + Xpx)`.
- Zoom automatique d'iOS au toucher d'un champ < 16 px : règle 16 px pour `input, select, textarea, [contenteditable]` sur `(max-width:700px), (hover:none) and (pointer:coarse)` (téléphone couché, iPad compris). Ne pas la restreindre à la largeur.
- Élément fixe qui doit rester visible clavier ouvert : se caler sur `var(--vv-top)` (zone visible), pas sur le haut de la page.
- Effets `:hover` (soulèvement, ✕ pâles) neutralisés en `(hover:none)` ; `user-select:none` toujours doublé de `-webkit-user-select:none`.
- Téléphone couché (`max-height:500px` paysage) : bandeau du haut non collant.
- Pas de notifications dans Safari iPhone (seulement l'appli de l'écran d'accueil, iOS 16.4+, et appli ouverte) → `savePillConfig` le dit au lieu d'activer un rappel muet.
- Export : feuille de partage (`navigator.share({files})`) sur iOS.
- Icône d'écran d'accueil : `apple-touch-icon-v4.png` (180×180, opaque — iOS noircit la transparence).
- Connexion Google dans l'appli de l'écran d'accueil iPhone (`_IOS_STANDALONE`) : `authDomain` = `alexandramallah.github.io` (pages de connexion Firebase copiées dans le dépôt du site perso, dossier `__/auth/` + `.nojekyll`, voir son README) et `signInWithRedirect`. Ailleurs : config normale + fenêtre surgissante. Prérequis côté Google Cloud : URI de redirection `https://alexandramallah.github.io/__/auth/handler` sur le client OAuth Web. **⏸ Désactivé** (`_IOS_SAME_SITE_AUTH = false`) tant que l'URI n'est pas ajouté ; les fichiers restent en place sur le site perso.
- iOS ≥ 16 requis en pratique (`structuredClone`, `AbortSignal.timeout`, `overflow:clip`).

## Fonctionnalités en attente / à faire

- **Bodytrax importer** : importer les métriques corporelles depuis export Samsung Health ou Bodytrax CSV

---

## Problèmes résolus — ne pas recasser

| Problème | Solution |
|----------|----------|
| `parseICS()` retourne objet pas array | Toujours `.events.map()` et `.events.length` |
| Flash Firebase "Non connecté" | Bouton sign-in seulement dans `onAuthStateChanged` |
| Mobile dark mode | `<meta name="color-scheme" content="light">` + `html { color-scheme: light }` |
| Eau step=100 → valeurs 100/200 | `inputStep = target <= 30 ? 1 : 100` + migration `/100` |
| Cache GitHub Pages | Script timestamp `?_cb=` en head |
| Couché/Réveil ordre | Couché (bedtimeInput) GAUCHE, Réveil (wakeTimeInput) DROITE |
| Bouton "Recharger" dangereux | Supprimé du header (existait dans une version précédente) |
| Bouton qui ne répond pas avec un nom contenant une apostrophe (« Tir à l'arc », catégories, comptes…) | Texte passé en argument d'un handler inline : `onclick="f(${_jsq(nom)})"` (SANS guillemets autour). Jamais `'${escapeHtml(x)}'` ni `.replace(/'/g,"&#39;")` : le navigateur redécode avant d'exécuter. Texte affiché dans `_showConfirm` / `innerHTML` : `escapeHtml()`. |
| Message « champ obligatoire » invisible derrière une fenêtre / toast invisible qui bloque les taps | `showToast` : z-index 100000 + `pointer-events:none` + `visibility:hidden` une fois disparu ; affiché en haut quand une fenêtre est ouverte ou en mode édition. |
| Apostrophe dans `onclick` inline | Utiliser `_pickEmSuggest(i)` avec index plutôt qu'interpolation de string (ex: "Mal à l'aise") |
| `ReferenceError: _hbM is not defined` | Après suppression du thème Minimal, vérifier TOUTES les occurrences de `_hbM` et `_isM` (barColor, couleurs projet, pill calendar) |
| Poids composition corporelle disparu | `fillBodyCompForm` appelé à chaque `renderHealth()` pas seulement au premier bind |
| `renderStepsStats` dupliquée | Remplacer l'ancienne par un commentaire, garder uniquement celle qui utilise `_stepsMonthDates()` |
| `location.reload()` ne marche pas en PWA Samsung | Utiliser `window.location.href = '/Mon-Tableau-de-Vie/?_r=' + Date.now()` |
| Icône PWA pas mise à jour | iOS lit `apple-touch-icon` dans `<head>`, pas le manifest. Renommer le fichier icône à chaque changement. |
| Notes perdues au rechargement SW | `_noteFlushToLocalStorage()` + `pagehide` listener |
| SW bloqué en cache HTTP | `{ updateViaCache: 'none' }` + `reg.update()` |
| SW sert une vieille version après mise à jour | `index.html` exclu du précache dans `sw.js` — il ne faut JAMAIS l'ajouter dans `ASSETS` |
| Fenêtre/page qui clignote et saute au défilement (ordinateur) | Pas de `backdrop-filter`, `will-change` ni `translateZ` sur `.modal-bg`, `.modal` et `.sticky-header-group` (flou recalculé à chaque image). Défilement de la page verrouillé tant qu'une modale est ouverte (`html.modal-lock`, posé en JS), survols suspendus pendant le scroll (`html.is-scrolling`), animation `fadeIn` en opacité seule (pas de `transform`), `scrollbar-gutter: stable`. Ne pas réintroduire ces effets. |
| Contenu qui déborde / est coupé sur téléphone (320-430 px) | Audité sur 5 largeurs (320, 360, 375, 390, 412, 430) en mode normal + édition + toutes les fenêtres : plus aucun débordement. Bloc « ANTI-DÉBORDEMENT MOBILE » à la fin du CSS : champs `min-width:0`, grilles `minmax(0,1fr)`, `canvas{max-width:100%}`, boutons de pied de fenêtre qui passent à la ligne, libellés `…` qui passent à la ligne, toasts/pastille bornés à `100vw`. Pour toute nouvelle grille : `minmax(0,1fr)` (jamais `1fr` seul), et `min-width:0` sur les enfants de flex/grid contenant du texte ou des champs. |
| Symbole (€, %, kg, kcal, h…) seul sur une ligne | Toujours une **espace insécable** (`\u00a0`) entre le nombre et l'unité, jamais une espace normale : `${x.toFixed(2)}\u00a0€`. Balayé sur toute l'appli (v1277). |
| Mot seul sur une ligne (« Cumulé » / « épargné : 5000 € », « : » en fin de ligne, dernière ligne d'un seul mot) | Script de typographie (après la mesure de `--sticky-stack-bottom`), appliqué à l'affichage sur tous les nœuds de texte, y compris ceux ajoutés plus tard : « libellé : valeur » court = un bloc, deux derniers mots collés, libellés ≤ 20 caractères / 3 mots jamais coupés, emoji collé au mot voisin (espaces insécables). Plus `text-wrap: pretty` (corps) / `balance` (titres). Pas besoin d'y penser en écrivant du HTML. Attention : un libellé collé ne peut plus se couper → dans une grille étroite, prévoir `auto-fit/minmax` plutôt que `repeat(3,1fr)`. |
| Suppressions qui reviennent / appareil en veille qui écrase le cloud / note ouverte qui écrase la version d'un autre appareil | Fusion à 3 voies (voir « Firebase sync »). Notes : l'éditeur n'est réenregistré que s'il diffère de ce qui y a été chargé (`_noteLoaded`), et il est rafraîchi après une synchro (`_noteRefreshFromState`). |
| Onglet resté figé après une modif ailleurs (tâche cochée → balance hormonale…) | `onViewChange` redessine Aujourd'hui / Travail / Domestique / Journal à l'ouverture ; `_checkDayChange()` redessine tout au passage d'un nouveau jour. |
| To-do Domestique écrite dans le jour consulté dans Aujourd'hui | `getDay(k)` = un jour précis ; `getToday()` = jour affiché. Domestique utilise toujours `getDay(todayKey())`. Idem import auto des pas. |
| Kcal dépensées figées / sport compté deux fois | Recalcul complet à chaque changement (`_autoCalcKcal(steps, force, dk)`, `_recalcKcalForDay`) sauf si saisie manuelle (`day.calDepManual`). Jamais d'ajout incrémental. |
| Supprimer une transaction ne corrigeait ni les espèces ni la mission postdoc | `_undoTxSideEffects(tx)` ; frais pro liés via `tx.postdocMissionId/postdocMissionField`, ajustés par `_adjustTxMission`. |
| Habitudes transformées en compteur à cause d'un mot du nom (« Ne pas… », « peau ») | Types forcés seulement par id (`h-pas`, `h-eau`, `h-lecture`). Les migrations qui touchent à des choix (pilule/cycle auto-activés, noms des projets seed) ne tournent qu'une fois (drapeaux `_autoEnabledOnce`, `_nameMigrated`). Projets seed reconnus par id → renommables. |
| Anneau « Habitudes » | = habitudes actives (`_activeHabits()`, comme la carte « Mes habitudes ») **+ étapes des routines matin/soir** (choix d'Alexandra, 19/10/2026). Ex. 4 habitudes + 5 étapes = /9. La carte, elle, ne compte que ses 4. |
| Dates décalées d'un jour (fériés, abonnements, dates par défaut, espèces, notes) | Toujours `todayKey(d)` (heure locale), jamais `toISOString().slice(0,10)`. Abonnements : `nextOccurrence` garde le jour d'origine (31 → dernier jour du mois). Période budget en cours : `end` = fin d'aujourd'hui (les compteurs de jours utilisent `now` à part). `initTxDate(force)` remet la date à aujourd'hui si elle était automatique. |
| Fonds lavande / couleurs vives qui ne suivaient pas le thème Sérieux | `var(--surface-soft)`, `var(--surface-weekend)`, et `var(--red)/--green/--orange` pour les textes d'état (jamais `#faf8fd`, `#dc2626`, `#16a34a` en dur). |
| Hors connexion = page d'erreur ; rechargement à la 1re visite | `sw.js` garde une copie de secours de la page (`__hors-ligne.html`), mise à jour après chaque chargement réseau réussi et servie seulement hors ligne (toujours network-first ; jamais dans `ASSETS`) + bibliothèques jsDelivr/gstatic. `controllerchange` ne recharge que si la page était déjà contrôlée (`_hadSWController`). |
| Saisie qui rame (note Finances, rêves) / rappel pilule muet sur Android / météo rechargée à chaque retour | `_saveStateSoon()` (anti-rebond 600 ms + envoi à la fermeture) ; rappel via `registration.showNotification` (clic géré dans `sw.js`), marqué « notifié » seulement si affiché ; météo au plus toutes les 20 min (`_weatherLoadedAt`). |
| Deux fonctions du même nom (la 2e écrase la 1re en silence) | Vérifier avant d'ajouter une fonction : `grep -n "function nom" index.html`. Aucun doublon au 18/10/2026. |
| Mise à jour qui rechargeait la page au milieu d'une saisie | `controllerchange` → `_swUpdatePending`, rechargement seulement quand `_userBusy()` est faux (aucune fenêtre ouverte, aucun champ actif, rien tapé depuis 15 s, aucune sauvegarde en cours), sinon réessai toutes les 3 s / au retour au premier plan. |
| Données locales illisibles au démarrage | `loadState` garde le brut sous `tableauDeVie_v3_secours_<date>`, oublie la base de synchro et pose `window._loadStateError` → message + le cloud gagne au chargement (sinon la fusion 3 voies aurait pris le vide pour des suppressions). |
| RDV manuel ↔ tâche liée (`calEventId`) | Modifier le RDV met la tâche à jour, modifier la tâche met le RDV à jour, supprimer le RDV délie la tâche ; le calendrier ne cache la tâche que si le RDV existe. |
| Export de sauvegarde | Sans les clés de l'Assistant IA (`aiAssistant.keys` vidé) ; l'import garde celles de l'appareil. |
| To-do non faites perdues le lendemain | `_carryOverTodos()` (au démarrage et au changement de jour) DÉPLACE les to-do non faites des 30 derniers jours vers aujourd'hui, une fois par jour (`todoCarriedAt`), même id (pas de doublon entre appareils), pastille ↪️ (`carriedFrom`). |
| Tâches Domestique absentes du calendrier | `getAllCalEvents` : type `domtask` ; tâches et plantes en retard affichées aujourd'hui. |
| Accessibilité | Script au rendu : `[onclick]` non-bouton → `tabindex=0` + `role=button` + Entrée/Espace ; champs sans étiquette → `aria-label` = placeholder. Pas besoin d'y penser dans les gabarits. |
| Messages de liste vide | Classe `.empty-state` (une seule apparence). |
| Import qui vidait l'appli | Il existait 2 `importData` ; une seule reste (gère « dump localStorage » et « état direct »). |
| Écran « L'app n'a pas pu démarrer » qui effaçait tout (`localStorage.clear()`) | Remplacé par « Recharger » + « Télécharger mes données (secours) ». Ne jamais remettre de bouton qui efface. |
| Fenêtre (modale) dont « Annuler/Valider » est inaccessible sur téléphone quand le clavier est ouvert | Overlay des fenêtres calé sur `visualViewport` (`--vv-h` / `--vv-top`, posés en JS) ; `.modal .actions` collée en bas (`position:sticky`) ; toucher une zone vide de la fenêtre range le clavier. Tout refus de validation (champ obligatoire vide) doit afficher un message via `_needField(id, msg)` — jamais de `return` silencieux, sinon on croit que « Valider ne marche pas ». |
| Liste de suggestions sous un champ (ex. « cordon bleu ») impossible à choisir sur téléphone | La règle « toucher une zone vide d'une fenêtre range le clavier » prenait la liste pour une zone vide. Les listes de suggestions portent `data-keep-keyboard` (exemptées) + `onmousedown="event.preventDefault()"`. |
| Fenêtre ouverte depuis une autre fenêtre qui s'affiche DERRIÈRE | Même z-index 100 → la plus basse dans le HTML perd. Donner un z-index supérieur à la fenêtre ouverte depuis une autre (`#txModal` : 300) ; confirmations à 9000. |
| Un `style="…text-overflow:ellipsis"` inline repasse à la ligne sur mobile | La règle anti-débordement force `white-space:normal !important` sur ces styles inline : mettre ce CSS dans une classe (`.cat-note`). |
| Graphique « jauge prévue » rouge à tort / mois qui sautent | Rythme jugé à la date du dernier paiement prévu, pas à aujourd'hui ; hauteur des graphiques de catégories fixe (ligne de note à hauteur fixe). |
| « Aujourd'hui » (humeur, sommeil, poids, journal…) saisi sur un appareil qui disparaît des DEUX appareils (21/10/2026) | `_merge3` : sur un vrai conflit de valeur simple, la valeur de l'appareil qui fusionne gagnait, même si c'était juste la valeur par défaut (`null`, `""`, `0`) d'un jour ouvert sans rien saisir ; elle repartait au cloud et effaçait l'autre. Maintenant `_isEmptyVal` : un côté vide perd toujours contre un côté rempli. Ne jamais traiter une valeur par défaut comme un choix. (Les listes à `id` et les objets étaient déjà fusionnés élément par élément, d'où dépenses et tâches épargnées.) |
| Mal de ventre / Endométriose saisi sur un appareil absent de l'autre (10/11/2026) | Ces échelles vont de 0 à 4 : **0 = « Ok 😌 », une vraie réponse**. `_isEmptyVal` (fix du 21/10) traitait 0 comme « vide », donc 0 contre `null` (jour juste ouvert sur l'autre appareil) donnait `null`. Maintenant deux niveaux dans `_merge3` : `_isNullish` (null/`""` = jamais rempli) perd contre tout, y compris 0 ; 0/false/[]/{} perdent seulement contre une vraie valeur. Ne jamais supposer qu'un 0 est « vide » : vérifier l'échelle du champ. |
| Saisie faite sur le téléphone (ex. Mal de ventre le matin, puis l'appli quittée aussitôt) qui n'arrive jamais sur l'ordi, alors que tout s'affiche normalement sur le téléphone (10/11/2026) | Le cloud n'avait pas la valeur : l'envoi avait été interrompu et `_fbSaveNow` ne le retentait jamais (catch = simple toast). Voir « Envoi raté ou interrompu = retenté tout seul » dans Firebase sync. Diagnostic utile : console de l'ordi `_readCloudState(_snapCache.state).history[todayKey()]` pour voir ce que contient le cloud. |
| Bouton « Effacer la période » collé/superposé aux champs de dates (fiche tâche) | Marge négative (`margin:-4px`) : ne jamais mettre de marge négative sous un champ de date, il se superpose dès que la ligne se redimensionne. |
| Éditeur de recettes : « pain de mie » se remplit avec les g/kcal d'un autre aliment (« Pain burger ») et la case « unité » reste vide (08/11/2026) | `_autoFillRecipeIngKcal` cherchait à CHAQUE lettre (`oninput`) et figeait le premier aliment contenant « pai » ; la base n'était plus jamais remise à jour. Maintenant : pendant la frappe seul un nom complet reconnu remplit (`exactOnly`), un partiel au `onchange` seulement s'il est unique, un changement d'aliment réinitialise la base (`row.dataset.foodName`) sauf si le poids a été saisi à la main ; la case unité se remplit pour tout aliment ayant un `unitLabel` (même « 1 »). |
| Journal alimentaire : changer le poids d'un ingrédient (100 g → 200 g) ne change pas les calories, surtout sur téléphone (20/11/2026) | Pour un ingrédient sans « base » (absent de la liste Kcal aliments, venu d'Open Food Facts, ou vieux repas), `_updateIngByWeight` redemandait la valeur à Open Food Facts à chaque changement : service souvent en panne (503) → rien ne bougeait. Maintenant recalcul sur place, dans l'ordre : 1) liste Kcal aliments (avec poids de référence) ; 2) règle de trois sur le couple poids/kcal AFFICHÉ avant (`_propG`/`_propKcal`, remis à jour si on corrige les kcal à la main dans `_updateIngByKcal`) ; 3) `kcal100g` mémorisée en dernier (peut être PÉRIMÉE sur un vieux repas : ne jamais la mettre en premier). `_gramsOf(val)` lit « 200 », « 54,75 », « 20cl ». Le repli Open Food Facts de `searchIngCalories` passe par `_offSearch` (réessais) et ne double plus la conversion des cl. |
| Poids/kcal avec VIRGULE décimale (« 18,75 » = Tranchette de cheddar) lus comme 18 ou 75 | `_ingBaseWeight` et `_parseFoodQuery` normalisent `\d,\d` en `\d.\d` ; les champs lus au clavier font `.replace(',', '.')` avant `parseFloat`. Un clavier français de téléphone tape la virgule : toujours normaliser avant de lire un nombre saisi. |
| Éditeur de recettes : changer les grammes d'un ingrédient met ses kcal à 0 / ne les recalcule pas (23/11/2026, 2 temps) | (1) Une ligne rouverte n'avait aucune « base » de calcul (`row.dataset.baseG/baseKcal/baseUnits`, posée seulement au choix d'un aliment) → `0 × g / 100`. (2) Choix d'Alexandra : **la liste « Kcal aliments » fait foi**, même si on a effacé la case kcal de la ligne. `_recEnsureBase(row, need, silent)` : 1) si le nom est dans la liste (exact, ou un seul aliment possible) → base = sa définition (g/kcal/pièces) ; 2) sinon base mémorisée sur la ligne (`_recInitBaseFromSaved` : valeurs enregistrées) ; 3) sinon on NE TOUCHE PAS aux kcal et un message invite à les renseigner dans Kcal aliments. À l'ouverture, une ligne avec grammes mais kcal vides/0 est recalculée d'après la liste. Testé sur ses 142 lignes + cas « kcal effacées → enregistrer → rouvrir → changer les g ». |
| Planning des tâches : la période d'une tâche ne s'affiche que sur ~4 mois dans le Calendrier général (18/12/2026) | `getAllCalEvents` ne créait qu'une entrée par jour pendant 120 jours à partir de `workStart` : une période longue (ex. 01/01/2026 → 30/01/2027, ou une année de fin saisie par erreur) disparaissait du Calendrier après le 30 avril alors que la carte « Planning de mes tâches » était juste. Garde-fou relevé à 800 jours. Ne jamais remettre une borne courte. |
| Fiche d'un projet perso (Domestique) qui ne change pas après « Enregistrer » | `savePersoProject` reconstruit la fiche (`renderPersoProjects`, qui restaure l'onglet actif) ; l'ancienne mise à jour partielle ne marchait pas pour un premier budget ni pour le titre. |

---

## Fichiers du repo

```
/Users/alexandramallah/Documents/Mon-Tableau-de-Vie/
├── index.html      ← LE SEUL FICHIER QUI COMPTE
├── README.md       ← readme public GitHub
├── CLAUDE.md       ← ce fichier
└── .gitignore
```

**Ne jamais créer d'autres fichiers** sauf demande explicite. Tout le code vit dans `index.html`.

---

## Démarrage rapide pour un nouveau Claude

1. Lire ce fichier en entier
2. `Read /Users/alexandramallah/Documents/Mon-Tableau-de-Vie/index.html` pour voir le code actuel
3. Faire les modifications demandées, puis mettre à jour `CLAUDE.md` (règle en haut de ce fichier)
4. Pousser :
```bash
cd /Users/alexandramallah/Documents/Mon-Tableau-de-Vie
git add index.html CLAUDE.md
git commit -m "feat: description"
git push origin main
```
5. Incrémenter le `<title>Mon Tableau de Vie · vXX</title>` à chaque push
6. Attendre ~2 min → https://alexandramallah.github.io/Mon-Tableau-de-Vie/ est à jour
