# Diagrama de Secuencia - Sistema de Juego Multijugador

## Tabla de Vistas y Funcionalidades

| Vista | Funcionalidad Principal | Eventos Clave |
|-------|------------------------|---------------|
| **Conexión y Autenticación** | Establecer conexión inicial con el servidor | `connect_request`, `connection_response` |
| **Selección de Oponente** | Elegir y desafiar a otro jugador | `players_list`, `player_selected`, `challenge_request`, `challenge_response` |
| **Pantalla de Carga** | Mostrar progreso de carga del juego | `loading_start`, `loading_update`, `loading_complete` |
| **Ruleta Inicial** | Determinar qué jugador comienza | `roulette_start`, `roulette_result` |
| **Juego Principal** | Desarrollar la partida | `match_start`, `player_move`, `game_state_update` |
| **Fin de Partida** | Mostrar resultados finales | `match_end` |

## Secuencia Detallada

### 1. Conexión y Autenticación
```mermaid
sequenceDiagram
    participant ClienteA
    participant Servidor
    ClienteA->>Servidor: connect_request { server_url, user_name }
    Servidor-->>ClienteA: connection_response { accepted: true/false, error_message }

