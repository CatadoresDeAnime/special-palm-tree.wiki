# Bot

## Behavior trees
El comportamiento del bot será representado mediante behaviour trees. Los árboles consistirán de tres tipos de nodos:

- Acción: una acción básica a realizar
- Selección: analiza el estado del juego para ejecutar un hijo del nodo seleccionador
- Secuencia: ejecuta los hijos del nodo de secuencia

Al ser arboles, podremos definir comportamientos sencillos e ir mezclando los arboles para formar comportamientos más complejos.

## Acciones
Lista de acciones básicas que el bot puede realizar:

- Activar ruleta
- Cambiar pieza activa
- Bajar pieza a tablero
- No hacer nada

Estarán implementadas como funciones que retornan eventos para enviar al Game Engine

## Seleccionadores
Estarán implementados como funciones que analizan el estado del juego y retornan un entero indicando el nodo hijo a ejecutar.

Algunos posibles seleccionadores serían:
- isWinning: analiza si está ganando el juego
- isLossing:
- randomChoice:
- hasQueenInHand:
- hasPoorDefense:

## Secuencias
Ejecuta los nodos en secuencia

## Implementación
```typescript
BehaviorTree {
	tree: Node
	currentNode: Node
	handler: GameHandler
}
Node {
	type: NodeType
	childs: Node[]
	action: func
	select: func
}
NodeType {
	SELECTION
	ACTION
	SEQUENCE
}
```

## Representación
Para crear y mantener distintos behavior trees, podemos representarlos en un archivo. El archivo podría ser un json, yml, etc. Los distintos archivos podrían ser referenciados entre sí usando el atributo *name* de los nodos de acción, si el nombre no coincide con alguna de las acciones básicas, se buscaría un archivo de behavior tree con el nombre indicado.

Se necesitaría implementar un parser que leea los archivosy genere un objecto de tipo *Node*.

Ejemplo:
A continuación se muestra una posible representación del siguiente arbol tanto en yml como en json.

![](https://i.ibb.co/D1ghv8x/Game-Game-Engine-Architecture-drawio.png)

```yml
# Ejemplo en yml
select:
  selector: isWinning
    childs:
    - sequence:
        childs:
          - select:
            selector: hasDefense
            childs:
              - action:
                name: activateRoulette
              - action:
                name: dummy
          - action:
            name: activateRoulette
    - action:
      name: activateRoulette
```

```json
// Ejemplo en json
{
  "type": "SELECT",
  "selector": "isWinnig",
  "childs": [
    {
      "type": "SEQUENCE",
      "childs": [
        {
          "type": "SELECT",
          "selector": "hasDefense",
          "childs": [
            {
              "type": "ACTION",
              "name": "activateRoulette"
            },
            {
              "type": "ACTION",
              "name": "dummy"
            }
          ]
        },
        {
          "type": "ACTION",
          "name": "activateRoulette",
        }
      ]
    },
    {
      "type": "ACTION",
      "name": "activateRoulette"
    }
  ]
}
```