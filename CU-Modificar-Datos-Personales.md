#Caso de Uso: Modificar Datos Personales

### Actores: 
* Usuario
 
### Precondiciones:
* El usuario tiene que estar validado en el sistema

### Postcondiciones:
* Los datos personales del usuario quedarán modificados por el usuario.

### Escenario Principal:
* 1. El sistema muestra el nombre, fecha nacimiento, sexo, contraseña y repetir contraseña.
* 2. El usuario modifica los campos que desea y le da a Modificar cambios.
* 3. El sistema comprueba que el valor del campo contraseña y repetir contraseña coinciden.
* 4. El sistema comprueba que la fecha es valida.
* 5. El sistema actualiza los datos modificados por el usuario.

### Extensiones:  
* 3a. Las contraseñas no coinciden.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
* 4a La fecha es anterior a la de hoy
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.

### Frecuencia: 
* Baja.