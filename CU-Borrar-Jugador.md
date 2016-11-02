#Caso de Uso: Borrar Jugador

### Actores: 
* SuperAdministrador, Administrador.
 
### Precondiciones:
* El SuperAdministrador/Administrador está validado en el sistema.
* El Jugador del sistema existe.

### Postcondiciones:
* El jugador dejará de existir en el sistema.

### Escenarios:
* 1. El sistema da la opción de introducir el NICK del jugador.
* 2. EL SuperAdministrador/Administrador introduce el NICK del jugador.
* 3. El sistema comprueba que el NICK existe y no está vacío.
* 4. El sistema comprueba que es un Jugador y elimina al jugador del sistema.

### Extensiones:  
* 3.a. NICK no existente o campo vacío.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. El usuario no es Jugador.
 * 1. El sistema dará un mensaje de error.

### Frecuencia: 
* Media.