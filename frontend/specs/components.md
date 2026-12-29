# Especificación de componentes — dashboard de rendimiento

## Restricciones y estructura de archivos

Implementación exclusivamente con HTML semántico y Tailwind CSS v4 compilado mediante `@tailwindcss/cli`. Sin React, Vue, JavaScript, librerías de gráficos, CDN, `tailwind.config.js` ni sintaxis de Tailwind v3. El archivo CSS de entrada debe comenzar con `@import "tailwindcss";`. No incluir lógica de filtros: los datos son estáticos.

Estructura prevista dentro de `frontend/`:

```text
frontend/
├── index.html              # Página del dashboard
├── src/
│   └── input.css           # Entrada CSS: @import "tailwindcss";
├── dist/
│   └── output.css          # CSS compilado, enlazado desde index.html
└── specs/
    ├── pm-brief.md
    ├── data.md
    └── components.md
```

Comandos desde el directorio `frontend/` (requiere Node.js y npm):

```sh
mkdir -p src dist
npm init -y
npm install -D tailwindcss @tailwindcss/cli
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css
```

El último comando compila para producción. Para desarrollo, usar el mismo comando con `--watch` al final. `index.html` debe enlazar `./dist/output.css`. Las clases usadas en el HTML deben estar completas y literales para que el escaneo de Tailwind las detecte.

## Diseño global y responsive

- **Mobile-first:** base de una columna. Desde `md` (768 px), usar dos columnas para tarjetas y comparativas; desde `lg` (1024 px), mostrar los cuatro KPI en una fila de cuatro columnas. Las comparativas se distribuyen en dos columnas desde `md`; en móvil quedan apiladas.
- **Paleta:** fondo marfil muy claro, superficies blancas, texto azul tinta, acento violeta/índigo para las métricas y barras, y verde para indicar retorno favorable. Retorno menor que 1 se señala con texto e icono/etiqueta “Por debajo del coste”, además de un color de alerta; nunca comunicar un estado únicamente con color. Mantener contraste alto y no asignar significados distintos solo por tono.
- **Tipografía:** sans serif del sistema; títulos con peso semibold/bold, valores KPI grandes y tabulares, etiquetas y ayudas en tamaño menor pero legible.
- **Espaciado y superficies:** espaciado consistente en múltiplos de 4 px; tarjetas con padding generoso, bordes sutiles y radios moderados; separar visualmente los tres bloques con títulos numerados y descripciones breves.
- **Jerarquía:** encabezado y periodo primero; bloque 1 para lectura inmediata; bloque 2 para comparar drivers; bloque 3 para auditar anuncios individuales. En todos los elementos de gráfico/barra, el valor debe aparecer como texto junto a su etiqueta.
- **Formato:** euros con coma decimal y dos decimales; porcentajes con tres decimales conforme a `data.md`; retorno con tres decimales y sufijo “×” opcional, aclarando que es comisión/coste. En las tasas agregadas se suman numeradores y denominadores; no se promedian porcentajes.

## Catálogo de componentes

### Encabezado del dashboard
- **Propósito:** identificar la vista, el contexto y el periodo analizado.
- **Pregunta que responde:** ¿qué dashboard estoy viendo y de qué periodo son los datos?
- **Datos de `data.md`:** título “Rendimiento de campañas” y periodo “Noviembre de 2026”; indicar que son datos simulados.
- **Etiqueta HTML:** `<header>` con `<h1>` y texto de periodo en `<p>` o `<time datetime="2026-11">`.
- **Comportamiento por tamaño:** móvil en una columna, título y periodo alineados al inicio; en tablet y escritorio pueden compartir línea si hay espacio, sin reducir legibilidad.

### Bloque 1 — KPIs
Contenedor con título de sección y cuatro tarjetas; cada tarjeta incluye etiqueta, cifra destacada, unidad/contexto y una explicación breve de la fórmula. Pregunta general: **¿cómo rindió el mes de un vistazo?** Datos totales: 778,50 € de comisiones, 0,038 % de conversión, retorno 1,639 y engagement 7,682 %.

#### KPI: comisiones totales
- **Propósito:** mostrar cuánto generaron las ventas en comisión.
- **Pregunta que responde:** ¿cuánto dinero genero en comisiones?
- **Datos de `data.md`:** total mensual de 778,50 €; 63 conversiones y comisión por unidad según producto.
- **Etiqueta HTML:** `<article>` dentro del bloque; título `<h3>` y valor en `<p>` destacado.
- **Comportamiento por tamaño:** una tarjeta por fila en móvil, dos columnas desde `md` y cuatro desde `lg`.

#### KPI: tasa de conversión
- **Propósito:** resumir qué proporción del alcance se convirtió en venta.
- **Pregunta que responde:** ¿qué tan bien convierten mis anuncios?
- **Datos de `data.md`:** 63 conversiones / 165.000 de alcance × 100 = 0,038 % (redondeado).
- **Etiqueta HTML:** `<article>` con cifra, unidad `%` y texto auxiliar “conversiones / alcance”.
- **Comportamiento por tamaño:** mismas columnas responsive del bloque KPI; la fórmula auxiliar permanece visible en móvil.

#### KPI: retorno
- **Propósito:** contrastar las comisiones generadas con el gasto promocional.
- **Pregunta que responde:** ¿las comisiones superan el coste?
- **Datos de `data.md`:** 778,50 € / 475 € = 1,639. Aclarar que >1 significa que la comisión supera el coste.
- **Etiqueta HTML:** `<article>`; valor numérico y explicación textual del umbral.
- **Comportamiento por tamaño:** mismas columnas responsive. La interpretación “por encima del coste” se expresa con texto, no solo con color.

#### KPI: engagement rate
- **Propósito:** resumir la interacción obtenida respecto al alcance.
- **Pregunta que responde:** ¿qué nivel de engagement hubo en el mes?
- **Datos de `data.md`:** 12.676 interacciones / 165.000 de alcance × 100 = 7,682 %.
- **Etiqueta HTML:** `<article>` con valor y ayuda que identifica likes, comentarios, compartidos y guardados como interacciones.
- **Comportamiento por tamaño:** mismas columnas responsive; la ayuda puede ocupar una segunda línea.

### Bloque 2 — Drivers
Sección de comparativas para explicar qué producto y plataforma contribuyen al resultado. Preguntas generales: **¿qué producto genera más comisión?, ¿qué plataforma da mejor retorno?, ¿dónde se concentra el engagement?** Utilizar filas de etiquetas y valores con barras HTML estáticas hechas con elementos contenedores y clases Tailwind; el número y la unidad deben estar escritos junto a cada barra. La longitud compara elementos dentro de su propia métrica; no sustituye al valor textual.

#### Comisiones por producto
- **Propósito:** comparar la contribución monetaria de A, B y C.
- **Pregunta que responde:** ¿qué productos generan más ingresos/comisiones?
- **Datos de `data.md`:** A 172,50 €; B 378,00 €; C 228,00 €. Orden descendente: B, C, A.
- **Etiqueta HTML:** `<figure>` con `<figcaption>` y lista `<ul><li>`; barra decorativa dentro de cada elemento, oculta a tecnologías de asistencia si el valor ya está expresado en texto (`aria-hidden="true"`).
- **Comportamiento por tamaño:** una columna en móvil; puede ocupar una columna dentro de la cuadrícula de drivers desde `md`. Cada fila envuelve etiquetas si es necesario; valor siempre legible.

#### Retorno por plataforma
- **Propósito:** comparar comisiones frente al coste de cada plataforma.
- **Pregunta que responde:** ¿qué plataformas generan mejor retorno?
- **Datos de `data.md`:** Instagram 1,985; TikTok 1,978; YouTube 0,966. Referencia de retorno 1 para cubrir el coste; YouTube queda por debajo.
- **Etiqueta HTML:** `<figure>` con `<figcaption>`, lista de filas y barra HTML con valor visible; incluir una leyenda textual “1 = comisiones iguales al coste”.
- **Comportamiento por tamaño:** apilado en móvil y en una celda desde `md`; distinguir el valor bajo 1 con texto “Por debajo del coste”, además de cualquier tratamiento visual.

#### Engagement por plataforma
- **Propósito:** mostrar diferencias en la proporción de interacciones según plataforma.
- **Pregunta que responde:** ¿cuál es el engagement rate por plataforma?
- **Datos de `data.md`:** Instagram 6,951 %; TikTok 8,666 %; YouTube 6,162 %.
- **Etiqueta HTML:** `<figure>` con título/leyenda, lista de filas y barras decorativas con porcentaje textual.
- **Comportamiento por tamaño:** una columna en móvil; se coloca junto a la comparativa por producto desde `md`. Etiquetas y porcentajes no se superponen a las barras.

#### Engagement por producto
- **Propósito:** comparar la proporción de interacciones de cada producto.
- **Pregunta que responde:** ¿cuál es el engagement rate por producto?
- **Datos de `data.md`:** A 8,177 %; B 7,563 %; C 7,394 %.
- **Etiqueta HTML:** `<figure>` con `<figcaption>` y lista de filas con barra más valor escrito.
- **Comportamiento por tamaño:** una columna en móvil; comparte cuadrícula de dos columnas desde `md`. Mantener el orden A, B, C y el mismo estilo de escala para facilitar comparación.

### Bloque 3 — Detalle operacional
Sección que permite verificar de dónde proceden los agregados. Pregunta general: **¿qué ocurrió en cada anuncio y cuál quedó por debajo del coste?**

#### Tabla de los nueve anuncios
- **Propósito:** consultar cada combinación de plataforma/producto y sus resultados operacionales.
- **Pregunta que responde:** ¿cuánto alcance, interacción, conversión, comisión y coste tuvo cada anuncio?
- **Datos de `data.md`:** los nueve registros NOV-01 a NOV-09. Incluir columnas: ID/fecha, plataforma, producto, coste, alcance, interacciones, conversiones, comisiones y retorno. Interacciones se suman de likes, comentarios, compartidos y guardados; las comisiones se obtienen con las tarifas A 7,50 €, B 18 € y C 12 € por venta.
- **Etiqueta HTML:** `<table>` con `<caption>`, `<thead>`, `<tbody>`, encabezados `<th scope="col">` y una fila por anuncio. Alinear los valores numéricos a la derecha.
- **Comportamiento por tamaño:** en móvil, envolver la tabla en una región con desplazamiento horizontal (`overflow-x-auto`) y ancho mínimo para sus columnas; la página no debe desbordarse ni romper su ancho. No ocultar columnas esenciales. En tablet/escritorio usar el ancho disponible y conservar encabezados claros; mantener visible la identificación de la tabla y permitir scroll cuando no quepa.

#### Lista de anuncios con retorno menor que 1
- **Propósito:** llamar la atención sobre promociones cuya comisión no cubrió el coste.
- **Pregunta que responde:** ¿qué anuncio perdió dinero frente al coste de promoción?
- **Datos de `data.md`:** NOV-03 — YouTube, producto A; comisión 22,50 €, coste 45 €, retorno 0,500. Es el único anuncio bajo 1.
- **Etiqueta HTML:** `<aside>` con título `<h3>` y lista `<ul><li>`; cada elemento expresa plataforma, producto, comisión, coste y retorno, más la frase “Por debajo del coste”.
- **Comportamiento por tamaño:** ancho completo en móvil y puede ocupar una columna del bloque desde `md`; si hay varios elementos, apilarlos. El aviso incluye texto explícito y no depende solo del color o de un icono.

## Reglas de consistencia y accesibilidad

- Usar `<main>` para el contenido central, `<section>` con encabezado para cada bloque y una jerarquía de títulos sin saltos arbitrarios.
- Mantener los datos y cálculos exactamente como aparecen en `data.md`. Agregados calculados como suma de numeradores / suma de denominadores, nunca promedio de tasas de anuncios.
- Barras con longitud visual proporcional dentro de cada comparativa, valor textual siempre visible y etiqueta de categoría asociada. La barra es decorativa si duplica el texto.
- No usar color como único indicador: expresar verbalmente éxito, umbral y retorno bajo. Contraste suficiente, tablas con encabezados comprensibles y contenido que siga siendo útil sin depender de decoración.
- Ningún componente requiere interacción. El desplazamiento horizontal está limitado al contenedor de la tabla en móvil, no a toda la página.
