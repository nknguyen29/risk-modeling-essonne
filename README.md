# Modélisation Conceptuelle des Risques dans le Département de l'Essonne

## Introduction

Le département de l'Essonne est exposé à divers risques pouvant affecter la population, les infrastructures, l'environnement et l'économie. La modélisation de ces risques repose sur le **Dossier Départemental des Risques Majeurs (DDRM)** de l'Essonne. Le modèle est composé de trois ensembles : **Risque**, **Gestion des Risques** et **Associations**.

### Risque

Le package **Risque** regroupe les **Enjeux** (éléments vulnérables) et les **Aléas** (événements potentiels). Les enjeux incluent la population, les infrastructures et l'environnement, tandis que les aléas couvrent les risques naturels (inondations, séismes) et technologiques (accidents industriels, pollutions).

### Gestion des Risques

Ce package traite des **Mesures** (plans de prévention, secours) et des **Acteurs** (préfecture, communes, services de secours) qui les mettent en œuvre.

### Associations

Les **Associations** modélisent les relations entre aléas, enjeux et mesures, permettant de comprendre les interactions entre ces éléments.

## Modélisation des Enjeux

La classe **Enjeu** représente tout élément vulnérable et se décline en sous-classes :

- **Population** : avec des attributs comme la densité et l'état de santé, pour évaluer la vulnérabilité démographique.
- **Infrastructures** : telles que les ponts et hôpitaux, avec des critères comme l’âge et la criticité.
- **Transport** : regroupant les infrastructures de transport, avec des informations sur le nombre de passagers et la fréquence.
- **Environnement** : qui inclut les écosystèmes naturels.
- **Industries** : avec des attributs liés aux risques industriels.
- **PatrimoineCulturel** : pour préserver les monuments et sites culturels.

## Modélisation des Aléas

Les aléas sont des événements potentiels causant des dommages, regroupés en deux catégories :

- **Naturel** : comprenant les inondations, les mouvements de terrain, les tempêtes, les incendies de forêt et les séismes.
- **Technologique** : couvrant les accidents industriels, les pollutions, les ruptures de canalisation et les risques nucléaires.

## Modélisation de la Gestion des Risques

### Classe "Mesures"

Les **Mesures** regroupent les actions de gestion des risques, avec plusieurs sous-classes :

- **InformationPréventive** : sensibilisation du public (DDRM, DICRIM).
- **PlansDeSecours** : plans d'urgence tels que le **PCS** et le **PIDAF**.
- **MesuresSpécifiques** : actions ciblées comme le **PPRN** pour les risques naturels et le **PPRT** pour les risques technologiques.

### Classe "Acteurs"

Les **Acteurs** incluent la **Préfecture**, les **Communes**, les **Services de l'État** et les **Exploitants industriels**.

## Modélisation des Associations

### Inondation déclenchant un Risque Nucléaire

Scénario : Une inondation entraîne la montée des eaux de la rivière proche d'une centrale nucléaire située dans le département. Les systèmes de protection contre les inondations sont dépassés, ce qui conduit à l'inondation des installations essentielles de la centrale.

Un exemple concret est l'inondation survenue en 2011 à la centrale nucléaire de Fort Calhoun, située près de la rivière Missouri aux États-Unis. De fortes précipitations et la fonte des neiges ont provoqué une montée des eaux qui a submergé les systèmes de protection de la centrale. Des barrières de protection ont été percées, et le site a dû passer en mode d’alimentation de secours pour maintenir le refroidissement du réacteur. Cet événement reflète les risques que les inondations posent aux centrales nucléaires, similaires à ceux observés lors de la catastrophe de Fukushima en 2011, où un tsunami a endommagé les systèmes de refroidissement, entraînant un accident nucléaire.

#### Sitographie Inondation et Risque Nucléaire

- OECD-NEA, "Flooding Risk at Nuclear Power Plants," 2018. [https://www.oecd-nea.org/nsd/docs/2018/csni-r2018-14.pdf](https://www.oecd-nea.org/nsd/docs/2018/csni-r2018-14.pdf)
- UCSUSA, "Flood Risk to Nuclear Power Plants," 2018. [https://www.ucsusa.org/resources/flood-risk-nuclear-power-plants](https://www.ucsusa.org/resources/flood-risk-nuclear-power-plants)
- IRSN, "Les effets des inondations sur la sûreté des centrales nucléaires," 2021. [https://www.irsn.fr/savoir-comprendre/surete/effets-inondations-sur-surete-centrales-nucleaires](https://www.irsn.fr/savoir-comprendre/surete/effets-inondations-sur-surete-centrales-nucleaires)
- ASN, "Guide de l'ASN sur le risque d'inondation," 2013. [https://www.asn.fr/l-asn-informe/actualites/guide-de-l-asn-sur-le-risque-d-inondation](https://www.asn.fr/l-asn-informe/actualites/guide-de-l-asn-sur-le-risque-d-inondation)
- ASN, "Guide de l'ASN n°13 sur la protection des installations nucléaires contre les inondations externes," 2013. [https://www.asn.fr/l-asn-informe/actualites/guide-de-l-asn-sur-le-risque-d-inondation](https://www.asn.fr/l-asn-informe/actualites/guide-de-l-asn-sur-le-risque-d-inondation)
  
### Séisme provoquant une Rupture de Canalisation

Scénario : Un tremblement de terre endommage les canalisations de gaz dans une zone urbaine, provoquant des fuites et des explosions.

Le tremblement de terre de Northridge en Californie, en 1994, illustre bien le risque de rupture de canalisation provoqué par un séisme. Ce séisme a causé des ruptures dans les canalisations de gaz, entraînant plusieurs incendies et explosions à travers la région.

#### Sitographie Séisme et Rupture de Canalisation

- GEIDE, "Séisme - Risques et mesures de prévention," 2012. [https://geide.asso.fr/Upload/seisme.pdf](https://geide.asso.fr/Upload/seisme.pdf)
- IRSN, "Quels sont les effets des séismes ?" 2012. [https://www.irsn.fr/savoir-comprendre/surete/quels-sont-effets-seismes](https://www.irsn.fr/savoir-comprendre/surete/quels-sont-effets-seismes)

### Tempête déclenchant des Risques Industriels

Scénario : Une tempête avec des vents violents endommage les installations d'une usine chimique, entraînant une fuite de substances toxiques.

Lors de l'ouragan Sandy en 2012, plusieurs installations industrielles situées sur la côte Est des États-Unis ont été gravement touchées. Les centrales nucléaires de Salem et Oyster Creek, situées dans le New Jersey, ont dû être temporairement fermées en raison de la montée des eaux qui menaçait leurs systèmes d'admission d'eau de refroidissement.

#### Sitographie Tempête et Risques Industriels

- Radisson, L., "Les industriels vont devoir s'adapter à des tempêtes plus violentes," 2024. [https://www.actu-environnement.com/ae/news/risques-industriels-natech-tempetes-violentes-barpi-inventaire-rex-44622.php4](https://www.actu-environnement.com/ae/news/risques-industriels-natech-tempetes-violentes-barpi-inventaire-rex-44622.php4)

### Associations Spécifiques

Certaines mesures sont spécifiquement liées à des aléas particuliers :

- **PGRI** et **PAPI** sont associés à **Inondation** : Ces plans sont conçus pour gérer les risques liés aux inondations, un aléa majeur dans l'Essonne.

- **PIDAF** est associé à **FeuDeForêt** : Il vise à prévenir et à combattre les incendies de forêt.

- **Seveso** est lié à **RisquesIndustriels** : La directive Seveso réglemente les sites industriels présentant des risques majeurs.

- **ADR_RID** est associé à **TransportDeMatièresDangereuses** : Cette réglementation assure la sécurité lors du transport de substances dangereuses.

- **MesuresAdaptationClimatique** sont liées à **RisqueClimatique** : Elles comprennent les stratégies pour s'adapter aux effets du changement climatique.
