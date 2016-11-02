#Caso de Uso: Registrar Patrocinador

### Actores: 
* Administrador
 
### Precondiciones:
* El Administrador tiene que estar validado en el sistema.

### Postcondiciones:
* El invitado quedará registrado en el sistema tomando el rol de Patrocinador.

### Escenarios:
* 1. El sistema da la opción de introducir dni, nombre, sexo, nick, contraseña y repetir contraseña.
* 2. El administrador introduce todos los datos y le da a Registrar Patrocinador.
* 3. El sistema comprueba que el campo DNI no está vacío y es correcto.
* 4. El sistema comprueba que el campo NICK no está vacío y no existe en el sistema.
* 5. El sistema comprueba que el valor del campo contraseña y repetir contraseña coinciden.
* 6. El sistema registra al usuario en el sistema como Patrocinador.

### Extensiones:  
* 3.a. DNI Incorrecto o está vacío.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 4.a. NICK Existente o está vacío.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 5.a. Las contraseñas no coinciden.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.

### Frecuencia: 
* Media.