#Caso de Uso: Mostrar partidos

### Actores: 
* Usuario
 
### Precondiciones:
* El usuario está validado en el sistema.
* El usuario está dentro de un torneo.

### Postcondiciones:
* El usuario podrá visualizar los partidos que hay dentro de ese torneo.

### Punto de extensión:
 * verPartido en 2a.

### Escenarios:
* 1. El sistema muestra los partidos que existen junto con su estado y resultado.
* 2. El usuario visualiza los partidos y no selecciona ningún partido concreto.

### Extensiones:
* 2a El usuario selecciona un partido concreto.
 * 1. El usuario desea consultar un partido de la lista.
 * 2. El usuario selecciona un partido de la lista (verPartido).

### Frecuencia: 
* Casi diario.