#Caso de Uso: Finalizar partida

### Actores: 
* Patrocinador
 
### Precondiciones:
* El Patrocinador está validado en el sistema.

### Postcondiciones:
* La partida del torneo finaliza con un ganador definido.

### Escenarios:
* 1. El sistema da la opción de finalizar partida.
* 2. El Patrocinador da a la opción finalizar partida.
* 3. El sistema comprueba que existe un ganador y finaliza la partida.

### Extensiones:  
* 3.a. En la partida los equipos están empatados.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 1-2.a. El Patrocinador le da a cancelar "finalizar partida"
 * 1. El sistema muestra un mensaje y vuelve al caso de uso anterior.

### Frecuencia: 
* Alta.