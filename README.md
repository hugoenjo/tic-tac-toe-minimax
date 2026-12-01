# Tres en raya — IA optimizada con Minimax

Implementación de tres en raya para terminal en Python, con una IA basada en **Minimax y poda alfa-beta**. El objetivo del proyecto es estudiar cómo optimizar una búsqueda adversaria sin cambiar el resultado óptimo del algoritmo.

## Características

- Juego interactivo para una persona contra la IA.
- Minimax con poda alfa-beta.
- Ordenación de movimientos: victorias inmediatas, bloqueos, centro, esquinas y laterales.
- Tabla de transposiciones con resultados exactos y cotas inferiores/superiores.
- Canonización de tableros mediante rotaciones y reflexiones para reutilizar posiciones simétricas.
- Preferencia por ganar en el menor número de movimientos y retrasar las derrotas.
- Estadísticas de búsqueda: nodos, podas y aciertos de memoria.

## Requisitos

- Python 3.10 o superior.
- No requiere dependencias externas.

## Instalación y ejecución

```bash
git clone https://github.com/hugoenjo/program-.git
cd program-
git switch mejora-alfa-beta
python main.py
```

En Windows puedes usar `py main.py`.

## Pruebas

La suite compara la búsqueda optimizada con una implementación Minimax de referencia, recorriendo las posiciones legales alcanzables, y comprueba que la IA puede forzar al menos un empate frente a cualquier primera jugada humana.

```bash
python -m unittest -v
```

## Comparación de algoritmos

Ejecuta el benchmark desde la raíz del repositorio:

```bash
python comparar_algoritmos.py
```

Compara Minimax clásico con la versión optimizada e informa de puntuación, nodos explorados, podas, reutilizaciones de memoria y tiempo. Los tiempos dependen del equipo y de la carga del sistema; utiliza los resultados de tu propia ejecución al documentar el rendimiento.

## Cómo funciona

1. **Evaluación:** una victoria de O recibe una puntuación positiva y una victoria de X una negativa. La profundidad favorece victorias rápidas y derrotas tardías.
2. **Poda alfa-beta:** descarta ramas que no pueden mejorar la decisión actual.
3. **Ordenación:** examina primero movimientos prometedores para aumentar las oportunidades de poda.
4. **Memoria:** guarda resultados y cotas para evitar repetir trabajo.
5. **Simetrías:** trata como equivalentes las posiciones que solo difieren por giros o reflejos.

## Estructura

```text
program-/
├── main.py
├── test_minimax.py
├── comparar_algoritmos.py
└── README.md
```

## Alcance y limitaciones

El tablero es pequeño y el algoritmo resuelve el juego completo mediante búsqueda. Las estadísticas de rendimiento son específicas de cada posición y ejecución; no deben interpretarse como una mejora universal para cualquier problema de búsqueda.

## Autor

Hugo Enjo
