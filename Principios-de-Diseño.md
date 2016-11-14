# Diagrama de Diseño aplicando Principios

![Modelo de Diseño v1](https://github.com/nahumrosillo/Torni-Juegos/blob/master/figuresWiki/Modelo%20Dise%C3%B1o%20v1.png)

# Hay que hacer los siguientes cambios

## Clase Usuario y Roles:

* La clase usuario almacena datos y además tiene la responsabilidad de validar en el sistema al usuario, hay que aplicar el SRP.

* Cada rol, superadministrador, administrador, patrocinador y jugador tienen las mismas funcionalidades:
 * Registrar
 * Borrar

Aplicando el SRP debe ser encapsulado en otra clase y sea esta la que decida que rol crear dependiendo de quien tenga que registrarse.

👍 Una solución sería separar la clase Usuario en dos clases, una para hacer Login, una clase abstracta y heredar de ella otra clase por ejemplo para logear a través del Nick y la contraseña (NickPassLogin), y si el día de mañana queremos añadir la posibilidad de loguear a través del DNI y contraseña (DniPassLogin) o huella dactilar (DniFingerPrintLogin), solo tenemos que crear otra clase y que herede de esta (Login).

👍 Además, añadiríamos un enumerado a la clase Usuario, que tendrán los valores: SuperAdministrador, Administrador, Patrocinador y Jugador, así las clases descendientes desaparecerían.

👍 Añadiremos también una clase StoreLogins, que almacenará los usuarios que están en el Logueados en el sistema actualmente, se añadirán y borrarán así vayan Logueandose o Cerrando sesión.

* 👎 Una posible solución puede ser aplicar el patrón Factory, aunque, lo veremos mas adelante si es viable o no.

* 👎  Otra posible solución es declarar la clase usuario como abstracta y que tenga algún método abstracto.
Cada rol definirá su comportamiento, no es lo mismo borrar un patrocinador que registrarlo.


## Clases Juego, Torneo, Partidas

* 👍 Separar la interfaz del Usuario (UI) con el comportamiento.
Juego, Torneo y Partidas almacena los torneos y demás tiene la responsabilidad de mostrar por la UI los torneos, aplicando el principio de SRP.

* 👍 Aplicando el principio de SRP, tanto Juego, como las demás tiene la responsabilidad que en el momento en el que un Juego va a ser creado, este comprobará si las restricciones son correctas y almacenar los Juegos, por lo que debemos separar y crear una clase para la Gestión de Juegos y demás, así si en algún momento cambia alguna restricción, la clase juego no se verá modificada en lo absoluto.



Como tenemos una clase que separa la interfaz del Usuario, con el Dominio, es bueno tambien tener una clase que separe la BD con el Dominio para así seguir el modelo de las 3 capas, dicha clase será abstracta, de la que heredaran de ella la forma en la que guardaremos los registros, en principio será en Memoria, pero mas adelante tendremos que añadir una SQL y guardarlo de forma permanente en el sistema.

### Principio de responsabilidad única (SRP)
### Principio cerrado-abierto (OCP)
### Principio de segregación de interfaces (ISP)
### Principio de sustitución de Liskov (LSP)
### Principio de inversión de dependencias (DIP)