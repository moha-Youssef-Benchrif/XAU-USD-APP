# XAU-USD-APP : XAU Radar

Application web d'une seule page (un fichier `index.html`, sans build) pour suivre l'or (XAU/USD) en scalping : calendrier économique, fenêtres de non-trading, alertes de prix, journal de trades, graphique interactif et agents IA de lecture.

L'interface est en français. Les heures s'affichent dans le fuseau choisi (Maroc par défaut) et sont converties en UTC en interne.

## Ce que fait l'application

- **Centre** : calendrier du jour (impact Fort / Moyen / Faible), cadran des événements, plan de trade du jour, brief copiable.
- **Calendrier** : vues Plan, Semaine, Mois et Radar des événements (le calendrier fourni couvre décembre 2026).
- **Alertes** : alertes de prix (au-dessus / en dessous, en pourcentage) et annonces des fenêtres de non-trading.
- **Règles de risque** : fenêtre avant / après chaque événement, perte maximale et nombre maximal de trades par jour.
- **Journal** : trades réels et en rejeu, statistiques avec intervalles de confiance, croisement trades × calendrier.
- **Graphique** : chandeliers M15 / H1 / D1 ([Lightweight Charts](https://github.com/tradingview/lightweight-charts) via CDN), légende OHLC en direct, mesure, alerte au clic, EMA 20 / EMA 50 / ATR, plein écran.
- **Fiabilité des règles** : moteur de règles (supports / résistances) évalué sur l'historique avec statut *Mesurée*, *Indicative* ou *Insuffisante*.
- **Agents IA** (Claude) : briefing de séance, coach du Journal et explication d'un événement. Ils ne s'exécutent que sur clic, lisent les données par des outils en lecture seule, et n'envoient jamais vos notes ni commentaires de trades.

## Utilisation

Ouvrez `index.html` dans un navigateur récent (ou servez le dossier avec n'importe quel serveur statique). Les données saisies restent dans le stockage local du navigateur.

Plusieurs fonctions dépendent de l'environnement d'artefact Claude dans lequel l'application est publiée, et sont absentes ou limitées en dehors : synchronisation des données de marché et du calendrier, agents IA, Google Agenda, annonces vocales et notifications du bureau. Sans cet environnement, l'application reste utilisable pour la saisie manuelle (prix, événements, journal).

Le fichier `data/xau-h1.json` (historique H1 du contrat GC=F, issu de Yahoo Finance) n'est volontairement pas inclus dans ce dépôt.

## Limites importantes

- **Ce n'est pas un conseil financier.** L'outil n'exécute aucun ordre et ne prédit pas la direction du prix.
- Les niveaux et les statistiques portent sur le **contrat à terme GC=F**, pas sur le spot XAU/USD de votre courtier, et sont **bruts de spread et de glissement**.
- Avec peu de trades, les statistiques du Journal sont indicatives : un écart entre deux groupes est surtout du hasard.
- Les agents IA peuvent se tromper : vérifiez toujours avec vos propres données.

## Licence

MIT, voir [LICENSE](LICENSE).
