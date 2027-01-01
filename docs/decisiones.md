# Decisiones clave del proyecto

> Estado: diseño terminado en su mayor parte; la implementación aún no ha empezado.

**Pregunta de negocio:** ¿a qué clientes conviene enviar una campaña de SMS para cambiar realmente su comportamiento de compra?

No se trata de predecir quién comprará, sino de estimar cuánto cambia la probabilidad de compra de cada cliente **gracias al SMS** (*uplift*). Así se evita gastar en quien compraría igualmente y molestar a quien reacciona mal.

## Ciencia de datos

| Decisión | Por qué |
|---|---|
| **Datos de X5 RetailHero:** campaña real de SMS con grupo tratado y grupo de control, unos 200.000 clientes etiquetados y unos 45 millones de registros de compra | El efecto causal solo se puede medir bien con un experimento, y obliga a construir las variables desde transacciones sin procesar |
| **Validar el experimento antes de modelar:** tamaño de los grupos, equilibrio entre ellos y efecto medio | Si el reparto no fue aleatorio, ningún modelo corrige el sesgo |
| **Ninguna variable posterior al SMS** | Evita fugas de información que inflarían los resultados |
| **Comparar S-learner, T-learner, X-learner y *class transformation*** | Cubren las dos formas principales de estimar uplift con un coste bajo |
| **Coeficiente Qini como métrica principal**, con validación cruzada y un conjunto de test que se usa una sola vez | Fijar una métrica de antemano evita elegir el modelo a conveniencia |
| **Elegir clientes por beneficio esperado** (`uplift × valor − coste`) con un presupuesto, frente a un *top-k* como referencia | La decisión final es de negocio, no solo estadística |
| **Comparar tres estrategias en el conjunto de test:** no enviar SMS, enviarlo a clientes al azar y enviarlo a los que elige el modelo | El SMS se repartió al azar, así que se puede medir su efecto real en los clientes elegidos sin lanzar otra campaña |
| **Escribir un [plan de test A/B](plan-ab.md), sin ejecutarlo** | Los datos históricos no garantizan que el modelo funcione en campañas futuras; el plan explica cómo comprobarlo |

Los costes y valores por cliente no vienen en los datos: serán supuestos documentados, con análisis de sensibilidad.

## Cómo se dividen los datos

| Parte | Clientes (aprox.) | Uso |
|---|---|---|
| **Entrenamiento (80 %)** | 160.000, en 5 grupos de 32.000 | Comparar modelos con validación cruzada: se entrena con 4 grupos, se evalúa con el quinto y se repite 5 veces |
| **Test (20 %)** | 40.000 | Medir el resultado final, una sola vez |

Cada parte mantiene la misma proporción de clientes con y sin SMS, y de clientes que compran y no compran (partición estratificada).

### Por qué 80/20 con validación cruzada

El uplift es la diferencia entre dos grupos, así que su medida tiene mucho ruido. Por ejemplo, este es el margen de error aproximado (intervalo del 95 %) al medir el efecto en el 30 % de clientes con mayor uplift estimado, suponiendo un reparto al 50 % y una tasa de compra del 60 %:

| Clientes evaluados | Margen de error |
|---|---|
| 40.000 (una única validación fija) | ±1,8 puntos |
| 160.000 (los 5 grupos de la validación cruzada) | ±0,9 puntos |

Con una sola validación fija, un modelo podría ganar por azar. La validación cruzada evalúa con todo el conjunto de entrenamiento y deja el test intacto para el final.

Por el mismo motivo, la relación entre las variables y la compra se explora solo con el 80 %. Si se eligieran variables mirando el test, el resultado final sería demasiado optimista. La validación del experimento sí usa todos los clientes, porque no sirve para elegir variables ni modelos.

### Por qué un hash y no `StratifiedKFold`

Un hash convierte cada `client_id` en un valor fijo que se comporta como si fuera aleatorio. El reparto se hace en tres pasos:

1. Separar a los clientes en cuatro combinaciones: con o sin SMS, y compra o no compra.
2. Ordenar cada combinación por el hash de `client_id`.
3. Cortar cada lista según los porcentajes y guardar el resultado en las columnas `split` y `fold`.

`StratifiedKFold`, de scikit-learn, también estratifica, pero se descarta por dos motivos:

- **Depende del orden de las filas.** Aunque se fije la semilla, si las filas llegan en otro orden, los grupos cambian. Spark no garantiza ese orden, así que dos ejecuciones podrían dar particiones distintas. Ordenar antes lo evitaría, pero es un paso fácil de olvidar y el fallo no daría ningún error.
- **Trabaja en memoria con Python.** El hash se calcula directamente en Spark, donde se preparan los datos, y la partición queda guardada en la tabla. Todos los modelos usan exactamente los mismos grupos.

**Límite:** el reparto es idéntico siempre que los clientes sean los mismos. Una muestra local tendrá su propia partición, también reproducible.

## Ingeniería

| Decisión | Por qué |
|---|---|
| **Spark en Databricks para preparar los datos, pandas para modelar** | Spark resuelve el volumen; la tabla final cabe en memoria |
| **El mismo código en local y en Databricks** | Cualquiera puede ejecutar el proyecto sobre una muestra sin tener cuenta |
| **Docker, versiones fijadas, tests y CI en GitHub Actions** | Resultados reproducibles y errores detectados antes de llegar a `main` |
| **Configuración validada al arrancar** | Un error se detecta en segundos y no a mitad de un proceso largo |

## Lo que se ha descartado

- **API en tiempo real:** un SMS planificado no necesita decisiones al instante. Una lista de clientes por campaña es más simple, barata y fácil de auditar.
- **Varios tratamientos a la vez:** los datos solo contienen uno (SMS sí o no).
- **Partición temporal:** todos los clientes pertenecen a la misma campaña, así que se usa una partición aleatoria estratificada.
