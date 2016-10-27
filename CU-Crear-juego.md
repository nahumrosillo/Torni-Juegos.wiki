#Caso de Uso: Crear juego

### Actores: 
* Administrador
 
### Precondiciones:
* El Administrador está validado en el sistema.
* El juego a crear en el sistema no existe.

### Postcondiciones:
* El juego se da de alta en el sistema.

### Escenarios:
* 1. El sistema da la opción de introducir el nombre del juego.
* 2. EL Administrador introduce el nombre del juego.
* 3. El sistema comprueba que el nombre no existe.
* 4. El sistema registra el juego en el sistema.

### Extensiones:  
* 3.a. Juego existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.

### Frecuencia: 
* Media-Baja.