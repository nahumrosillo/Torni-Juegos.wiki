# Requisitos

### Usuario

* **Superadministrador**: Solo habrá uno y será quien pueda dar de alta y de baja a los administradores.

* **Administrador**: Son los encargados de gestionar a los patrocinadores. Y gestionar juegos.

* **Patrocinador**: Encargados de gestionar torneos con premio dentro de cada juego.

* **Jugador**: Se inscriben en torneos para jugar, o bien, pueden crear sus propios torneos.

* **Grupo**: Formado por un grupo de jugadores. El tamaño lo indicará el jugador o el patrocinador al crear el torneo.

* Tienen un nombre, dni, fecha de nacimiento y un sexo.

***

### Juego

* Para crear torneos es necesario que antes exista el juego en la aplicación. Solo el superadministrador y los administradores podrán añadir juegos a la aplicación. Si un juego ya existe, entonces no se añade. Pueden almacenarse como máximo 10 juegos diferentes.

* Cada Juego podrá tener entre 0 y 100 torneos como máximo.

* Un juego tendrá un nombre, una descripción como máximo 100 caracteres y una categoría (Acción, Juego de Mesa y Deporte).

***

### Torneo

* Dado un juego, cualquier jugador y cualquier patrocinador podrá crear torneos siempre y cuando no existan más de 100 torneos. Solo los patrocinadores podrá crear torneos con premios al ganador.

* Si el usuario (jugador o patrocinador) decide crear un torneo. Tendrá que establecer una serie de parámetros:

 * **Fecha de inscripción**: fecha inicial para inscribirse al torneo.
 * **Fecha inicio**: Comienza el torneo, es la fecha inicial del primer partido.
 * **Fecha fin**: Finaliza el torneo, es la fecha del ultimo partido.
 * **Número mínimo de participantes**: número de jugadores mínimo que van a participar. Tiene que ser mayor o igual que 2.
 * **Número máximo de participantes**: número de jugadores máximo que pueden participar. Tiene que ser un numero par para evitar que algún jugador quede fuera.
 * **Premio**: premio en metálico para el ganador. Solo para los patrocinadores.

* El creador del torneo, podrá establecer la fecha de los partidos o bien dejar al sistema para que lo decida.

* Desde la fecha de inscripción hasta la fecha de inicio, cualquier jugador podrá inscribirse o desinscribirse al torneo siempre y cuando haya cupo. El jugador podrá elegir el grupo o bien dejarle al sistema que lo decida él. Pasado este tiempo se cierran las inscripciones y comienza el torneo. Si no se ha alcanzado el número máximo de jugadores, entonces el torneo acaba por falta de jugadores. En caso contrario comienza el torneo con el primer partido.

* Si un jugador abandona el torneo o abandona un partido, entonces ese equipo queda descalificado.

* Un jugador no podrá inscribirse en un torneo si previamente ya está inscrito en otro en el mismo periodo de tiempo. Los torneos requieren estar con total disponibilidad desde la fecha de inscripción hasta la fecha que termina, por ello, no se permite inscribirse en varios torneos comprendidos entre la fecha de inscripción y la fecha final.

* Una vez creado un torneo no será posible modificar ningún parámetro del torneo.

* Un patrocinador podrá crear tantos torneos como desee siempre y cuando no coincida ninguna de sus fecha entre fecha de inscripción y fecha final. Podrá establecer un premio. Un jugador solamente podrá crear un torneo y sin premio, tendrá que esperar a que acabe para volver a crear otro.

* En un torneo solamente podrá participar jugadores, el creador del torneo no podrá participar en su propio torneo pero si en otros.

***

### Partido

* Cada partido del torneo tendrá una fecha, un grupo local, un grupo visitante, puntuación del grupo local y puntuación del grupo visitante.

* El creador del torneo será el responsable de modificar en tiempo real la puntuación del partido. También de decidir cuando el partido a finalizado. Si en 2 hora el creador no ha finalizado el torneo entonces el sistema dará por finalizado el partido.

* Cada partido tiene asociado un ranking del partido. Al terminar el partido se almacenaran los resultados del partido. El grupo ganador, el equipo perdedor y el resultado de cada uno.

