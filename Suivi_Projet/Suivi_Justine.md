
## 08/12/2026

On a fait la présentation de mi parcours

Notes prises : 
- Faire les plans de la carte commande 
- Précision des composants 
- mettre les schélas des cartes et des simulations
- Décomposer ce qu’on fait
- Avec Éric : plan hyper claire : côté avec angles etc….
- Numéro diapositives 
- Faire attention aux fautes dans les diapo
- Faire attention aux fautes oral (vocabulaire ex : empreinte, alimentation…)


Début de KiCad de manière sérieuse : 

Choix de composants : 
- MCU : STM32G474 ou famille G4 (170 MHz, timers avancés, ADC rapides, FDCAN intégré, ampli-op internes). Il est bien adapté à une commande vectorielle (FOC), avec le ST Motor Control SDK pour démarrer.
- Étage de puissance : 3 demi-ponts, MOSFET 150 V à faible Rds(on), plusieurs en parallèle par interrupteur pour 120 A en pic. 
- Condensateurs de bus ≈ 1000 µF ou plus, avec une bonne conception de boucle de commutation.
- Drivers de grille : driver triphasé ≥ 100 V (famille DRV835x par exemple) ou demi-ponts discrets. Il faut des protections intégrées (UVLO, désaturation) et une sortie de défaut vers le MCU.
- Mesure de courant : shunts low-side sur les 3 phases (≈ 0,5 mΩ, avec dissipation à 120 A à dimensionner) ou capteurs à effet Hall en ligne. Ajouter un comparateur matériel de surintensité.
Autres mesures : tension de bus par pont diviseur, NTC sur les MOSFET, température moteur via la broche 5 si elle est confirmée.
Entrées Hall : alimentation 5 V du moteur, pull-ups, filtres RC, entrées tolérantes 5 V du STM32.
Alimentation 12 V : protection inversion de polarité, TVS, filtrage, buck 5 V puis LDO 3,3 V. Le Raspberry Pi (jusqu'à 5 V/3–5 A selon le modèle) demande une alimentation dédiée, sans passer par le 3,3 V de la carte.
CAN : transceiver 3,3 V (type TCAN1042), terminaison 120 Ω commutable, 500 kbit/s en CAN classique pour commencer.
UART : 3,3 V direct avec le Pi, 115200 à 921600 bauds. Trame avec en-tête, CRC et fréquence de télémétrie de 20 à 50 Hz. Précision utile : le Touch Display 2 se branche en DSI sur le Pi, donc l'UART relie seulement le Pi et ta carte.