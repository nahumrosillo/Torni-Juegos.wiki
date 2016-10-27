#Caso de Uso: Modificar Datos Personales

### Actores: 
* Usuario
 
### Precondiciones:
* El usuario tiene que estar validado en el sistema

### Postcondiciones:
* Los datos personales del usuario quedarán modificados por el usuario.

### Escenarios:
* 1. El sistema muestra los campos rellenados de los datos del usuario.
* 2. El usuario modifica los campos que desea y le da al botón de Modificar cambios.
* 3. El sistema comprueba que el valor del campo contraseña y repetir contraseña coinciden.
* 4. El sistema actualiza los datos modificados por el usuario.

### Extensiones:  
* 3.a. Las contraseñas no coinciden.
 * 1. El sistema muestra un mensaje de error por pantalla y vuelve al paso 1, con este campo vacío.
### Frecuencia: 
* Baja.