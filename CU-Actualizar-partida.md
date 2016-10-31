#Caso de Uso: Actualizar partida

### Actores: 
* Patrocinador
 
### Precondiciones:
* El Patrocinador está validado en el sistema.
* La partida tiene que estar en estado "En curso".

### Postcondiciones:
* La partida quedará actualizada.

### Escenarios:
* 1. El sistema da la opción de actualizar partida.
* 2. El Patrocinador introduce la opcion actualizar partida.
* 3. El sistema muestra la puntuación del equipo local y equipo visitante
* 4. El Patrocinador actualiza las puntuaciones.
* 5. El sistema comprueba que las puntuaciones son correcta y guarda las nuevas puntuaciones en el partido.
* 6. Vuelve al paso 1 hasta que el patrocinador le da a finalizar torneo.

### Extensiones:  
* 5.a. Las puntuaciones son incorrectos (letras).
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 3.
* 1-4.a. El Patrocinador le da a cancelar actualizar partida.
 * 1. El sistema muestra un mensaje y vuelve al caso de uso anterior.

### Frecuencia: 
* Alta.