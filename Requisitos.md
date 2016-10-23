# Requisitos

### Juego

* Para crear torneos es necesario que antes exista el juego en la aplicación. Solo el superadministrador y los administradores podrán añadir juegos a la aplicación. Si un juego ya existe, entonces no se añade. Pueden almacenarse como máximo 10 juegos diferentes.

* Cada Juego podrá tener entre 0 y 100 torneos como máximo.

* Un juego tendrá un nombre, una descripción como máximo 100 caracteres y una categoría (Acción, Juego de Mesa y Deporte).

### Torneo

* Dado un juego, cualquier jugador y cualquier patrocinador podrá crear torneos siempre y cuando no existan más de 100 torneos. Solo los patrocinadores podrá crear torneos con premios al ganador.

* Si el usuario (jugador o patrocinador) decide crear un torneo. Tendrá que establecer una serie de parámetros:

 * **Fecha de inscripción**: fecha inicial para inscribirse al torneo.
 * **Fecha inicio**: Comienza el torneo, es la fecha inicial del primer partido.
 * **Fecha fin**: Finaliza el torneo, es la fecha del ultimo partido.
 * **Numero mínimo de participantes**: numero de jugadores mínimo que van a participar. Tiene que ser mayor o igual que 2.
 * **Número máximo de participantes**: número de jugadores máximo que pueden participar. Tiene que ser un numero par para evitar que algún jugador quede fuera.