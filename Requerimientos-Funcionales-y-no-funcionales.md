# Requerimientos

| Código | Descripción | Usuario Funcional |
|---|---|---|
| RQ01 | El programa permite configurar una partida ingresando el nombre del jugador humano, las fichas iniciales, el valor de las ciegas y la dificultad de los bots. Si no se ingresan datos se usan los valores por defecto (1.000 fichas y ciegas de 10/20) | @Valerie-23, @JuanS-8 |
| RQ02 | El programa permite crear una mesa con un máximo de 4 jugadores (1 humano y 3 bots) y 1 bot crupier, rechazando el ingreso de jugadores adicionales | @Valerie-23, @JuanS-8 |
| RQ03 | El programa permite que el bot crupier baraje una baraja de 52 cartas y reparta 2 cartas propias a cada jugador activo al inicio de cada mano. El crupier no apuesta ni recibe cartas | @Valerie-23, @JuanS-8 |
| RQ04 | El programa cobra automáticamente la ciega pequeña y la ciega grande a los jugadores ubicados a la izquierda del botón, y rota el botón una posición al terminar cada mano | @Valerie-23, @JuanS-8 |
| RQ05 | El programa controla el orden de los turnos en cada ronda de apuestas (pre-flop, flop, turn y river) y determina cuándo termina cada ronda | @Valerie-23, @JuanS-8 |
| RQ06 | El programa permite al jugador humano realizar las acciones de retirarse, pasar, igualar, apostar, subir o ir all-in, mostrando solo las acciones válidas y rechazando las apuestas que no cumplan las reglas | @Valerie-23, @JuanS-8 |
| RQ07 | El programa permite que los bots tomen decisiones de forma automática según su estrategia (conservadora, agresiva o aleatoria), realizando siempre acciones válidas | @Valerie-23, @JuanS-8 |
| RQ08 | El programa permite que el crupier queme una carta y reparta las cartas comunitarias: 3 en el flop, 1 en el turn y 1 en el river | @Valerie-23, @JuanS-8 |
| RQ09 | El programa evalúa la mejor mano de 5 cartas de cada jugador combinando sus 2 cartas propias con las 5 comunitarias, según el ranking oficial del póker (de carta alta a escalera real) | @Valerie-23, @JuanS-8 |
| RQ10 | El programa determina el ganador de la mano y le entrega el bote. Si hay empate, divide el bote en partes iguales, y si un jugador va all-in, calcula los botes secundarios | @Valerie-23, @JuanS-8 |
| RQ11 | El programa otorga el bote sin mostrar cartas cuando todos los jugadores excepto uno se retiran de la mano | @Valerie-23, @JuanS-8 |
| RQ12 | El programa muestra en una ventana gráfica la mesa con las cartas del jugador humano, las cartas comunitarias, las fichas y la apuesta de cada jugador, el valor del bote y la fase actual, ocultando las cartas de los bots hasta el final de la mano | @Valerie-23, @JuanS-8 |
| RQ13 | El programa elimina de la mesa a los jugadores que se quedan sin fichas y finaliza la partida cuando queda un solo jugador o cuando el jugador humano es eliminado | @Valerie-23, @JuanS-8 |
| RQ14 | El programa permite registrar y consultar los jugadores en la base de datos H2 con su nombre, fichas, manos jugadas y manos ganadas | @Valerie-23, @JuanS-8 |
| RQ15 | El programa guarda en la base de datos H2 el historial de cada mano con las cartas comunitarias, las acciones realizadas, el valor del bote y los ganadores | @Valerie-23, @JuanS-8 |
| RQ16 | El programa permite guardar la partida en la base de datos H2 entre una mano y otra y continuarla posteriormente | @Valerie-23, @JuanS-8 |
| RQ17 | El programa permite generar un reporte de estadísticas del jugador con el total de manos jugadas, manos ganadas y el máximo de fichas alcanzado | @Valerie-23, @JuanS-8 |
| RQ18 | El programa muestra en pantalla cada acción realizada por los jugadores (humano y bots) en el orden en que ocurre, junto con el resultado de la mano | @Valerie-23, @JuanS-8 |
| RQ19 | El programa permite al jugador humano salir de la partida al terminar una mano, con la opción de guardarla antes de salir | @Valerie-23, @JuanS-8 |
| RQ20 | El programa permite al jugador humano elegir su acción mediante botones, habilitando solo los de las acciones válidas y permitiendo elegir el monto de la apuesta | @Valerie-23, @JuanS-8 |
| RQ21 | El programa reproduce sonidos al barajar, repartir las cartas, apostar fichas y ganar un bote | @Valerie-23, @JuanS-8 |

# Requerimientos No Funcionales

| Código | Descripción | Usuario Funcional |
|---|---|---|
| RNF01 | El programa se desarrolla en lenguaje Java con JDK 17 utilizando el entorno de desarrollo IntelliJ IDEA | @Valerie-23, @JuanS-8 |
| RNF02 | El proyecto se construye con Maven 3.9, manteniendo la estructura estándar (src/main/java y src/test/java) | @Valerie-23, @JuanS-8 |
| RNF03 | El programa se diseña aplicando los principios SOLID, de manera que las capas superiores dependan de interfaces y no de implementaciones concretas | @Valerie-23, @JuanS-8 |
| RNF04 | El programa se organiza por capas (vista, controlador, servicio, modelo, DTO y DAO), y cada clase tiene una única responsabilidad | @Valerie-23, @JuanS-8 |
| RNF05 | El programa almacena la información en una base de datos H2 embebida en modo archivo, accedida mediante JDBC | @Valerie-23, @JuanS-8 |
| RNF06 | El acceso a la base de datos se realiza únicamente por medio del patrón DAO, y los DAO solo reciben y devuelven objetos DTO | @Valerie-23, @JuanS-8 |
| RNF07 | Las consultas a la base de datos se realizan con PreparedStatement, sin concatenar valores en las sentencias SQL | @Valerie-23, @JuanS-8 |
| RNF08 | Las tablas de la base de datos se crean automáticamente al iniciar el programa a partir del archivo schema.sql, y la configuración de conexión se encuentra en el archivo database.properties | @Valerie-23, @JuanS-8 |
| RNF09 | El programa cuenta con pruebas unitarias realizadas únicamente con JUnit 5 | @Valerie-23, @JuanS-8 |
| RNF10 | Las pruebas de los DAO se ejecutan sobre una base de datos H2 en memoria para no afectar los datos reales del juego | @Valerie-23, @JuanS-8 |
| RNF11 | Las pruebas unitarias cubren como mínimo el 80 % de las líneas de código de los paquetes de modelo y servicio | @Valerie-23, @JuanS-8 |
| RNF12 | El barajado de las cartas se puede reemplazar por un orden fijo para que las pruebas sean repetibles | @Valerie-23, @JuanS-8 |
| RNF13 | Cada decisión de un bot se toma en menos de 3 segundos y la evaluación de las manos de los 4 jugadores en menos de 50 milisegundos | @Valerie-23, @JuanS-8 |
| RNF14 | El programa permite agregar nuevas estrategias de bots o una nueva interfaz gráfica sin modificar la lógica principal del juego | @Valerie-23, @JuanS-8 |
| RNF15 | Un error de conexión o escritura en la base de datos no detiene la partida; el programa informa el error al usuario | @Valerie-23, @JuanS-8 |
| RNF16 | El código fuente y la documentación (requerimientos y diagramas UML) se gestionan en un repositorio de GitHub con control de versiones | @Valerie-23, @JuanS-8 |
| RNF17 | La interfaz gráfica se construye con Java Swing sin librerías externas, y los sonidos se generan con javax.sound sin usar archivos de audio. Si el equipo no tiene salida de sonido, el juego continúa sin sonido | @Valerie-23, @JuanS-8 |
| RNF18 | El programa permite cambiar entre la vista gráfica y la vista por consola sin modificar la lógica del juego | @Valerie-23, @JuanS-8 |

