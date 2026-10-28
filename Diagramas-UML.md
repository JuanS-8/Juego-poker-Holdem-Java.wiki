```mermaid
classDiagram
    direction TB

    %% =====================================================
    %% 1. ARRANQUE Y CONTROLADOR
    %% =====================================================
    namespace app {
        class Principal {
            +main(args : String[])$ void
        }
        class ConfiguracionApp {
            +crearControlador() ControladorJuego
        }
    }

    namespace controlador {
        class ControladorJuego {
            -servicioJuego : ServicioJuego
            -vista : VistaJuego
            +ejecutar() void
        }
    }

    %% =====================================================
    %% 2. VISTA
    %% =====================================================
    namespace vista {
        class VistaJuego {
            <<interfaz>>
            +pedirConfiguracion() ConfiguracionPartida
            +mostrarMesa(mesa : MesaDTO) void
            +mostrarMensaje(mensaje : String) void
            +mostrarResultado(historial : HistorialManoDTO) void
            +preguntarContinuar() boolean
            +preguntarGuardar() boolean
        }
        class ProveedorAccion {
            <<interfaz>>
            +pedirAccion(contexto : ContextoDecision) Accion
        }
        class VistaConsola {
            -lector : Scanner
        }
    }

    %% =====================================================
    %% 3. SERVICIOS
    %% =====================================================
    namespace servicio {
        class ServicioJuego {
            -mesa : Mesa
            -configuracion : ConfiguracionPartida
            -servicioApuestas : ServicioApuestas
            -servicioShowdown : ServicioShowdown
            -gestorBote : GestorBote
            -jugadorDAO : JugadorDAO
            -partidaDAO : PartidaDAO
            -historialDAO : HistorialManoDAO
            -escucha : EscuchaEventosJuego
            +iniciarPartida(configuracion : ConfiguracionPartida) void
            +jugarMano() HistorialManoDTO
            +partidaTerminada() boolean
            +guardarPartida() void
            +cargarPartida(idPartida : String) void
            +consultarEstadisticas(nombre : String) JugadorDTO
            +obtenerMesa() MesaDTO
        }
        class ServicioApuestas {
            -validador : ValidadorAccion
            +cobrarCiegas(mesa : Mesa, pequena : int, grande : int, gestor : GestorBote) void
            +ejecutarRonda(mesa : Mesa, fase : FaseJuego, gestor : GestorBote) boolean
        }
        class ValidadorAccion {
            +accionesValidas(jugador : Jugador, porIgualar : int, subidaMinima : int) Set~TipoAccion~
            +validar(accion : Accion, jugador : Jugador, porIgualar : int, subidaMinima : int) void
        }
        class GestorBote {
            -aportes : Map~Jugador, Integer~
            +agregarAporte(jugador : Jugador, monto : int) void
            +total() int
            +calcularBotes() List~Bote~
            +reiniciar() void
        }
        class Bote {
            <<record>>
            -monto : int
            -elegibles : Set~Jugador~
        }
        class ServicioShowdown {
            -evaluador : EvaluadorMano
            +repartirBotes(botes : List~Bote~, comunitarias : CartasComunitarias) Map~Jugador, Integer~
        }
        class EscuchaEventosJuego {
            <<interfaz>>
            +alRealizarAccion(jugador : Jugador, accion : Accion) void
            +alCambiarFase(fase : FaseJuego, mesa : MesaDTO) void
            +alTerminarMano(historial : HistorialManoDTO) void
        }
        class ConfiguracionPartida {
            <<record>>
            -nombreJugador : String
            -fichasIniciales : int
            -ciegaPequena : int
            -ciegaGrande : int
            -dificultad : DificultadBot
        }
    }

    %% =====================================================
    %% 4. MODELO
    %% =====================================================
    namespace modelo {
        class Mesa {
            +MAX_JUGADORES : int = 4$
            -jugadores : List~Jugador~
            -crupier : Crupier
            -comunitarias : CartasComunitarias
            -posicionBoton : int
            +agregarJugador(jugador : Jugador) void
            +rotarBoton() void
            +jugadorCiegaPequena() Jugador
            +jugadorCiegaGrande() Jugador
            +jugadoresActivos() List~Jugador~
        }
        class Crupier {
            -nombre : String
            -baraja : Baraja
            +prepararBaraja() void
            +repartirCartasPropias(jugadores : List~Jugador~) void
            +repartirFlop(comunitarias : CartasComunitarias) void
            +repartirTurn(comunitarias : CartasComunitarias) void
            +repartirRiver(comunitarias : CartasComunitarias) void
        }
        class Jugador {
            <<abstracta>>
            -id : String
            -nombre : String
            -fichas : int
            -cartas : List~Carta~
            -apuestaActual : int
            -estado : EstadoJugador
            +apostar(monto : int) int
            +retirarse() void
            +recibirCarta(carta : Carta) void
            +limpiarMano() void
            +decidirAccion(contexto : ContextoDecision)* Accion
        }
        class JugadorHumano {
            -proveedor : ProveedorAccion
            +decidirAccion(contexto : ContextoDecision) Accion
        }
        class JugadorBot {
            -estrategia : EstrategiaBot
            +decidirAccion(contexto : ContextoDecision) Accion
        }
        class EstadoJugador {
            <<enumeración>>
            ACTIVO
            RETIRADO
            ALL_IN
            ELIMINADO
        }
        class Baraja {
            -cartas : List~Carta~
            -barajador : Barajador
            +barajar() void
            +robar() Carta
            +quemar() void
            +reiniciar() void
        }
        class Barajador {
            <<interfaz>>
            +barajar(cartas : List~Carta~) void
        }
        class BarajadorAleatorio {
            -aleatorio : Random
        }
        class CartasComunitarias {
            -cartas : List~Carta~
            +agregar(carta : Carta) void
            +limpiar() void
        }
        class Carta {
            <<record>>
            -valor : Valor
            -palo : Palo
        }
        class Valor {
            <<enumeración>>
            DOS
            TRES
            CUATRO
            CINCO
            SEIS
            SIETE
            OCHO
            NUEVE
            DIEZ
            JOTA
            REINA
            REY
            AS
            -numero : int
        }
        class Palo {
            <<enumeración>>
            CORAZONES
            DIAMANTES
            TREBOLES
            PICAS
        }
        class Accion {
            <<record>>
            -tipo : TipoAccion
            -monto : int
        }
        class TipoAccion {
            <<enumeración>>
            RETIRARSE
            PASAR
            IGUALAR
            APOSTAR
            SUBIR
            ALL_IN
        }
        class ContextoDecision {
            <<record>>
            -cartasPropias : List~Carta~
            -cartasComunitarias : List~Carta~
            -porIgualar : int
            -subidaMinima : int
            -bote : int
            -fichas : int
            -fase : FaseJuego
            -accionesValidas : Set~TipoAccion~
        }
        class FaseJuego {
            <<enumeración>>
            PRE_FLOP
            FLOP
            TURN
            RIVER
            SHOWDOWN
        }
    }

    %% =====================================================
    %% 5. BOTS
    %% =====================================================
    namespace bot {
        class EstrategiaBot {
            <<interfaz>>
            +decidir(contexto : ContextoDecision) Accion
        }
        class EstrategiaConservadora {
            -evaluador : EvaluadorMano
        }
        class EstrategiaAgresiva {
            -evaluador : EvaluadorMano
        }
        class EstrategiaAleatoria {
            -aleatorio : Random
        }
        class FabricaEstrategiaBot {
            +crear(dificultad : DificultadBot) EstrategiaBot
        }
        class DificultadBot {
            <<enumeración>>
            FACIL
            MEDIO
            DIFICIL
        }
    }

    %% =====================================================
    %% 6. EVALUADOR DE MANOS
    %% =====================================================
    namespace evaluador {
        class EvaluadorMano {
            <<interfaz>>
            +evaluar(propias : List~Carta~, comunitarias : List~Carta~) ResultadoMano
        }
        class EvaluadorManoEstandar {
            -reglas : List~ReglaMano~
            -combinaciones(cartas : List~Carta~, k : int) List~List~Carta~~
        }
        class ResultadoMano {
            <<record>>
            -categoria : CategoriaMano
            -mejoresCinco : List~Carta~
            -desempate : List~Integer~
            +compareTo(otro : ResultadoMano) int
        }
        class CategoriaMano {
            <<enumeración>>
            CARTA_ALTA
            PAR
            DOBLE_PAR
            TRIO
            ESCALERA
            COLOR
            FULL
            POKER
            ESCALERA_COLOR
            ESCALERA_REAL
        }
    }

    namespace evaluador_reglas {
        class ReglaMano {
            <<interfaz>>
            +verificar(cincoCartas : List~Carta~) Optional~ResultadoMano~
        }
        class ReglaEscaleraReal
        class ReglaEscaleraColor
        class ReglaPoker
        class ReglaFull
        class ReglaColor
        class ReglaEscalera
        class ReglaTrio
        class ReglaDoblePar
        class ReglaPar
        class ReglaCartaAlta
    }

    %% =====================================================
    %% 7. MAPEADORES Y DTO
    %% =====================================================
    namespace mapeador {
        class JugadorMapper {
            +aDTO(jugador : Jugador) JugadorDTO
            +aEntidad(dto : JugadorDTO) Jugador
        }
        class CartaMapper {
            +aDTO(carta : Carta) CartaDTO
            +aEntidad(dto : CartaDTO) Carta
        }
        class MesaMapper {
            +aDTO(mesa : Mesa, fase : FaseJuego, bote : int, mostrarBots : boolean) MesaDTO
        }
    }

    namespace dto {
        class JugadorDTO {
            <<record>>
            -id : String
            -nombre : String
            -fichas : int
            -esBot : boolean
            -manosJugadas : int
            -manosGanadas : int
            -maximoFichas : int
        }
        class EstadoPartidaDTO {
            <<record>>
            -idPartida : String
            -jugadores : List~JugadorDTO~
            -posicionBoton : int
            -ciegaPequena : int
            -ciegaGrande : int
            -numeroMano : int
        }
        class HistorialManoDTO {
            <<record>>
            -id : String
            -idPartida : String
            -numeroMano : int
            -comunitarias : List~CartaDTO~
            -acciones : List~AccionDTO~
            -ganancias : Map~String, Integer~
            -bote : int
            -fecha : LocalDateTime
        }
        class AccionDTO {
            <<record>>
            -idJugador : String
            -fase : String
            -tipo : String
            -monto : int
        }
        class CartaDTO {
            <<record>>
            -valor : String
            -palo : String
        }
        class MesaDTO {
            <<record>>
            -fase : String
            -bote : int
            -comunitarias : List~CartaDTO~
            -asientos : List~AsientoDTO~
        }
        class AsientoDTO {
            <<record>>
            -nombre : String
            -fichas : int
            -apuestaActual : int
            -estado : String
            -cartasVisibles : List~CartaDTO~
        }
    }

    %% =====================================================
    %% 8. ACCESO A DATOS (DAO + H2)
    %% =====================================================
    namespace dao {
        class DAOGenerico~T, ID~ {
            <<interfaz>>
            +guardar(dto : T) void
            +buscarPorId(id : ID) Optional~T~
            +listarTodos() List~T~
            +actualizar(dto : T) void
            +eliminar(id : ID) boolean
        }
        class JugadorDAO {
            <<interfaz>>
            +buscarPorNombre(nombre : String) Optional~JugadorDTO~
        }
        class PartidaDAO {
            <<interfaz>>
            +buscarUltimaGuardada() Optional~EstadoPartidaDTO~
        }
        class HistorialManoDAO {
            <<interfaz>>
            +buscarPorPartida(idPartida : String) List~HistorialManoDTO~
        }
        class ExcepcionAccesoDatos
    }

    namespace dao_jdbc {
        class DAOJdbcAbstracto~T, ID~ {
            <<abstracta>>
            #proveedor : ProveedorConexion
            #ejecutarActualizacion(sql : String, parametros : Object...) int
            #consultarLista(sql : String, parametros : Object...) List~T~
            #consultarUno(sql : String, parametros : Object...) Optional~T~
            #mapearFila(resultado : ResultSet)* T
        }
        class JugadorDAOH2
        class PartidaDAOH2
        class HistorialManoDAOH2
        class ProveedorConexion {
            <<interfaz>>
            +obtenerConexion() Connection
        }
        class ProveedorConexionH2 {
            -url : String
            -usuario : String
            -clave : String
        }
        class InicializadorBD {
            -proveedor : ProveedorConexion
            +crearTablas() void
        }
    }

    namespace excepcion {
        class ExcepcionAccionInvalida
    }

    %% =====================================================
    %% RELACIONES
    %% =====================================================

    %% --- arranque y MVC
    Principal ..> ConfiguracionApp : usa
    ConfiguracionApp ..> ControladorJuego : crea
    ControladorJuego --> "1" ServicioJuego
    ControladorJuego --> "1" VistaJuego
    VistaJuego <|.. VistaConsola
    ProveedorAccion <|.. VistaConsola
    EscuchaEventosJuego <|.. VistaConsola

    %% --- servicios
    ServicioJuego --> "1" Mesa
    ServicioJuego --> "1" ServicioApuestas
    ServicioJuego --> "1" ServicioShowdown
    ServicioJuego --> "1" GestorBote
    ServicioJuego --> "1" EscuchaEventosJuego
    ServicioJuego --> "1" ConfiguracionPartida
    ServicioJuego --> "1" JugadorDAO
    ServicioJuego --> "1" PartidaDAO
    ServicioJuego --> "1" HistorialManoDAO
    ServicioJuego ..> JugadorMapper : usa
    ServicioJuego ..> MesaMapper : usa
    ServicioApuestas --> "1" ValidadorAccion
    ValidadorAccion ..> ExcepcionAccionInvalida : lanza
    GestorBote ..> Bote : crea
    ServicioShowdown --> "1" EvaluadorMano
    ConfiguracionPartida --> DificultadBot

    %% --- modelo
    Mesa "1" *-- "1" Crupier
    Mesa "1" *-- "1" CartasComunitarias
    Mesa "1" o-- "2..4" Jugador
    Crupier "1" *-- "1" Baraja
    Baraja --> "1" Barajador
    Barajador <|.. BarajadorAleatorio
    Baraja "1" o-- "0..52" Carta
    CartasComunitarias "1" o-- "0..5" Carta
    Jugador "1" o-- "0..2" Carta
    Jugador <|-- JugadorHumano
    Jugador <|-- JugadorBot
    Jugador --> EstadoJugador
    Jugador ..> ContextoDecision
    Jugador ..> Accion
    JugadorHumano --> "1" ProveedorAccion
    JugadorBot --> "1" EstrategiaBot
    Carta --> Valor
    Carta --> Palo
    Accion --> TipoAccion
    ContextoDecision --> FaseJuego

    %% --- bots
    EstrategiaBot <|.. EstrategiaConservadora
    EstrategiaBot <|.. EstrategiaAgresiva
    EstrategiaBot <|.. EstrategiaAleatoria
    FabricaEstrategiaBot ..> EstrategiaBot : crea
    FabricaEstrategiaBot ..> DificultadBot
    EstrategiaConservadora --> "1" EvaluadorMano
    EstrategiaAgresiva --> "1" EvaluadorMano

    %% --- evaluador
    EvaluadorMano <|.. EvaluadorManoEstandar
    EvaluadorManoEstandar "1" o-- "10" ReglaMano
    ReglaMano <|.. ReglaEscaleraReal
    ReglaMano <|.. ReglaEscaleraColor
    ReglaMano <|.. ReglaPoker
    ReglaMano <|.. ReglaFull
    ReglaMano <|.. ReglaColor
    ReglaMano <|.. ReglaEscalera
    ReglaMano <|.. ReglaTrio
    ReglaMano <|.. ReglaDoblePar
    ReglaMano <|.. ReglaPar
    ReglaMano <|.. ReglaCartaAlta
    EvaluadorMano ..> ResultadoMano
    ResultadoMano --> CategoriaMano

    %% --- mapeadores y DTO
    JugadorMapper ..> JugadorDTO
    CartaMapper ..> CartaDTO
    MesaMapper ..> MesaDTO
    MesaMapper --> "1" CartaMapper
    EstadoPartidaDTO "1" *-- "1..4" JugadorDTO
    HistorialManoDTO "1" *-- "0..5" CartaDTO
    HistorialManoDTO "1" *-- "*" AccionDTO
    MesaDTO "1" *-- "2..4" AsientoDTO
    AsientoDTO "1" *-- "0..2" CartaDTO

    %% --- DAO
    DAOGenerico <|-- JugadorDAO
    DAOGenerico <|-- PartidaDAO
    DAOGenerico <|-- HistorialManoDAO
    JugadorDAO ..> JugadorDTO
    PartidaDAO ..> EstadoPartidaDTO
    HistorialManoDAO ..> HistorialManoDTO
    DAOGenerico <|.. DAOJdbcAbstracto
    DAOJdbcAbstracto <|-- JugadorDAOH2
    DAOJdbcAbstracto <|-- PartidaDAOH2
    DAOJdbcAbstracto <|-- HistorialManoDAOH2
    JugadorDAO <|.. JugadorDAOH2
    PartidaDAO <|.. PartidaDAOH2
    HistorialManoDAO <|.. HistorialManoDAOH2
    DAOJdbcAbstracto --> "1" ProveedorConexion
    DAOJdbcAbstracto ..> ExcepcionAccesoDatos : lanza
    ProveedorConexion <|.. ProveedorConexionH2
    InicializadorBD --> "1" ProveedorConexion
```