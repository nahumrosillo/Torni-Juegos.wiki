#Caso de Uso: Registrar Jugador

### Actores: 
* Invitado
 
### Precondiciones:

### Postcondiciones:
* El invitado quedará registrado en el sistema tomando el rol de Jugador.

### Escenario Principal:
* 1. El usuario introduce el Dni, el nombre, el sexo, el nick, una contraseña y un "repetir contraseña" y le da al botón Registrar Jugador.
* 2. El sistema comprueba que el campo DNI es correcto.
* 3. El sistema comprueba que el campo NICK no existe en el sistema.
* 4. El sistema comprueba que el valor del campo contraseña y repetir contraseña coinciden.
* 5. El sistema registra al usuario en el sistema como Jugador.

### Extensiones:  
* 2a. DNI Incorrecto.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 3a. NICK Existente.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 4a. Las contraseñas no coinciden.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
### Frecuencia: 
* Casi diario.