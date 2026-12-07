# Guía para generar emails HTML desde Figma

## Contexto

Usa el frame de Figma que se indique para generar el email. Reproduce el
contenido visible en ese frame —textos, imágenes, botones, enlaces y orden de
los elementos— sin inventar ni omitir contenido. Sigue la distribución y la
alineación que muestra el diseño; no impongas un layout único si el frame
presenta una composición distinta.

El email debe ser compatible con clientes de correo: construye cada bloque
como una tabla independiente, usa estilos críticos en línea y añade los
estilos responsive y de dark mode necesarios. Incluye reglas para Outlook
mediante comentarios condicionales `<!--[if mso]> ... <![endif]-->`.

Entrega el HTML como un fragmento que incluya los metadatos de color, el bloque
`<style>` con sus media queries y el `<body>` con el contenido. No incluyas las
etiquetas `<html>` ni `<head>`. Para indicar compatibilidad con modo claro y
oscuro, incluye los metadatos `color-scheme` y `supported-color-schemes` con
los valores `light dark`.

## Datos que debe facilitar el usuario

Antes de generar el email, el usuario debe proporcionar exactamente tres
grupos de información. No empieces la conversión si falta alguno de los datos
necesarios para evitar inventar contenido o enlaces.

1. **Frame de Figma seleccionado**
   - Indica el frame exacto que se utilizará como referencia.
   - Facilita el nombre visible del frame y asegúrate de que está seleccionado
     antes de ejecutar la generación.
   - El nombre permite que el agente detecte el frame correcto y copie su
     contenido, jerarquía, textos, alineación, columnas, espaciados y orden.
   - No selecciones otro frame ni mezcles componentes de varios frames.

2. **URL pública CRM de cada imagen**
   - Facilita la ruta HTTPS completa que se utilizará en el atributo `src`,
     por ejemplo:
     `https://crm.volkswagen.es/email/2026/marca/campana/img/imagen.png`.
   - Adjunta o identifica la URL correspondiente a hero, fondos, GIF, tarjetas,
     logos, CTAs y recursos móvil/escritorio.
   - No sustituyas imágenes por archivos locales ni inventes una ruta cuando no
     exista una URL CRM aprobada.

3. **Nombre de componentes y enlaces del frame padre**
   - Facilita el nombre exacto de cada componente de Figma.
   - Indica el enlace asociado en el frame padre para cada componente que sea
     imagen o CTA.
   - Separa claramente entre enlaces de imágenes y enlaces de botones.
   - Usa esos nombres y URLs para crear las variables AMPscript necesarias,
     por ejemplo `@heroImage`, `@ctaParticipa`, `@logoVWClubHeader` o
     `@ctaUneteIntro`.
   - Cada variable debe construirse con `concat(...)` y el enlace aprobado,
     incluyendo campaña, país, idioma, publisher, adlid y parámetros
     `adplt`, `format`, `adpay`, `adcr` y `adap` que correspondan al modelo.

## Contenido y bloques

- Usa el frame indicado como referencia de contenido y diseño. Conserva los
  textos, el orden, las imágenes, los CTA y los enlaces que aparecen en él.
- Mantén cada bloque visual en una tabla propia con
  `role="presentation"`. Usa tablas anidadas para organizar columnas y
  elementos dentro de un bloque.
- Respeta la composición del frame en cada bloque: alineación, proporción de
  columnas, espaciado, fondos y orden de texto e imagen. No fuerces el mismo
  patrón de columnas o alineación en todo el email.
- En el bloque de «Únete al club», situado antes del footer, respeta
  específicamente si el contenido está orientado a la izquierda o a la
  derecha según el frame de Figma. No traslades esa regla a los demás bloques:
  cada uno debe seguir la distribución que le corresponda en el diseño.
- No sustituyas contenido o recursos del frame por alternativas inventadas.
  Si falta un recurso o un destino de enlace, déjalo señalado para confirmar.

## Bloques fijos y estructura

Mantén estos tres bloques fijos en el email, cada uno en su propia tabla:

1. **View in browser**, al principio del email.
2. **Header Club / No Club**, conservando las dos variantes y su lógica
   condicional aprobada.
3. **Footer Club / No Club**, conservando las dos variantes y su lógica
   condicional aprobada.

El bloque *view in browser* debe permanecer sobre el fondo gris exterior del
email. Mantén su estructura, estilo y enlace de visualización web
(`%%view_email_url%%`); no lo integres en la superficie blanca del contenido
ni lo rediseñes como un bloque de campaña.

Conserva las condiciones, variables, imágenes y enlaces aprobados de las
variantes Club / No Club del header y del footer. No elimines una variante ni
sustituyas su lógica por contenido inventado. Inserta el contenido diseñado
en Figma entre el header y el footer.

Cada bloque se construye como una tabla independiente. Antes y después del
contenido de cada bloque, repite esta fila espaciadora:

```html
<tr>
    <td width="6%" style="width: 6%">&nbsp;</td>
    <td height="15" style="height: 15px; font-size: 15px; line-height: 15px;">&nbsp;</td>
    <td width="6%" style="width: 6%">&nbsp;</td>
</tr>
```

Mantén la fila dentro de la tabla del bloque correspondiente y no la
reemplaces por márgenes CSS, que pueden no respetarse en clientes de correo.

## Tablas y estilos inline

- Usa `role="presentation"` en las tablas de maquetación y los atributos
  `width`, `cellpadding="0"`, `cellspacing="0"` y `border="0"` cuando
  corresponda.
- Mantén el email fluido y centrado, con un ancho máximo habitual de 600 px,
  salvo que el diseño o la plantilla aprobada indiquen otra cosa.
- Define en línea los estilos esenciales de cada elemento —ancho, color,
  tipografía, alineación, espaciado y fondo— además de las clases del bloque
  `<style>`. No dependas de CSS externo, Flexbox o Grid.
- Usa imágenes con `alt`, ancho definido y `display: block` cuando
  corresponda. Para imágenes fluidas, limita su ancho al contenedor.
- Evita márgenes entre celdas como único recurso de espaciado; usa padding o
  celdas espaciadoras según el patrón de la plantilla.

## Responsive

Incluye media queries para adaptar el email a móvil y escritorio. En pantallas
estrechas, apila columnas cuando la composición lo requiera y conserva el
orden lógico del contenido. En escritorio, reproduce las proporciones y la
alineación del frame.

Define valores de respaldo en línea para que el diseño siga siendo legible en
clientes que ignoran media queries. Comprueba que las columnas, imágenes,
espaciados y botones no desborden el ancho disponible.

## Outlook

Incluye los comentarios condicionales `<!--[if mso]> ... <![endif]-->` para
los ajustes que Outlook necesite, como una tabla contenedora de ancho fijo o
estilos de respaldo compatibles. Mantén balanceados los comentarios y las
tablas que abren y cierran dentro de ellos.

No conviertas los comentarios condicionales en comentarios HTML normales.
Para los estilos esenciales, prioriza atributos HTML y estilos inline
compatibles con Outlook.

## AMPscript

- Los bloques, asignaciones y condicionales AMPscript deben escribirse como
  comentarios HTML, conservando el texto AMPscript en su interior. No uses
  líneas AMPscript sin envolverlas como comentario.
- Ejemplo correcto:

```html
<!-- %%[
SET @heroImage = concat(
  'https://www.volkswagen.es/es.html',
  '?adchan=em&country=ES&language=es&campaign=', @campaign,
  '&publisher=VW&adpl=&adlid=', @adlid,
  '&adplt=body&format=image&adpay=non-paid&adcr=hero-image&adap=SD|',
  Format(SystemDateToLocalDate(Now()), "dd/MM/yyyy HH:mm:ss")
)
]%% -->
<a href="%%=redirectTo(@heroImage)=%%">
  <img src="https://crm.volkswagen.es/email/2026/marca/campana/img/hero.png" alt="Hero" />
</a>
```

- Los condicionales deben tener el formato comentado:

```html
<!-- %%[ IF @IsClubVW == "True" THEN ]%% -->
<!-- contenido Club -->
<!-- %%[ ELSE ]%% -->
<!-- contenido No Club -->
<!-- %%[ ENDIF ]%% -->
```

- Cada enlace aprobado del frame padre debe convertirse en una variable
  AMPscript identificable, `@heroImage`, `@ctaParticipa`, `@ctaUneteIntro`,
  `@logoVWClubHeader`, `@urlMiGuantera`, `@iniciaSesion` o el nombre acordado
  para el componente concreto.
- Las variables de imagen y CTA deben utilizarse en `href` mediante
  `%%=redirectTo(@nombreVariable)=%%`.
- El atributo `src` debe contener la URL HTTPS CRM aprobada.
- No inventes enlaces, variables, IDs de bloques de contenido ni URLs CRM.
  Si falta algún dato, indícalo para confirmar antes de entregar.

## Modo claro y oscuro

Incluye los metadatos:

```html
<meta name="color-scheme" content="light dark" />
<meta name="supported-color-schemes" content="light dark" />
```

Define en `<style>` el comportamiento de modo claro y oscuro según el cliente:

### Gmail

- Gmail debe conservar los colores aprobados del diseño y forzar una salida
  clara; no debe transformar beige, texto o fondos al esquema oscuro.
- Usa el resto seguro de Gmail `u + .body` y clases propias como
  `.gmail-force-light`, `.gmail-exterior`, `.gmail-beige`, `.gmail-black` y
  `.gmail-red`.
- Mantén los estilos claros como respaldo en línea. No apliques
  `prefers-color-scheme: dark` ni filtros a los elementos de Gmail.
- No uses variables visuales distintas de las imágenes aprobadas: los recursos
  locales o remotos deben conservarse tal como aparecen en el frame.

### iPhone Mail

- Usa `@media (prefers-color-scheme: dark)` para convertir fondos de diseño a
  negro o gris y textos principales a blanco.
- Evita colores corporativos, beige o rojo como sustitutos de fondos oscuros.
  Usa tonos grises neutros en la escala de grises.
- Conserva los botones con texto blanco sobre fondo negro/gris o con fondo
  blanco y texto negro, según contraste.

### Outlook normal, Outlook Web y Outlook Classic

- Los comentarios condicionales `<!--[if mso]> ... <![endif]-->` deben incluir
  los ajustes necesarios para mantener textos, fondos y tablas legibles en
  Outlook.
- Para Outlook normal y Classic utiliza la paleta oscura de respaldo: negro,
  blancos y grises en escala de grises.
- Añade reglas específicas para `data-ogsc` y `data-ogsb`, con clases dedicadas
  y sin depender únicamente de `prefers-color-scheme`.
- Mantén todas las propiedades esenciales en línea. Los estilos CSS solo
  complementan el fallback de los clientes compatibles.

Comportamiento recomendado:

```css
@media (prefers-color-scheme: dark) {
  .dm-outer,
  .dm-outer table,
  .dm-outer td,
  .dm-outer div { background-color: #000000 !important; }

  .dm-content,
  .dm-content table,
  .dm-content td,
  .dm-content div { background-color: #171717 !important; }

  .dm-text,
  .dm-text * { color: #ffffff !important; }
}

u + .body .gmail-force-light,
u + .body .gmail-force-light table,
u + .body .gmail-force-light td,
u + .body .gmail-force-light div { filter: none !important; }

[data-ogsc] .dm-outer,
[data-ogsb] .dm-outer { background-color: #000000 !important; }

[data-ogsc] .dm-content,
[data-ogsb] .dm-content { background-color: #171717 !important; }

[data-ogsc] .dm-text,
[data-ogsb] .dm-text { color: #ffffff !important; }
```

## Revisión antes de entregar

- Confirma que el usuario indicó el nombre exacto del frame y que ese frame fue
  seleccionado antes de generar el HTML.
- Confirma que los `src` son URLs HTTPS CRM aprobadas y que no se usaron
  recursos locales como sustitución.
- Confirma que los nombres de componentes de Figma y sus enlaces del frame
  padre se utilizaron para crear las variables AMPscript correspondientes.
- Confirma que todas las instrucciones AMPscript están envueltas en comentarios
  HTML y que los condicionales `IF`, `ELSE` y `ENDIF` están balanceados.
- Confirma que el frame utilizado es el que se especificó.
- Comprueba que se mantienen los bloques fijos *view in browser*, header
  Club / No Club y footer Club / No Club, con sus fondos y condiciones
  aprobados.
- Comprueba que el contenido y su orden corresponden al diseño.
- Verifica la orientación izquierda/derecha del bloque «Únete al club» antes
  del footer y no la impongas al resto de bloques.
- Comprueba la maquetación de escritorio y móvil, y los modos claro y oscuro.
- Revisa el balance de las tablas y de los comentarios condicionales `mso`.
- Entrega el fragmento con metadatos, `<style>` y `<body>`, sin `<html>` ni
  `<head>`.
