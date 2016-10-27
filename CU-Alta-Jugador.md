#Caso de Uso: Alta Jugador

### Actores: 
* SuperAdministrador
 
### Precondiciones:
* El SuperAdministrador está validado en el sistema.
* El usuario al que vamos a darle privilegios de Jugador existe.
* El usuario no es Jugador.

### Postcondiciones:
* El usuario tendrá el rol de Jugador.

### Escenarios:
* 1. El sistema da la opción de introducir el NICK del usuario.
* 2. EL SuperAdministrador introduce el NICK del usuario.
* 3. El sistema comprueba que el NICK existe.
* 4. El sistema comprueba que el usuario no es Jugador y registra al usuario como un nuevo Jugador del sistema.

### Extensiones:  
* 3.a. NICK no existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. El usuario ya es Jugador.
 * 1. El sistema dará un mensaje de error.

### Frecuencia: 
* Media-Alta.