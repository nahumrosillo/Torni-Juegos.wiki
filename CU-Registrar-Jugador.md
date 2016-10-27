#Caso de Uso: Registrar Jugador

### Actores: 
* Invitado
 
### Precondiciones:

### Postcondiciones:
* El invitado quedará registrado en el sistema tomando el rol de Jugador.

### Escenarios:
* 1. El sistema da la opción de introducir dni, nombre, sexo, nick, contraseña, repetir contraseña...
* 2. El usuario introduce todos los datos y le da al botón Registrar Jugador.
* 3. El sistema comprueba que el campo DNI es correcto.
* 4. El sistema comprueba que el campo NICK no existe en el sistema.
* 5. El sistema comprueba que el valor del campo contraseña y repetir contraseña coinciden.
* 6. El sistema registra al usuario en el sistema como Jugador.

### Extensiones:  
* 3.a. DNI Incorrecto.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 4.a. NICK Existente.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 5.a. Las contraseñas no coinciden.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
### Frecuencia: 
* Casi diario.