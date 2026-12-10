# JOURNAL.md — Journal d'équipe, CEG 3536, projet final 

Équipe : Ilies Allal, Salim Allal, Yana Océane Randrianelson et Adam Goulart, Section : A01 (groupe 9)  
Dépôt Git : https://github.com/Ilii13/LabCEG3536_Groupe9.git

 Pour le projet, Ilies est resté responsable du code et de l'intégration, Adam et Salim se sont partagé les essais, et Océane la rédaction. La validation a tourné : chaque période, une autre personne relisait le travail. Chacun a aussi écrit au moins un pilote I²C.

# Partie I

## Partie I — Rôles et rotation

| Séance | Réalise | Valide | Pilote I²C écrit par chacun | Pilote SPI ou routine assembleur de chacun |
|---|---|---|---|---|
| Séance 1 (20 nov.) | Ilies (code), Adam et Salim (essais), Océane (rédaction) | Salim | Ilies : TouchPad ; Adam : extenseur des DEL ; Salim : extenseur des commutateurs ; Océane : LCD et rétroéclairage | Ilies : trame_xor8 |
| Entre les séances | Ilies (code, tableau.c), Océane (rédaction) | Adam | — | Ilies : crit.s |
| Séance 2 (27 nov.) | Ilies (essais), Adam et Salim (co), Océane (code) | Océane | — | Adam : SPI1 et BME680 ; Salim : gestionnaire EXTI9 (exti_l4.s) |

## Partie I — Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Pas de l'horloge I²C | (PRESC + 1) / 4 MHz | (0 + 1) / 4 MHz = 250 ns | T1 |
| SCL bas / SCL haut | (SCLL + 1) × pas / (SCLH + 1) × pas | 20 × 250 ns = 5,0 µs / 16 × 250 ns = 4,0 µs | T1 |
| Fréquence SCL (avec les délais de synchronisation) | 1 / (5,0 + 4,0 + délais ≈ 1,3 µs) | environ 97 kHz calculé ; 94,1 kHz mesuré | T1 |
| `TIMINGR` retenu | PRESC = 0, SCLDEL = 4, SDADEL = 2, SCLH = 15, SCLL = 19 | 0x00420F13 | T1 |
| Durée d'une écriture de deux octets de données | 27 bits / fréquence SCL | 27 / 94,1 kHz = 287 µs (mesuré : 1 291 cycles = 323 µs, avec START, STOP et attentes) | T1 (DWT) |
| Débit SPI | PCLK2 / 2^(BR + 1) | 4 MHz / 2^(1 + 1) = 1 MHz | T7 |
| Pire cas de réécriture du LCD | 32 caractères × (position + caractère) × 1 tick | 32 × 2 × 1 ms = 64 ms | T3 |
| Transactions I²C par seconde au repos | relevé sur 10 s | 1 647 transactions en 10 s, soit environ 165 par seconde | T10 |

## Partie I — Relevés des modules

| Module | Relevé | Valeur | Preuve (fichier) |
|---|---|---|---|
| Bus I²C | Adresses trouvées par `i2c_scan` | 0x2D, 0x38, 0x39, 0x3E, 0x5A (ligne « I,5,2D,38,39,3E,5A ») | Figure T1-a |
| Bus I²C | `GPIOF->IDR` bits 0 et 1 au repos ; `I2C2->ISR` après une transaction | IDR = 0x3 (SDA et SCL à 1) ; BUSY = 0 | Figures T1-d et T1-e |
| Extenseur des DEL | Octet écrit pour allumer Y1 seule ; R4 seule | Non relevé séparément ; changement observé : sortie 255 → 219 | Figure T2-f |
| Extenseur des commutateurs | Octet lu au repos ; SW1 enfoncé ; SW8 enfoncé | Non relevé en octets ; chaque appui donne une ligne E,t,10,n | Figures T2-a et T2-b |
| LCD | Octets de commande confirmés (fonction, allumage, effacement, mode) | Affichage correct des deux pages ; octets non relevés au débogueur | Figures T3-g et T3-h |
| Rétroéclairage | Registres rouge / vert / bleu confirmés | Rouge en MANUEL et en alarme, vert en AUTONOME | Figures T3-f, T3-g et T11-f |
| TouchPad | Front actif de THI ; `0x5E` relu après `tp_init` ; deux seuils relus | Front descendant (EXTI6) ; 0x5E = 0x8C ; seuils 12 et 6 | Section L4-A |
| Capteur environnemental | Identifiant lu ; page utilisée pour chaque registre | 0x61 ; SPI1 CR1 = 0x034C, CR2 = 0x1700 | Figure T7-a |
| Capteur environnemental | Température / humidité / pression au repos ; écart avec le capteur analogique | 24,9 °C / 26,7 % / 1016,0 hPa ; analogique 25,1 °C, écart 0,2 °C | Figures T7-a et T3-h |
| PIR | Durée du niveau haut ; `pir_t_ms` de deux fronts successifs | Front à 10 927 ms, PWM à 0 à 10 989 ms ; durée du niveau haut non relevée | Figure T6-a |

Table des touches (électrode → touche), relevée au débogueur :

| Électrode | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Touche | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Fn | Next/Back |

## Partie I — Essais hôte (E11)

| Plateforme | Compilateur et version | `test_evq` (réussis / échecs) | `test_tableau` (réussis / échecs) | Date et validation Git |
|---|---|---|---|---|
| Windows | MinGW-w64 GCC 13 | compilé sans avertissement, non exécuté | compilé sans avertissement, non exécuté | 9 déc. |
| Linux | gcc 13.3.0 (Ubuntu 24.04) | 10 / 0 | 6 / 0 | 7 déc. |
| STM32 (cible) | arm-none-eabi-gcc | commande `q` : Q,echecs=0 | commande `f` : F,echecs=0 | 4 déc. |

Cas ajoutés à `tableau_test.c` (au-delà des 6 fournis) :

| Cas | Description | Résultat |
|---|---|---|
| — | Aucun cas ajouté : les 6 cas fournis couvrent les deux pages et le formatage | 6 / 0 |

## Partie I — Banc de `trame_xor8` (T9)

| Cas | Attendu | Obtenu | Verdict |
|---|---|---|---|
| Chaîne vide | 0x00 | 0x00 | Réussi |
| « A » | 0x41 | 0x41 | Réussi |
| « T,0 » | 0x48 | 0x48 | Réussi |
| « 123456789 » | 0x31 | 0x31 | Réussi |
| Octets 0x00 à 0xFF | 0x00 | 0x00 | Réussi |

La commande `x` répond « X,echecs=0 » sur la carte (figure T9-a).

## Partie I — Journal des séances

### Séance 1 — 20 nov. — réalise : Ilies, Adam, Salim et Océane / valide : Salim
- Objectifs : faire marcher le bus I²C, les extenseurs et le LCD.
- Fait : configuration de I2C2, balayage du bus, pilotes des DEL, des commutateurs et du LCD.
- Décisions (découpage, répartition du bus, format des lignes) : une seule transaction I²C par tick ; le TouchPad passe en premier, puis les commutateurs, les DEL et le LCD. Les lignes E gardent le format « E,temps,type,valeur ».
- Difficultés et solutions : le calcul de TIMINGR a été vérifié à la mesure DWT (94,1 kHz, dans l'intervalle de 90 à 100 kHz).
- Mesures : balayage du bus, TIMINGR, IDR et BUSY (T1).
- Validations Git : voir l'historique du dépôt (git log)

### Entre les séances — travail sur hôte
- Fait (tableau.c, test_tableau, fsm.c, lecture de l4a_defaut.c) : tableau.c complété, test_tableau réussi (6 cas), début de fsm.c, lecture de l4a_defaut.c pour le diagnostic L4-A.
- Validations Git : voir l'historique du dépôt (git log)

### Séance 2 — 27 nov. — réalise : Ilies, Adam, Salim et Océane / valide : Océane
- Objectifs : TouchPad, capteur environnemental, PIR, télémétrie et diagnostic L4-A.
- Fait : pilote du TouchPad, SPI1 et BME680, gestionnaire EXTI9 en assembleur, trame_xor8, démonstration intermédiaire.
- Décisions : le gestionnaire PIR ne touche pas au bus ; il lève un drapeau et la boucle principale fait le reste.
- Difficultés et solutions : la télémétrie perdait des ticks (ticks_perdus = 46 656, 4,55 Hz au lieu de 5 Hz). La correction a été faite à la séance 3 (voir la décision collective).
- Mesures (capteur, PIR, télémétrie, L4-A) : identifiant 0x61, arrêt PIR en 62 ms, 0x5E relu à 0x80 dans la version défectueuse.
- Validations Git : voir l'historique du dépôt (git log)

## Partie I — Composante L4-A : diagnostic d'un défaut TouchPad/I²C

Variante : 0 — version défectueuse et version corrigée : voir l'historique de l4a_defaut.c dans le dépôt (git log)

1. Symptôme (attendu, observé, conditions de reproduction) : avec `l4a_tp_init` et `l4a_tp_lire`, un appui devrait donner une ligne « E,t,8,x », un bip, ou « VERROU » si Touch En est à 0. Aucun de ces effets n'apparaît. Pourtant, i2c_erreurs reste à 0 et l'adresse 5A est bien dans la ligne I. Le défaut revient à chaque redémarrage.

2. Hypothèses, classées avant toute mesure :

| Rang | Hypothèse | Niveau (lignes et broches / adressage et protocole / configuration du composant / interruption et garde) | Ce qu'on observerait si elle était vraie |
|---|---|---|---|
| 1 | Électrodes pas mises en marche (registre 0x5E) ou seuils faux | Configuration du composant | 0x5E relu différent de 0x8C, ou seuils différents de 12 et 6 |
| 2 | THI n'arrive pas, ou la garde Touch En bloque | Interruption et garde | thi_flag reste à 0 alors que EXTI6 est bien configuré |
| 3 | Mauvaise adresse ou octets inversés | Adressage et protocole | NACK, i2c_erreurs en hausse, SADD différent de 0xB4 |

3. Mesures :

| Hypothèse visée | Mesure (registre, balayage, relecture, compteur) | Résultat | Preuve (fichier) |
|---|---|---|---|
| 1 | Relecture de 0x5E, 0x41 et 0x42 | 0x5E = 0x80 au lieu de 0x8C | Débogueur, Live Expressions |
| 2 | EXTI6 (FTSR1, IMR1), touch_enabled, thi_flag | Bits à 1, thi_flag reste à 0 | Débogueur, Live Expressions |
| 3 | i2c_erreurs, NACKF, I2C2->CR2 | 0 erreur, SADD = 0xB4 | Débogueur, Live Expressions |

4. Essai discriminant — prédiction écrite **avant** l'essai : si l'hypothèse 1 est la bonne, écrire 0x8C dans 0x5E doit suffire pour que chaque appui donne une ligne E.

   Résultat de l'essai : après la correction, chaque touche donne une ligne E et Touch En à 0 affiche « VERROU ».

5. Interprétation (hypothèses écartées, hypothèse retenue, pourquoi) : l'hypothèse 3 est écartée, car le bus répond sans erreur à la bonne adresse. L'hypothèse 2 est écartée aussi : l'interruption est bien configurée, et thi_flag reste à 0 seulement parce que le composant ne détecte rien. L'hypothèse 1 est retenue : avec 0x5E = 0x80, aucune électrode n'est en marche.

6. Correction et non-régression (les 12 touches, la garde Touch En) : dans l4a_defaut.c, la valeur écrite dans 0x5E passe de 0x80 à 0x8C. Ensuite, les touches 0 à 9, Fn et Next donnent chacune une ligne E. Deux touches ensemble sont ignorées, et Touch En à 0 refuse la touche avec « VERROU » (T4).

7. Conclusion et limites (ce qui est démontré, ce qui est supposé, ce qui reste à vérifier) : le défaut vient de la valeur écrite dans 0x5E, et la corriger suffit. Les seuils n'ont pas été modifiés ; leur réglage fin n'a pas été testé avec des doigts mouillés ou des gants.

## Partie I — Table des états et des priorités (en vue du jalon J3)

| État | Événement (par priorité décroissante) | Condition | État suivant | Sorties (moteur, DEL, avertisseur, LCD) |
|---|---|---|---|---|
| ARRÊT | E-Stop, défaut, User | User avec le sens avant ou arrière | ARRÊT_URGENCE, DÉFAUT, MARCHE_AVANT ou MARCHE_ARRIÈRE | Moteur coupé, LCD « ARRET » |
| MARCHE_AVANT | E-Stop, défaut, obstacle ou PIR, feu, limitation, User | — | ARRÊT_URGENCE, DÉFAUT, ARRÊT_ÉVÉNEMENT, ARRÊT | Moteur en avant, consigne bornée par le plafond |
| MARCHE_ARRIÈRE | E-Stop, défaut, obstacle ou PIR, feu, User | — | ARRÊT_URGENCE, DÉFAUT, ARRÊT_ÉVÉNEMENT, ARRÊT | Moteur en arrière |
| ARRÊT_URGENCE | Fn | E-Stop relâché | ARRÊT | Moteur coupé, DEL rouge, avertisseur, LCD « URGENCE » |
| ARRÊT_ÉVÉNEMENT | E-Stop, défaut, Fn | cause disparue (PB9 = 0, SW1 relâché) | ARRÊT | Moteur coupé, rétroéclairage rouge clignotant, cause affichée |

Priorités des interruptions (valeur, justification) : E-Stop — 0, il doit couper le moteur avant tout le reste ; encodeur — 1, pour ne perdre aucun front ; SysTick — 2, la base de temps ; PIR — 2, il lève seulement un drapeau ; THI — 3, le TouchPad peut attendre quelques millisecondes.

## Partie I — Tableau des essais (T1 à T10)

| Essai | Date | Résultat observé | Verdict | Preuve (fichier) |
|---|---|---|---|---|
| T1 Bus I²C et balayage | 4 déc. | Ligne I,5,2D,38,39,3E,5A ; TIMINGR = 0x00420F13 ; 94,1 kHz ; écriture en 323 µs ; NACK compté puis reprise | Réussi | Figures T1-a à T1-g |
| T2 Extenseurs | 4 déc. | Une ligne E par appui ; SW1 et SW2 ensemble donnent deux lignes ; DEL réécrites seulement quand elles changent (27 écritures en 10 s sans changement) | Réussi en partie (les 20 appuis ne sont pas tous sur la capture) | Figures T2-a à T2-f |
| T3 LCD et rétroéclairage | 4 déc. | F,echecs=0 ; pages conduite et capteurs ; rouge en MANUEL, vert en AUTONOME | Réussi en partie (pages ARRÊT, MARCHE AR, URGENCE et bleu non photographiés) | Figures T3-a à T3-h |
| T4 TouchPad et garde | 27 nov. et 4 déc. | Une ligne E par touche ; deux touches ignorées ; Touch En à 0 : « VERROU » | Réussi | Figures T4-a à T4-d |
| T5 Commandes du TouchPad | 4 déc. | Plafond à 50, 90 et 100 % ; Next refusé en marche | Réussi | Figures T5-a à T5-e |
| T6 PIR | 27 nov. et 4 déc. | Arrêt en 62 ms ; Fn refusé tant que PB9 = 1 | Réussi | Figures T6-a à T6-d |
| T7 Capteur environnemental | 27 nov. et 4 déc. | ID 0x61 ; écart de 0,2 °C ; humidité > 70 % : consigne limitée à 30 % | Réussi | Figures T7-a à T7-e |
| T8 Événements et priorités | 27 nov. et 4 déc. | SW3 : 30 % ; SW1 : feu ; SW1 et SW2 : obstacle prioritaire ; SW4 : fin | Réussi | Figures T8-a à T8-f |
| T9 Télémétrie contrôlée | 4 déc. | X,echecs=0 ; 5,00 Hz et ticks_perdus = 0 avec le main.c corrigé | Réussi après correction | Figures T9-a à T9-e |
| T10 Robustesse et non-régression | 4 déc. | Commande d : DÉFAUT code 2 ; file saturée (max 32, 9 débordements) ; Z,ok | Réussi | Figures T10-a à T10-d |

# Partie II

## Partie II — Rôles et rotation

| Période | Réalise | Valide | Module sans matériel de chacun | Routine assembleur ou intégration de chacun |
|---|---|---|---|---|
| Entre les séances 1 et 2 (prise en main de l'outil) | Ilies (code), Adam et Salim (essais), Océane (rédaction) | Salim | Ilies : fsm.c ; Salim : test_fsm | Ilies : intégration de automate_gen.c |
| Séance 2 (27 nov.) | Ilies (code), Adam et Salim (essais), Océane (rédaction) | Adam | Adam : essais de la file (test_evq) | Ilies : evq.c avec crit_entrer et crit_sortir |
| Jalon J3 (27 nov.) | Ilies (automate.json) | Océane | — | — |
| Entre les séances 2 et 3 | Ilies (code), Adam et Salim (essais hôte) | Salim | Ilies : trajet.c et regul.c ; Adam : test_trajet et test_regul ; Salim : surv.c, essai.c et test_surv | — |
| Séance 3 (4 déc.) | Ilies (code), Adam et Salim (essais), Océane (rédaction) | Adam | — | Ilies : correction de main.c (répartition des tâches) |
| Démonstration finale (4 déc.) | Toute l'équipe | Océane | — | — |

## Partie II — Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Fronts par fenêtre à 100 tr/min | 100 × 748 / 600 | 124,7 fronts | T14 |
| Résolution de la vitesse à 100 tr/min | 1 front / fronts par fenêtre | 1 / 124,7 = 0,8 % | T14 |
| Constante Q16.16 de la fenêtre de 100 ms | 600 × 65 536 / 748, arrondie | 52 569 | banc du lab. 3 |
| Fronts du trajet de référence | 105 × 748 | 78 540 fronts | T13 |
| Durée prévue du trajet de référence | somme des tours / (tr/min / 60) | 20 / 2,5 + 40 / 4,17 + 15 / 1,67 + 30 / 3,33 = 8 + 9,6 + 9 + 9 = 35,6 s | T13 |
| Commande initiale du régulateur à 150 tr/min | 150 × 100 / 340 | 44 % | T14 |
| Durée de masquage admise | 200 cycles / 4 MHz | 50 µs | T11 |
| Occupation de la file au pire cas prévu | rafale `e` de la commande d'essai | 32 (file pleine, le reste refusé) ; 1 à 2 au repos | T11 |

## Partie II — Automate (L5-B)

| Date | Version de la table (somme) | Résultat du vérificateur | Erreurs et contre-exemples | Correction |
|---|---|---|---|---|
| 4 déc. | 9EE89009 | RESULTAT OK : 7 états accessibles, 10 entrées, 8 invariants, table complète et déterministe | Aucun | — |
| 7 déc. | copie fautive (automate_fautif.json) | Invariant 2 violé | ARRET_EVENEMENT --USER_AUT--> AUTONOME | Transition retirée ; retour à la version 9EE89009 |

Invariants imposés et ajoutés par l'équipe :

| Invariant | Type | Pourquoi | Résultat |
|---|---|---|---|
| 1. Moteur à 0 dans INIT, PRÊT et les trois arrêts | Imposé | Le moteur ne doit jamais tourner à l'arrêt | OK |
| 2. Pas de passage direct d'un arrêt vers MANUEL ou AUTONOME | Imposé | Pas de reprise sans Fn | OK |
| 3. ESTOP mène à ARRET_URGENCE depuis tous les états | Imposé | Priorité absolue de l'E-Stop | OK |
| 4 et 5. Pas de passage direct entre MANUEL et AUTONOME | Ajouté | On change de mode seulement à l'arrêt | OK |
| 6. Alarme à 1 implique moteur à 0 | Ajouté | Cohérence des sorties | OK |
| 7 et 8. Tous les états sont atteignables et PRÊT reste atteignable | Ajouté | Pas d'état mort ni de blocage | OK |

Version fautive conservée : fichier `hote/automate/automate_fautif.json`, contre-exemple :

```
INIT --INIT_OK--> PRET --USER_MAN--> MANUEL --OBSTACLE--> ARRET_EVENEMENT --USER_AUT--> AUTONOME
invariant 2 viole : AUTONOME atteint depuis un arret sans ACQUIT
```

Correspondance entre les événements de la file et les entrées du modèle
(traduction faite dans `fsm.c`) :

| Événement, garde | Entrée du modèle |
|---|---|
| EV_ESTOP | ESTOP |
| Défaut I²C, encodeur muet, sens opposé, commande s ou n, SW5 | DEFAUT |
| SW2 (obstacle) ou PIR | OBSTACLE |
| Température ≥ 50,0 °C | THERMIQUE |
| SW1 (feu rouge) | FEU |
| SW4 ou fin du dernier segment | FIN |
| Fn, si la cause a disparu | ACQUIT |
| Fin de l'initialisation sans erreur | INIT_OK |
| User, mode = manuel | USER_MAN |
| User, mode = autonome | USER_AUT |

Comparaison des traces (au moins trois séquences) :

| Séquence | Pas | Hôte Windows | Hôte Linux | Cible (commande `g`) |
|---|---|---|---|---|
| 1 — urgence, obstacle, défaut et fin | 15 | Non exécuté | 15 lignes identiques | G,echecs=0 |
| 2 — feu, tentative de reprise, acquittement, fin | 14 | Non exécuté | 14 lignes identiques | G,echecs=0 |
| 3 — défaut, thermique, urgence, acquittement | 14 | Non exécuté | 14 lignes identiques | G,echecs=0 |

## Partie II — File d'événements et sections critiques (L5-A)

| Question | Réponse de l'équipe | Preuve |
|---|---|---|
| Producteurs (gestionnaires) et consommateur | Producteurs : E-Stop, PIR, rafale d'essai et boucle principale. Consommateur : la boucle principale. | evq.c, main.c |
| Instructions placées dans la section critique | Lecture et écriture de tete, queue, nombre et des compteurs | evq.c |
| Politique de débordement retenue, et pourquoi | Refus du nouvel événement, compté dans evq_debordements et signalé par « FILE ». Les essais existants n'avaient pas à être réécrits. | Figures T10-c et T11-f |
| Mécanisme de garantie pour E-Stop et défaut | Deux cases de secours, drapeau estop_flag et appel direct de fsm_traiter si l'ajout échoue | test_evq, cas 9 |
| `crit_autotest` (commande `c`) : cas réussis | Tous : C,echecs=0 | Figure T11-a |
| `crit_max_cycles` relevé (repos, scénario S3, rafale) | 38 à 43 au repos ; 99 après la rafale (24,8 µs, sous 50 µs) ; S3 non relevé | Figures T9-b et T11-b |
| `evq_max` relevé (repos, scénario S3, rafale) | 1 à 2 au repos ; 32 pendant la rafale ; S3 non relevé | Figures T11-c et T11-d |
| Rafale `e` : événements acceptés, refusés, consommés | Total 3 → 42 (39 acceptés), débordements 0 → 8 (8 refusés), file vide ensuite (tous consommés) | Figures T11-c et T11-d |
| Délai de E-Stop pendant une rafale | Non mesuré | — |

## Partie II — Réglage du régulateur

Les gains de départ ont donné le résultat demandé dès le premier essai, donc ils ont été gardés.

| Essai | Kp (Q8) | Ki (Q8) | Consigne (tr/min) | Vitesse à 2 s | Erreur (%) | Dépassement | Observation |
|---|---|---|---|---|---|---|---|
| 1 | 26 | 26 | 150 (S1) | 149,2 à 150,8 | 0,5 | Aucun | Stable |
| 1 | 26 | 26 | 250 (S2, reprise) | 252,7 (à 2,2 s) | 1,1 | Faible | Stable après la reprise au feu rouge |
| 1 | 26 | 26 | 100 (S3) | 94,7 à 101,1 | 5,3 | Aucun | Plus d'écart à basse vitesse (résolution de 0,8 %) |
| 1 | 26 | 26 | 200 (S4) | 200,5 | 0,3 | Aucun | Lu sur le LCD (figure T3-g) |

Gains retenus : Kp = 26/256, Ki = 26/256 — raison : erreur sous 10 % à 2 s dans les quatre segments, sans dépassement gênant. Sur PC, l'erreur reste sous 0,5 %.

## Partie II — Relevés de la partie II

| Essai | Relevé | Valeur | Preuve (fichier) |
|---|---|---|---|
| T13 | Distance aux changements de segment (20, 60, 75) et à la fin (105) | S1 → S2 à dist_x10 = 200 (20 tours) ; S3 vu à 61,4 tours ; fin à 105 tours non capturée | Figures T14-a et T14-c |
| T13 | Reprise après un arrêt au feu rouge : distance avant / après | 23,8 tours / 23,8 tours | Figures T13-a et T13-b |
| T14 | Erreur 2 s après chaque changement de consigne (quatre segments) | 0,5 % ; 1,1 % ; 5,3 % ; 0,3 % | Figures T14-a à T14-d, T3-g |
| T14 | Plafond abaissé pendant S2 : commande et vitesse | Consigne ramenée à 102 tr/min (30 % de 340) | Figure T14-b |
| T15 | Délai entre la commande `s` et l'état DÉFAUT | 518 ms (4 627 → 5 145 ms) | Figure T15-a |
| T15 | Délai entre la commande `n` et l'état DÉFAUT | Non relevé | — |
| T16 | Limitation à 42,0 °C ; arrêt à 52,0 °C ; sortie à 25,0 °C | 42,0 °C : limitation ; arrêt thermique 54 ms après la commande 2 ; niveau 0 en 5 ms après la commande 3 | Figure T16-a |
| T18 | Initialisation : durée de INIT, ressources vérifiées | INIT puis PRÊT, init_ok = true ; bus, capteur et TouchPad vérifiés | Figure T18-a |
| T18 | Démarrage avec un module absent (commande `d`) | État 6 (DÉFAUT), init_ok = false | Figure T18-d |

## Partie II — Portage (L5-C)

| | Windows x86-64 | Linux x86-64 | STM32 |
|---|---|---|---|
| Compilateur et version | MinGW-w64 GCC 13 | gcc 13.3.0 | arm-none-eabi-gcc (STM32CubeIDE 2.2.0) |
| Options | -std=gnu11 -Wall -Wextra -O0 -g | -std=gnu11 -Wall -Wextra -O0 -g | -mcpu=cortex-m33 -mthumb |
| Tailles : `int`, `long`, pointeur, `size_t` | 4 / 4 / 8 / 8 | 4 / 8 / 8 / 8 | 4 / 4 / 4 / 4 |
| Fichiers remplacés (couche d'adaptation) | crit_hote.c remplace crit.s ; banc.h | crit_hote.c remplace crit.s ; banc.h | Aucun |
| `test_evq` / `test_tableau` | Compilés, non exécutés | 10 / 0 et 6 / 0 | Q,echecs=0 et F,echecs=0 |
| `test_trajet` / `test_regul` / `test_surv` | Compilés, non exécutés | 15 / 0, 15 / 0 et 35 / 0 | Essais sur le banc (T13 à T16) |
| `test_automate` (traces) | Non exécuté | 3 séquences identiques | G,echecs=0 |
| Rejeu de la trace du scénario S3 | Non fait | Non fait | — |
| Rejeu de la trace du scénario S5 | Non fait | Non fait | — |

Différences observées et explication : `long` fait 4 octets sous Windows (modèle LLP64) et 8 sous Linux (LP64). Le code n'utilise que des types à taille fixe (uint32_t, int32_t), donc evq_event_t fait 12 octets sur les trois plateformes. Sur hôte, il n'y a ni PRIMASK ni interruptions : crit_hote.c remplace crit.s par des fonctions vides.

## Partie II — Décision collective et désaccord (L5-D)

Décision technique prise en équipe :

| Élément | Contenu |
|---|---|
| Question à trancher | Comment supprimer les ticks perdus de la télémétrie (46 656 ticks perdus, 4,55 Hz au lieu de 5 Hz) ? |
| Options envisagées | Passer l'horloge à 16 MHz ; alléger les tâches ; répartir les tâches dans le temps |
| Critères | Risque de casser autre chose, temps restant avant la démonstration, facilité à prouver le résultat |
| Choix et raison | Répartir les tâches (t modulo 10 : potentiomètre à 2, capteur à 4, LCD à 7). Passer à 16 MHz obligeait à recalculer TIM1, SysTick, l'ADC, LPUART1, I2C2 et SPI1. |
| Résultat observé après coup | ticks_perdus = 0 et 5,00 Hz avec le main.c corrigé (figures T9-b et T9-d) |

Désaccord (scénario de `dossier/scenario_desaccord.md`, faute de vrai désaccord) :

| Élément | Contenu |
|---|---|
| Objet du désaccord | Quand la file est pleine, faut-il refuser le nouvel événement ou écraser le plus ancien ? |
| Position de chacun | Ilies voulait écraser le plus ancien, pour garder les événements récents. Salim et Adam voulaient refuser le nouvel événement, pour ne pas réécrire les essais existants. Océane a noté les arguments et proposé de trancher avec les critères. |
| Démarche suivie | Les critères ont été écrits avant de discuter : ne jamais perdre d'E-Stop ni de défaut, masquer moins de 200 cycles, limiter le risque de régression, tenir compte du temps. Les deux options ont ensuite été comparées avec test_evq. |
| Issue | Refus avec deux cases de secours : le cas 9 de test_evq réussit sans réécrire les essais existants. Le choix serait revu si des événements trop anciens posaient problème dans fsm.c. |

## Partie II — Séances

### Séance 2 — date : 27 nov.

- Objectifs : intégrer l'automate et faire la démonstration intermédiaire.
- Réalisé : automate.json écrit et vérifié par l'outil, code généré intégré dans fsm.c, démonstration intermédiaire.
- Problèmes rencontrés, hypothèses, essais : T9 échouait à cause des ticks perdus. Hypothèse : trop de tâches longues sur le même tick.
- Validations Git (auteur, identifiant, objet) : voir l'historique du dépôt (git log)
- À faire avant la séance 3 : trajet, régulateur, surveillances, correction des ticks perdus.

### Entre les séances 2 et 3

- Réalisé : trajet.c, regul.c, surv.c et essai.c, avec leurs essais hôte (test_trajet, test_regul, test_surv).
- Validations Git : voir l'historique du dépôt (git log)

### Séance 3 — date : 4 déc.

- Objectifs : essais T11 à T18 sur la carte et démonstration finale.
- Réalisé : trajet complet, régulation, mode essai, captures T11 à T18.
- Problèmes rencontrés, hypothèses, essais : les ticks perdus restaient. Le main.c a été corrigé vers 16 h 50 en répartissant les tâches. Les captures prises avant ce changement montrent encore ticks_perdus en hausse.
- Validations Git : voir l'historique du dépôt (git log)
- À faire avant la démonstration finale : vidéo et rapport.

### Démonstration finale — date : 4 déc.

- Scénarios S1 à S5 : résultat de chacun : S1 réussi (INIT puis PRÊT, NRST en marche) ; S2 réussi (couleurs, plafond) ; S3 réussi en partie (arrêt au feu et reprise au même endroit, fin à 105 tours non capturée) ; S4 réussi (PIR, commandes 1, 2 et 3, souffle sur le capteur) ; S5 réussi en partie (s, d et e faits ; n et délai de l'E-Stop non relevés).
- Questions posées et réponses à approfondir dans le rapport : questions sur la politique de débordement de la file et sur la correction des ticks perdus ; les deux sont expliquées dans le rapport (sections 6 et 11).

## Vidéo de présentation (énoncé, section 7.2)

Durée visée : 7 à 10 minutes. Filmer les scénarios dès qu'ils fonctionnent, sans attendre la veille de la remise.

| Séquence | Durée prévue | Qui parle | Ce qui est montré (véhicule, afficheur, télémétrie, code) | Tournée le |
|---|---|---|---|---|
| Présentation de l'équipe, du véhicule et de l'architecture | 1 min | Océane | Banc, schéma des modules | 4 déc. |
| Démonstration : conduite manuelle, trajet autonome, arrêt et reprise, E-Stop, défaut injecté | 4 min | Adam et Salim | Véhicule, LCD, télémétrie | 4 déc. |
| Explication technique du membre A | 1 min 30 | Ilies | Automate vérifié et code généré, file d'événements | 4 déc. |
| Explication technique du membre B | 1 min 30 | Salim | Trajet sur la distance et régulateur PI | 4 déc. |
| Bilan : limites, ce qui serait fait autrement | 1 min | Océane | Diapositive de bilan | 8 déc. |

Durée finale : 8 min environ — fichier : CEG3536_Projet_Groupe9.mp4 — outils de montage : Clipchamp

## Sources et outils

| Source ou outil | Usage |
|---|---|
| Compléments du laboratoire 4 et du projet | Squelettes de départ, bme680_comp.c, l4a_defaut.c, telemetrie.py |
| Outil `automate.py` | Vérification de automate.json, génération du code, comparaison des traces |
| Corrigé du laboratoire 3 (le cas échéant) | Base de la file d'événements et des routines assembleur |
| Fiches techniques, manuel | MPR121, AiP31068L, BME680, RM0438, DS12737, CMSIS, manuel de Zhu |
| Outils d'IA générative (outil, version, usage) ou « aucun usage » | ChatGPT (OpenAI, version web) : explication des consignes, aide pour certaines parties en C et en assembleur. 
