# 3. Kit mains-libres Bluetooth

[← Retour au projet](../README.md)

Jumelage par code, connexion automatique, messages et appels.

## Le principe

Le véhicule est équipé d'un système audio Bluetooth qui permet d'utiliser un téléphone en mains-libres. Un seul statechart, **Interface téléphone**, gère le jumelage, la connexion, les messages et les appels.

![Statechart de l'interface téléphone](images/bluetooth.jpg)

Interface téléphone : jumelage, connexion, messages et appels.

## Jumelage du téléphone

Le jumelage exige que le contact soit mis et le moteur à l'arrêt : c'est la position *Main Libre* de la clé.

1.  **Démarrage :** l'état *rien* passe à *Init_bluethoot* quand la clé est sur Main Libre (`cle==2`) et que le Bluetooth du téléphone est activé. L'écran affiche « Kit Bluetooth Vehicule ».
2.  **Saisie du code :** le téléphone demande un code à quatre chiffres. Chaque appui sur le clavier est pris en compte par les états *premier_appuie* à *quatrieme_appuie* : le premier chiffre est multiplié par 1000, le deuxième par 100, le troisième par 10 et le dernier par 1.
3.  **Validation :** le bouton OK compare le code saisi au code attendu (`code_initial = 1234`).

- code correct : état *code_correct*, message de confirmation et voyant `jumele` allumé ;
- code incorrect : l'écran affiche « False » et, après une seconde, le code est remis à zéro pour permettre une nouvelle saisie.

## Connexion d'un téléphone jumelé

À chaque entrée dans le véhicule, une fois le contact mis (`cle==1`) et si le téléphone est jumelé, la **connexion est automatique** : le témoin `tel_connecte` s'allume et le téléphone redirige toute communication vers le système audio. Quand le contact est coupé, le témoin s'éteint.

## Messages et appels

Une fois connecté, le statechart passe dans l'état *msg*, dont l'état initial est *Repos* :

- **Message :** l'événement `ev_msg` (bouton d'action extérieure) allume le témoin de SMS non lus.
- **Appel entrant :** `ev_appel` passe dans l'état *Sonnerie* et lance la sonnerie en boucle (fichier `sonnerie.wav` lu par `PlaySound`).
- **Acceptation :** la commande « ok » au volant (`ev_okappel`) arrête la sonnerie et passe dans *appel_en_cours* ; la source audio en cours d'écoute est alors coupée.
- **Refus ou raccrochage :** la commande « annuler » arrête la sonnerie ou la conversation, rétablit la source audio et retourne à *Repos*. Accepter ou refuser un appel remet aussi le témoin de SMS non lus à faux.

## Affichages

Dès que le téléphone est connecté, le tableau de bord affiche trois informations : le témoin de téléphone connecté, la charge restante de la batterie du téléphone (rechargeable par `ev_recharge_tel`) et le témoin de SMS non lus.
