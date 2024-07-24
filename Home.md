# Brick Breaker

## Autor

Juan Pablo Poveda Cañon

## Resumen

![fb28b1c4f6fd6d509a90ca8d7eab5dd1_icon](https://github.com/juancanon1725/ProyectoARSW/assets/98672541/89558996-fa16-42e8-9dec-3906bacebaf4)

La meta principal de un juego de Brick Breaker multijugador es romper tantos ladrillos como sea posible mientras compites contra otros jugadores. Los objetivos específicos pueden variar según la versión del juego, pero en general incluyen:

- Romper Ladrillos: Utilizar la pelota para romper la mayor cantidad de ladrillos en tu lado del tablero.

- Competencia: Superar a los oponentes en términos de puntos o velocidad para ser el primero en alcanzar un objetivo específico.

- Power-ups: Utilizar potenciadores estratégicamente para obtener ventajas sobre los adversarios.

- Evitación de Pérdida: Evitar perder la pelota, ya que esto puede resultar en la pérdida de puntos o ventajas.

### Tecnologías

* HTML/CSS: Para estructurar y diseñar la interfaz de usuario.
* JavaScript: Para la lógica del cliente y la interactividad.
* MongoDB: Una base de datos NoSQL flexible y escalable, ideal para almacenar datos de usuarios y partidas en tiempo real.
* Maven: gestiona y construye cualquier componente Java.
* Azure: aloja la aplicación, maneja bases de datos y proporciona servicios en tiempo real, autenticación, monitoreo y CI/CD, garantizando un desarrollo y despliegue eficiente y seguro.

### Historias de Usuario

1. Como jugador, quiero mover la plataforma del juego con las teclas de flecha para controlar la dirección de las pelotas.

Criterios de Aceptación:
El jugador puede mover la plataforma a la izquierda y derecha usando las teclas de flecha.
La plataforma no puede salir de los límites del tablero de juego.
La plataforma debe responder inmediatamente a las pulsaciones de las teclas.

2. Como jugador, quiero que mi plataforma tenga un color único para distinguirla de otros jugadores.

Criterios de Aceptación:
Cada jugador tiene un color único asignado a su plataforma.
El color de la plataforma es visible para todos los jugadores en la partida.
El color de la plataforma se mantiene constante durante la partida.

3. Como jugador, quiero ver mi puntuación actual para conocer mi progreso en el juego.

Criterios de Aceptación:
La puntuación del jugador se muestra en la pantalla.
La puntuación se actualiza en tiempo real cuando el jugador destruye bloques.
La puntuación se resetea al comenzar una nueva partida.

4. Como jugador, quiero que se genere un nuevo conjunto de bloques al destruir todos los bloques actuales para continuar jugando.

Criterios de Aceptación:
Cuando todos los bloques actuales son destruidos, se genera un nuevo conjunto de bloques.
La dificultad del juego aumenta progresivamente con cada nuevo conjunto de bloques.
La puntuación del jugador continúa acumulándose con cada nuevo conjunto de bloques.

5. Como jugador, quiero que el juego termine cuando la pelota cae al fondo del tablero para tener una condición de fin de juego.

Criterios de Aceptación:
El juego muestra un mensaje de "Game Over" cuando la pelota cae al fondo del tablero.
El jugador puede reiniciar el juego presionando la tecla "Espacio".
La puntuación se resetea al reiniciar el juego.

6. Como jugador, quiero que las pelotas reboten correctamente en los bloques, paredes y la plataforma para tener una física realista en el juego.

Criterios de Aceptación:
Las pelotas rebotan al chocar con la plataforma del jugador, los bloques y las paredes.
La dirección de rebote de la pelota depende del ángulo de colisión.
Las pelotas no pueden pasar a través de los bloques, paredes o la plataforma del jugador.
