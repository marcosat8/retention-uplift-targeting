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

Los costes y valores por cliente no vienen en los datos: serán supuestos documentados, con análisis de sensibilidad.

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
