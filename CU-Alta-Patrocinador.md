#Caso de Uso: Alta Patrocinador

### Actores: 
* Administrador
 
### Precondiciones:
* El Administrador está validado en el sistema.
* El usuario al que vamos a darle privilegios de Patrocinador existe.
* El usuario no es Patrocinador.

### Postcondiciones:
* El usuario tendrá el rol de Patrocinador.

### Escenarios:
* 1. El sistema da la opción de introducir el NICK del usuario.
* 2. EL Administrador introduce el NICK del usuario.
* 3. El sistema comprueba que el NICK existe.
* 4. El sistema comprueba que el usuario no es Patrocinador y registra al usuario como un nuevo Patrocinador del sistema.

### Extensiones:  
* 3.a. NICK no existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. El usuario ya es Patrocinador.
 * 1. El sistema dará un mensaje de error.

### Frecuencia: 
* Media-Baja.