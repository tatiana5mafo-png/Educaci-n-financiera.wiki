## ¿Qué es nuestro algoritmo Algoritmo?
#### Programación Dinámica.
El problema de la Mochila 0/1 busca maximizar el beneficio total al seleccionar un subconjunto de elementos, cada uno con un costo y un valor, sin superar una capacidad máxima.
En nuestro caso, los elementos son categorías de gastos o metas de ahorro y la capacidad máxima es el presupuesto disponible. Con este algoritmo se obtiene la mejor distribución del dinero para cubrir necesidades y al mismo tiempo optimizar el ahorro.

#### Complejidad temporal y espacial.
- Tiempo: `O(n · W)` donde `n` es el número de categorías/metas y `W` es el presupuesto disponible.
- Espacio: `O(n · W)` si se usa una tabla completa, pero puede optimizarse a `O(W)` con reducción de memoria.