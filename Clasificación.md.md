## ¿Qué hago con este algoritmo y dónde se clasifica?  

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


## ¿Cómo lo aplicamos?

En el **Proyecto 1** definimos una aplicación financiera para jóvenes de 16 a 25 años, cuyo objetivo principal es ayudar en la **gestión de ingresos, control de gastos y formación de hábitos de ahorro**. Detectamos que una de las dificultades más grandes de este público es **decidir en qué gastar y cuánto ahorrar con un presupuesto limitado**.  

El algoritmo de la Mochila 0/1 se aplica en nuestro proyecto de la siguiente forma:  

1. **Transformación del problema financiero en un modelo algorítmico:**  
   - **Presupuesto mensual** → capacidad máxima de la mochila.  
   - **Categorías de gasto o metas de ahorro** → objetos de la mochila.  
   - **Costo** de cada categoría → dinero necesario para cumplirla (ejemplo: $200.000 para transporte, $150.000 para ocio, $300.000 para ahorrar en un viaje).  
   - **Beneficio** → utilidad financiera o nivel de satisfacción que aporta cada categoría (ejemplo: el ahorro tiene mayor beneficio porque mejora la estabilidad futura, mientras que el ocio aporta bienestar inmediato pero con menor beneficio a largo plazo).  

2. **Optimización automática de decisiones financieras:**  
   El algoritmo analiza todas las combinaciones posibles de gastos y determina cuál conjunto ofrece **el mayor beneficio sin superar el presupuesto**. Esto evita que el usuario tenga que hacer cálculos complejos y facilita la toma de decisiones inteligentes.  

3. **Ejemplo aplicado a un caso real de un usuario:**  
   - Presupuesto = $500.000.  
   - Categorías = transporte (100, 60), ahorro (200, 100), ocio (150, 120), viaje (300, 90).  
   - Resultado: el algoritmo recomienda “ahorro + ocio” con beneficio total = 220.  
   - Interpretación: el sistema sugiere destinar parte del presupuesto al ahorro (garantizando estabilidad futura) y al mismo tiempo permitir un gasto en ocio (para mantener equilibrio personal).  

4. **Justificación de elección:**  
   - La programación dinámica garantiza una **solución óptima**, mientras que otros enfoques como algoritmos voraces (Greedy) podrían ser más rápidos, pero no siempre encuentran la mejor distribución.  
   - Es un algoritmo muy estudiado y validado en problemas financieros, lo que le da **solidez matemática** y credibilidad a nuestra solución.  
   - Se adapta fácilmente a la lógica de nuestra app y complementa el uso de estructuras de datos como listas, diccionarios y colas que ya implementamos en el proyecto.  

En conclusión, aplicar este algoritmo en nuestra app no solo resuelve el problema de cómo distribuir el dinero de manera más eficiente, sino que también educa a los jóvenes usuarios en la importancia de **tomar decisiones informadas** y **optimizar recursos limitados** para mejorar su futuro financiero.  
