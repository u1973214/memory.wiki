Per a crear el menú he fet un html amb les opcions que diu l'enunciat conectat al menu_controller.js per obrir les altres pàgines.
Per a fer que les opcions funcionin amb phaser he guardat les variables del nombre de cartes i de la dificultat, per a que a l'hora de repartir les cartes tingui en compte aquest nombre i al fer un error tingui en compte la dificultat per a restar més o menys punt.
Per a fer que les cartes siguin aleatòries he fet un recorregut que omple amb un nombre aleatòris un array per agafar les posicions aleatòries d'un altre array que conté totes les cartes disponibles.
Per a fer que les cartes es quedin un segon mostrant-se he fet una funció timeout a dintre de l'if que detecta que no és correcte el click, a dintre de la funció de timeout faig un recorregut que fica totes les cartes visibles.

He pogut arreglar els problemes que havia tingut amb el merge, i a l'hora de que s'apliquin els canvis de les opcions(com a la pràctica 3).

