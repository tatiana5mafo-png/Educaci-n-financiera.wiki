## 2. ¿Qué hago con este algoritmo y dónde se clasifica?  

**Clasificación:**  
El algoritmo de la Mochila 0/1 pertenece a la familia de la **Programación Dinámica**, dentro de la categoría de **algoritmos de optimización**.  
Se caracteriza porque divide el problema en **subproblemas más pequeños y solapados**, que se resuelven una sola vez y cuyos resultados se almacenan para reutilizarse, evitando cálculos repetidos.  

También se clasifica como un problema **NP-completo en su versión general**, pero la programación dinámica ofrece una solución eficiente cuando los valores de entrada son razonables.  

**Uso en general:**  
El algoritmo se utiliza en cualquier situación donde se requiere **asignar recursos limitados a un conjunto de opciones para maximizar un beneficio**. Algunos ejemplos de aplicación real son:  

- **Finanzas:**  
  Seleccionar las inversiones más rentables bajo un presupuesto limitado.  
- **Logística:**  
  Llenar un contenedor con el máximo valor de mercancía sin exceder el peso.  
- **Ciberseguridad:**  
  Asignar recursos de protección a diferentes activos con distintos niveles de riesgo.  
- **Educación/planificación personal:**  
  Escoger un conjunto de cursos o actividades que maximicen el aprendizaje dentro de un tiempo limitado.  

En todos los casos, el denominador común es el mismo: **un recurso escaso** (dinero, tiempo, espacio, energía) que debe distribuirse de forma óptima entre varias opciones.  

En el contexto de nuestra aplicación, el recurso escaso es el **presupuesto mensual de los jóvenes usuarios**, y el beneficio que queremos maximizar es su **bienestar financiero y capacidad de ahorro**.  