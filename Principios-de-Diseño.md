# Diagrama de Diseño aplicando Principios

![Modelo de Diseño v1](https://github.com/nahumrosillo/Torni-Juegos/blob/master/figuresWiki/Modelo%20Dise%C3%B1o%20v1.png)

# Hay que hacer los siguientes cambios

## Clase Usuario y Roles:

* La clase usuario almacena datos y además tiene la responsabilidad de validar en el sistema al usuario, hay que aplicar el SRP.

* Cada rol, superadministrador, administrador, patrocinador y jugador tienen las mismas funcionalidades:
 * Registrar
 * Borrar

Aplicando el SRP debe ser encapsulado en otra clase y sea esta la que decida que rol crear dependiendo de quien tenga que registrarse.

Una posible solución puede ser aplicar el patrón Factory, aunque, lo veremos mas adelante si es viable o no.

Otra posible solución es declarar la clase usuario como abstracta y que tenga algún método abstracto.
Cada rol definirá su comportamiento, no es lo mismo borrar un patrocinador que registrarlo.


## Clase Juego

* Separar la interfaz del Usuario (UI) con el comportamiento.
Juego almacena los torneos y demás tiene la responsabilidad de mostrar por la UI los torneos, aplicando el principio de SRP.

* Además aplicando el mismo principio Juego tiene la responsabilidad que en el momento en el que un Juego va a ser creado, este comprobará si las restricciones son correctas y almacenar los Juegos, por lo que debemos separar y crear una clase para la Gestión de Juegos, así si en algún momento cambia alguna restricción, la clase juego no se verá modificada en lo absoluto.


### Principio de responsabilidad única (SRP)
### Principio cerrado-abierto (OCP)
### Principio de segregación de interfaces (ISP)
### Principio de sustitución de Liskov (LSP)
### Principio de inversión de dependencias (DIP)