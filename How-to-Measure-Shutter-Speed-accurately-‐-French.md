# Méthodes de mesure de la vitesse d'un obturateur

## Plan
- Introduction
  - problématique de la photo : la bonne quantité de lumière
  - role de l'obturateur
  - différents types d'obturateur
  - différentes méthodes 
    - sonore
    - lumière : chronomètre
    - lumière : intégration
- Obturateur Central
    -  Problématique : overture/fermeture progressive 
    - mesure avec un chronomètre
    - mesure par intégration
- Obturateur plan focal
    - problématique : ombrage
    - cas des 3 capteurs
    - Prise en compte par chronomètre
    - Prise en compte par intégration
-  Conclusion
  - chronomètre : limité mais simple à mettre en oeuvre
  - intégration : exigent mais permet de résoudre tous les pb.

## Préambule

_Scientifique de formation, ingénieur de métier, et photographe argentique de loisir, c'est pour vérifier la fiabilité de mes appareils photo que je me suis fabriqué mon premier testeur d'obturateur, dont j'ai publié les plans en open-source. C'est à partir de ce moment que je me suis rendu compte que mesurer une vitesse d'obturation fait partie des choses qui ont l'air simple à première vue mais qui est en réalité bien plus complexe qu'il n'y parait.  
C'est pour prendre en compte cette complexité que je me suis efforcé d'améliorer sans cesse mes appareils, que je commercialise maintenant sur le site [PhotographyElectronics.com](https://photographyelectronics.com)._  
_Afin d'aider le plus grand nombre à comprendre pourquoi mesurer la vitesse d'un obturateur n'est pas chose facile, et comment mes propres appareils font face à cette difficulté, j'ai rassemblé dans cet article l'état de mes propres connaissances et de mes analyses._  
_On y trouve quelques notions un peu techniques qui nécessitent un peu de concentration, mais j'espère que cela restera compréhensible par le plus grand nombre._  
 
## Introduction

Suite à l'essor de la photographie numérique dans les années 2000, la photographie argentique a rapidement périclité et quasiment disparu en tant qu'industrie. La pratique de la photographie argentique subsiste à la marge toutefois en tant que loisir et pratique artistique, grâce à la persistance de la disponibilité de pellicules, dont la fabrication est en partie portée à bout de bras par l'industrie du cinéma.  
Depuis quelques années cette pratique voit même un regain d'intérêt auprès des jeunes générations, qui y voient une approche différente de la photographie. Une autre rendu, une autre approche, une autre démarche.  
L'offre en appareils photo argentiques neufs étant très restreinte, les adeptes de la pratique argentique se tournent majoritairement vers les appareils photographiques d'occasion. L'offre en appareils argentiques d'occasion est pléthorique, puisqu'il est possible de trouver sur le marché toutes les générations d'appareils photos.  
Ces appareils commencent cependant à afficher un âge vénérable. Le modèle Canon AE-1, par exemple, qui fait partie des appareils très prisés des nouvelles générations de photographes argentiques, a été produit de 1976 à 1984. Les exemplaires disponibles ont donc maintenant tous entre 40 et 50 ans.  
La question qui se pose est donc de savoir si l'appareil que l'on a entre les mains, ou qu'on est sur le point d'acheter, est toujours capable de prendre des photos. Les prises de vues que l'on va faire seront elles correctement exposées ? Ne risque-t-on pas de gâcher de la pellicule onéreuse dans un appareil dont on ne connais pas l'état ?

Il est possible, pour vérifier l'état d'un appareil, de le charger en pellicule et de faire une série de prises de vue de test. Cette méthode a toutefois l'inconvénient d'être couteuse en pellicule, longue à mettre en oeuvre et peut passer à coté de certains défauts.  
L'idéal est de pouvoir vérifier au préalables toutes les fonctions de l'appareil avant de le charger en pellicule, voir avant de l'acheter.  
Parmi les fonctions les plus critiques, il y a celle assurée par l'obturateur. Cette partie de l'appareil photo est un pièce d'horlogerie extrêmement délicate, dont la précision est fondamentale pour l'exposition de la pellicule. Comme c'est un système mécanique, il est soumis au phénomène d'usure, de frottement, de grippage qui peuvent altérer sont fonctionnement. Le contrôle de son bon fonctionnement, à l'aide d'un testeur d'obturateur, fait partie des opérations indispensables avant toute utilisation d'un appareil argentique que l'on ne connait pas.

A la grande époque de l'argentique, les testeurs d'obturateurs étaient des appareils professionnels destinés aux fabricants et réparateurs d'appareils photo. Ils coutaient extrêmement cher et les réparateurs indépendants s'endettaient lourdement pour acquérir un tel appareil indispensable à leur activité. Ils étaient complexes à utiliser et nécessitaient d'être calibrés régulièrement pour conserver leur fiabilité. 
La question de leur précision ne se posait pas. Ils étaient fabriqués par des spécialistes du métier, et utilisés également par des professionnels. Si l'appareil était correctement calibré, le résultat était fiable. Il n'y avait pas de doute à cela. Les appareils de marque Kyoritsu notamment restent encore aujourd'hui des références, malgré leur âge.  

Il est toutefois possible de trouver différents modèles de testeurs d'obturateur neufs, dans une large gamme de prix. Cela va du petit montage open source à base d'Arduino à fabriquer soi-même pour quelques euros jusqu'à l'appareil pour professionnel à plusieurs centaines d'euros, en passant par des modèles commerciaux à quelques dizaines d'euros.  
Mais de nombreuses questions se posent face à cette offre très diverse : tous ces appareils donnent ils tous des résultats fiables ? Comment fonctionnent ils ? Permettent ils de tester tout type de type d'obturateur et de format d'appareil photo ? Conviennent il à la fois pour les photographes amateurs et pour les réparateurs professionnels? Quelles sont les caractéristiques qui les distinguent, en dehors de celle du prix ?

C'est précisément pour répondre à ces questions que j'ai rédigé cet article. Nous verrons dans un premier temps un rappel du rôle de l'obturateur, des différents familles d'obturateurs et de leurs caractéristiques, puis nous passerons en revue les différentes méthodes permettant de tester leur fonctionnement.

## Rôle de l'obturateur

Une pellicule argentique permet de retranscrire une large gamme de nuances de luminosité, à condition d'être correctement exposée. Il y a une quantité idéale de lumière qui permet d'obtenir la meilleure dynamique de la pellicule, c'est à dire le plus de nuances à la fois dans les ombres et les basses lumières. Cette quantité idéale de lumière dépend uniquement de la sensibilité "nominale" de la pellicule. Si la scène est peu lumineuse, le photographe devra faire rentre beaucoup de cette faible lumière dans l'appareil pour éviter la sous-exposition. Si la scène est très lumineuse le photographe devra restreindre la quantité de lumière rentrant dans son appareil pour éviter la sur-exposition.
Il dispose pour cela de deux paramètres : l'ouverture du diaphragme et la durée d'exposition.  
L'ouverture du diaphragme agit sur l'intensité lumineuse qui frappe la pellicule.  
L'obturateur agit sur sa durée.  
<img width="417" height="419" alt="{4B9D2F7C-B79C-4E9C-9A87-BB52BBB1E102}" src="https://github.com/user-attachments/assets/623ecd0d-078a-4eb5-b923-145e011ef272" />  

L'exposition de la pellicule est le produit de l'intensité par la durée d'exposition (voir figure 1). C'est l'aire du rectangle H.  
Le but du photographe (ou de l'appareil photo s'il dispose d'automatismes) est que cette aire soit toujours la même : si l'intensité lumineuse est faible il faut que le temps soit long (figure 2).  
<img width="414" height="417" alt="{CA3EA1A2-A649-44C1-B91E-C1766D33E7E4}" src="https://github.com/user-attachments/assets/5ac1f350-9140-432c-9f0f-99799c913045" />  
Si l'intensité lumineuse est forte, il faut que le temps soit court (figure 3).  
<img width="408" height="419" alt="{0777B86D-745F-4927-8EA5-8296A73CAB9C}" src="https://github.com/user-attachments/assets/f1fe2d73-4952-43ec-bb86-4ed95971c169" />

Afin de permettre la plus grande souplesse d'utilisation possible dans des conditions d'illumination très variées, les fabricants d'obturateurs se sont attachés à pouvoir permettre à la fois des vitesses lentes, de l'ordre de la seconde, et des vitesses très rapides, de l'ordre du millième de seconde. C'est ces vitesses élevées (c'est à dire les temps d'exposition courts) qui représente le plus grand challenge technique pour les fabricants d'obturateurs. Nous verrons également que c'est à ces vitesses élevées que les testeurs d'obturateurs sont le plus en difficulté.

## Méthodes de mesure disponibles

### Méthode du chronomètre

La première méthode de mesure qui vient à l'esprit est la méthode du chronomètre. C'est très simple, il suffit de déclencher un chronomètre à l'ouverture de l'obturateur et d'arrêter ce chronomètre à la fermeture de l'obturateur.  
<img width="421" height="394" alt="{EB40FE55-2293-42C3-B580-BA183075F693}" src="https://github.com/user-attachments/assets/0038a867-6c29-42c7-8c6f-a71c4b2b4e56" />  

L'appareil à construire est donc un appareil qui sache successivement : détecter l'ouverture de l'obturateur, déclencher un chronomètre, détecter la fermeture, arrêter le chronomètre.
Un tel appareil est très simple à concevoir à l'aide de photodiodes (ou phototransistors), qui conduisent le courant électrique lorsqu'elles sont illuminées.  Il faut placer une source de lumière d'un coté de l'obturateur, une photodiode et son circuit électronique de détection ainsi que son chronomètre de l'autre coté, et le tour est joué.  

On trouve en open-source des montages à base de microcontroleur Arduino qui font cela pour un investissement de quelques euros.  
On trouve également des appareil commerciaux construits sur ce principe pour quelques dizaines à quelques centaines d'euros, selon leur qualité et la présence ou non de fonctions annexes.

### Méthode par intégration

Il est possible d'imaginer une autre façon de mesurer la vitesse d'obturation, qui se passe totalement de chronomètre. En effet, nous avons vu que l'exposition est le produit de l'intensité lumineuse et de la durée d'exposition. H = E0 x t.  
Et donc mathématiquement, si l'on divise les deux membres de l'égalité par l'intensité, on a :  t = H / E0.  
<img width="415" height="401" alt="{FF79F843-8744-4C6E-9E13-031ACD2C8D6E}" src="https://github.com/user-attachments/assets/42596b4a-8eee-4938-914d-37739be33719" />  

Si l'on dispose d'un appareil qui soit capable de mesurer à la fois l'exposition H et l'intensité lumineuse E0, on peut en déduire directement le temps par la formule ci dessus. C'est ce que j'appelle la méthode par intégration, car elle nécessite de mesurer l'intégrale (la quantité totale) de lumière qui a frappé son détecteur. 
Cette méthode peut sembler particulièrement tordue. Elle est objectivement plus complexe à mettre en oeuvre car mesurer de façon fiable une exposition et une intensité est bien plus difficile techniquement que mesurer simplement la présence ou l'absence de lumière. Mais nous verrons par la suite que si un appareil réussit à résoudre techniquement ces difficultés, il est capable de réaliser des mesures bien plus fiables qu'un appareil à chronomètre.

### Méthodes graphiques

Il existe également d'autres méthodes de mesure, basées sur des analyses graphiques.  
Le document [iso:516-2019] décrit une méthode utilisant un tambour rotatif, qui permet d'évaluer les caractéristiques des obturateurs plan focal.  
Une autre méthode est celle utilisant un oscilloscope : en branchant un oscilloscope à la sortie d'un circuit de détection, il est possible de visualiser la courbe d'ouverture et de fermeture de l'obturateur et d'évaluer sur le graphique le temps effectif.  
Pour que cette technique soit fiable il faut que le circuit de détection présente des caractéristiques d'autant plus exigentes que la vitesse que l'on veut mesurer est élevée: linéarité de la réponse par rapport à l'illumination, bande passante (et donc réactivité) suffisante , etc.  
Ces caractéristiques minimales sont décrites dans le document normatif [iso-516:2019].  
  
Les illustrations présentes dans la suite ce document ont été réalisées à l'aide d'un oscilloscope numérique branché à la sortie du circuit de détection d'un Baby Shutter Tester mkII, qui répond aux exigences de la norme pour des vitesse jusqu'au 1/2000s. En pratique, ses caractéristiques permettent de également mesurer de façon tout à fait satisfaisante des vitesses au 1/4000s.  
Note : Brancher un oscilloscope sur un Baby Shutter Tester mkII nécessite une légère modification de celui-ci. Si vous êtes intéressés par une telle modification, adressez-vous à son fabricant.

## Obturateur parfait et obturateur réel

Un obturateur parfait est soit totalement ouvert, soit totalement fermé. Aux basses vitesses (temps de pause élevés), les obturateurs peuvent être considérés comme parfaits, car ce qu'il se passe durant la transition entre ouvert et fermé est négligeable par rapport au reste.

Dans le cas d'un obturateur parfait les deux méthodes de mesure donnent également des résultats parfaitement justes, aux imperfections instrumentales près. 

Toutefois, les obturateurs ne sont pas des objets parfaits. En particulier ils mettent un certain temps à s'ouvrir et à se refermer. La vitesse maximale d'un obturateur est justement conditionnée par ces phénomènes transitoires. Au point qu'à la vitesse maximale, on observe que le phénomène transitoire est prépondérant.
Aux vitesses maximales, la courbe d'illumination d'un obturateur ressemble plus à un trapèze ou à une gaussienne qu'à un rectangle.  
<img width="413" height="469" alt="{3B5B180E-D152-4594-A694-C21C6F7322F4}" src="https://github.com/user-attachments/assets/27928f8c-5ba2-4bf5-9944-84a87906f69e" />  

Dans ce cas il n'existe pas un temps d'obturation, mais un ensemble de valeurs possibles, selon la valeur de seuil choisie, c'est à dire selon la valeur d'illumination qui déclenchera le chronomètre.  

<img width="417" height="413" alt="{B30C4AFE-FCCE-47BF-9D3C-9537AAB3746B}" src="https://github.com/user-attachments/assets/f1e0ca2c-8f75-40c3-896d-65b93f5d80d0" />  

On peut toutefois définir le temps effectif comme le temps moyen pondéré par l'illumination. Il est facile de démontrer mathématiquement que te = H / E0. Il est effectif, car cela va correspondre à l'exposition effective de la pellicule, qui ne se soucie pas de l'allure de la courbe d'illumination mais qui est influencée uniquement par la quantité totale de lumière. Mathématiquement, le temps effectif d'une courbe d'illumination correspond à la largeur d'un rectangle de hauteur E0 et de surface égale à celle de la courbe considérée.  

Dans le cas d'un obturateur réel, la mesure par chronomètre donne des résultats intrinsèquement faux : selon le seuil de déclenchement du chronomètre,  le temps mesuré sera différent.
Et vice versa : pour un seuil de déclenchement donné, le temps mesuré sera différent selon l'intensité de la source lumineuse.

Il existe toutefois un cas pour lequel la méthode est juste:
Si l'on fait l'hypothèse que les courbes d'illumination à l'ouverture et à la fermeture sont symétriques en leur milieu, le temps effectif est identique à celui mesuré à E0/2 (figure 7).
Pour qu'une mesure par chronomètre soit juste il faut donc:  

- que les courbes d'illumination à l'ouverture et à la fermeture de l'obturateur soit symétriques en leur milieu (cas d'un trapèse ou d'une gaussienne par exemple)
- que le seuil de déclenchement du chronomètre soit E0/2

A contrario, la mesure par intégration est juste même dans le cas d'un obturateur réel, et quel que soit le profil d'ouverture et de fermeture de l'obturateur. Ce qu'elle mesure étant par construction le temps effectif, la valeur mesurée est représentative de l'exposition de la pellicule à cette vitesse là.  
<img width="413" height="400" alt="{716E5676-F31F-47B1-AB3A-872FA4403E52}" src="https://github.com/user-attachments/assets/b3f3edc8-2734-4a18-b975-23b83e5a1a39" />  

A noter que la mesure par intégration est parfaitement indépendante de l'intensité de la source lumineuse du dispositif. Comme H et E0 sont affectés de la même façon par l'intensité de la source lumineuse, ce facteur s'élimine dans la formule de calcul et le résultat final n'est pas influencé par cette intensité.  
  
## Mesure des obturateurs réels

On peut classer les obturateurs en deux familles distinctes : les obturateurs centraux et les obturateurs plans focal.  

- Un obturateur central est un obturateur placé proche du centre optique (généralement dans l'objectif).  
- Un obturateur plan focal est un obturateur proche du plan focal (de la pellicule).  

<img width="422" height="421" alt="image" src="https://github.com/user-attachments/assets/82bcd5f6-1c1d-408f-bd62-df49d022441a" />  

Ces deux familles présentent des caractéristiques très différentes. Elles nécessitent des méthodes de test adaptées à leur propriétés respectives.

### Obturateur central  

Comme dit plus haut, un obturateur central est un obturateur situé proche du centre optique de l'appareil photo. Il est également appelé "leaf shutter" en anglais car constitué de feuillets qui vont s'écarter ou se refermer pour laisser passer ou pas la lumière.  On trouve sur ce type d'obturateur principalement aux deux extrémités de la gammes des appareils photos : sur les moyens et grands formats d'une part et sur les "point and shoot" d'autre part.  

Les obturateurs centraux ont en général une vitesse maximale qui plafonne au 1/500s, voir moins. Leur vitesse est limitée par l'inertie mécanique des lamelles qui doivent s'ouvrir et se refermer sur toute la surface de l'obturateur.

Un obturateur central permet l'illumination simultanée de l'ensemble de l'image. Cette illumination est toutefois progressive.  Comme chaque élément de surface de l'obturateur est mis à contribution pour illuminer chaque point de l'image, l'illumination augmente progressivement durant l'ouverture de l'obturateur, et diminue progressivement durant sa fermeture.  

Pour rendre compte correctement de cela, et s'approcher de la situation réelle, pour tester un obturateur central il est donc impératif d'éclairer avec une source de lumière diffuse l'ensemble de sa surface afin de la prendre en compte dans son intégralité.  
Par ailleurs, toujours pour prendre en compte toute la surface de l'obturateur, le test devra être effectué à pleine ouverture du diaphragme.  

<img width="418" height="420" alt="image" src="https://github.com/user-attachments/assets/124ce985-df8c-462a-af5f-6c273ad842d7" />


Notons que si la source de lumière est diffuse et par ailleurs proche de l'obturateur, chaque point du plan focal est éclairé de façon égale, au vignetage près. La mesure de la courbe d'illumination ne dépend donc pas de la taille du capteur.  

(figure 11 courbe expérimentale d'illumination d'un obturateur central)

Nous voyons sur la figure 11 que la courbe d'illumination d'un obturateur central présente trois phases :
- l'ouverture
- la pleine ouverture
- la fermeture


#### Mesure d'un obturateur central au chronomètre

- Si on mesure le temps d'ouverture au chronomètre à la base de la courbe (valeur de seuil faible ou forte illumination), le temps mesuré sera supérieur au temps effectif.  
- Si on mesure le temps d'ouverture au chronomètre à la base de la courbe (valeur de seuil élevée ou faible illumination), le temps mesuré sera inférieur au temps effectif.  

Selon le profil d'illumination, l'écart de mesure peut représenter jusqu'à 1 Ev, voir plus !  Sans précaution supplémentaire, et quelle que soit la qualité du circuit électronique utilisé, la mesure d'un obturateur central au chronomètre donne des résultats qui peuvent être très différents du temps effectif.

Toutefois,  

- si par un procédé de calibration quelconque, il est possible d'ajuster le seuil de déclenchement du chronomètre à E0/2,  
- et que l'on peut faire l'approximation que les courbes d'ouverture et de fermeture sont symétriques en leur milieu,  
- Alors le temps mesuré à E0/2 est proche du temps effectif

Les obturateurs centraux sont le plus souvent associés à un objectif, qui ont chacun une valeur d'ouverture et un coefficient de transmission propre. Donc, si l'appareil de mesure possède un mécanisme qui permet la calibration du déclenchement à E0/2, cette calibration devra être recommencée à chaque nouvel obturateur testé. 

Si l'appareil possède une calibration dynamique, capable d'ajuster au cours de la mesure le seuil E0/2, le résultat sera approximativement fiable à la condition que les courbes d'illumination soient symétriques.

#### Mesure d'un obturateur central par intégration

Par définition, une mesure par intégration donne directement la valeur du temps effectif.  
La valeur du temps effectif mesurée par intégration sera donc fondamentalement juste, quelle que soit l'allure de la courbe d'illumination, aux imprécisions instrumentales près.

### Obturateur plan focal

Un obturateur plan focal est un obturateur qui agit à proximité du plan focal de l'appareil photo. On trouve ce type d'obturateur principalement sur les formats 24x36 reflexes et télémétriques. 

Un obturateur plan focal a pour caractéristique de ne pas illuminer simultanément chaque point de l'image.  Il est constitué de deux rideaux qui se déplacent dans la même direction.

- Avant le déclenchement le premier rideau est fermé et le deuxième rideau est ouvert. 
- Au moment du déclenchement, le premier rideau s'ouvre, puis, après le temps d'exposition qui a été défini, le deuxième rideau se ferme.  
- Pour réarmer le mécanisme sans voiler le film, le premier rideau est fermé, puis le deuxième rideau est ouvert.

Les modèles d'obturateurs plan focal les plus anciens mettent en oeuvre deux rideaux en tissus à déplacement horizontal, qui balayent l'ensemble de l'image en environ 12 millisecondes.
Les modèles les plus modernes utilisent des rideaux à lamelles à déplacement vertical, qui balayent l'ensemble du cadre en environ 6 millisecondes.  
L'avantage de l'obturateur plan focal est qu'il permet des vitesses d'obturation très élevées, au 1/1000e de seconde voir plus rapide pour les modèles haut de gamme. En effet, bien que les rideaux mettent 6 millisecondes à parcourir la surface de l'image, la fermeture du deuxième rideau peut être déclenchée avant que le premier ne soit complètement ouvert. Un rapide calcul montre que sur un appareil 24x36 dont les rideaux se déplacent horizontalement en 6 ms, à la vitesse de 1/1000s, l'espacement entre les deux rideaux ne fait que 4mm de large.  
Ces obturateurs, bien que très performants, doivent être parfaitement réglés. En effet, non seulement le moment de déclenchement de chaque rideau doit correspondre à la vitesse souhaitée, mais si la vitesse de déplacement des rideaux est différente l'une de l'autre, l'image ne sera pas exposée de façon uniforme d'un bout à l'autre de l'image. Il est donc nécessaire de s'assurer non seulement que la vitesse est celle attendue, mais quelle est uniforme en tout point de l'image.  
Pour cela les testeurs d'obturateur plan focal mettent généralement en oeuvre trois capteur: un central et deux autres aux extrémités du cadre. Le capteur central sert de référence, et les deux autres permettent de vérifier l'écart de temps d'exposition par rapport à ce point central. Ce dispositif permet également de mesurer le temps de défilement de chacun des rideaux. Si l'exposition n'est pas uniforme, le réparateur pourra ajuster la vitesse de défilement des rideaux, par exemple en jouant sur la tension des ressorts, pour avoir une vitesse de défilement similaire des deux rideaux.

Un particularité qu'il ne faut pas négliger est que les deux rideaux ne sont pas positionné exactement dans le même plan (voir figure ...) compte tenu du fait que la lumière arrive de multiple directions, mais principalement de biais aux bords du cadre, cela conduit à une exposition non uniforme d'un coté à l'autre du cadre. Avant de s'attacher à une éventuelle différence de vitesse entre les rideaux, il faut vérifier l'uniformité de l'exposition. Un défaut pouvant compenser l'autre, la différence d'exposition due à la parallaxe peut être compensée par une différence de temps de défilement.

# Conclusion