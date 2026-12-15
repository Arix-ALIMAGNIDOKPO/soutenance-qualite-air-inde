<!-- .slide: class="cover" -->

<h1>Suivi et prévision<br>de la qualité de l'air</h1>

<p class="cover-sub">dans les grandes villes indiennes, 2015-2020</p>

<p class="cover-ctx">Projet d'analyse de données · Master Informatique</p>

<p class="byline"></p>

Note: 10 s. Se présenter rapidement, annoncer le sujet : 26 villes indiennes, cinq ans et demi de mesures quotidiennes, quatre questions et un tableau de bord.

---

### Au programme

1. Données et prétraitement
2. Quatre questions, quatre réponses
3. Démonstration du tableau de bord
4. Limites et recommandations

Note: 10 s. Annoncer le fil : d'abord la mission et les questions, puis les données, les réponses, la démonstration et pour finir ce que nous recommandons.

---

### La mission

<p class="center">Une agence environnementale (fictive) veut comprendre la pollution de l'air de 26 grandes villes indiennes et disposer d'un outil simple de suivi et d'alerte.</p>

<div class="kpis" style="--n:4">
<div class="kpi t1"><span class="v">26</span><span class="l">villes suivies</span></div>
<div class="kpi t2"><span class="v">12</span><span class="l">polluants et l'indice AQI</span></div>
<div class="kpi t3"><span class="v">5,5 ans</span><span class="l">de mesures quotidiennes, de janvier 2015 à juillet 2020</span></div>
<div class="kpi t4"><span class="v">29 531</span><span class="l">journées de mesure, toutes villes confondues</span></div>
</div>

<p class="src">Données publiques du Central Pollution Control Board (CPCB), diffusées sur Kaggle : <i>Air Quality Data in India</i></p>

Note: 35 s. Le commanditaire n'est pas technicien : il attend des résultats interprétables. Les données viennent de l'agence nationale indienne de contrôle de la pollution. Une ligne = une ville et un jour.

---

### Quatre questions

<div class="qgrid">
<div class="qcard t1 fragment fade-up"><i class="ico ico-map"></i><div><span class="k">1 · Les villes</span><span class="q">Les villes se regroupent-elles selon une logique géographique, économique ou statistique ? Combien de profils ?</span></div></div>
<div class="qcard t3 fragment fade-up"><i class="ico ico-chart-line"></i><div><span class="k">2 · L'évolution</span><span class="q">La série du PM2.5 est-elle stationnaire ? Quelle transformation appliquer, et pourquoi ?</span></div></div>
<div class="qcard t2 fragment fade-up"><i class="ico ico-trending-up"></i><div><span class="k">3 · La prévision</span><span class="q">Quel modèle de prévision retenir, et fait-il mieux qu'un modèle naïf ?</span></div></div>
<div class="qcard t4 fragment fade-up"><i class="ico ico-triangle-alert"></i><div><span class="k">4 · Les anomalies</span><span class="q">Quels pics sont détectés comme anomalies, et la détection est-elle exploitable ?</span></div></div>
</div>

<p class="center small fragment">Objectif : des réponses chiffrées, et un tableau de bord lisible par un non-spécialiste.</p>

Note: 40 s. Faire apparaître les questions une par une. Le PM2.5 (particules fines) sert de fil rouge : c'est le polluant le plus nocif et celui qui pèse le plus dans l'indice AQI.

---

<!-- .slide: class="section" -->

## 1. Données et prétraitement

---

### Des données imparfaites

<div class="split">
<div><img src="img/figures/manquants_ville_variable.png" alt="Carte de chaleur des valeurs manquantes par ville et par polluant"><p class="src">Part de valeurs manquantes par ville et par polluant</p></div>
<div><ul>
<li><strong>24,8 %</strong> de valeurs manquantes</li>
<li><strong>34</strong> couples ville × polluant jamais mesurés, surtout les composés organiques</li>
<li><strong>Des erreurs de capteur</strong> : à Ahmedabad, le CO recopie le NO 1 317 jours sur 1 400</li>
<li><strong>Un réseau qui change</strong> : Delhi passe de 10 à 37 stations, 15 villes n'en ont qu'une</li>
</ul></div>
</div>

Note: 50 s. Les manques ne sont pas aléatoires par ville : c'est souvent tout un appareil (colonnes foncées) ou toute une station (lignes foncées, Mumbai) qui manque. Les tests montrent des manques plutôt liés à la ville et à l'année qu'au niveau de pollution (pas d'indice de MNAR).

---

### Exclure l'impossible, garder les vrais pics

| Problème repéré | Décision |
|---|---|
| 11 478 zéros exacts : appareils à l'arrêt | convertis en valeurs manquantes |
| CO d'Ahmedabad recopié du NO | CO et AQI d'Ahmedabad exclus |
| PM2.5 supérieur au PM10 (256 jours), physiquement impossible | les deux mesures exclues |
| AQI au-delà de 500, fin de l'échelle (543 jours) | plafonné à 500, le jour est gardé |
| Trous de 1 à 3 jours | interpolation linéaire (4 508 valeurs) |

<p class="center small fragment">Bilan : 1,1 % des mesures exclues, 1,5 % imputées. Les pics réels, comme Diwali ou les brûlis, sont conservés.</p>

Note: 60 s. Principe : on n'exclut que l'impossible ou l'erreur de mesure, jamais un pic parce qu'il est fort (les 131 jours d'AQI hors échelle hors Ahmedabad sont de vrais épisodes extrêmes, PM2.5 médian 392). Imputation : testée en masquant 3 899 vraies valeurs ; l'interpolation linéaire fait 20,8 % d'erreur, contre 25,6 % pour le KNN et 47,1 % pour la moyenne saisonnière (annexe). Les valeurs imputées servent au tableau de bord mais sont retirées des séries temporelles et de la détection.

---

### Un projet reproductible

<div class="steps">
<div class="step s1"><i class="ico ico-eraser"></i>Prétraitement<small>mesures.csv</small></div>
<div class="step s2"><i class="ico ico-map"></i>Villes<small>villes.csv</small></div>
<div class="step s3"><i class="ico ico-chart-line"></i>Séries<small>decomposition.csv</small></div>
<div class="step s4"><i class="ico ico-trending-up"></i>Prévision<small>previsions.csv</small></div>
<div class="step s5"><i class="ico ico-triangle-alert"></i>Anomalies<small>anomalies.csv</small></div>
<div class="step s6"><i class="ico ico-layout-dashboard"></i>Tableau de bord<small>Power BI</small></div>
</div>

<p class="center small">Une commande, <span class="cmd">python run_all.py</span>, relance les cinq notebooks et régénère toutes les tables lues par le tableau de bord.</p>

Note: 25 s. Un notebook par étape, les fonctions dans src/, les tables finales dans data/processed/. Le dépôt est versionné, avec une branche par partie fusionnée par pull request.

---

<!-- .slide: class="section" -->

## 2. Quatre questions, quatre réponses

---

#### Question 1 / 4

### Trois profils de villes

<div class="split">
<div><img src="img/figures/groupes_villes.png" alt="Projection des 18 villes sur les deux premiers axes de l'ACP, colorées par groupe"><p class="src">18 villes, profils de 2019 sur les deux premiers axes de l'ACP (66 % de l'information)</p></div>
<div><ul class="profiles">
<li><span class="dot" style="background:var(--gange)"></span><span class="name">Plaine du Gange</span><span class="val">Delhi, Gurugram, Kolkata, Lucknow, Patna : 94,7 µg/m³ de PM2.5</span></li>
<li><span class="dot" style="background:var(--mines)"></span><span class="name">Villes minières</span><span class="val">Brajrajnagar, Talcher : 53,7 µg/m³, CO et SO2 élevés</span></li>
<li><span class="dot" style="background:var(--autres)"></span><span class="name">Autres villes</span><span class="val">11 villes, surtout du Sud et des côtes : 41,2 µg/m³</span></li>
</ul></div>
</div>

Note: 45 s. Chaque ville est résumée par la moyenne et l'écart-type de 5 polluants en 2019, standardisés. Axe 1 : niveau général de pollution. Axe 2 : type de pollution, le CO (charbon) contre l'ozone et le NO2 (trafic). K-means à 3 groupes : silhouette maximale (0,313) ; un 4e groupe ne ferait qu'isoler Patna.

---

<!-- .slide: class="dense" -->

#### Question 1 / 4

### D'abord la géographie, puis l'économie

<div class="answer-box"><span class="k">Réponse :</span> trois profils distincts, séparés d'abord par la géographie, puis par l'activité minière.</div>

- <i class="ico ico-map-pin t1"></i> **Géographie** : la plaine du Gange, loin de la mer, se détache ; les 4 villes côtières sont dans le groupe le moins pollué <!-- .element: class="fragment" -->
- <i class="ico ico-layers t1"></i> **Économie** : les mines de charbon d'Odisha forment un profil à part ; l'industrie seule ne suffit pas (Mumbai, Chennai) <!-- .element: class="fragment" -->
- <i class="ico ico-check t1"></i> **Pas un artefact** : K-means et classification de Ward donnent les mêmes groupes, inchangés par 4 tests de robustesse <!-- .element: class="fragment" -->

Note: 40 s. Tests de robustesse : ajout des PM10, seuil de couverture à 70 %, année 2018, retrait de Patna ; indice de Rand ajusté de 1 à chaque fois. L'analyse discriminante reclasse 17 villes sur 18 en validation croisée.

---

#### Question 2 / 4

### Une saison très marquée à Delhi

<div class="split">
<div><img src="img/figures/decomposition_delhi.png" alt="Décomposition MSTL du PM2.5 à Delhi"><p class="src">Delhi : série observée, tendance, saison annuelle et résidu (décomposition MSTL)</p></div>
<div><ul>
<li><strong>Novembre</strong> : PM2.5 multiplié par 2,15 ; <strong>août</strong> : par 0,43</li>
<li>À Chennai, ville côtière, la saison est faible (de 1,33 à 0,73)</li>
<li><strong>Tendance</strong> : environ −5 µg/m³ par an, significative au seuil de 10 % seulement</li>
<li><strong>Confinement</strong> : −25 % à Delhi et −36 % à Chennai en avril 2020</li>
</ul></div>
</div>

Note: 45 s. Delhi (Nord, plaine du Gange) et Chennai (côte sud-est) : deux villes suivies depuis 2015, aux climats opposés. Modèle multiplicatif, car l'écart-type de chaque mois croît avec sa moyenne. Hiver : air froid et stable, brûlis, chauffage ; été : la mousson lave l'air. Une partie de la baisse à Delhi vient du changement de réseau de stations.

---

#### Question 2 / 4

### La série n'est pas stationnaire

<div class="answer-box"><span class="k">Réponse :</span> non. Trois transformations la rendent stationnaire, sans différenciation.</div>

| Transformation | Pourquoi |
|---|---|
| Logarithme | la variance augmente avec le niveau |
| Retrait des saisons | la moyenne dépend de la période de l'année |
| Retrait de la tendance | le niveau baisse lentement, avec une rupture en 2020 |

<p class="center small fragment">Test ADF : pas de racine unitaire, donc pas besoin de différencier. Test de Zivot-Andrews : rupture fin février 2020 à Delhi, fin mars à Chennai.</p>

Note: 40 s. Trois tests : ADF (hypothèse : racine unitaire), KPSS (hypothèse inverse : stationnarité), Zivot-Andrews (ADF avec une rupture). La série brute passe les tests à Delhi, mais à tort : ils ne voient pas une saison fixe sur 5,5 cycles. Le résidu est stationnaire dans les deux villes. Candidats transmis à la prévision : ARIMA(1, 0, 0) à Delhi, ARIMA(1, 0, 1) à Chennai.

---

#### Question 3 / 4

### Prévoir le PM2.5 de 1 à 7 jours

<p class="center small">Validation à origine glissante sur 2019 : chaque jour, le modèle ne voit que le passé et prévoit les 7 jours suivants.</p>

<img class="fig" src="img/figures/mae_par_horizon.png" alt="Erreur absolue moyenne par horizon des quatre modèles, Delhi et Chennai, 2019">

<p class="src">Persistance : « demain comme aujourd'hui ». Naïf saisonnier : « comme il y a 7 jours ». ARIMA(1, 1, 2) sur le logarithme. Holt-Winters quotidien.</p>

Note: 45 s. 371 origines, du 25 décembre 2018 au 30 décembre 2019. Ordre choisi sur les données jusqu'à fin 2018 seulement (AIC et BIC). Coefficients réestimés chaque lundi. Pourquoi d = 1 alors que la question 2 conclut à l'absence de racine unitaire : la décomposition utilise des fenêtres centrées, donc des jours futurs, interdits en validation glissante ; l'essai sans différenciation fait moins bien aux horizons longs.

---

#### Question 3 / 4

### L'ARIMA bat la persistance

<div class="answer-box"><span class="k">Réponse :</span> un ARIMA(1, 1, 2) sur le logarithme, le meilleur des quatre modèles dans les deux villes et à tous les horizons.</div>

<div class="kpis">
<div class="kpi t1"><span class="v">−17 %</span><span class="l">d'erreur à 7 jours à Delhi : 44 µg/m³ contre 53 pour la persistance</span></div>
<div class="kpi t3"><span class="v">−28 %</span><span class="l">d'erreur à 7 jours à Chennai : 15 µg/m³ contre 21</span></div>
<div class="kpi t4"><span class="v">≈ 0 %</span><span class="l">à 1 jour à Delhi : la persistance est presque aussi bonne</span></div>
</div>

<p class="center small fragment">Limite : l'intervalle à 95 % ne contient la mesure que 87 à 92 % du temps.</p>

Note: 40 s. Le gain grandit avec l'horizon : à J+4, −12,6 % à Delhi et −21,6 % à Chennai. Holt-Winters est entre les deux. Le naïf saisonnier est le moins bon : l'effet du jour de la semaine (± 3 à 4 %) est trop faible. Pendant le confinement, à Chennai, l'ARIMA fait moins bien que la persistance à J+4 et J+7 : fenêtres petites, pas de test de significativité.

---

#### Question 4 / 4

### Repérer les pics anormaux

<p class="center small">Chaque jour, le PM2.5 est comparé aux 30 jours précédents. Seul le passé sert : la méthode peut tourner en temps réel.</p>

<img class="fig" src="img/figures/alertes.png" alt="PM2.5 de Delhi et Chennai en 2018 et 2019 avec les alertes et les fenêtres de Diwali et des brûlis">

<p class="src">Delhi et Chennai, 2018-2019 : alertes du z-score glissant (points rouges), Diwali et brûlis agricoles (bandes)</p>

Note: 40 s. Deux méthodes comparées : le z-score (moyenne, écart-type) et sa version robuste (médiane, écart absolu médian), sur 14, 30 ou 60 jours, avec des seuils de 2 à 3. Évaluation sur cinq villes du Nord et Chennai, avec une liste d'événements : Diwali, brûlis du 15 octobre au 30 novembre, confinement. Réglage retenu : méthode robuste, 30 jours, seuil 3.

---

#### Question 4 / 4

### Diwali retrouvé 18 fois sur 22

<div class="answer-box"><span class="k">Réponse :</span> oui, en partie. La détection retrouve les fêtes, mais ses alertes restent à vérifier une par une.</div>

<div class="kpis">
<div class="kpi t1"><span class="v">82 %</span><span class="l">des Diwali retrouvés (18 sur 22), contre 32 % par hasard</span></div>
<div class="kpi t3"><span class="v">≈ 19</span><span class="l">alertes par an et par ville</span></div>
<div class="kpi t4"><span class="v">× 1,5 à 3,2</span><span class="l">plus d'alertes pendant les brûlis, à Delhi et Gurugram</span></div>
</div>

<p class="center small fragment">Le confinement n'est pas détecté : c'est une baisse, et la méthode ne cherche que les hausses.</p>

<p class="center small fragment">70 à 92 % des alertes tombent hors des événements connus : un majorant des fausses alertes, la liste d'événements étant courte.</p>

Note: 40 s. Le « hasard » : la même proportion calculée sur des fenêtres de 4 jours à la même période de l'année, sans Diwali ; la détection repère donc la fête et pas seulement la saison. Le seuil fixe de 60 µg/m³ (norme indienne sur 24 h) retrouve tous les Diwali mais déclenche environ 220 alertes par an et par ville. Exemple d'alerte hors liste : Bhogi à Chennai, les 13 janvier 2018 et 14 janvier 2020.

---

<!-- .slide: class="section" -->

## 3. Démonstration du tableau de bord

---

### Une page par question

<div class="dash">
<figure><img src="img/dashboard/01_ou_agir.png" alt="Page Où agir"><figcaption><b>Où agir ?</b> Les villes et leurs profils</figcaption></figure>
<figure><img src="img/dashboard/02_quand_agir.png" alt="Page Quand agir"><figcaption><b>Quand agir ?</b> Saisons et dépassements</figcaption></figure>
<figure><img src="img/dashboard/03_quels_pics_surveiller.png" alt="Page Quels pics surveiller"><figcaption><b>Quels pics surveiller ?</b> Anomalies et causes</figcaption></figure>
<figure><img src="img/dashboard/04_anticiper.png" alt="Page Anticiper"><figcaption><b>Anticiper</b> Prévision à 7 jours</figcaption></figure>
</div>

Note: 2 min 30 au total pour la démonstration. Faire la démonstration en direct dans Power BI Desktop. En cas de problème, flèche du bas : une capture par page. La carte (Azure Maps) ne s'affiche qu'une fois connecté à un compte Power BI : se connecter avant la soutenance.

--

### Où agir ?

<img class="shot" src="img/dashboard/01_ou_agir.png" alt="Page Où agir du tableau de bord">

<p class="center small">17 villes sur 23 dépassent la norme annuelle de 40 µg/m³ ; la plaine du Gange est 2,3 fois plus polluée que les autres villes.</p>

Note: Montrer le filtre par profil de ville, et la lecture des profils en bas à droite.

--

### Quand agir ?

<img class="shot" src="img/dashboard/02_quand_agir.png" alt="Page Quand agir du tableau de bord">

<p class="center small">À Delhi, 72 % des jours dépassent le seuil journalier de 60 µg/m³ ; novembre atteint 5,6 fois le niveau d'août.</p>

Note: Changer de ville (Chennai) et de polluant pour montrer l'interactivité. La tendance de fond vient de la décomposition de la question 2.

--

### Quels pics surveiller ?

<img class="shot" src="img/dashboard/03_quels_pics_surveiller.png" alt="Page Quels pics surveiller du tableau de bord">

<p class="center small">À Delhi, 86 pics anormaux, dont 59 % en octobre et novembre ; 48 % tombent pendant un événement connu.</p>

Note: Filtrer une année, survoler un pic : la cause probable apparaît (brûlis, Diwali, confinement ou aucun événement connu).

--

### Anticiper

<img class="shot" src="img/dashboard/04_anticiper.png" alt="Page Anticiper du tableau de bord">

<p class="center small">À Delhi, avec 3 jours d'avance, 88 % des dépassements de 2019 sont annoncés (215 sur 243), pour 34 fausses alertes.</p>

Note: Changer l'échéance de 1 à 7 jours : le gain sur la persistance grandit. L'info-bulle donne la fourchette à 95 %, un peu trop étroite.

---

<!-- .slide: class="section" -->

## 4. Limites et recommandations

---

<!-- .slide: class="dense" -->

### Les limites

- <i class="ico ico-radio-tower t4"></i> **Les stations** : un réseau qui change, et 15 villes sur 26 mesurées par une seule station <!-- .element: class="fragment" -->
- <i class="ico ico-cloud-rain t4"></i> **Pas de météo** : le vent, la pluie et le froid pèsent autant que les émissions <!-- .element: class="fragment" -->
- <i class="ico ico-house t4"></i> **2020 atypique** : le confinement crée une rupture que les modèles ignorent <!-- .element: class="fragment" -->
- <i class="ico ico-eraser t4"></i> **Le nettoyage** : la règle « PM2.5 > PM10 » a retiré quelques vrais pics, dont le lendemain de Diwali 2017 à Delhi <!-- .element: class="fragment" -->
- <i class="ico ico-sparkles t4"></i> **Peu d'événements** : 22 Diwali pour régler et évaluer la détection <!-- .element: class="fragment" -->

Note: 50 s. Delhi : la série officielle est 5 % plus basse que celle des stations historiques, 11 % en 2018, l'année du passage à 37 stations ; une partie de la baisse mesurée vient du réseau, pas de l'air. Sans météo, on ne peut pas séparer l'effet du temps de celui des émissions, ni attribuer une alerte à une source.

---

<!-- .slide: class="dense" -->

### Nos recommandations

1. **Où** : concentrer l'effort sur les villes de la plaine du Gange <!-- .element: class="fragment" -->
2. **Quand** : renforcer la surveillance d'octobre à janvier, saison des brûlis, de Diwali et de l'hiver <!-- .element: class="fragment" -->
3. **Anticiper** : diffuser la prévision à 7 jours, en signalant que sa fourchette est un peu étroite <!-- .element: class="fragment" -->
4. **Vérifier** : traiter chaque alerte comme un signal à confirmer, et enrichir la liste d'événements <!-- .element: class="fragment" -->
5. **Compléter** : ajouter les données météo et suivre les changements du réseau de stations <!-- .element: class="fragment" -->

Note: 50 s. Chaque recommandation renvoie à une page du tableau de bord : Où agir, Quand agir, Anticiper, Quels pics surveiller. La liste d'événements pourrait inclure les autres fêtes (Nouvel An, Bhogi, Holi), les tempêtes de poussière et les feux détectés par satellite.

---

<!-- .slide: class="statement" -->

#### Si vous ne retenez qu'une chose

## La plaine du Gange, en hiver

C'est là et à ce moment que la pollution se concentre, et la prévision à 7 jours permet de s'y préparer. <!-- .element: class="fragment" -->

Note: 15 s. Conclure calmement, puis passer aux questions.

---

<!-- .slide: class="section" -->

## Merci ! Des questions ?

Note: Annexes en dessous (flèche du bas) pour répondre aux questions : synthèse des réponses, choix de l'imputation, prévision en novembre 2019, réglage de la détection.

--

### Annexe : les quatre réponses

| Question | Réponse |
|---|---|
| 1. Les villes | 3 profils : plaine du Gange, villes minières, autres villes ; logique géographique puis économique |
| 2. La stationnarité | non stationnaire ; logarithme, retrait des saisons et de la tendance, sans différenciation |
| 3. La prévision | ARIMA(1, 1, 2) sur le logarithme : −17 % (Delhi) et −28 % (Chennai) d'erreur à 7 jours |
| 4. Les anomalies | méthode robuste sur 30 jours : 18 Diwali sur 22, environ 19 alertes par an et par ville |

--

### Annexe : choix de l'imputation

<img class="fig" src="img/figures/erreur_imputation.png" alt="Erreur des méthodes d'imputation selon la longueur du trou">

<p class="center small">3 899 vraies valeurs masquées puis reconstituées : l'interpolation linéaire fait la plus petite erreur pour les trous de 1 à 3 jours.</p>

--

### Annexe : la prévision en novembre 2019

<img class="fig" src="img/figures/arima_delhi_novembre_2019.png" alt="Prévisions ARIMA à 1 et 7 jours à Delhi en novembre 2019 avec l'intervalle à 95 %">

<p class="center small">Le mois le plus difficile à Delhi : à 1 jour, la prévision suit les pics avec un jour de retard ; à 7 jours, elle reste proche d'un niveau moyen.</p>

--

### Annexe : régler la détection

<img class="fig" src="img/figures/compromis_detection.png" alt="Diwali retrouvés en fonction du nombre d'alertes par an et par ville">

<p class="center small">Plus le seuil baisse, plus on retrouve de Diwali, mais plus les alertes sont nombreuses ; la fenêtre de 60 jours signale aussi la remontée d'automne.</p>
