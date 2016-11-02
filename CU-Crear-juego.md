#Caso de Uso: Crear juego

### Actores: 
* Administrador
 
### Precondiciones:
* El Administrador está validado en el sistema.
* El juego a crear en el sistema no existe.

### Postcondiciones:
* El juego se añadirá al sistema.

### Escenarios:
* 1. El sistema da la opción de introducir el nombre, descripción, categoría del juego.
* 2. El Administrador introduce el nombre, la descripción y elige una de las categorías disponibles en el sistema (Aventura, Acción, Deporte, etc)
* 3. El sistema comprueba que el nombre no existe.
* 4. El sistema comprueba que la categoría es correcta.
* 4. El sistema registra el juego en el sistema.

### Extensiones:  
* 3.a. El nombre ya existe o está vacío.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.
* 4.a. La categoría no es correcta.
 * 1. El sistema dará un mensaje de error por pantalla y vuelve al paso 1.

### Frecuencia: 
* Baja.