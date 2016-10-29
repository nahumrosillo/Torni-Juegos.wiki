#Caso de Uso: Modificar juego

### Actores: 
* Administrador
 
### Precondiciones:
* El Administrador está validado en el sistema.
* El juego a modificar existe en el sistema.

### Postcondiciones:
* Los datos del juego quedarán modificados en el sistema.

### Escenarios:
* 1. El sistema muestra el nombre, descripción y la categoría del juego.
* 2. EL Administrador modifica los campos que desea y le da a Guardar cambios.
* 3. El sistema comprueba si ha habido cambios en el nombre y comprueba que el nuevo nombre no existe en el sistema.
* 4. El sistema modifica el juego en el sistema.

### Extensiones:  
* 3.a. El nuevo nombre existe en el sistema
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.

### Frecuencia: 
* Baja.