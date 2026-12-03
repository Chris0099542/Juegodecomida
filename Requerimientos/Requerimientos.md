# Requerimientos – Mi videojuego

## Software

| Requisito | Detalle |
|---|---|
| **Sistema operativo** | Windows 10/11, macOS o Linux |
| **Python** | Versión 3.8 a 3.13 (recomendado 3.12) |
| **Pygame** | Versión 2.0 o superior (recomendado 2.6.1). Se instala con `pip install pygame` |

Las librerías `random`, `os`, `json` y `math` ya vienen incluidas con Python.

## Hardware (estimado)

| Componente | Mínimo |
|---|---|
| **Procesador** | Cualquier procesador de doble núcleo |
| **Memoria RAM** | 2 GB |
| **Espacio en disco** | 100 MB (incluyendo Python y Pygame) |
| **Pantalla** | Resolución de 800 × 600 o mayor |
| **Controles** | Teclado y mouse |
| **Audio** | Bocinas o audífonos (opcional) |

El juego funciona a 60 cuadros por segundo con una resolución interna de 400 × 500, así que no necesita tarjeta gráfica dedicada.

## Archivos necesarios

```
carpeta_del_juego/
├── juego_prueba2.py
├── imagenes/          (obligatoria)
│   ├── hamburguesa.png, dona.png, refresco.png, pizza.png
│   ├── manzana.png, zanahoria.png, brocoli.png, sandia.png, naranja.png
│   ├── jugador_der_0.png … jugador_der_3.png
│   ├── jugador_izq_0.png … jugador_izq_3.png
│   ├── jugador_quieto_0.png … jugador_quieto_3.png
│   └── cielo.png, nubes_lejos.png, montanas.png, nubes_cerca.png, colinas.png, pasto.png
├── sonidos/           (opcional)
│   └── comer.wav, golpe.wav, click.wav, nivel.wav, gameover.wav, musica.wav
└── guardado.json      (se crea solo al pasar el primer nivel)
```

- Si falta alguna imagen, el juego **no arranca**.
- Si faltan los sonidos o no hay bocinas, el juego **funciona en silencio**.
- La carpeta del juego debe permitir escritura para poder guardar el progreso.

## Cómo ejecutar

```bash
pip install pygame
python juego_prueba2.py
```

## Controles

| Tecla | Acción |
|---|---|
| ← → | Mover al jugador / navegar menús |
| ↑ ↓ | Navegar menús |
| Enter | Seleccionar opción |
| Esc | Pausa |
| F11 | Pantalla completa |
| M | Activar / silenciar sonido |
