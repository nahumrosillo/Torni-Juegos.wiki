#Caso de Uso: Validar Usuario

###Actores: 
* Usuarios
 
###Precondiciones:

###Postcondiciones:
* El usuario quedará registrado en el sistema.

### Escenarios:
* 1. El sistema da la opcion de introducir dni, nombre apellidos, sexo, nick, contraseña...
* 2. EL usuario introduce  el DNI
* 3. El sistema comprueba que el DNI es correcto.
* 4. El usuario introduce el NICK.
* 5. El sistema comprueba que el NICK no existe en el sistema.
* 6. El usuario introduce nombre, apellidos, sexo y contraseña.
* 7. El sistema comprueba que la contraseña cumple con los requisitos.
* 8. El sistema registra al usuario en el sistema.

### Extensiones:  
* 3.a. DNI Incorrecto.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 5.a. NICK Existente.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1, con los demás campos ya rellenados.
* 7.a. Contraseña no segura.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1, con los demás campos ya rellenados.
### Frecuancia: 
* Casi diario.