Écho méthodologique — Universal Brain Model (UBM)

Statut : note exploratoire de recherche
Projet : Panpsychisme informationnel — Formalisation dynamique
Nature : rapprochement méthodologique, sans équivalence théorique ni conclusion ontologique.

---

1. Objet de cette note

Les travaux sur le Universal Brain Model (UBM), développés par des chercheurs de Meta FAIR, ouvrent une piste de comparaison avec certaines questions explorées dans ce dépôt : la représentation de l'information, les invariants entre configurations, la transformation des états et la dépendance au contexte.

L'objectif n'est pas d'intégrer les conclusions de l'UBM à notre modèle, ni de prétendre que ces recherches démontrent le panpsychisme.

Il s'agit plutôt d'identifier un terrain commun : comment extraire une structure informationnelle relativement stable à partir de manifestations physiques différentes ?

2. Ce qu'est l'UBM

L'UBM est un modèle de fondation destiné à apprendre des représentations communes de l'activité cérébrale à partir de plusieurs modalités de mesure :

- EEG : électroencéphalographie ;
- MEG : magnétoencéphalographie ;
- iEEG : électroencéphalographie intracrânienne ;
- fMRI : imagerie par résonance magnétique fonctionnelle ;
- fNIRS : spectroscopie fonctionnelle dans le proche infrarouge.

La présentation publique du modèle fait état d'un corpus de préentraînement de l'ordre de 113 000 heures d'enregistrements cérébraux.

Le principe central est de rechercher des représentations transférables entre modalités, plutôt que de construire un modèle entièrement indépendant pour chaque dispositif.

Précaution de reproductibilité : le dépôt public "universal-brain-base" ne doit pas être assimilé automatiquement à l'intégralité du modèle décrit dans la publication. La documentation distingue le point de contrôle public du modèle de grande taille évalué dans l'article.

Références :

- Modèle public : https://huggingface.co/facebook/universal-brain-base
- Dépôt de recherche : https://github.com/facebookresearch/universal-brain

3. Premier point de résonance : les invariants informationnels

Dans notre dépôt, la distinction entre Vacuité et Plénitude sert à explorer deux aspects complémentaires :

- Vacuité : structure relationnelle, géométrie, organisation et invariance ;
- Plénitude : actualisation locale, amplitude et intensité d'un état.

L'UBM offre un terrain de comparaison méthodologique : ses représentations cherchent à préserver des informations pertinentes lorsque le dispositif de mesure change.

On peut donc poser la question suivante :

«Une structure informationnelle peut-elle conserver certaines propriétés malgré la transformation du moyen physique par lequel elle est observée ?»

Cette question ne signifie pas que les représentations neuronales de l'UBM correspondent à la Vacuité, ni que ses états latents sont des états quantiques.

Le rapprochement porte uniquement sur le problème de l'invariance sous transformation.

4. Deuxième point de résonance : contexte et mémoire

Les expériences de ce dépôt abordent plusieurs dimensions temporelles :

- V82 : test de mémoire historique, avec résultat négatif dans la dynamique classique linéaire étudiée ;
- V77–V78 : exploration de la décohérence markovienne et non markovienne ;
- V79 : dépendance à l'histoire de l'environnement ;
- V86–V88 : étude de la phase d'Uhlmann et de ses limites numériques.

L'UBM permet d'envisager une question complémentaire :

Une représentation cérébrale conserve-t-elle une information pertinente sur son contexte temporel, au-delà de l'état instantané mesuré ?

Il faudrait distinguer trois choses :

1. La dépendance statistique à des données antérieures.
2. La mémoire dynamique d'un système.
3. La durée vécue, au sens phénoménologique.

Ces notions ne sont pas interchangeables. Une dépendance à l'histoire mesurée dans un modèle ne constitue pas, à elle seule, une démonstration de durée vécue.

5. Troisième point de résonance : géométrie et information

Les travaux de ce dépôt mobilisent notamment :

- la fidélité de Bures ;
- la phase de Berry ;
- la phase d'Uhlmann ;
- la dynamique de Ginzburg–Landau ;
- les structures topologiques et les nombres d'enroulement.

Ces outils permettent d'étudier des propriétés géométriques ou relationnelles de systèmes mathématiques définis.

L'UBM, de son côté, apprend des espaces de représentation à partir de signaux cérébraux.

Une question de recherche commune pourrait être formulée ainsi :

«Quelles propriétés géométriques des représentations résistent aux changements de modalité, au bruit et aux transformations du signal ?»

Il faudra cependant respecter une distinction mathématique essentielle : la fidélité de Bures est définie pour des états quantiques dans un formalisme approprié. Elle ne peut pas être appliquée directement à n'importe quel vecteur latent d'un réseau neuronal sans définir une correspondance mathématique justifiée.

6. Hypothèses exploratoires à tester

Les propositions suivantes sont des hypothèses de travail, et non des résultats acquis.

H1 — Stabilité intermodale

Une représentation apprise à partir d'une modalité cérébrale conserve-t-elle certaines propriétés lorsqu'elle est confrontée à une autre modalité ?

Test possible : comparer les représentations obtenues à partir de modalités différentes, en contrôlant les sujets, les tâches et les conditions expérimentales.

Critère : mesurer la stabilité de propriétés définies à l'avance, plutôt que de conclure à une invariance sur la seule base d'une visualisation.

H2 — Robustesse aux transformations

Certaines propriétés des représentations persistent-elles sous bruit, réduction de résolution ou transformation du signal ?

Test possible : appliquer des perturbations contrôlées et mesurer les changements des représentations.

Critère : établir une courbe de dégradation en fonction de l'intensité de la perturbation.

H3 — Dépendance historique

L'information contenue dans une représentation dépend-elle de l'histoire du signal et de son environnement, ou seulement de l'état instantané ?

Test possible : comparer des modèles utilisant uniquement l'état présent avec des modèles intégrant une fenêtre temporelle ou un historique explicite.

Critère : mesurer le gain prédictif hors échantillon, avec des contrôles contre les fuites de données et les différences entre sujets.

7. Ce que cette comparaison ne démontre pas

Cette note ne démontre pas :

- que l'UBM détecte ou mesure la conscience ;
- que ses représentations possèdent une phénoménalité ;
- que l'information cérébrale est indépendante de son substrat physique ;
- que la Vacuité correspond à un espace latent neuronal ;
- que la Plénitude correspond à une activité cérébrale mesurable ;
- que les résultats numériques V45 à V89 sont validés par les travaux de Meta FAIR.

Les résultats d'un modèle d'apprentissage automatique doivent être distingués de leur interprétation philosophique.

Une représentation mathématique utile n'est pas, en elle-même, une explication de l'expérience subjective.

8. Proposition d'intégration dans le projet

L'UBM pourrait devenir un point de comparaison externe pour notre recherche, selon trois axes :

Axe| Question commune| Méthode envisageable
Invariance| Qu'est-ce qui demeure stable sous transformation ?| Comparaison de représentations
Temporalité| Quelle information dépend de l'histoire ?| Analyse temporelle et prédiction
Géométrie| Comment les relations entre états évoluent-elles ?| Mesures géométriques et métriques

Une éventuelle implémentation devrait être indépendante des résultats déjà obtenus dans les expériences V45–V89. Elle nécessiterait des données accessibles, une définition préalable des métriques et des protocoles de validation reproductibles.

9. Références

1. Meta FAIR — Universal Brain Model, modèle et documentation publique :
   https://huggingface.co/facebook/universal-brain-base

2. Meta FAIR — Code source du projet :
   https://github.com/facebookresearch/universal-brain

3. Meta FAIR — NeuralBench, publication et cadre d'évaluation :
   https://arxiv.org/abs/2605.08495

4. NeuralBench — Documentation :
   https://facebookresearch.github.io/neuroai/neuralbench/

---

Conclusion

Le point de rencontre entre l'UBM et le panpsychisme informationnel n'est pas une preuve de conscience universelle.

Il se situe, à ce stade, dans une question plus fondamentale :

Comment une organisation informationnelle peut-elle être reconnue à travers plusieurs manifestations physiques, plusieurs échelles d'observation et plusieurs transformations temporelles ?

L'UBM fournit un exemple contemporain de recherche sur les représentations communes de phénomènes biologiques mesurables.

Notre projet explore, dans un cadre mathématique distinct, les relations entre structure, actualisation, géométrie et information.

Le rapprochement mérite d'être étudié précisément parce qu'il permet de formuler des questions testables tout en maintenant ouverte — et distincte — la question ontologique de la conscience.
