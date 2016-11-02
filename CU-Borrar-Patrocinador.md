#Caso de Uso: Borrar Administrador

### Actores: 
* Administrador
 
### Precondiciones:
* El Administrador está validado en el sistema.
* El patrocinador que vamos a borrar del sistema existe.

### Postcondiciones:
* El patrocinador dejará de existir en el sistema.

### Escenarios:
* 1. El sistema da la opción de introducir el NICK del Patrocinador.
* 2. El Administrador introduce el NICK del Patrocinador.
* 3. El sistema comprueba que el NICK no está vacío y existe.
* 4. El sistema comprueba que es un Patrocinador y elimina al Patrocinador del sistema.

### Extensiones:  
* 3.a. NICK no existente o está vacío.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. El usuario no es Patrocinador.
 * 1. El sistema dará un mensaje de error.

### Frecuencia: 
* Baja.