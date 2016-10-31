#Caso de Uso: Iniciar partida

### Actores: 
* Patrocinador
 
### Precondiciones:
* El Patrocinador está validado en el sistema.
* El Patrocinador está visualizando una partida.
* La Fecha actual coincide con la fecha del partido.

### Postcondiciones:
* La partida pasa al estado En curso.

### Escenarios:
* 1. El sistema da la opción iniciar partida.
* 2. El Patrocinador da a la opción iniciar partida.
* 3. La partida pasa al estado "En curso" en el sistema.

### Extensiones:  
* 1-2.a. El Patrocinador no inicia la partida.
 * 1. El sistema muestra un mensaje y vuelve al caso de uso anterior.

### Frecuencia: 
* Alta.