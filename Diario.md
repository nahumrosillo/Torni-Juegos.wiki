# 3 de Noviembre
 * Pérdida de un compañero (Davíd Ureba), aliado caído, quedamos dos.
 
 ## Cambios en el analisis:
 * Afinar los nombres de los métodos de Partido, por ejemplo, consultarPartido() pasa a consultarResultado() que devolverá un objeto de tipo Resultado, otro método será actualizarPartido(), que se llamará modificarResultado().
 * Crear la clase Resultado: Equipo ganador, Equipo perdedor, resultado ganador, resultado perdedor.
 * La clase Juego tiene que tener un método para devolver un torneo seleccionado.
 * La clase torneo tiene que tener un método para devolver un partido seleccionado.
 * La clase ranking estará asociado entre Torneo y Partido.
 * Añadir a torneo un metodo getEstado() que devolverá un string indicando el estado, se calculará dependiendo las fechas.

# 2 de Noviembre
* **Nahum**:
 * Revisado algunos casos de usos escritos por Orrequia. Indicado con :+1: 
 * Falta añadir un escenario en aquellos Casos de Uso que lo requieran. Es la opción de Cancelar en algun punto de cada Caso de Uso.

# 31 de Octubre

* **Nahum**:
 * Crear Torneo : CU revisado.
 * Añadido los diferentes estados de un partido en los Requisitos.
 * Detallado el CU Inscribir en el Torneo y CU Desinscribir en el Torneo.
 * Añadido las operaciones al Modelo Conceptual de Datos

* **Orrequia**:
 * Detallado el CU Crear partida, CU Iniciar partida, CU Actualizar partida y CU Finalizar partida.
 * Realización del Modelo Conceptual de Datos.

***
# 29 de Octubre

### Casos de Uso finalizados correctamente:

* **Orrequia:**
 * Consultar juego
 * Consultar partido
 * Consultar torneo
 * Consultar ranking torneo

### Correciones:
* **Nahum:**
 * El CU Crear Torneo tiene mucha miga. Orrequia lo ha descrito, pero tiene fallos. Me encargo yo de corregirlo en estos dias. De momento: CU Crear Torneo :-1: 

***
# 27 de Octubre

### Actualizado los DCU por las correcciones del profesor:
 * Modificado: Desaparece el concepto de Grupo de Jugadores.
 * Modificado: Cada usuario solo puede tener un rol.
### Casos de Uso finalizados correctamente:

* **Orrequia:**
  * Registrar Administrador
  * Registrar Patrocinador
  * Registrar Jugador
  * Borrar Administrador
  * Borrar Patrocinador
  * Borrar Jugador
  * Crear juego

* **Nahum:**
 * Registrar Jugador
 * Validar Usuario
 * Modificar datos personales
 * Mostrar Juegos

***