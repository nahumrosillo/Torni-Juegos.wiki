#Caso de Uso: Validar Usuario

### Actores: 
* Usuarios
 
### Precondiciones:
* El usuario tiene que existir en el sistema.

### Postcondiciones:
* El usuario quedará validado en el sistema.

### Escenario Principal:
* 1. El sistema da la opcion de introducir el Nick y Contraseña del usuario.
* 2. El usuario instroduce su Nick y su contraseña.
* 3. El sistema comprueba que los datos introducidos por el usuario son correctos y muestra un mensaje por pantalla: "Usuario Validado".

### Extensiones:  
* 3a. Datos incorrectos.
 * 1. Los datos introducidos son incorrectos, vuelve al paso 1.

### Frecuancia: 
* Constantemente