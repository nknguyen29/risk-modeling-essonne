# Modélisation Conceptuelle des Risques dans le Département de l'Essonne

## Introduction

Le département de l'Essonne est exposé à une variété de risques majeurs qui peuvent avoir des conséquences significatives sur la population, les infrastructures, l'environnement et l'économie locale. Comprendre et gérer ces risques est important pour assurer la sécurité et le bien-être des habitants. C'est dans cette optique que nous avons élaboré une modélisation conceptuelle des données, basée sur le **Dossier Départemental des Risques Majeurs (DDRM)** officiel de l'Essonne. Ce document détaillé vise à expliquer les choix effectués lors de la création des classes et des relations dans notre modèle.

## Structure Générale du Modèle

Notre modèle est structuré autour de trois principaux ensembles : les **Risque** (qui comprend **Aléas** et **Enjeux**), la **Gestion des Risques** et les **Associations**.

### Risque

Le package **Risque** regroupe les classes relatives aux **Enjeux** et aux **Aléas**. Les enjeux représentent les éléments vulnérables susceptibles d'être affectés par un aléa, tandis que les aléas sont les événements potentiels pouvant causer des dommages.

### Gestion des Risques

Le package **Gestion des Risques** concerne les **Mesures** prises pour prévenir ou atténuer les effets des aléas, ainsi que les **Acteurs** impliqués dans la mise en œuvre de ces mesures.

### Associations

Les **Associations** définissent les relations entre les différents éléments du modèle. Elles permettent de comprendre comment les aléas impactent les enjeux, comment les mesures sont déclenchées par les aléas, et quels acteurs sont responsables de la mise en œuvre des mesures pour protéger les enjeux.

## Modélisation des Enjeux

### Justification du Package "Enjeux"

Dans le contexte du DDRM, les enjeux représentent tout ce qui peut être affecté par un aléa. Il est important de les identifier et de les caractériser pour évaluer la vulnérabilité du territoire et planifier les actions de prévention et de protection.

### Classe "Enjeu" et ses Sous-classes

La classe **Enjeu** est la classe mère qui représente de manière abstraite tout élément vulnérable du territoire. Elle se décline en plusieurs sous-classes pour capturer les différentes catégories d'enjeux :

- **Population** : Cette classe comprend des attributs tels que l'âge, l'état de santé, la densité et la connaissance des risques de la population. Ces informations sont importants pour évaluer la vulnérabilité démographique et pour élaborer des plans d'évacuation et de sensibilisation adaptés.

- **Infrastructures** : Elle englobe les infrastructures importantles comme les ponts, les hôpitaux, les écoles, avec des attributs tels que l'âge, le type et la criticité.

- **Transport** : Cette classe regroupe les différents modes de transport (routes, chemins de fer, transports en commun) avec des informations sur le type, le nombre de passagers et la fréquence.

- **Environnement** : Elle inclut les écosystèmes naturels et la qualité des sols.

- **Industries** : Cette classe prend en compte les activités industrielles avec des attributs tels que la proximité, le nombre d'employés et le secteur d'activité. Les industries peuvent être à la fois des enjeux à protéger et des sources potentielles de risques technologiques.

- **PatrimoineCulturel** : Elle recense les monuments et sites culturels. La préservation du patrimoine est importante pour l'identité locale.

## Modélisation des Aléas

### Justification du Package "Aléas"

Les aléas représentent les événements naturels ou anthropiques susceptibles de causer des dommages. Le département de l'Essonne est exposé à une variété d'aléas, tels que les inondations, les mouvements de terrain, les risques climatiques, les risques industriels, entre autres. La modélisation de ces aléas est importantle pour comprendre leur nature, leur fréquence et leur impact potentiel.

### Classe "Aléa" et ses Sous-classes

La classe **Aléa** est la classe mère qui regroupe les caractéristiques communes à tous les aléas, avec des attributs comme l'origine, l'intensité, la fréquence et les conséquences. Elle se subdivise en plusieurs sous-classes pour représenter les différents types d'aléas :

- **Naturel** : Cette sous-classe regroupe les aléas d'origine naturelle.

  - **Inondation** : Avec des attributs tels que la montée des eaux, les précipitations et les dégâts aux infrastructures, cette classe est particulièrement importante compte tenu des risques d'inondation dans l'Essonne.

  - **MouvementDeTerrain** : Inclut le type de mouvement (glissement, effondrement) et les dégâts sur les infrastructures.

  - **RisqueClimatique** : Regroupe les aléas liés aux conditions climatiques extrêmes, subdivisés en :

    - **Tempête** : Avec des informations sur les vents et les dégradations potentielles.

    - **IntempériesHivernales** : Incluant la neige et le verglas, qui peuvent perturber les transports et les infrastructures.

    - **Canicule** : Avec des attributs sur la température et la durée, reflétant les épisodes de fortes chaleurs.

  - **Séisme** : Bien que moins fréquents, les séismes sont modélisés avec des attributs sur la magnitude et l'impact sur les infrastructures.

  - **FeuDeForêt** : Cette classe prend en compte la surface touchée et la destruction des écosystèmes, un enjeu important pour les zones forestières du département.

  - **RuptureDeDigueBarrage** : Représente le risque lié aux infrastructures hydrauliques.

- **Technologique** : Cette sous-classe concerne les aléas liés aux activités humaines.

  - **RisquesIndustriels** : Avec des informations sur le secteur industriel concerné et les conséquences possibles, reflétant les risques d'accidents industriels.

  - **RisquesNucléaires** : Inclut l'exposition radioactive et la brèche de confinement, bien que ce risque soit moins présent en Essonne.

  - **TransportDeMatièresDangereuses** : Modélise les risques liés au transport de substances dangereuses, avec des attributs sur l'explosion et les émissions toxiques.

  - **RuptureDeCanalisation** : Prend en compte les risques liés aux réseaux de distribution de gaz, d'eau ou d'autres fluides.

  - **RisquesLiésAuxPollutions** : Englobe les pollutions diverses, avec une sous-classe spécifique :

    - **PollutionAtmosphérique** : Avec des attributs sur les émissions toxiques et l'impact environnemental.

- **SanitaireEpidémiques** : Cette classe représente les risques sanitaires, tels que les épidémies, un sujet d'actualité important.

- **Cyber** : Modélise les risques liés aux cyberattaques, qui peuvent avoir des conséquences sur les infrastructures critiques.

- **MenaceTerroriste** : Représente le niveau de menace lié au terrorisme, un risque qui doit être pris en compte dans la planification de la sécurité.

## Modélisation de la Gestion des Risques

### Justification du Package "Gestion des Risques"

La gestion des risques est une composante importantle du DDRM, qui décrit les mesures prises pour prévenir, informer et protéger la population face aux aléas identifiés. Notre modèle reflète cette dimension en détaillant les différentes mesures et les acteurs impliqués.

### Classe "Mesures" et ses Sous-classes

La classe **Mesures** représente les différentes actions et plans mis en place pour gérer les risques. Elle se décline en plusieurs sous-classes :

- **InformationPréventive** : Cette sous-classe inclut les outils d'information et de sensibilisation, tels que le DDRM lui-même et le DICRIM (Document d'Information Communal sur les Risques Majeurs). L'information préventive est fondamentale pour préparer la population et réduire la vulnérabilité.

  - **PGRI** : Le Plan de Gestion des Risques d'Inondation, spécifique à la gestion des inondations.

  - **PAPI** : Le Programme d'Action de Prévention des Inondations, qui vise à réduire les conséquences des inondations.

- **PlansDeSecours** : Regroupe les plans d'urgence et de secours.

  - **PCS** : Le Plan Communal de Sauvegarde, qui organise la réponse locale en cas de crise.

  - **PICS** : Le Plan Intercommunal de Sauvegarde, pour une coordination entre communes.

  - **PIDAF** : Le Plan de Défense des Forêts Contre les Incendies, important pour prévenir et lutter contre les feux de forêt.

  - **Seveso** : La Directive Seveso, qui encadre les sites industriels à haut risque.

- **MesuresSpécifiques** : Englobe des actions ciblées sur certains risques.

  - **POI** : Le Plan d'Opération Interne, élaboré par les exploitants industriels pour organiser les moyens privés en cas d'accident.

  - **PPRN** : Le Plan de Prévention des Risques Naturels, qui réglemente l'utilisation des sols en zones à risques naturels.

  - **PPRT** : Le Plan de Prévention des Risques Technologiques, pour les zones à risques industriels.

  - **ADR_RID** : La Réglementation du transport de matières dangereuses, pour assurer un transport sécurisé.

  - **MesuresAdaptationClimatique** : Inclut les stratégies locales d'adaptation au changement climatique et les réglementations d'urbanisme associées.

### Classe "Acteurs"

Les **Acteurs** jouent un rôle important dans la gestion des risques. Cette classe regroupe les entités responsables de la mise en œuvre des mesures :

- **Préfecture** : Coordonne les actions au niveau départemental et déclenche les plans d'urgence.

- **Communes** : Responsables de l'information préventive et de l'organisation des secours locaux.

- **Services de l'État** : Incluent les services de secours, les forces de l'ordre et les services techniques.

- **Exploitants industriels** : Doivent assurer la sécurité de leurs installations et élaborer des plans internes d'intervention.

### Associations "Déclenche" (risque naturel -> risque technologique)

Les relations concrètes ajoutées au modèle permettent de mettre en évidence des scénarios où un aléa naturel peut provoquer un aléa technologique spécifique. Cela renforce la compréhension des risques et la nécessité d'une approche intégrée de la gestion des risques.

#### Inondation déclenchant un Risque Nucléaire

Scénario : Une inondation exceptionnelle provoquée par de fortes précipitations entraîne la montée des eaux de la rivière proche d'une centrale nucléaire située dans le département. Les systèmes de protection contre les inondations sont dépassés, ce qui conduit à l'inondation des installations essentielles de la centrale. Les systèmes de refroidissement sont affectés, augmentant le risque de surchauffe du réacteur et potentiellement d'un accident nucléaire.

Un exemple concret est l'inondation survenue en 2011 à la centrale nucléaire de Fort Calhoun, située près de la rivière Missouri aux États-Unis. De fortes précipitations et la fonte des neiges ont provoqué une montée des eaux qui a submergé les systèmes de protection de la centrale. Des barrières de protection ont été percées, et le site a dû passer en mode d’alimentation de secours pour maintenir le refroidissement du réacteur. Cet événement reflète les risques que les inondations posent aux centrales nucléaires, similaires à ceux observés lors de la catastrophe de Fukushima en 2011, où un tsunami a endommagé les systèmes de refroidissement, entraînant un accident nucléaire

Liens pertinents :

- <https://www.oecd-nea.org/nsd/docs/2018/csni-r2018-14.pdf>
- <https://www.ucsusa.org/resources/flood-risk-nuclear-power-plants>

- IRSN, "Les effets des inondations sur la sûreté des centrales nucléaires," 2021
  https://www.irsn.fr/savoir-comprendre/surete/effets-inondations-sur-surete-centrales-nucleaires
- ASN, "Guide de l'ASN sur le risque d'inondation," 2013
  https://www.asn.fr/l-asn-informe/actualites/guide-de-l-asn-sur-le-risque-d-inondation
- ASN, "Guide de l'ASN n°13 sur la protection des installations nucléaires contre les inondations externes",2013
  https://www.asn.fr/l-asn-informe/actualites/guide-de-l-asn-sur-le-risque-d-inondation
  

#### Séisme provoquant une Rupture de Canalisation

Scénario : Un tremblement de terre endommage les canalisations de gaz dans une zone urbaine, provoquant des fuites et des explosions.

Le tremblement de terre de Northridge en Californie, en 1994, illustre bien le risque de rupture de canalisation provoqué par un séisme. Ce séisme a causé des ruptures dans les canalisations de gaz, entraînant plusieurs incendies et explosions à travers la région.

- Séisme - GEIDE
  https://geide.asso.fr/Upload/seisme.pdf
- IRSN "Quels sont les effets des séismes ?" 2012
  https://www.irsn.fr/savoir-comprendre/surete/quels-sont-effets-seismes

#### Tempête déclenchant des Risques Industriels

Scénario : Une tempête avec des vents violents endommage les installations d'une usine chimique, entraînant une fuite de substances toxiques.

Lors de l'ouragan Sandy en 2012, plusieurs installations industrielles situées sur la côte Est des États-Unis ont été gravement touchées. Les centrales nucléaires de Salem et Oyster Creek, situées dans le New Jersey, ont dû être temporairement fermées en raison de la montée des eaux qui menaçait leurs systèmes d'admission d'eau de refroidissement.

- L. Radisson "Les industriels vont devoir s'adapter à des tempêtes plus violentes" 2024
  https://www.actu-environnement.com/ae/news/risques-industriels-natech-tempetes-violentes-barpi-inventaire-rex-44622.php4

### Associations Spécifiques

Certaines mesures sont spécifiquement liées à des aléas particuliers :

- **PGRI** et **PAPI** sont associés à **Inondation** : Ces plans sont conçus pour gérer les risques liés aux inondations, un aléa majeur dans l'Essonne.

- **PIDAF** est associé à **FeuDeForêt** : Il vise à prévenir et à combattre les incendies de forêt.

- **Seveso** est lié à **RisquesIndustriels** : La directive Seveso réglemente les sites industriels présentant des risques majeurs.

- **ADR_RID** est associé à **TransportDeMatièresDangereuses** : Cette réglementation assure la sécurité lors du transport de substances dangereuses.

- **MesuresAdaptationClimatique** sont liées à **RisqueClimatique** : Elles comprennent les stratégies pour s'adapter aux effets du changement climatique.

## Conclusion

Ces relations permettent de modéliser les interactions complexes entre les aléas, les enjeux, les mesures et les acteurs. Elles reflètent la réalité de la gestion des risques, où chaque aléa nécessite des mesures spécifiques, mises en œuvre par des acteurs déterminés, pour protéger des enjeux précis. Cette modélisation facilite la compréhension globale du système de gestion des risques dans l'Essonne.
