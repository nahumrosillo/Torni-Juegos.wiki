#Caso de Uso: Baja Administrador

### Actores: 
* SuperAdministrador
 
### Precondiciones:
* El SuperAdministrador está validado en el sistema.
* El usuario al que vamos a quitarle privilegios de Administrador existe.
* El usuario es Administrador.

### Postcondiciones:
* El usuario dejará de ser Administrador.

### Escenarios:
* 1. El sistema da la opción de introducir el NICK del usuario.
* 2. El SuperAdministrador introduce el NICK del usuario.
* 3. El sistema comprueba que el NICK existe.
* 4. El sistema comprueba que el usuario es Administrador y elimina al usuario de Administrador del sistema.

### Extensiones:  
* 3.a. NICK no existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. El usuario no es Administrador.
 * 1. El sistema dará un mensaje de error.

### Frecuencia: 
* Baja.