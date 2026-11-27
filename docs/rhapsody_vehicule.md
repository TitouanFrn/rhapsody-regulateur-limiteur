# 1. Modélisation et simulation du véhicule

[← Retour au projet](../README.md)

Tableau de bord, clé de contact, déplacement, pédales et énergie.

## Interface et environnement

L'interface est organisée en blocs fonctionnels :

- **Environnement :** un curseur `alpha` (−20° à +20°) simule le dénivelé de la route, et `distance_vehicule_ext` (0 à 100) la distance au véhicule qui précède, nécessaire au régulateur adaptatif.
- **Véhicule :** la clé de contact `cle` (On, Off, Main Libre), le compteur de vitesse, la distance parcourue et les voyants.
- **Pédales :** deux curseurs `accelPedal` et `brakePedal`, de 0 à 10.
- **Énergie :** jauge de carburant et niveau de batterie, avec alerte et bouton de recharge.
- **Régulateur/limiteur :** boutons + / -, bouton On/Off, sélecteur de mode, pause, voyants, distance de sécurité (25, 50 ou 75) et vitesse limite.
- **Action extérieure et téléphone :** boutons simulant un message ou un appel, écran, clavier numérique, interrupteur Bluetooth et batterie du téléphone.

## Alimentation : la clé de contact

Le statechart **Alimentation** gère l'état global du véhicule. La voiture démarre éteinte (*Off_demm*) : il est impossible d'accélérer. Deux cas sont alors possibles :

- **mode mains-libres :** la clé sur *Main Libre* (`cle==2`) permet de jumeler le téléphone sans démarrer le moteur ;
- **démarrage :** la clé sur *On* (`cle==1`) appelle `demarrer()`, traverse l'état transitoire *demarrage_en_cours* puis atteint *On_dem* : le véhicule peut avancer.

Couper le contact (`cle==0`) appelle `arreter()` et ramène à *Off_demm*. Hors démarrage, la pédale d'accélération est forcée à zéro.

![Statechart Alimentation](images/alimentation.jpg)

Statechart Alimentation : états du véhicule selon la position de la clé.

## Simulation du déplacement

Le statechart **Simu_Vitesse_Déplacement** ne contient qu'un état, *calcul_vitesse*, exécuté toutes les 100 ms : l'opération `calcul_vitesse_distance(throttle)` met à jour la vitesse et la distance à partir du couple, en tenant compte de l'inertie, des frottements et de l'angle de la route.

![Statechart de simulation du déplacement](images/deplacement.jpg)

Calcul périodique de la vitesse (`tm(100)`).

## Pédales et moteur

Le statechart **Gestion_pédales_moteur** transforme les commandes du conducteur en couple moteur, avec deux états :

- **acce** : toutes les 100 ms, `accelerer(accelPedal)` calcule le couple et deux opérations mettent à jour la consommation d'énergie. Cette action n'a lieu que si le régulateur ou le limiteur ne prend pas la main (états *Reg_Off*, *pause*, *LIM_OFF*, *LIM_Attente* ou *LIM_init*) ; sinon, c'est lui qui calcule le couple.
- **frein** : toutes les 50 ms, `freiner(brakePedal)`. L'état de départ est *frein*, le véhicule étant éteint.

![Statechart de gestion des pédales](images/pedales.jpg)

Gestion des pédales et du moteur.

> **Amélioration suite à l'évaluation.** Notre première version comparait les deux pédales (le frein l'emportait s'il était au moins aussi enfoncé que l'accélérateur), ce qui était une mauvaise interprétation du cahier des charges. Le **frein est maintenant prioritaire dès qu'il est touché** : les gardes des transitions deviennent `brakePedal==0` pour entrer dans *acce* et `brakePedal>0` pour en sortir.

## Carburant et batteries

Le statechart **Gestions carburant/batterie** gère les recharges : `ev_recharge_carburant` remet la jauge à 100, `ev_recharge_energie` la batterie du véhicule à 100 et `ev_recharge_tel` celle du téléphone à 100. Les alertes s'éteignent quand le niveau est revenu à 100.

![Statechart de gestion du carburant](images/carburant.jpg)

Recharge du carburant et des batteries.
