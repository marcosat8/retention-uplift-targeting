# Retention Uplift Targeting

**¿A qué clientes conviene enviar una campaña de SMS para cambiar realmente su comportamiento de compra?**

> 🚧 **En desarrollo.** El diseño está terminado y la implementación acaba de empezar. Todavía no hay resultados.

## El problema

Un modelo clásico predice quién va a comprar. Pero muchos de esos clientes comprarían igualmente, así que enviarles un SMS es gastar sin ganar nada.

Este proyecto estima el ***uplift***: cuánto cambia la probabilidad de compra de cada cliente **gracias al SMS**.

| Tipo de cliente | Sin SMS | Con SMS | ¿Enviar? |
|---|---|---|---|
| Se deja convencer | No compra | Compra | **Sí** |
| Compra siempre | Compra | Compra | No, es un gasto innecesario |
| No compra nunca | No compra | No compra | No, es un gasto perdido |
| Reacciona mal | Compra | No compra | **Nunca** |

## El enfoque

1. **Datos:** campaña real de SMS de X5 RetailHero, con grupo de control, unos 200.000 clientes etiquetados y unos 45 millones de registros de compra.
2. **Validación del experimento:** comprobar que el SMS se repartió al azar.
3. **Variables:** resumir el historial de compras de cada cliente, sin usar nada posterior al SMS.
4. **Modelos:** comparar S-learner, T-learner, X-learner y *class transformation*.
5. **Decisión:** elegir a los clientes por beneficio esperado, con un presupuesto limitado.
6. **Resultado:** comparar no enviar SMS, enviarlo al azar y enviarlo a los clientes que elige el modelo.

## Estado

- [x] Diseño del sistema
- [ ] Preparación del entorno y de los datos
- [ ] Validación del experimento y análisis exploratorio
- [ ] Variables y modelos de uplift
- [ ] Comparación de estrategias e informe final
- [ ] Simulador de campañas

## Documentación

- [Decisiones clave](docs/decisiones.md): qué se ha elegido, qué se ha descartado y por qué.
- [Plan de test A/B](docs/plan-ab.md): cómo comprobaría una empresa que el modelo funciona antes de usarlo.
