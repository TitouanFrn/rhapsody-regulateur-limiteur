# Régulateur-limiteur de vitesse et kit mains-libres Bluetooth

> Projet d'ingénierie documenté sur mon portfolio : **https://titouanfrn.github.io/rhapsody.html**
> Mots-clés : IBM Rhapsody, statecharts, UML, systèmes embarqués

> Seul le rapport a été fourni : le modèle Rhapsody lui-même n'est pas inclus.

Spécification par statecharts et simulation sous IBM Rhapsody.

## Présentation du projet

Mini-projet réalisé avec **Lisa Boulard** : spécifier et simuler, avec des **statecharts sous IBM Rhapsody**, un véhicule équipé d'un **régulateur de vitesse**, d'un **limiteur de vitesse** et d'un **kit mains-libres Bluetooth**.

Chaque comportement est modélisé par un diagramme d'états, et le tout est piloté depuis un tableau de bord simulé (panel diagram) où l'on joue le rôle du conducteur : clé de contact, pédales, boutons du volant, téléphone.

![Tableau de bord de simulation sous Rhapsody](docs/images/ihm.jpg)

Panel diagram : tableau de bord du véhicule et environnement de simulation (pente de la route, distance au véhicule qui précède).

## Les statecharts

| Statechart                 | Rôle                                                          |
|----------------------------|---------------------------------------------------------------|
| Alimentation               | Clé de contact : Off, Main libre, démarrage, On               |
| Simu_Vitesse_Déplacement   | Calcul périodique de la vitesse et de la distance             |
| Gestion_pédales_moteur     | Accélération et freinage, priorité au frein                   |
| Gestion carburant/batterie | Recharges du carburant et des batteries                       |
| Mode_AUTO                  | Régulateur (avec régulateur adaptatif) et limiteur, exclusifs |
| Boutons set+ / set-        | Détection d'appui simple ou double                            |
| Interface téléphone        | Jumelage, connexion, messages et appels                       |

## Pages du projet

[1. Modélisation et simulation du véhicule](docs/rhapsody_vehicule.md)

Tableau de bord, clé de contact, déplacement, pédales et gestion de l'énergie.

[2. Régulateur, limiteur et boutons set+ / set-](docs/rhapsody_regulateur.md)

Activation, pause, régulateur adaptatif, système d'urgence, limiteur et double appui.

[3. Kit mains-libres Bluetooth](docs/rhapsody_bluetooth.md)

Jumelage par code, connexion automatique, messages et appels.

## À savoir

Seul le rapport a été fourni pour ce projet : le modèle Rhapsody lui-même n'est pas téléchargeable sur cette page. Les schémas viennent directement des diagrammes du rapport.

---

## Auteur

Titouan Fourneau, étudiant ingénieur en systèmes embarqués à l'ESIEE Paris
([LinkedIn](https://www.linkedin.com/in/titouan-fourneau-4245a0288/) · [Portfolio](https://titouanfrn.github.io)).

## Licence

Distribué sous licence MIT, voir [LICENSE](LICENSE).
