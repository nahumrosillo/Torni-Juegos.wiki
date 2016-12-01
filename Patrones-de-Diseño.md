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