#Caso de Uso: Modificar juego

### Actores: 
* Administrador
 
### Precondiciones:
* El Administrador está validado en el sistema.
* El juego a crear en el sistema existe.

### Postcondiciones:
* El juego se modifica en el sistema.

### Escenarios:
* 1. El sistema da la opción de introducir el nombre del juego.
* 2. EL Administrador introduce el nombre del juego.
* 3. El sistema comprueba que el nombre existe.
* 4. El sistema modifica el juego en el sistema.

### Extensiones:  
* 3.a. Juego no existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.

### Frecuencia: 
* Media-Baja.