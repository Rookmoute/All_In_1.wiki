**🚀 Widget EdgeTX 2.11.X: "All_IN_1" – Compatible bouton ou tactile ! 🚀**

Si vous pilotez des hélicos sous RotorFlight, ce widget All_IN_1 (version 2.1.0) (en Français pour le moment) est un dashboard tout-en-un qui affiche toutes vos télémétries essentielles sur l'écran de votre radio.
 
Fini les widgets multiples qui encombrent – tout est regroupé, personnalisable et super visuel ! 😎

Je vais vous expliquer toutes les fonctionnalités en détail, basées sur le code Lua. 
C'est du home-made, à **afficher en plein écran avec ou sans barre titre.**
________________________________________
**1.	Points forts du widget, gestion de la capacité et outil pour choisir vos capteurs**

*	Vous configurez votre batterie dans l’affichage, de 1000 mAh à 10000 mAh ainsi vous n’êtes plus dépendant du réglage RotorFlight.

*	Vous devez créer un capteur télémétrie mAh avec source Curr, calculé et Consomm en formule
*	Votre capacité restante sera calculée par le widget en fonction de votre batterie et du capteur mAh.

*	Dans les réglages du widget, Seuil Info, vous réglez la valeur entre 20 et 50 pour que le script vous informe vocalement tous les 3% de la capacité restante à partir de ce seuil.

*	**Dans TOOLS vous choisissez vos capteurs** avec un écran très simplifié.
________________________________________
**2. Affichage Principal des Télémétries**
Le widget lit et affiche en temps réel une tonne de données de capteurs :
*	VBAT : Tension batterie principale (ex. LiPo).
*	VBEC : Tension BEC (régulateur pour électronique).
*	CURR : Courant consommé (en A).
*	RPM : Tours par minute (ex. tête rotor pour hélicos).
*	RSSI : Signal radio (qualité lien RX/TX en %).
*	TFBL : Température FBL (contrôleur flybarless).
*	TESC : Température ESC (contrôleur moteur).
*	CONS : Consommation totale (en mAh).
*	VFR : Qualité frame rate (en %).
*	CHP : Charge processeur FBL max en temps réel.
________________________________________
**3. Deux Modes d'Affichage Visuel**
Choisissez entre LEDS (barres linéaires) ou ARCS (jauges circulaires) – switchable via un bouton ou variable globale (GV7).
*	**Mode LEDS** (segments.lua) : Barres horizontales avec 10 segments par jauge. Couleurs dynamiques (bleu/orange/rouge) selon seuils (ex. fuel >50% bleu, <20% rouge). Affiche min/max quand liaison faible (VFR <5%).
*	**Mode ARCS** (arcs.lua) : Circulaires avec arcs remplis (270°). Épaisseur configurable (option "Thick") Couleurs configurables comme le mode LEDS. Affiche un arc intérieur pour min/max (rouge pour alertes).
Les deux modes montrent les valeurs actuelles + extrêmes (ex. min RSSI, max TEMP). Super pour monitorer en vol ! 📈
________________________________________
**4. Suivi des Extrêmes et Stats Avancées**
*	Mins/Max : Tracke automatiquement les minima (ex. RSSI min, VFR min) et maxima (ex. TEMP max, Courant max) pendant le vol. Reset quand timer <30s et repasse >30s (détection décollage).
*	Stats Batterie : Barre de capacité (en %) avec couleurs dynamiques. Calcule :
*	Courant moyen/maxi.
*	Conso moyenne (mAh/min).
*	Temps restant estimé (basé sur conso actuelle, si >30s de vol).
*	Compteur de Vols : Incrémente auto (GV8) à chaque décollage détecté. Affiche "Vols: X".
________________________________________
**5. Alertes et Annonces Vocales**
*	Fuel Bas : Annonce vocale du % batterie quand < seuil configurable ("SeuilInfo", def 40%). Parle tous les 3% en dessous (ex. "30 pourcent").
*	Couleurs Alertes configurables : 
*	Capacité : Bleu >50%, Orange 20-50%, Rouge <20%.
*	TEMP (TFBL/TESC) : Bleu <40°C, Orange 40-60°C, Rouge >60°C.
*	RSSI/VFR : Bleu >60%, Orange 40-60%, Rouge <40%.
*	**Tracking activé quand RSSI=100% >2s (mode "vol en cours"). Ce tracking permet d’avoir un enregistrement correct de la valeur mini du RSSI.**
________________________________________
**6. Personnalisation et Édition**
*	Options Widget : Dans l'interface EdgeTX– Épaisseur traits, Nb cellules batterie, Seuil alerte, Couleurs (Bleu/Orange/Rouge/Fond/Arcs/Texte).
*	Config Capteurs : Dans TOOLS via affichage simplifié pour mapper vos capteurs (ex. mAh pour avoir le cumule de consommation. Recharge auto toutes les 100 boucles.
*	Édition Capacité : Bouton "LiPo: XmAh" cliquable (tactile ou ENTER). Popup avec +/-/valeur (10-200 x100mAh). Sauvegarde en GV1.
*	Changement Mode : Bouton icône écran. Popup avec "LEDS" ou "ARCS" (sélection +/-/ENTER). Sauvegarde en GV7.
*	Anti-Rebond Tactile : Pour écrans tactiles, ignore taps rapides (<0.2s).
________________________________________
**7. Installation Rapide**
*	Copiez les dossiers /WIDGETS et /SCRIPTS/ dans votre SD.
*	Ajoutez le widget à un écran télémétrie en plein écran avec ou sans barre titre.
*	Testez ! Si erreur (ex. fichier manquant), il affiche un message clair.

