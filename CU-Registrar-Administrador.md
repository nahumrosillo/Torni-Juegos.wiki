#Caso de Uso: Registrar Administrador

### Actores: 
* SuperAdministrador
 
### Precondiciones:
* El SuperAdministrador tiene que estar validado en el sistema.

### Postcondiciones:
* El invitado quedará registrado en el sistema tomando el rol de Administrador.

### Escenarios:
* 1. El sistema da la opción de introducir dni, nombre, sexo, nick, contraseña y repetir contraseña.
* 2. El SuperAdministrador introduce todos los datos y le da a Registrar Administrador.
* 3. El sistema comprueba que el campo DNI no está vacío y es correcto.
* 4. El sistema comprueba que el campo NICK no está vacío y no existe en el sistema.
* 5. El sistema comprueba que el valor del campo contraseña y repetir contraseña coinciden.
* 6. El sistema registra al usuario en el sistema como Administrador.

### Extensiones:  
* 3.a. DNI Incorrecto o vacío.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 4.a. NICK Existente o vacío.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 5.a. Las contraseñas no coinciden.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.

### Frecuencia: 
* Media-Baja.