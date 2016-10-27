#Caso de Uso: Crear juego

### Actores: 
* Patrocinador
 
### Precondiciones:
* El Patrocinador está validado en el sistema.
* El torneo a crear en el sistema no existe.
* El juego del torneo a crear en el sistema existe.


### Postcondiciones:
* El torneo se da de alta en el sistema.

### Escenarios:
* 1. El sistema da la opción de introducir el nombre del torneo.
* 2. El Patrocinador introduce el nombre del torneo.
* 3. El sistema comprueba que el nombre no existe.
* 4. El sistema registra el torneo en el sistema.

### Extensiones:  
* 3.a. Torneo existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.

### Frecuencia: 
* Media-Baja.