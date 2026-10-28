# Requerimientos

| Código | Descripción | Usuario Funcional |
|---|---|---|
| RQ01 | El programa permite configurar una partida ingresando el nombre del jugador humano, las fichas iniciales, el valor de las ciegas y la dificultad de los bots. Si no se ingresan datos se usan los valores por defecto (1.000 fichas y ciegas de 10/20) | @Vinni |
| RQ02 | El programa permite crear una mesa con un máximo de 4 jugadores (1 humano y 3 bots) y 1 bot crupier, rechazando el ingreso de jugadores adicionales | @Vinni |
| RQ03 | El programa permite que el bot crupier baraje una baraja de 52 cartas y reparta 2 cartas propias a cada jugador activo al inicio de cada mano. El crupier no apuesta ni recibe cartas | @Vinni |
| RQ04 | El programa cobra automáticamente la ciega pequeña y la ciega grande a los jugadores ubicados a la izquierda del botón, y rota el botón una posición al terminar cada mano | @Vinni |
| RQ05 | El programa controla el orden de los turnos en cada ronda de apuestas (pre-flop, flop, turn y river) y determina cuándo termina cada ronda | @Vinni |
| RQ06 | El programa permite al jugador humano realizar las acciones de retirarse, pasar, igualar, apostar, subir o ir all-in, mostrando solo las acciones válidas y rechazando las apuestas que no cumplan las reglas | @Vinni |
| RQ07 | El programa permite que los bots tomen decisiones de forma automática según su estrategia (conservadora, agresiva o aleatoria), realizando siempre acciones válidas | @Vinni |
| RQ08 | El programa permite que el crupier queme una carta y reparta las cartas comunitarias: 3 en el flop, 1 en el turn y 1 en el river | @Vinni |
| RQ09 | El programa evalúa la mejor mano de 5 cartas de cada jugador combinando sus 2 cartas propias con las 5 comunitarias, según el ranking oficial del póker (de carta alta a escalera real) | @Vinni |
| RQ10 | El programa determina el ganador de la mano y le entrega el bote. Si hay empate, divide el bote en partes iguales, y si un jugador va all-in, calcula los botes secundarios | @Vinni |
| RQ11 | El programa otorga el bote sin mostrar cartas cuando todos los jugadores excepto uno se retiran de la mano | @Vinni |
| RQ12 | El programa muestra en pantalla las cartas del jugador humano, las cartas comunitarias, las fichas y la apuesta de cada jugador, el valor del bote y la fase actual, ocultando las cartas de los bots hasta el final de la mano | @Vinni |
| RQ13 | El programa elimina de la mesa a los jugadores que se quedan sin fichas y finaliza la partida cuando queda un solo jugador o cuando el jugador humano es eliminado | @Vinni |
| RQ14 | El programa permite registrar y consultar los jugadores en la base de datos H2 con su nombre, fichas, manos jugadas y manos ganadas | @Vinni |
| RQ15 | El programa guarda en la base de datos H2 el historial de cada mano con las cartas comunitarias, las acciones realizadas, el valor del bote y los ganadores | @Vinni |
| RQ16 | El programa permite guardar la partida en la base de datos H2 entre una mano y otra y continuarla posteriormente | @Vinni |
| RQ17 | El programa permite generar un reporte de estadísticas del jugador con el total de manos jugadas, manos ganadas y el máximo de fichas alcanzado | @Vinni |

# Requerimientos No Funcionales

| Código | Descripción | Usuario Funcional |
|---|---|---|
| RNF01 | El programa se desarrolla en lenguaje Java con JDK 17 utilizando el entorno de desarrollo IntelliJ IDEA | @Vinni |
| RNF02 | El proyecto se construye con Maven 3.9, manteniendo la estructura estándar (src/main/java y src/test/java), y se compila, prueba y empaqueta con el comando mvn clean verify | @Vinni |
| RNF03 | El programa se diseña aplicando los principios SOLID, de manera que las capas superiores dependan de interfaces y no de implementaciones concretas | @Vinni |
| RNF04 | El programa se organiza por capas (vista, controlador, servicio, modelo, DTO y DAO), y cada clase tiene una única responsabilidad | @Vinni |
| RNF05 | El programa almacena la información en una base de datos H2 embebida en modo archivo, accedida mediante JDBC | @Vinni |
| RNF06 | El acceso a la base de datos se realiza únicamente por medio del patrón DAO, y los DAO solo reciben y devuelven objetos DTO | @Vinni |
| RNF07 | La vista solo recibe objetos DTO y nunca entidades del modelo. La conversión entre entidades y DTO se realiza en clases Mapper | @Vinni |
| RNF08 | Las consultas a la base de datos se realizan con PreparedStatement, sin concatenar valores en las sentencias SQL | @Vinni |
| RNF09 | Las tablas de la base de datos se crean automáticamente al iniciar el programa a partir del archivo schema.sql, y la configuración de conexión se encuentra en el archivo database.properties | @Vinni |
| RNF10 | El programa cuenta con pruebas unitarias realizadas únicamente con JUnit 5, sin librerías adicionales de pruebas, utilizando clases de prueba propias (dobles de prueba) para reemplazar dependencias | @Vinni |
| RNF11 | Las pruebas de los DAO se ejecutan sobre una base de datos H2 en memoria para no afectar los datos reales del juego | @Vinni |
| RNF12 | Las pruebas unitarias cubren como mínimo el 80 % de las líneas de código de los paquetes de modelo y servicio | @Vinni |
| RNF13 | El barajado de las cartas se puede reemplazar por un orden fijo para que las pruebas sean repetibles | @Vinni |
| RNF14 | Cada decisión de un bot se toma en menos de 1 segundo y la evaluación de las manos de los 4 jugadores en menos de 50 milisegundos | @Vinni |
| RNF15 | El programa permite agregar nuevas estrategias de bots o una nueva interfaz gráfica sin modificar la lógica principal del juego | @Vinni |
| RNF16 | Un error de conexión o escritura en la base de datos no detiene la partida; el programa informa el error al usuario | @Vinni |
| RNF17 | El programa funciona por consola, mostrando la información de la mesa de forma clara y validando cada dato que ingresa el usuario | @Vinni |
| RNF18 | El código fuente y la documentación (requerimientos y diagramas UML) se gestionan en un repositorio de GitHub con control de versiones | @Vinni |