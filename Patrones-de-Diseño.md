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

### Motivación: 
Necesitabamos conseguir que Match avisara al torneo una vez que este finalize para este poder actualizarse, si todas las partidas actuales están terminadas, torneo crea nuevas partidas con los ganadores de la anterior. Lo mismo pasa cuando Torneo cambia, este debe de avisar al Ranking para que se actualice y mantenga los resultados en tiempo real.

### Implementación:
```typescript
export interface Observer {
	update(...any);
}

export interface Subject {
	registerObserver(observer: Observer);
	removeObserver(observer: Observer);
	notify();
}
```
Tenemos dos interfaces, el Observer es la clase que se debe de actualizar y Subject es la clase que cuando cambie, tiene que notificar al Observer para que se actualize.

### Explicación:

La clase Tournament, implementa ambos roles, ya que se tiene que actualizar, y cuando se actualize, debe de llamar a Ranking para que este se actualize.

La clase Match, tiene el rol de Subject, una vez que la partida finaliza, avisa a torneo para que se actualize y si este no tiene mas partidas no finalizadas, creará nuevas partidas partiendo de los ganadores anteriores.

La clase Ranking, tiene el rol de Object, una vez que torneo avisa al Ranking para que se actualice, este deberá mantener los resultados al día.

# Factory Method

## Clase: Match

### Motivación:
Veíamos que Tournament tenía muchas responsabilidades, entre ellas, tenía que crear todas las partidas y una vez que estas se iban finalizando, volvía a crear nuevas partidas, y con el fin de que en el futuro podemos crear mas tipos de partidas, actualmente solo existe la interfaz Match y un tipo concreto de Match, que se llama NormalMatch, pero en el futuro pensamos que podrían existir otros típos, como por ejemplo: QuickMarch.

### Implementación:
```typescript
export interface MatchFactory {

	createMatchs(tournament: Tournament, teams: Array<Team>): Array<Match>;
}
export class NormalMatchFactory implements MatchFactory {

	private currentDateMatch: Date;
	private difDateMatchs: number;

	private teams: Array<Team>;

	constructor(startT: Date, endT: Date, nTeams: number) {

		this.currentDateMatch = startT;
		this.difDateMatchs = (endT.getTime() - startT.getTime()) / nTeams-1;

		this.teams = new Array<Team>();
	}
 
	createMatchs(tournament: Tournament, teams: Array<Team>): Array<Match> {

		for(let i: number = 0 ; i < teams.length ; ++i) {
			this.teams.push(teams[i]);
		}

		let matchs: Array<Match> = new Array<Match>();

		while(this.teams.length >= 2) {

			let teamLocal: Team = this.teams.shift();
			let teamVisitor: Team = this.teams.shift();

			matchs.push(new NormalMatch(tournament, this.currentDateMatch, teamLocal, teamVisitor));

			this.currentDateMatch.setTime(this.currentDateMatch.getTime() + this.difDateMatchs);
		}
		return matchs;
	}
}
```
### Explicación: 
Como vemos en la implementación, esta factoría únicamente tiene un método que se llama createMatchs, que devuelve un array de partidas, a partir de los equipos que recibe y los equipos que no pudiese competir en la ronda anterior que está incluido dentro de la factoría.

## Clase: Tournament

### Motivación:
La clase Game solo podía contener un tipo de torneo, pero pensamos que en el futuro podrían existir mas tipos de torneos, aunque actualmente solo existe NormalTournament, en el futuro se podría crear la clase QuickTournament, por ejemplo.
