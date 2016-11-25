# Comandos de desarrollo para Torni-Juegos

### Instalar las dependencias
Comando: `npm install`

Es necesario instalar las dependencias, solo se hace una vez y su peso aproximado es de 180 MB.

### Ejecutar los Tests Unitarios con Karma
Comando: `ng test`

* Ejecutará todos los tests unitarios del software. Mostrará el numero de test con éxito / test totales.

* Además creará una carpeta `/coverage` que incluye un `index.html`. Al abrirlo te mostrará en tu navegador estadísticas sobre el código del proyecto: Statements, Branches, Functions y Lines.

* Cada componente tiene su propio fichero con los test unitarios. Se identifican fácilmente porque acaban en `.spec.ts`

### Ejecutar los Tests "End To End" con Protractor

Requisito: Necesita estar lanzado el servidor con `ng serve`.

Comando: `ng e2e`

* Abres una Consola y ejecutas `ng serve` y luego sin cerrarla abres otra Consola y ejecutas `ng e2e`.

* Ejecutará los tests End To End de todo el software.

* Los tests End To End están en la carpeta raíz `e2e`.


***


### Construir el Proyecto

Comando: `ng build -prod`

* No hace falta usar este comando.

* Construye el proyecto en `/dist` con los ficheros de producción.
