#Caso de Uso: Alta Administrador

###Actores: 
* SuperAdministrador
 
###Precondiciones:
* El SuperAdministrador está validado en el sistema.
* El usuario al que vamos a darle privilegios de Administrador existe.
* El usuario no es Administrador.

###Postcondiciones:
* El usuario tendrá el rol de Administrador.

### Escenarios:
* 1. El sistema da la opcion de introducir el NICK del usuario.
* 2. EL SuperAdministrador introduce el NICK del usuario.
* 3. El sistema comprueba que el NICK existe y además no es Administrador.
* 4. El sistema registra al usuario como un nuevo Administrador del sistema.

### Extensiones:  
* 3.a. NICK no existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 3.b. El usuario ya es Administrador
 * 1. El sistema dará un mensaje de error y finaliza el CU.

### Frecuencia: 
* Casi diario.