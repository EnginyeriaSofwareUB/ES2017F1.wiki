# Slothwars






## Objectius
* Destruir l'equip contrari de peresosos.
* Mantenir el teu propi equip viu.

## Descripció del mode de joc.
* Cada jugador pot formar-se un equip de 4 peresosos, que s'escolliran abans de començar la partida.
* La partida es fa sobre un mapa, el tamany del qual és més gran que la pantalla de l'ordinador. El disseny del mapa pot canviar segons la partida. 
* Els peresosos només poden caminar per les branques dels arbres del mapa. No poden anar per terra i generalment no podran ni volar ni nedar.
* Cada peresós té associat unes habilitats segons el tipus del que sigui. Així, hi pot haver un peresós que sigui mag (menys vida, però fa més mal) i un peresós que sigui tanck (menys mal, però més vida).
* Certes habilitats impliquen la destrucció de les branques del mapa. Si un peresós avança per un lloc on no hi ha branques, cau i es mor.
* Cada peresós disposa de "punts d'acció". Moure's i fer habilitats gasten aquests punts.

## Exemple de seqüència d'una partida.
* Quan es demana començar la partida, s'entra a la pantalla de sel·lecció d'equips.
* Els jugadors sel·leccionen un peresós cada un, per torns, fins completar un equip de 4. D'aquesta manera, cap dels dos té un aventatge substancial sobre l'altre. Cada cop, es té un temps màxim per realitzar l'elecció.
* La partida comença posicionant els 8 peresosos de forma aleatòria sobre el mapa, sobre terreny jugable (és a dir, no pot ser que algún peresós comenci dins l'aigua, cosa que implicaria que mor directament).
* Els torns funcionen de la següent manera: jugador 1 peresós 1 fa l'acció; jugador 2 peresós 1 fa l'acció; jugador 1 peresós 2 fa l'acció; jugador 2 peresós 2 fa l'acció; etcètera. Els torns, així, corresponen a cada peresós, i van canviant simultàniament entre un jugador i l'altre. Cada torn té un temps màxim per decidir les accions.
* Els punts d'acció es poden gastar tan en moviments com en habilitats. Compte, perquè una mala planificació pot voler dir que quedin punts d'acció sense gastar aquest torn.
* La partida respecte d'un jugador, pot tenir tres estats finals: victòria (has eliminat l'equip contrari), derrota (t'han eliminat l'equip), empat (us heu eliminat mutuament).
* A l'acabar la partida, es presenta una pantalla amb un resum de les estadístiques del joc (morts K.O., morts per caiguda, morts múltiples).

## Future work i millores
* Modes de joc diferent, per exemple: introduir un temps de partida límit.
* Introduir habilitats extres que es poden obtenir a partir d'objectes que caurien dins la partida de forma aleatòria.
* Possibilitat d'equipar objectes d'una armeria.
* Introduir efectes de temps (pluja, neu) que actuen de forma adversa als jugadors.
* Introduir la probabilitat de que els peresosos caiguin de forma aleatòria o es passin un torn sense fer res només perquè és la seva naturalesa.
* Posar diferents tipus de mapa.