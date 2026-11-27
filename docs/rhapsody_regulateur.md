# 2. Régulateur, limiteur et boutons set+ / set-

[← Retour au projet](../README.md)

Activation, régulateur adaptatif, urgence, limiteur et double appui.

## Le régulateur de vitesse

Il compare en continu la vitesse mesurée à la vitesse de consigne et calcule le couple moteur nécessaire pour la maintenir, y compris sur une route en pente. Le régulateur et le limiteur sont regroupés dans un état composite **Mode_AUTO**, qui garantit leur **exclusivité** : le conducteur active l'un ou l'autre.

![Statechart du régulateur de vitesse](images/regulateur.jpg)

Statechart du régulateur : mode régulation, régulateur adaptatif et urgence.

## Activation, pause et désactivation

- **Activation :** un appui sur `evOnOff` active le régulateur si la vitesse est d'au moins 30 km/h et si le moteur est démarré (`speed>=30.0 && IS_IN(On_dem)`). La consigne prend alors la vitesse courante.
- **Pause :** le système passe d'abord par l'état *pause* et n'entre en régulation que si la pédale d'accélération est relâchée. Si le conducteur accélère pendant la régulation, elle est suspendue, puis reprend au relâchement : le véhicule revient progressivement à la consigne.
- **Désactivation :** par un nouvel appui sur `evOnOff`, ou implicitement si le conducteur freine, si la vitesse passe sous 30 km/h ou si le moteur est coupé. Le couple du régulateur est alors remis à zéro.

Dans l'état *normal*, set+ et set- modifient la consigne de ±1 km/h (la baisse n'est possible que si elle reste au-dessus de 30 km/h). Le couple vient du code fourni :

    error  = (double)(5.0 * (vitesseConsigne - speed) / 6.0);
    steady = (double)(vitesseConsigne / 12.0);
    throttle = steady + error;

## Régulateur adaptatif et urgence

**Choix de conception :** dès que le régulateur est activé, le régulateur adaptatif l'est aussi. C'est un système de sécurité pour l'usager, il nous a semblé préférable de le mettre systématiquement.

Le conducteur choisit une distance de sécurité `d_securite` (25, 50 ou 75) :

- si la distance au véhicule qui précède dépasse `d_securite × 1,5`, le système reste (ou revient) dans l'état *normal* ;
- sinon, il passe dans *reg_adaptatif* et le couple est recalculé, puis borné entre 0 et 10 ;
- si la distance est inférieure ou égale au seuil d'urgence `d_urg = d_securite / 2`, il passe dans *urgence_pause* : le régulateur est désactivé, le voyant d'alerte s'allume et une **alarme sonore** est émise.

L'objectif est d'alerter le conducteur pour qu'il reprenne la main : la force de freinage du régulateur étant limitée, c'est toujours à lui de freiner plus fort.

## Le limiteur de vitesse

Le conducteur programme une vitesse à ne pas dépasser : quand le véhicule l'atteint, le limiteur bloque l'effet de la pédale d'accélérateur.

![Statechart du limiteur de vitesse](images/limiteur.jpg)

Statechart du limiteur : initialisation, attente, limitation active et mise en pause.

1.  **Activation** par `evmode`, sans condition sur la vitesse. L'état *LIM_init* fixe la limite à la vitesse courante moins 5.
2.  **Attente :** par sécurité, le limiteur ne se déclenche pas si la vitesse dépasse déjà la limite. La demande est mémorisée (état *LIM_Attente*, voyant allumé) jusqu'à ce que la vitesse redescende, puis il passe en *LIM_ON*.
3.  **Limitation active :** le couple demandé est accepté tant qu'il ne dépasse pas le couple maximal ; une fois la limite atteinte, il est ramené à la valeur de maintien.
4.  **Reprise en main :** le conducteur sort de *LIM_ON* vers *LIM_OFF* en demandant la pause ou en enfonçant vigoureusement l'accélérateur (plus de 9), et le limiteur revient quand les conditions sont de nouveau remplies.

<!-- -->

    double throttleMax = steady + error;
    if (speed < vitesseConsigne_max) {
      if (throttleDemande > throttleMax) throttle = throttleMax;
    } else {
      throttle = steady;
    }

Un **double appui rapide** (moins de 500 ms) sur set+ ou set- modifie la limite de 10 km/h. Passer du régulateur au limiteur (et inversement) se fait avec `evmode` ou `evOnOff`, avec les mêmes conditions d'activation.

## Boutons set+ et set-

Les deux boutons sont partagés entre le régulateur et le limiteur. Un statechart dédié transforme les événements bruts en deux variables, `setplus` et `setmoins`, qui valent 0, 1 ou 2 selon le nombre d'appuis :

- un premier appui fait passer à la valeur 1 ;
- un second appui avant 500 ms fait passer à 2 : c'est le double appui ;
- sans second appui, une temporisation de 500 ms remet la valeur à 0.

**Utilisation :** le régulateur réagit à un appui simple (±1 km/h) et le limiteur à un double appui (±10 km/h), ce qui correspond au raccourci demandé dans le cahier des charges.

![Statechart de détection des appuis sur set+ et set-](images/setplusmoins.jpg)

Détection de l'appui simple ou double sur set+ et set-.
