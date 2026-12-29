# Brief de producto: dashboard de rendimiento para influencer

## Restricciones del proyecto (desde el inicio)
- Solo HTML y Tailwind CSS v4. Sin React, Vue, JavaScript ni librerías de gráficos.
- Tailwind v4 compilado con `@tailwindcss/cli`. Prohibido `cdn.tailwindcss.com`, `tailwind.config.js`, las directivas `@tailwind` y cualquier instrucción de v3.

## Problema
Los datos de ventas, alcance, interacciones y costes de las promociones de la influencer están dispersos entre Instagram, TikTok y YouTube. Sin una vista unificada, le cuesta comparar resultados y decidir rápidamente dónde concentrar sus esfuerzos.

## Usuaria y necesidades
**Usuaria principal:** una influencer que empieza a trabajar con marcas y promociona productos en Instagram, TikTok y YouTube.

Necesita conocer sus comisiones, identificar los productos y las plataformas con mejor rendimiento, evaluar la conversión de sus anuncios y comparar el engagement por plataforma y producto, todo en una vista clara y rápida de consultar.

## Objetivo
Reunir métricas de rendimiento en un dashboard estático que permita entender de un vistazo los ingresos y el desempeño de las promociones, y facilite decisiones informadas sobre productos y plataformas.

## Alcance
Dashboard con datos de ejemplo para Producto A (50 €), Producto B (120 €) y Producto C (80 €), una comisión del 15 % por venta y resultados desglosados por Instagram, TikTok y YouTube. Presentará KPIs, comparativas de rendimiento y detalle operacional.

### Estructura en tres bloques
1. **KPIs:** comisiones generadas; ingresos por ventas; conversiones y tasa de conversión global.
2. **Drivers:** ingresos por producto; retorno (ingresos/costes) por plataforma; engagement rate por plataforma y por producto.
3. **Detalle operacional:** tabla de rendimiento por plataforma y producto; alcance, conversiones e interacciones; ingresos, costes y comisiones asociados.

## Fuera de alcance
APIs reales, login, base de datos y filtros interactivos. No se implementarán integraciones, autenticación, persistencia ni gráficos mediante librerías.

## Preguntas y elementos que las responden
| Pregunta | Elemento del dashboard |
|---|---|
| ¿Cuánto dinero genero en comisiones? | KPI de comisiones generadas y detalle operacional por producto/plataforma. |
| ¿Qué productos generan más ingresos? | Comparativa de ingresos por producto (drivers). |
| ¿Qué tan bien convierten mis anuncios (conversiones / alcance)? | KPI de tasa de conversión y detalle de conversiones y alcance. |
| ¿Qué plataformas generan mejor retorno (ingresos / costes)? | Comparativa de retorno por plataforma (drivers). |
| ¿Cuál es el engagement rate por plataforma y por producto? | Comparativas de engagement por plataforma y por producto (drivers). |

## Supuestos
- Los ingresos son el valor bruto de las ventas atribuidas a las promociones; la comisión se calcula como ingresos × 15 %. No se descuentan costes de los ingresos ni de las comisiones.
- Se entiende por conversión una venta atribuida; tasa de conversión = conversiones ÷ alcance × 100. Si el alcance es cero, se muestra “—”.
- El retorno solicitado es ingresos ÷ costes de promoción; si los costes son cero, se muestra “—”. No equivale a beneficio ni a ROI neto.
- Engagement rate = interacciones ÷ alcance × 100. “Interacciones” agrupa las acciones disponibles (por ejemplo, Me gusta, comentarios y compartidos); se usa la misma definición en las tres plataformas y por producto.
- Las métricas de ejemplo se atribuyen a una misma ventana temporal y usan euros. El brief no determina el periodo ni los datos reales: se mostrarán valores de demostración claramente identificados.
- Los precios indicados son el ingreso por unidad antes de aplicar la comisión; no se especifican impuestos, devoluciones ni ventas compartidas entre plataformas.

## Criterios de éxito
- La usuaria puede responder las cinco preguntas usando los elementos indicados, sin cálculos manuales ni filtros interactivos.
- Los tres bloques muestran al menos tres elementos cada uno y las métricas se pueden comparar por plataforma y/o producto según corresponda.
- Los cálculos usan consistentemente las fórmulas y supuestos descritos; los datos de demostración se identifican como tales y los cocientes sin denominador se representan sin errores.
- La página respeta las restricciones técnicas y presenta la información con jerarquía visual clara y legible.
