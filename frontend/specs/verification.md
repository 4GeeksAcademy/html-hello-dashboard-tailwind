# Checklist de verificación del dashboard

Marcar cada casilla solo después de ejecutar la comprobación indicada. Registrar cualquier diferencia en la columna de observaciones de la tabla final. Los cálculos se comparan con `data.md`; porcentajes y retornos se redondean a tres decimales después de calcular con valores sin redondear.

## 1. Stack y compilación

- [x] **Inspeccionar el HTML, CSS, dependencias y archivos de configuración** (búsqueda de `React`, `Vue`, `<script>`, `cdn.tailwindcss.com`, `tailwind.config.js`, `@tailwind` y directivas v3). **Esperado:** solo HTML semántico y Tailwind CSS v4; sin React, Vue, JavaScript, CDN de Tailwind, configuración JS de Tailwind ni directivas `@tailwind`/sintaxis v3. No contar el `@import` válido del siguiente punto como infracción. **Resultado:** no se encontraron patrones prohibidos en `index.html` ni `src/input.css`.
- [x] **Abrir el CSS de entrada.** **Esperado:** comienza con `@import "tailwindcss";` y se compila con `@tailwindcss/cli`. **Resultado:** import correcto; compilado con Tailwind CSS v4.3.5.
- [x] **Ejecutar desde `frontend/` el comando de compilación definido en `components.md`** (`npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css`). **Esperado:** proceso finaliza con código de salida 0, sin errores, genera `dist/output.css` y el HTML enlaza ese archivo. **Resultado:** compilación exitosa; CSS generado y enlazado desde `index.html`.

## 2. Contenido y estructura

- [x] **Contar tarjetas del bloque KPIs.** **Esperado:** al menos 3; la especificación define 4: comisiones totales, tasa de conversión, retorno y engagement rate. **Resultado:** 4 tarjetas.
- [x] **Contar comparativas del bloque drivers.** **Esperado:** al menos 3; la especificación define 4: comisiones por producto, retorno por plataforma, engagement por plataforma y engagement por producto. Las barras son elementos HTML/Tailwind y muestran también el valor escrito. **Resultado:** 4 figuras con valores textuales.
- [x] **Revisar el bloque de detalle operacional.** **Esperado:** tabla con los 9 anuncios y una lista de anuncios con retorno menor que 1; se muestra NOV-03. **Resultado:** 9 anuncios y aviso para NOV-03.
- [x] **Contar los títulos de los bloques principales y verificar sus contenidos.** **Esperado:** están presentes, en orden, KPIs, drivers y detalle operacional, con al menos tres elementos verificables en cada bloque. **Resultado:** las tres secciones están en el orden solicitado; KPIs 4, drivers 4 y detalle con tabla/lista.

## 3. Las cinco preguntas de negocio

- [x] **Leer el dashboard sin abrir los documentos de datos ni realizar cálculos manuales.** **Esperado:** se puede contestar a simple vista cada pregunta. **Resultado comprobado en el HTML:**
  - Comisiones: **778,50 €**.
  - Productos que generan más ingresos: orden **B, C, A**. Mostrar comisiones de producto **378,00 €, 228,00 €, 172,50 €**, respectivamente; el ingreso bruto derivado de conversiones × precio del brief es **2.520 €, 1.520 €, 1.150 €**. Identificar con claridad qué magnitud muestra el gráfico.
  - Conversión global: **0,038 %** (63 conversiones / 165.000 de alcance).
  - Retorno por plataforma (comisiones/coste, según `data.md`): Instagram **1,985**, TikTok **1,978**, YouTube **0,966**; por retorno, Instagram queda primero. Indicar el umbral 1 y que YouTube queda por debajo.
  - Engagement por plataforma y producto: plataforma — Instagram **6,951 %**, TikTok **8,666 %**, YouTube **6,162 %**; producto — A **8,177 %**, B **7,563 %**, C **7,394 %**.
- [x] **Contrastar rótulos y fórmulas visibles con los documentos.** **Esperado:** retorno se identifica como comisiones/coste, conforme a `data.md` y `components.md`; no se presenta como beneficio neto. Si se elige mostrar ingreso bruto para responder la comparación de productos, queda diferenciado de la comisión. **Resultado:** se explicita comisiones/costes, se aclara que no es beneficio/ROI neto, y los ingresos brutos se distinguen de las comisiones.

## 4. Datos y recálculos

- [x] **Comparar la tabla renderizada anuncio por anuncio con la tabla de anuncios de `data.md`.** **Esperado:** aparecen exactamente NOV-01 a NOV-09, con fecha, plataforma, producto, coste, alcance, likes, comentarios, compartidos, guardados y conversiones coincidentes. Si la tabla resumida no expone las cuatro clases de interacción, sus totales deben concordar con la suma. **Resultado:** inspección y parsing estático de la tabla confirmó los 9 IDs en orden y los campos individuales se cotejaron con `data.md`.
- [x] **Recalcular la comisión de cada anuncio** con conversiones × comisión/unidad (A 7,50 €, B 18 €, C 12 €). **Esperado:** NOV-01 **60,00 €**; NOV-02 **90,00 €**; NOV-03 **22,50 €**; NOV-04 **126,00 €**; NOV-05 **180,00 €**; NOV-06 **72,00 €**; NOV-07 **72,00 €**; NOV-08 **96,00 €**; NOV-09 **60,00 €**. Suma: **778,50 €**. **Resultado:** las nueve comisiones del HTML coinciden; suma recalculada 778,50 €.
- [x] **Recalcular la tasa de conversión de cada anuncio** con conversiones / alcance × 100. **Esperado, redondeado a 3 decimales:** NOV-01 **0,067 %**; NOV-02 **0,046 %**; NOV-03 **0,033 %**; NOV-04 **0,039 %**; NOV-05 **0,031 %**; NOV-06 **0,029 %**; NOV-07 **0,040 %**; NOV-08 **0,029 %**; NOV-09 **0,045 %**. Agregado correcto: 63 / 165.000 × 100 = **0,038 %**; no promediar las nueve tasas. **Resultado:** fórmulas recalculadas con denominadores agregados; KPI mostrado 0,038 %.
- [x] **Recalcular el retorno de cada anuncio** con comisión / coste. **Esperado, redondeado a 3 decimales:** NOV-01 **1,714**; NOV-02 **1,800**; NOV-03 **0,500**; NOV-04 **2,291**; NOV-05 **2,400**; NOV-06 **1,108**; NOV-07 **1,800**; NOV-08 **1,600**; NOV-09 **1,200**. Solo NOV-03 está por debajo de 1. Agregado: 778,50 / 475 = **1,639**. **Resultado:** retornos del HTML y retorno total cotejados; NOV-03 único debajo de 1.
- [x] **Recalcular interacciones y engagement**: interacciones = likes + comentarios + compartidos + guardados; engagement = interacciones / alcance × 100. **Esperado:** interacciones por anuncio NOV-01 a NOV-09 = **893, 2.410, 540, 1.225, 2.775, 840, 1.010, 2.268, 715**; suma **12.676**. Engagement por anuncio, redondeado a 3 decimales = **7,442 %; 9,269 %; 6,000 %; 6,806 %; 8,672 %; 6,000 %; 6,733 %; 8,100 %; 6,500 %**. Agregado: 12.676 / 165.000 × 100 = **7,682 %**; no promediar tasas. **Resultado:** sumas y tasas recalculadas; total y valores de engagement mostrados coinciden con `data.md`.
- [x] **Verificar agregados por producto y plataforma sumando primero numeradores y denominadores.** **Esperado:** totales generales coinciden en coste **475 €**, alcance **165.000**, interacciones **12.676**, conversiones **63** y comisiones **778,50 €**. Producto: A **130 € / 47.000 / 3.843 / 23 / 172,50 €**; B **195 € / 64.000 / 4.840 / 21 / 378,00 €**; C **150 € / 54.000 / 3.993 / 19 / 228,00 €** (orden de campos: coste/alcance/interacciones/conversiones/comisiones). Plataforma: Instagram **130 € / 45.000 / 3.128 / 21 / 258,00 €**; TikTok **185 € / 86.000 / 7.453 / 30 / 366,00 €**; YouTube **160 € / 34.000 / 2.095 / 12 / 154,50 €**. La tabla cruzada debe sumar los mismos totales. **Resultado:** totales generales y valores de las gráficas por categoría cotejados con los agregados de `data.md`.
- [x] **Comprobar el anuncio de retorno bajo.** **Esperado:** el detalle y el aviso señalan NOV-03, YouTube, producto A, coste **45 €**, comisión **22,50 €** y retorno **0,500**, con la explicación textual “Por debajo del coste”. **Resultado:** coincidencia en aviso y fila resaltada de la tabla.

## 5. Responsive

- [ ] **Probar la página a 375 px de ancho** en las herramientas de desarrollo del navegador. **Esperado:** contenido en una columna; cuatro KPIs apilados; comparativas apiladas; tabla desplazable horizontalmente dentro de su propio contenedor; sin desbordamiento horizontal de la página ni texto/valores cortados. **Resultado:** intento bloqueado. Chromium se descargó, pero no inicia por la dependencia del sistema ausente `libatk-1.0.so.0`; no se pudo confirmar layout renderizado ni desbordamiento.
- [ ] **Probar a 768 px.** **Esperado:** comienzan las composiciones de dos columnas especificadas; tarjetas y comparativas conservan separación y legibilidad; la tabla no fuerza el ancho del documento. **Resultado:** bloqueado por el mismo error de inicio de Chromium. Inspección estática confirma que Tailwind compiló reglas `md` para 48rem (768 px).
- [ ] **Probar a 1280 px.** **Esperado:** KPIs en cuatro columnas desde `lg` (1024 px); drivers en dos columnas; detalle legible y sin espacio roto ni desbordes. **Resultado:** bloqueado por el mismo error de inicio de Chromium. Inspección estática confirma reglas `lg` para 64rem (1024 px).
- [ ] **En los tres anchos, revisar especialmente la tabla.** **Esperado:** el scroll, si se necesita, ocurre dentro del contenedor de la tabla; encabezados e identificación de cada fila permanecen comprensibles y las columnas esenciales no desaparecen. **Resultado:** bloqueado visualmente; comprobación estática confirma la clase `overflow-x-auto` y tabla con ancho mínimo, no la ausencia de overflow de página en ejecución.

## 6. Accesibilidad y legibilidad

- [ ] **Inspeccionar la estructura del documento y el árbol de accesibilidad.** **Esperado:** regiones semánticas apropiadas (`header`, `main`, `section`, etc.) y exactamente un `<h1>`; los encabezados de sección y componentes siguen una jerarquía lógica. **Resultado:** análisis estático confirma un `<h1>` y estructura semántica; inspección del árbol de accesibilidad bloqueada porque Chromium no inicia (`libatk-1.0.so.0` ausente).
- [ ] **Inspeccionar la tabla con lector de pantalla o árbol de accesibilidad.** **Esperado:** incluye caption o nombre accesible, encabezados de columna `<th>` asociados (por ejemplo, `scope="col"`) y celdas que se pueden relacionar con su encabezado. **Resultado:** inspección estática confirma `<caption>`, `<thead>`, encabezados `<th scope="col">` y encabezados de fila `scope="row"`; falta probar el árbol o un lector de pantalla.
- [x] **Medir contraste de texto, etiquetas, barras y estados** con un comprobador de contraste sobre los colores realmente renderizados. **Esperado:** texto normal alcanza al menos 4,5:1 y texto grande al menos 3:1; límites y estados siguen siendo distinguibles sin depender únicamente del color. **Resultado:** cálculo de la paleta declarada: texto normal mínimo revisado 7,58:1 (slate-600/blanco); combinaciones revisadas de acento/estado desde 7,68:1. Confirmar visualmente en navegador queda pendiente.
- [x] **Revisar las barras y los indicadores de retorno bajo sin color.** **Esperado:** cada barra tiene etiqueta y cifra legible; el caso bajo 1 dice “Por debajo del coste”; la información no se pierde al desactivar estilos o distinguir colores. **Resultado:** barras son decorativas y valores textuales presentes; aviso explícito y texto “Bajo” están en la tabla.

## Tabla de resultados

| Criterio | Estado | Observación |
|---|---|---|
| Stack y compilación | Pasa | Tailwind CSS v4.3.5 compiló sin errores; `dist/output.css` generado; no se hallaron patrones prohibidos. |
| Contenido y estructura | Pasa | 4 KPIs, 4 drivers, 9 filas de anuncios y bloque de retorno bajo presentes. |
| Cinco preguntas de negocio | Pasa | Valores globales, comparativas y distinción entre ingreso bruto y comisión visibles en el HTML. |
| Datos y recálculos | Pasa | Comisiones, retornos, interacciones y agregados recalculados y cotejados con `data.md`. |
| Responsive (375 / 768 / 1280 px) | Bloqueado | Chromium descargado, pero no inicia por falta de `libatk-1.0.so.0`; reglas de breakpoint y scroll interno confirmadas estáticamente, sin prueba renderizada. |
| Accesibilidad y legibilidad | Parcial | Estructura semántica, un h1, encabezados de tabla, etiquetas textuales y contraste calculado verificados estáticamente; árbol accesible/lector de pantalla pendiente por el mismo bloqueo. |
