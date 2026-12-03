# Diagrama de clases UML – Mi videojuego

```mermaid
classDiagram
  direction TB
  class Juego {
    estado
    nivelActual
    iniciar()
    cambiarEstado()
    reiniciar()
  }
  class Pantalla {
    tipo
    mostrar()
  }
  class Jugador {
    posicion
    velocidad
    tamaño
    mover()
    comer()
  }
  class Comida {
    <<abstracta>>
    posicion
    imagen
    caer()
    reponer()
  }
  class ComidaSaludable {
    puntos = 5
    sumarPuntos()
  }
  class ComidaChatarra {
    daño = 1
    quitarVida()
  }
  class Dificultad {
    nombre
    vidas
    velocidad
  }
  class Nivel {
    numero
    meta
    estrellas
    desbloquear()
  }
  class Progreso {
    nivelDesbloqueado
    estrellas
    cargar()
    guardar()
  }
  Juego "1" *-- "1" Jugador
  Juego "1" *-- "*" Comida
  Comida <|-- ComidaSaludable
  Comida <|-- ComidaChatarra
  Juego --> Pantalla : muestra
  Juego --> Dificultad : usa
  Juego --> Nivel : juega
  Juego --> Progreso : guarda
  Progreso --> Nivel : desbloquea
```

## Descripción de las clases

| Clase | Descripción |
|---|---|
| **Juego** | Controla el estado actual del juego (menú, niveles, juego, pausa, game over, etc.). |
| **Pantalla** | Representa cada pantalla: menú, tutorial, dificultad, niveles, pausa, nivel superado, victoria y game over. |
| **Jugador** | Se mueve a la izquierda y derecha. Al perder vidas se vuelve más lento y más grande. |
| **Comida** | Clase base de la comida que cae desde arriba. |
| **ComidaSaludable** | Da 5 puntos y ayuda al jugador a recuperar su velocidad y tamaño. |
| **ComidaChatarra** | Quita 1 vida al jugador. |
| **Dificultad** | Fácil, Normal o Difícil: define las vidas iniciales y la velocidad de la comida. |
| **Nivel** | Cada nivel tiene una meta de puntos y otorga de 1 a 3 estrellas. |
| **Progreso** | Guarda las estrellas y el nivel desbloqueado en `guardado.json`. |

## Relaciones

- **Composición (◆):** el Juego contiene al Jugador y a varias Comidas.
- **Herencia (△):** ComidaSaludable y ComidaChatarra son tipos de Comida.
- **Asociación (→):** el Juego usa Pantalla, Dificultad, Nivel y Progreso; el Progreso desbloquea Niveles.
