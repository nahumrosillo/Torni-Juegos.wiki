#Caso de Uso: Finalizar torneo

### Actores: 
* Patrocinador
 
### Precondiciones:
* El Patrocinador está validado en el sistema.
* El torneo a finalizar en el sistema existe.

### Postcondiciones:
* El torneo se elimina del sistema.

### Escenarios:
* 1. El sistema da la opción de introducir el nombre del torneo.
* 2. El Patrocinador introduce el nombre del torneo.
* 3. El sistema comprueba que el nombre del torneo existe.
* 4. El sistema comprueba que todos los partidos del torneo están finalizados.
* 5. El Patrocinador le da a eliminar torneo.
* 6. El sistema elimina el torneo del sistema.

### Extensiones:  
* 3.a. El nombre del torneo no existe.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. Existe algún partido no finalizado.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 1-5.a. El Patrocinador le da a cancelar eliminación del torneo.
 * 1. El sistema muestra un mensaje y vuelve al caso de uso anterior.

### Frecuencia: 
* Alta.