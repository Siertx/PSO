# Optimización por enjambre de partículas (PSO)

Implementación en Java del algoritmo PSO para minimizar funciones de dos variables.

## Estructura
| Archivo | Contenido |
|---|---|
| `src/AlgoritmoPSO.java` | Bucle principal del algoritmo |
| `src/Particula.java` | Estado de cada partícula |
| `src/Problema.java` | Interfaz de la función objetivo |
| `src/Problema1.java` | Función de ejemplo |
| `src/Main.java` | Parámetros: 1000 partículas, 100 iteraciones, w = c1 = c2 = 0.5 |

## Ejecutar
```bash
javac -d out src/*.java
java -cp out Main
```
