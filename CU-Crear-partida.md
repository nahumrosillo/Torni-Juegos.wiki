#Caso de Uso: Crear partida

### Actores: 
* Patrocinador
 
### Precondiciones:
* El Patrocinador está validado en el sistema.
* El torneo al que pertenecerá la partida admite más partidas.

### Postcondiciones:
* La partida se crea en el torneo.

### Escenarios:
* 1. El sistema da la opción de introducir la fecha de la partida y los equipos que pertenecen a la partida.
* 2. El Patrocinador introduce los datos de la partida y le da a crear partida.
* 3. El sistema comprueba que fecha es válida y no existe otra partida en el torneo con esta misma fecha.
* 4. El sistema comprueba que los equipos que pertenecen a la partida son correctos.
* 5. El sistema registra la partida en el torneo.

### Extensiones:  
* 3.a. La fecha es inválida o ya existe otra partida con esta fecha en el torneo.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. Los equipos son incorrectos.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 1-2.a. El Patrocinador cancela la creación de la partida.
 * 1. El sistema muestra un mensaje y vuelve al caso de uso anterior.

### Frecuencia: 
* Alta.