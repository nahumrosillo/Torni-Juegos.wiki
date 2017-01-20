# Singleton

## Clase: Memory

### Motivación: 
Consideramos que tener varias instancias de una base de datos en memoria, no tiene sentido.

### Implementación:
```typescript
// memory.ts

export class Memory implements BD
{
      private static instance: Memory;
      /...

      static get getInstance() 
      {
    	     if (this.instance === null || this.instance === undefined) 
             {
                 this.instance = new Memory();
             }
             return this.instance;
      }

      private constructor() 
      { 
            /... 
      }

      /...
}
```

Desde fuera de la clase no se puede llamar al constructor, es privado. La única manera es llamando al método `static getInstance()`, que devuelve su propia instancia y solo la primera vez se instancia.

# Observer

## Clase: Tournament, Match y Ranking

### Motivación: Necesitabamos conseguir que Match avisara al torneo una vez que este finalize para este poder actualizarse, si todas las partidas actuales están terminadas, torneo crea nuevas partidas con los ganadores de la anterior. Lo mismo pasa cuando Torneo cambia, este debe de avisar al Ranking para que se actualice y mantenga los resultados en tiempo real.

### Implementación:

export interface Observer {
	update(...any);
}

export interface Subject {
	registerObserver(observer: Observer);
	removeObserver(observer: Observer);
	notify();
}

Tenemos dos interfaces, el Observer es la clase que se debe de actualizar y Subject es la clase que cuando cambie, tiene que notificar al Observer para que se actualize.

### Explicación:

La clase Tournament, implementa ambos roles, ya que se tiene que actualizar, y cuando se actualize, debe de llamar a Ranking para que este se actualize.

La clase Match, tiene el rol de Subject, una vez que la partida finaliza, avisa a torneo para que se actualize y si este no tiene mas partidas no finalizadas, creará nuevas partidas partiendo de los ganadores anteriores.

La clase Ranking, tiene el rol de Object, una vez que torneo avisa al Ranking para que se actualice, este deberá mantener los resultados al día.