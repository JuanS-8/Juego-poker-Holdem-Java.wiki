# Reglas de Negocio

| Código | Descripción | Requerimiento | Usuario Funcional |
|---|---|---|---|
| RN01 | La mesa admite como máximo 4 jugadores y 1 crupier, para un total de 5 participantes | RQ02 | @Valerie-23, @JuanS-8 |
| RN02 | En cada partida hay exactamente 1 jugador humano y 3 jugadores bot. El crupier siempre es un bot | RQ02 | @Valerie-23, @JuanS-8 |
| RN03 | El crupier solo baraja, quema y reparte cartas. No apuesta, no tiene fichas y no recibe cartas | RQ03, RQ08 | @Valerie-23, @JuanS-8 |
| RN04 | Se usa una baraja francesa de 52 cartas (4 palos y 13 valores, del 2 al As), sin comodines, y se baraja al inicio de cada mano | RQ03 | @Valerie-23, @JuanS-8 |
| RN05 | Cada jugador inicia la partida con 1.000 fichas, y las ciegas son de 10 (pequeña) y 20 (grande), salvo que el usuario configure otros valores | RQ01 | @Valerie-23, @JuanS-8 |
| RN06 | Cada jugador activo recibe 2 cartas propias, repartidas de una en una en el sentido de las manecillas del reloj, empezando por el jugador de la ciega pequeña | RQ03 | @Valerie-23, @JuanS-8 |
| RN07 | La ciega pequeña la paga el jugador a la izquierda del botón y la ciega grande el siguiente jugador. Si solo quedan 2 jugadores, el jugador del botón paga la ciega pequeña | RQ04 | @Valerie-23, @JuanS-8 |
| RN08 | Si un jugador no tiene fichas suficientes para pagar la ciega, apuesta todas sus fichas y queda en all-in | RQ04 | @Valerie-23, @JuanS-8 |
| RN09 | Al terminar cada mano, el botón avanza una posición en el sentido de las manecillas del reloj, saltando a los jugadores eliminados | RQ04 | @Valerie-23, @JuanS-8 |
| RN10 | Cada mano tiene las fases pre-flop, flop, turn, river y showdown, en ese orden | RQ05 | @Valerie-23, @JuanS-8 |
| RN11 | Antes del flop, del turn y del river, el crupier quema una carta. Luego reparte 3 cartas comunitarias en el flop, 1 en el turn y 1 en el river | RQ08 | @Valerie-23, @JuanS-8 |
| RN12 | En el pre-flop actúa primero el jugador a la izquierda de la ciega grande. En las demás fases actúa primero el primer jugador activo a la izquierda del botón | RQ05 | @Valerie-23, @JuanS-8 |
| RN13 | Las acciones permitidas son: retirarse, pasar, igualar, apostar, subir e ir all-in. Solo se puede pasar si no hay una apuesta pendiente por igualar | RQ06, RQ07 | @Valerie-23, @JuanS-8 |
| RN14 | La subida mínima es igual a la última apuesta o subida de la ronda, y nunca menor que la ciega grande. No existe un límite máximo de apuesta (No-Limit) | RQ06, RQ07 | @Valerie-23, @JuanS-8 |
| RN15 | Un jugador no puede apostar más fichas de las que tiene. Si apuesta todas sus fichas queda en all-in y no realiza más acciones en esa mano | RQ06, RQ07 | @Valerie-23, @JuanS-8 |
| RN16 | Una ronda de apuestas termina cuando todos los jugadores activos igualaron la apuesta más alta o están en all-in | RQ05 | @Valerie-23, @JuanS-8 |
| RN17 | Si todos los jugadores excepto uno se retiran, ese jugador gana el bote sin mostrar sus cartas y la mano termina | RQ11 | @Valerie-23, @JuanS-8 |
| RN18 | En el showdown, la mano de cada jugador es la mejor combinación de 5 cartas entre sus 2 cartas propias y las 5 comunitarias | RQ09 | @Valerie-23, @JuanS-8 |
| RN19 | El orden de las manos, de mayor a menor, es: escalera real, escalera de color, póker, full, color, escalera, trío, doble par, par y carta alta. El As puede usarse como carta baja en la escalera A-2-3-4-5 | RQ09 | @Valerie-23, @JuanS-8 |
| RN20 | Si dos o más jugadores tienen la misma categoría de mano, gana el que tenga las cartas más altas (kickers). Si persiste el empate, el bote se divide en partes iguales y las fichas sobrantes se entregan al primer ganador a la izquierda del botón | RQ10 | @Valerie-23, @JuanS-8 |
| RN21 | Un jugador en all-in solo puede ganar de cada rival la misma cantidad que él apostó. Las apuestas que superen esa cantidad forman botes secundarios, en los que solo participan los jugadores que aportaron a ellos | RQ10 | @Valerie-23, @JuanS-8 |
| RN22 | Las cartas de los bots permanecen ocultas para el jugador humano durante la mano y solo se muestran en el showdown | RQ12 | @Valerie-23, @JuanS-8 |
| RN23 | Un jugador que se queda con 0 fichas queda eliminado y no participa en las siguientes manos | RQ13 | @Valerie-23, @JuanS-8 |
| RN24 | La partida termina cuando queda un solo jugador con fichas, cuando el jugador humano es eliminado o cuando el jugador humano decide salir | RQ13, RQ19 | @Valerie-23, @JuanS-8 |
| RN25 | La partida solo se puede guardar o abandonar al terminar una mano, nunca en medio de ella | RQ16, RQ19 | @Valerie-23, @JuanS-8 |
| RN26 | El nombre de cada jugador es único en la base de datos. Si el nombre ya existe, se cargan sus estadísticas en lugar de crear un jugador nuevo | RQ14 | @Valerie-23, @JuanS-8 |
| RN27 | Al terminar cada mano se guarda su historial y se actualizan las estadísticas de los jugadores (manos jugadas, manos ganadas y máximo de fichas alcanzado) | RQ15, RQ17 | @Valerie-23, @JuanS-8 |