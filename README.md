<div align="center">
[FOODGAME]

Videojuego educativo para promover la alimentación saludable entre niños y jóvenes

Show Image Show Image Show Image

<!-- IMAGEN: captura del juego en acción --> <img src="https://github.com/Chris0099542/Juegodecomida/blob/main/Fotos/Captura%20de%20pantalla%202026-11-23%20123126.png" width="500"> </div>
Tabla de contenidos
¿Qué es [FOODGAME]?
Nuestra misión
Cómo se juega
Los niveles
Dificultad
Menús del juego
Controles
Herramientas y requisitos
Cómo ejecutar el juego
Estructura del proyecto
Equipo de creadores
¿Qué es [FOODGAME]?

[FOODGAME] es un videojuego de atrapar comida. La comida cae del cielo y el jugador se mueve de un lado a otro para atraparla. La comida sana suma puntos; la comida chatarra quita vidas.

La idea es sencilla: mientras juegan, los niños aprenden a reconocer qué alimentos les hacen bien y cuáles conviene evitar.

Nuestra misión

Hicimos este juego para promover la alimentación saludable entre niños y jóvenes. Queremos que elegir brócoli sobre una hamburguesa se sienta como una victoria, no como una obligación.

Este proyecto apoya el Objetivo de Desarrollo Sostenible 3 de la ONU: Salud y Bienestar. Fue creado por estudiantes con la idea de que aprender a comer bien también puede ser divertido.

Cómo se juega
<div align="center"> <!-- IMAGEN: captura del juego en acción (puede ser la misma de arriba u otra) --> <img src="https://github.com/Chris0099542/Juegodecomida/blob/main/Fotos/Captura%20de%20pantalla%202026-11-23%20123126.png" width="450"> </div>
Comida	Ejemplos	Efecto
Sana	Brócoli	+ Puntos
Chatarra	Hamburguesas, refrescos	− 1 Vida
En la parte de arriba de la pantalla verás tus puntos, tus vidas y el nivel en el que vas.
En la parte de abajo aparece el objetivo de puntos del nivel y la dificultad elegida.
Junta los puntos del objetivo para pasar al siguiente nivel.
Si te quedas sin vidas, pierdes el nivel.
Por cada nivel puedes ganar hasta 3 estrellas.
Los niveles

El juego tiene 5 niveles. Las reglas son las mismas en todos, pero la comida cae más rápido cada vez que pasas un nivel.

Nivel	Velocidad	Reto
1	Lenta	Aprende a distinguir la comida sana de la chatarra
2	Un poco más rápida	Empieza a moverte con más precisión
3	Media	Hay menos tiempo para decidir qué atrapar
4	Rápida	Esquivar la chatarra se vuelve difícil
5	Máxima	El reto final: reflejos y buenas decisiones
<div align="center"> <!-- IMAGEN: pantalla de selección de niveles --> <img src="https://github.com/Chris0099542/Juegodecomida/blob/main/Fotos/WhatsApp%20Image%202026-11-25%20at%209.27.28%20AMwwwww.jpeg" width="350"> </div>

Desde la pantalla Niveles puedes elegir cualquier nivel desbloqueado y ver las estrellas que ganaste en cada uno.

Dificultad
<div align="center"> <!-- IMAGEN: pantalla de dificultad --> <img src="https://github.com/Chris0099542/Juegodecomida/blob/main/Fotos/WhatsApp%20Image%202026-11-25%20at%209.27.28%20ww.jpeg" alt="Pantalla de selección de dificultad" width="450"> </div>

Antes de jugar puedes elegir entre tres dificultades:

Fácil
Normal
Difícil
Menús del juego
<div align="center"> <!-- IMAGEN: menú principal --> <img src="https://github.com/Chris0099542/Juegodecomida/blob/main/Fotos/WhatsApp%20Image%202026-11-25%20at%209.27.28%20AM.jpeg" width="400"> &nbsp;&nbsp; <!-- IMAGEN: menú de pausa --> <img src="https://github.com/Chris0099542/Juegodecomida/blob/main/Fotos/wwww.jpeg" alt="Menú de pausa" width="400"> </div>

Menú principal

Jugar: empieza la partida.
Cómo jugar: muestra las instrucciones.
Salir: cierra el juego.

Menú de pausa (presiona Esc durante la partida)

Continuar: regresa al juego.
Reiniciar: empieza el nivel desde cero.
Elegir nivel: abre la pantalla de niveles.
Menú principal: vuelve al inicio.
Controles
Tecla	Acción
A	Moverse a la izquierda
D	Moverse a la derecha
Esc	Pausa
Herramientas y requisitos
Herramienta	Uso
Python 3.13	Lenguaje principal
Pygame	Motor del juego, gráficos e input
ffpyplayer	Reproducción de video
pymediainfo	Lectura de información de video y audio
Cómo ejecutar el juego
Clona el repositorio:
bash
git clone https://github.com/Chris0099542/Juegodecomida.git
cd Juegodecomida
Instala Pygame:
bash
pip install pygame
Instala las librerías de video y audio:
bash
pip install ffpyplayer pymediainfo
Ejecuta el juego:
bash
python Menu.py

Nota: el archivo se llama Menu.py con M mayúscula. En Linux y macOS el nombre distingue mayúsculas, así que python menu.py no funcionará.

Estructura del proyecto
Juegodecomida/
├── Levels/          # Lógica de los 5 niveles
├── Materials/       # Imágenes, audio y video
├── Personajes/      # Sprites del jugador y de la comida
├── docs/images/     # Capturas usadas en este README
└── Menu.py          # Punto de entrada: menú principal
Equipo de creadores

Proyecto integrador, grupo 1-D.

Nombre	GitHub
Christopher Bernal	@Chris0099542
Luis Gonzalez	@lgonzalez88-sketch
<div align="center">

Gracias por jugar [FOODGAME]

Come sano, juega mejor.

</div>

