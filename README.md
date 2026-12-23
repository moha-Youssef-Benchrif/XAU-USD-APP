<p align="center">
  <img src="docs/img/banner.svg" alt="XAU/RADAR : suivre l'or (XAU/USD) en scalping, sans quitter une seule page" width="100%">
</p>

<p align="center">
  <img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-f5b942?style=flat-square">
  <img alt="Un seul fichier HTML" src="https://img.shields.io/badge/application-1%20seul%20fichier%20HTML-34d399?style=flat-square">
  <img alt="Sans build" src="https://img.shields.io/badge/build-aucun-60a5fa?style=flat-square">
  <img alt="Interface en français" src="https://img.shields.io/badge/interface-fran%C3%A7ais-a78bfa?style=flat-square">
</p>

**XAU Radar** est une application web d'une seule page pour préparer et suivre des séances de scalping sur l'or (XAU/USD) : calendrier économique, fenêtres de non-trading autour des annonces, alertes de prix, journal de trades avec statistiques honnêtes, graphique interactif et agents IA de lecture.

> **Ce n'est pas un conseil financier.** L'outil n'exécute aucun ordre et ne prédit pas la direction du prix. Il aide à se préparer, à respecter ses propres règles et à mesurer ses résultats sans se raconter d'histoires.

![Le Centre de contrôle : heure, sessions, prochain catalyseur et compte à rebours](docs/img/hero.webp)

> **À propos des captures d'écran.** Elles montrent la vraie application, avec le calendrier réel fourni. Le **journal de trades, le prix saisi et les bougies du graphique sont fictifs**, générés pour la démonstration : ce ne sont ni des résultats de trading ni des données de marché.

## Sommaire

- [Ce qu'on y trouve](#ce-quon-y-trouve)
- [Agents IA](#agents-ia)
- [Fenêtres de non-trading et journal](#fenêtres-de-non-trading-et-journal)
- [Sur téléphone](#sur-téléphone)
- [Comment ça marche](#comment-ça-marche)
- [Utilisation](#utilisation)
- [Confidentialité](#confidentialité)
- [Limites importantes](#limites-importantes)
- [Licence](#licence)

## Ce qu'on y trouve

| Onglet | À quoi il sert |
|---|---|
| **Centre** | Votre journée en un coup d'œil : heure et sessions (Asie, Londres, New York), prochain catalyseur avec compte à rebours, cadran des 24 h, événements du jour, préparation et plan de trade du jour. |
| **Plan** | **Plan de la semaine** que vous saisissez vous-même, scénarios A à D calculés à partir de vos zones, **fiabilité des règles** (niveaux évalués sur l'historique), simulateur de trade et plan de travail du jour. |
| **Semaine** · **Mois** | Les sept jours côte à côte, avec export, partage, impression et Google Agenda ; vue mensuelle avec recherche (NFP, FOMC…). |
| **Radar** | Ce qui fait bouger l'or sans heure fixe : vos lectures par thème, données publiques (taux réel américain, positions COT) et réserves d'or des banques centrales. |
| **Alertes** | Alertes de prix, alertes avant événement, alertes de mouvement en pourcentage et **règles de risque**. |
| **Journal** | Trades réels et en rejeu, **import CSV**, statistiques, réaction après événement, croisement trades × calendrier. |
| **Données** | Ajout et modification des événements, synchronisation navigateur ↔ app de bureau, sauvegarde et import. |
| **Graphique** | Bougies M15, H1 et jour avec bougie vivante, alertes déplaçables, outils de dessin, infobulles et menu clic droit, événements et niveaux du plan, rejeu de séances passées. |

### Centre : les événements du jour

Chaque événement a son impact (Fort, Moyen, Faible), ses colonnes *précédent*, *prévision* et *réel*, et un signal calculé pour l'or à partir de l'écart entre le réel et la prévision. Les heures s'affichent dans le fuseau que vous choisissez (Maroc par défaut) ; le sélecteur est en haut à droite.

![Les événements du jour avec précédent, prévision, réel et le lien « Expliquer »](docs/img/centre-evenements.webp)

### Semaine

![La semaine : sept jours côte à côte et jauge de biais des données](docs/img/semaine.webp)

### Alertes et règles de risque

Les alertes se déclenchent quand l'un de vos prix saisis franchit un niveau. L'application n'a **pas de flux de prix** : vous saisissez le prix de votre plateforme. Les règles de risque affichent un bandeau pendant la fenêtre de non-trading, et rappellent votre perte maximale et votre nombre maximal de trades par jour. Ce sont des **rappels** : l'application ne bloque jamais votre plateforme.

![Règles de risque et échelle des alertes autour du prix actuel](docs/img/alertes-risque.webp)

### Plan de la semaine

Le plan d'exemple fourni ne couvre que les 8 et 9 décembre 2026. Le panneau **Plan de la semaine** (onglet Plan) vous permet de créer le vôtre pour n'importe quelle semaine.

- **Ce que vous saisissez** : la semaine (le lundi), un prix de référence, vos zones de support et de résistance (12 au plus, chacune avec une note facultative) et quelques marges : marge d'entrée (3 $ par défaut), marge de stop (10 $), nombre de trades par jour (3), nombre de trades un jour d'annonce Fort (2) et multiplicateur de risque ce jour-là (×0,5).
- **Ce que l'application en déduit** : pour chaque jour du lundi au vendredi, les scénarios **A** (achat sur support), **B** (vente sur résistance), **C** (cassure haussière) et **D** (cassure baissière), avec entrée, stop et objectif. Pour A et B, l'objectif est la zone opposée la plus proche, ou 1,5 R si elle est trop proche de l'entrée (le texte du scénario le dit) ; pour C et D, c'est 1,5 R. Les jours d'annonce Fort du calendrier reçoivent une limite de trades réduite, un risque réduit et des règles « avant » et « après » ; les tâches du jour sont générées avec les heures de ces annonces.
- **Partout dans l'application** : le plan alimente le Centre (tâches du jour), le simulateur (préréglages A à D), les niveaux tracés sur le graphique, le bouton « Appliquer ces règles » et l'agent « Lecture du graphique ».
- **Renouvellement** : quand le plan expire (vendredi 22 h UTC), l'avis d'expiration propose **Renouveler le plan**. Les zones de la semaine précédente sont reprises mais marquées « à vérifier » ; si vous ne les modifiez pas, un second clic sur Enregistrer est nécessaire.
- **Zones proposées** : le bouton « Proposer des zones depuis le graphique » calcule, à partir des bougies H1 du graphique, jusqu'à 3 résistances et 3 supports (sommets et creux locaux regroupés, avec le nombre de touches). Ce sont des suggestions calculées par du code, à valider par vous ; elles ne sont pas des recommandations.
- **Retour** : « Revenir au plan d'exemple » supprime votre plan, avec un bouton Annuler.

### Import CSV dans le Journal

Le panneau **Importer des trades (CSV)** (onglet Journal) charge l'historique de votre courtier ou un export de cette application, sans supposer le format de votre courtier.

- **Source** : un fichier (2 Mo au plus) ou le contenu collé (2 000 lignes au plus). Séparateur virgule, point-virgule ou tabulation, détecté automatiquement.
- **Colonnes** : proposées d'après les en-têtes (français et anglais), puis modifiables. Date, sens, entrée, sortie et **résultat en $** sont obligatoires ; heure, stop, note et « plan respecté » sont facultatifs. Le calcul du résultat à partir des lots n'est pas fait.
- **Nombres et dates** : `4210,50`, `4 210.5`, `1.234,50` et `(20)` pour une perte sont compris. Un nombre ambigu comme `1,234` est **refusé** plutôt que deviné ; une date comme `08/12/2026` est refusée tant que vous n'avez pas choisi l'ordre jour/mois ou mois/jour. Les heures du fichier sont lues dans le fuseau d'affichage de l'application.
- **Aperçu avant import** : nombre de trades prêts, résultat net du fichier (à comparer avec votre relevé), doublons ignorés, lignes refusées avec leur raison.
- **Doublons** : un trade déjà présent (même heure, sens, entrée et sortie) est ignoré, donc réimporter le même fichier n'ajoute rien.
- **Annulation** : l'import s'annule d'un clic. L'export CSV du Journal se ré-importe tel quel (les trades de rejeu sont omis).

### Graphique

Bougies, légende OHLC en direct qui suit la souris, outil de mesure, **alerte au clic**, EMA 20, EMA 50, ATR 14, plein écran. Le graphique utilise [Lightweight Charts](https://github.com/tradingview/lightweight-charts) chargé depuis un CDN.

**En direct**
- Une **bougie vivante** se met à jour à chaque prix que vous saisissez (M15 et H1, axe aligné sur votre prix). Un badge indique la **fraîcheur** des données et un compte à rebours donne le temps restant avant la clôture de la bougie.
- Les données du graphique sont rafraîchies plus souvent par la tâche planifiée (toutes les heures en séance, du lundi au vendredi, au lieu de trois fois par jour : cela consomme davantage du quota de tâches).

**Interactif**
- **Glisser une alerte** : saisissez la ligne d'une alerte active et déplacez-la. Une confirmation est demandée avant tout changement ; la direction de l'alerte est recalculée si le prix passe de l'autre côté.
- **Outils de dessin** : ligne horizontale, ligne de tendance, rectangle. On les crée au clic ou en glissant, on les sélectionne, on les déplace par le corps ou par une extrémité, on les supprime avec Suppr (annulation possible), et « Mes tracés » les masque. Jusqu'à 60 tracés, enregistrés dans le navigateur.
- **Infobulles et clic** : survolez un repère d'événement ou un niveau du plan pour voir le détail ; un clic ouvre l'événement dans le Centre ou le niveau dans le Plan (plusieurs événements sur la même bougie : un petit menu). Sur mobile, un appui affiche le menu d'informations.
- **Menu clic droit / appui long** : créer une alerte ici, tracer une ligne horizontale ici, mesurer à partir d'ici, copier le prix, supprimer le tracé survolé.

Limites de cette partie : la bougie vivante n'est construite qu'à partir des prix que **vous** saisissez (ce n'est pas un flux temps réel) ; les tracés sont mémorisés sur l'échelle du contrat GC=F, donc affichés décalés si l'axe n'est pas aligné sur votre prix ; leur création n'est pas accessible au clavier ; le rejeu désactive le menu et le dessin.

![Graphique H1 avec alertes, niveaux du plan, repère d'événement, EMA 20 et EMA 50](docs/img/graphique.webp)

## Agents IA

Quatre agents, fondés sur Claude, lisent vos données **uniquement quand vous cliquez**, par des outils **en lecture seule**.

| Agent | Où | Ce qu'il fait |
|---|---|---|
| **Briefing de séance** | Centre | Résume les événements du jour, vos règles de risque, votre plan et votre prix. |
| **Coach du Journal** | Journal | Dit ce que vos chiffres permettent de conclure, et surtout ce qu'ils ne permettent pas encore de conclure. |
| **Explication d'un événement** | Lien « Expliquer » sur chaque événement | Explique l'événement, pourquoi il compte pour l'or, ce qu'il faut regarder, et comment il touche vos règles. |
| **Lecture du graphique** | Graphique | Décrit la période affichée (15 min, 1 h ou jour) : clôture par rapport aux EMA 20 et 50, ATR 14, plage récente, niveaux du plan et alertes les plus proches, avec leur distance en dollars et en multiples d'ATR. Les indicateurs sont **calculés par l'application**, pas par le modèle. |

![Le panneau du briefing de séance, avant de lancer l'agent : ce que Claude peut lire](docs/img/agents-briefing.webp)

![Le panneau « Lecture du graphique » après une lecture (texte de démonstration)](docs/img/agents-graphique.webp)

> Le texte de cette seconde capture est une **démonstration écrite à la main** pour montrer la mise en page : ce n'est pas une sortie de Claude.

```mermaid
sequenceDiagram
  actor T as Trader
  participant P as Page (index.html)
  participant C as Claude (sample)
  T->>P: Clic sur « Générer le briefing »
  P->>C: Consignes strictes + outils en lecture seule
  loop Au besoin
    C->>P: Appel d'un outil (ex. get_events)
    P-->>C: JSON réduit, sans vos notes
  end
  C-->>P: Texte en continu
  P-->>T: Affichage sûr (texte seul, jamais de HTML)
  Note over T,P: Arrêt possible à tout moment
```

**Garde-fous** (vérifiés par des tests automatiques) :

- Rien ne part au chargement de la page : une demande ne se lance qu'au clic, et vous pouvez l'arrêter.
- Les outils ne renvoient **jamais** vos notes, vos commentaires de trades, les notes de vos alertes, vos scénarios écrits ni les trades de rejeu.
- Les consignes interdisent d'inventer des chiffres, de prédire la direction du prix, de conseiller un achat ou une vente, et obligent à citer l'outil d'où vient chaque chiffre, à donner le nombre de trades et le statut de fiabilité.
- Le texte du modèle est affiché comme du **texte** : aucun HTML n'est interprété.
- L'agent ne peut ni passer d'ordre, ni modifier une donnée de l'application.

> Un agent peut se tromper. Le panneau le rappelle, et rien ne remplace la vérification avec vos propres données. Les agents utilisent le compte Claude de la personne qui clique.

## Fenêtres de non-trading et journal

L'application part d'une idée simple : **ne pas trader dans la fenêtre d'une annonce Forte** (par défaut 5 minutes avant, 2 minutes après, réglable), puis **mesurer** si vos trades pris pendant les annonces se comportent autrement que les autres.

![Frise du temps autour d'un événement Fort : fenêtre de non-trading, zone autour, zone au calme](docs/img/fenetre-evenement.svg)

Le bloc « Vos trades et le calendrier économique » classe chaque trade réel et compare les groupes, **avec des intervalles de confiance** et un statut de fiabilité :

```mermaid
flowchart TD
  A["Trade du Journal"] --> B{"Dans la couverture<br/>du calendrier ?"}
  B -- non --> X["Écarté"]
  B -- oui --> C{"Dans la fenêtre d'un<br/>événement Fort ?"}
  C -- oui --> D["Dans la fenêtre"]
  C -- non --> E{"À moins de 60 min<br/>d'un événement ?"}
  E -- oui --> F["Autour"]
  E -- non --> G["Au calme"]
  F --> H["Hors fenêtre"]
  G --> H
```

![Statistiques du Journal : trades, réussite, résultat net, facteur de profit, R moyen](docs/img/journal-stats.webp)

![Journal × calendrier : trades dans la fenêtre, autour et au calme, avec intervalle de confiance et statut](docs/img/journal-calendrier.webp)

**Statuts de fiabilité :** *Mesurée* dès 30 trades, *Indicative* dès 10, *Insuffisante* en dessous. Avec peu de trades, un écart entre deux groupes est surtout du hasard : l'application refuse de comparer deux groupes tant qu'il n'y a pas au moins 10 trades de chaque côté.

## Sur téléphone

L'interface s'adapte aux petits écrans, avec des zones tactiles agrandies.

![XAU Radar sur téléphone : Centre, Journal et Graphique](docs/img/mobile.webp)

## Comment ça marche

Tout tourne dans le navigateur : pas de serveur à installer. Vos données (trades, alertes, prix, réglages) restent dans le **stockage local** du navigateur. Certaines fonctions dépendent en plus de l'environnement d'artefact Claude dans lequel l'application est publiée.

```mermaid
flowchart LR
  subgraph NAV["Votre navigateur"]
    APP["index.html<br/>(application d'une seule page)"]
    LS[("Stockage local<br/>trades, alertes, prix, réglages")]
  end
  CDN["Lightweight Charts<br/>(CDN)"]
  subgraph CLA["Environnement d'artefact Claude (optionnel)"]
    DB[("db : calendrier, contrat GC=F,<br/>archives H1")]
    SAMPLE["sample : agents IA"]
    MCP["mcp : Google Agenda"]
    VOIX["tts / desktop :<br/>voix et notifications"]
  end
  TASKS["Tâches planifiées"]
  APP <--> LS
  APP --> CDN
  APP <--> DB
  APP --> SAMPLE
  APP --> MCP
  APP --> VOIX
  TASKS -->|"écrivent"| DB
```

## Utilisation

1. Téléchargez `index.html` (ou clonez ce dépôt) et ouvrez-le dans un navigateur récent. Un serveur statique n'est pas obligatoire : `python3 -m http.server` suffit si vous préférez.
2. Saisissez votre prix dans **Alertes** pour activer les alertes de prix.
3. Réglez vos **règles de risque** (fenêtre, perte maximale, trades maximum).
4. Consignez vos trades dans le **Journal**, avec l'événement lié, pour voir apparaître les statistiques.

Hors de l'environnement Claude, la synchronisation des données de marché et du calendrier, les agents IA, Google Agenda, les annonces vocales et les notifications du bureau sont absents ou limités. La saisie manuelle (prix, événements, journal) reste pleinement utilisable.

Le fichier `data/xau-h1.json` (historique H1 du contrat GC=F, issu de Yahoo Finance) n'est volontairement **pas inclus** dans ce dépôt.

## Confidentialité

- Vos trades, alertes et réglages restent dans votre navigateur.
- Les agents IA n'envoient des données qu'au clic, par outils en lecture seule, et jamais vos notes, commentaires de trades ou scénarios.
- L'application charge des ressources externes : Lightweight Charts (CDN `unpkg.com`) et des polices Google Fonts.

## Limites importantes

- Les niveaux et les statistiques portent sur le **contrat à terme GC=F**, pas sur le spot XAU/USD de votre courtier. Un écart (*basis*) existe et varie.
- Les résultats du Journal sont **bruts de spread et de glissement**.
- Le calendrier fourni couvre **décembre 2026**, et le plan d'exemple inclus ne couvre que les **8 et 9 décembre 2026**. Au-delà, créez votre plan dans le panneau Plan de la semaine et ajoutez vos événements dans l'onglet Données.
- L'import CSV ne devine pas : un nombre ou une date ambigus sont refusés, et un nombre comme `1,234` non guillemeté dans un CSV à virgules décale les colonnes (l'aperçu le montre). Les trades importés sont marqués « plan respecté » selon votre choix ou le fichier, sans que l'application puisse le vérifier.
- Les prix du plan de la semaine se saisissent dans l'échelle du **contrat GC=F** affichée sur le graphique, pas celle de votre courtier. Votre plan est enregistré **dans le navigateur** : il n'entre pas dans la sauvegarde de l'onglet Données et ne passe pas d'un appareil à l'autre. Les scénarios sont de l'arithmétique sur vos zones, pas des prévisions.
- Avec peu de trades, tout est indicatif. Essayer plusieurs fenêtres puis garder la plus flatteuse est un piège statistique : fixez la fenêtre d'abord, regardez ensuite.
- Les agents IA peuvent se tromper.

## Licence

MIT, voir [LICENSE](LICENSE).
