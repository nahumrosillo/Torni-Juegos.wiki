#Caso de Uso: Borrar Administrador

### Actores: 
* SuperAdministrador
 
### Precondiciones:
* El SuperAdministrador está validado en el sistema.
* El Administrador que vamos a borrar del sistema existe.

### Postcondiciones:
* El administrador dejará de existir en el sistema.

### Escenarios:
* 1. El sistema da la opción de introducir el NICK del Administrador.
* 2. El SuperAdministrador introduce el NICK del Administrador.
* 3. El sistema comprueba que el NICK existe y no está vacío.
* 4. El sistema comprueba que es un Administrador y elimina al Administrador del sistema.

### Extensiones:  
* 3.a. NICK no existente o está vacío.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. El usuario no es Administrador.
 * 1. El sistema dará un mensaje de error.

### Frecuencia: 
* Baja.