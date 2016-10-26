#Caso de Uso: Validar Usuario

###Actores: 
* Usuarios
 
###Precondiciones:

###Postcondiciones:
* El usuario quedará registrado en el sistema.

### Escenarios:
* 1. El sistema da la opcion de introducir dni, nombre apellidos, sexo, nick, contraseña, repetir contraseña...
* 2. EL usuario introduce todos los datos y le da a Registrar.
* 3. El sistema comprueba que el DNI es correcto.
* 4. El sistema comprueba que el NICK no existe en el sistema.
* 5. El sistema comprueba que la contraseña y repetir contraseña coinciden.
* 6. El sistema registra al usuario en el sistema.

### Extensiones:  
* 3.a. DNI Incorrecto.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 4.a. NICK Existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 5.a. Las contraseñas no coinciden.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
### Frecuencia: 
* Casi diario.