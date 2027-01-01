# Plan de test A/B

> **Este test no se ha ejecutado.** El proyecto usa datos históricos y no hay clientes a los que enviar un SMS. Este documento describe cómo comprobaría una empresa que el modelo funciona antes de usarlo en todas sus campañas.

## Por qué haría falta

El proyecto compara las estrategias con el conjunto de test de X5, donde el SMS se repartió al azar. Eso indica qué habría pasado **en aquella campaña**, pero no si el modelo funcionaría hoy, con otro mensaje o tras varios SMS seguidos.

**Pregunta del test:** con el mismo número de SMS, ¿se consiguen más compras eligiendo a los clientes con el modelo que eligiéndolos al azar?

## Diseño

Los clientes que han aceptado recibir SMS se reparten al azar en tres grupos del mismo tamaño:

| Grupo | Quién recibe el SMS | Para qué sirve |
|---|---|---|
| **A. Sin campaña** | Nadie | Saber cuánto se compra sin SMS |
| **B. Azar** | Un porcentaje fijo, elegido al azar | Medir el efecto de la campaña sin modelo |
| **C. Modelo** | El mismo porcentaje, elegido por el modelo | Medir lo que aporta el modelo |

- **Comparación principal:** C frente a B. Las comparaciones con A son secundarias.
- **Métrica que decide:** tasa de compra de **todo** el grupo, no solo de quienes reciben el SMS. Como B y C envían los mismos SMS, el coste es igual.
- **Métricas de control:** bajas de SMS, gasto medio y beneficio por cliente. El empeoramiento máximo aceptable se fija antes de empezar.

## Cuántos clientes

La mejora se diluye, porque solo una parte del grupo recibe el SMS:

```
mejora en el grupo = % que recibe SMS × (efecto en los elegidos por el modelo − efecto medio)
```

**Ejemplo con cifras inventadas:** si recibe el SMS el 30 % y el efecto es de 6 puntos en los elegidos y de 3 de media, la mejora del grupo es 0,30 × (6 − 3) = **0,9 puntos**.

Clientes necesarios por grupo, con una tasa de compra del 60 %, significación del 5 % y potencia del 80 %:

| Mejora que se quiere detectar | Clientes por grupo | Total (3 grupos) |
|---|---|---|
| 1 punto | 37.500 | 112.500 |
| 0,9 puntos | 46.300 | 138.900 |
| 0,5 puntos | 150.000 | 450.000 |

La mejora mínima definitiva se fijará con los resultados del modelo y con lo que compense al negocio.

## Duración

- El SMS se envía el mismo día a los grupos B y C, y el seguimiento empieza a la vez en los tres grupos.
- **A las 2 semanas** se toma la decisión. Son semanas completas, para incluir días laborables y fines de semana.
- **A las 4 semanas** se repite la medición, para ver si el SMS creó compras nuevas o solo las adelantó.
- No se para antes por ver un buen resultado, porque aumentaría el riesgo de un falso positivo. Solo se para si una métrica de control supera su límite.

## Cómo se decide

Antes de mirar los resultados se comprueba que los tres grupos tienen el tamaño previsto.

| Resultado de C frente a B | Decisión |
|---|---|
| Mejora clara y métricas de control correctas | Usar el modelo |
| Sin diferencia clara | No usarlo todavía; revisar el modelo o ampliar el test |
| Empeora, o falla una métrica de control | No usarlo e investigar la causa |

## Después del test

Si el modelo gana, en cada campaña se mantienen dos grupos pequeños. Los porcentajes son una propuesta inicial:

- **10 % de los elegidos, al azar, no recibe el SMS.** Mide si el modelo sigue funcionando.
- **5 % de toda la base queda fuera del modelo** y se reparte al azar entre recibir y no recibir el SMS. Aporta datos de los clientes que el modelo no elige, necesarios para reentrenarlo bien.
