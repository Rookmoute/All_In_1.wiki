Description du Widget "All_IN_1" pour EdgeTX
Ce widget est un outil autonome conçu pour les hélicoptères RC (comme sur une radio FrSky Horus X10S). Il affiche en temps réel les données importantes de votre modèle (télémétrie), comme la batterie, les températures, le signal radio, etc. Il est compatible avec EdgeTX 2.11.x et s'adapte aux daltoniens avec des couleurs personnalisables (bleu, orange, rouge).
L'idée est de tout avoir sous les yeux en un seul widget : voltages, courants, RPM, et plus. Il inclut des alertes visuelles (couleurs qui changent selon les seuils), des annonces vocales pour la batterie faible, un compteur de vols automatique, et des stats comme la consommation moyenne.
Informations Affichées
Le widget montre ces données principales (récupérées de vos capteurs télémétriques) :

Tension de la batterie principale (VBAT) : Voltage total et par cellule (ex. : 22.2V pour un pack 6S).
Tension BEC (VBEC) : Alimentation du récepteur et servos.
Courant (CURR) : Consommation instantanée en ampères (A), avec max et moyenne.
Capacité restante (FUEL) : Pourcentage de batterie restante (%), avec barre visuelle et stats (mAh consommés, temps restant estimé).
RPM (RPM) : Tours par minute du rotor principal.
Signal radio (RSSI) : Force du signal en % (avec min tracked).
Température FBL (TFBL) : Température du contrôleur Flybarless, avec max.
Température ESC (TESC) : Température du régulateur de vitesse, avec max.
Consommation (CONS) : mAh utilisés depuis le démarrage.
VFR : Qualité du lien frame rate (en %).
Charge processeur FBL (CHP) : Pourcentage max d'utilisation du processeur du FBL.
Timer : Temps de vol en minutes:secondes.
Compteur de vols : Nombre total de vols (incrémenté auto quand timer >30s).
Stats supplémentaires (si écran assez grand) : Courant moyen/max, mAh/min, temps de vol restant estimé (basé sur conso actuelle).

Les jauges changent de couleur :

Bleu : Tout va bien.
Orange : Attention (seuils moyens).
Rouge : Critique (seuils hauts/bas).

Quand le signal RSSI est stable à 100% (indicateur vert), il tracke les min/max (ex. : RSSI min, fuel min) pour analyse post-vol. Si liaison perdue (RSSI=0), il montre les min/max en superposition.
Annonces vocales : Si capacité < seuil configuré (ex. 40%), il annonce vocalement tous les 3% (ex. "30 pourcent").
Réglages Possibles
Vous pouvez personnaliser via les options du widget dans EdgeTX (jusqu'à 10 options) :

Thick : Épaisseur des arcs (8-12, défaut 10). Pas utilisé en mode segments.
Cells : Nombre de cellules de la batterie (3-6, défaut 6) pour calculer voltage par cellule.
SeuilInfo : Seuil pour annonces vocales de capacité (%) (20-50, défaut 40). Annonce tous les 3% en dessous.
Couleurs :
ColorBlue : Couleur normale (défaut bleu).
ColorOrng : Avertissement (défaut orange).
ColorRed : Critique (défaut rouge).
ColorBg : Fond du widget (défaut noir).
ColorArcBg : Fond des jauges (défaut gris foncé).
ColText : Couleur des textes principaux (défaut blanc).
ColText2 : Couleur des textes secondaires (défaut blanc).


Choix du mode d'affichage : Via Variable Globale 7 (GV7) dans EdgeTX.

0 : Mode "segments" (comme des barres LED horizontales, simple et clair).
1 : Mode "arcs" (cercles arrondis, plus moderne).
Utilisez le script tool "All_In_1_Display.lua" (dans /SCRIPTS/TOOLS/) pour changer facilement : Appuyez sur ENTER pour toggler, EXIT pour quitter.

Configuration des capteurs : Par défaut, il utilise des noms standards (ex. "Vbat" pour tension). Pour adapter à vos capteurs :

Utilisez le script tool "All_In_1_Sensors.lua" (dans /SCRIPTS/TOOLS/).
Sélectionnez chaque capteur (ex. "Tension pack"), choisissez la source télémétrique dans la liste (molette + ENTER).
Sauvegarde auto dans "AllIN1_cfg.lua". Il recharge toutes les ~10s pour mises à jour dynamiques.

Ce widget est autonome, pas besoin de config compliquée. Si vous volez, il compte les vols et estime le temps restant basé sur conso réelle (après 30s de vol). Pour plus de détails techniques, regardez les scripts !