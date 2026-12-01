# Tres en raya en Python

Juego de tres en raya para terminal desarrollado en Python. Permite jugar contra una IA que utiliza el algoritmo **Minimax** para elegir sus movimientos.

> Esta rama contiene la versión base del proyecto. La implementación optimizada con poda alfa-beta se mantiene en la rama `mejora-alfa-beta`.

## Características

- Tablero de 3 × 3 y turnos alternos.
- Detección de victorias y empates.
- Validación de entradas y casillas ocupadas.
- Modo jugador contra IA.
- IA basada en Minimax, que explora las posibles continuaciones para elegir una jugada óptima.

## Requisitos

- Python 3.10 o superior.
- No requiere dependencias externas.

## Ejecución

Clona el repositorio y entra en la carpeta:

```bash
git clone https://github.com/hugoenjo/program-.git
cd program-
python main.py
```

En Windows también puedes usar `py main.py`.

## Cómo se juega

1. El jugador utiliza **X** y la máquina **O**.
2. El tablero muestra las posiciones del 1 al 9.
3. Introduce el número de la casilla libre que quieras ocupar.
4. La partida termina cuando alguien consigue tres símbolos en línea o se completa el tablero.

## Algoritmo

Minimax evalúa las posibles jugadas hasta el final de la partida. La IA maximiza su puntuación y considera las respuestas del jugador como movimientos que la minimizan. Las victorias, derrotas y empates reciben puntuaciones distintas; además, se favorece ganar antes y retrasar una derrota.

## Estructura

```text
program-/
└── main.py
```

## Objetivo de aprendizaje

Este proyecto sirve para practicar lógica de programación, estructuras de datos, recursividad, búsqueda en árboles de juego y control de versiones con Git.

## Autor

Hugo Enjo
