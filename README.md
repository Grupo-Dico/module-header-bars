# LeanCommerce_LeanZote

## Descripcion

`LeanCommerce_LeanZote` administra banners promocionales para la barra superior del frontend en Magento 2.4.x.

Cada banner puede tener texto principal, boton de accion, contador regresivo, rango de publicacion, asignacion por store view, reglas de ocultamiento por URL y colores de apariencia.

El frontend no renderiza el banner activo desde HTML cacheado. El template solo monta el contenedor raiz y carga el JavaScript del modulo. El JavaScript consulta el endpoint `/leanzote/banner/active` por AJAX, y el endpoint responde JSON con headers `no-cache`.

## Objetivo

Permitir que el equipo admin publique promociones visibles en la barra superior del sitio sin cambios de codigo, manteniendo comportamiento correcto con cache, multistore, fechas, mobile y cierre por sesion.

## Arquitectura actual

- `view/frontend/templates/banner.phtml` monta `#leanzote-banner-root` y registra `LeanCommerce_LeanZote/js/banner` con `x-magento-init`.
- `view/frontend/web/js/banner.js` consulta `/leanzote/banner/active` por AJAX.
- `Controller/Banner/Active.php` devuelve JSON y agrega headers `Cache-Control`, `Pragma` y `Expires` para evitar cache del endpoint.
- `Model/Banner/ActiveBannerProvider.php` resuelve los banners activos segun estado, fechas, store view actual y URLs bloqueadas.
- Las fechas que llegan al frontend se envian en UTC como ISO 8601 con `Z`.
- El cierre del banner se maneja solo en navegador con `sessionStorage`.

Esta arquitectura evita que FPC/Varnish conserve un banner vencido o desactivado dentro del HTML de pagina. Al guardar un banner desde admin tambien se limpian los tipos de cache de bloque y page cache.

## Como usar el modulo

1. Ingresar al panel administrativo de Magento.
2. Ir a **Content > Promociones del sitio > Barra superior de anuncios**.
3. En el listado, hacer clic en **Add New Banner**.
4. Completar el formulario **Anuncio de barra superior**.
5. Guardar con **Guardar** o **Guardar y continuar editando**.
6. Revisar el frontend en una tienda asignada al banner.

Para editar un banner existente, ingresar al mismo listado y usar la accion de edicion del registro correspondiente.

## Campos del formulario

### 1. Publicacion y alcance

**Mostrar banner en frontend** (`is_active`)

Activa o desactiva manualmente el banner. Si esta apagado, el banner no se muestra aunque sus fechas esten vigentes.

**Mostrar en tiendas** (`store_id`)

Define en que store views se mostrara el banner.

- `0` representa **All Store Views**.
- Si se selecciona **All Store Views**, el banner aplica a todas las tiendas.
- Si se seleccionan stores especificos, el banner solo aplica a esos stores.
- Si no llega una seleccion valida, el modulo normaliza el valor a **All Store Views**.

### 2. Programacion

**Publicar desde** (`start_date`)

Fecha y hora local de Magento desde la que el banner puede aparecer.

**Publicar hasta** (`end_date`)

Fecha y hora local de Magento en la que el banner deja de mostrarse.

La fecha final no puede ser anterior a la fecha inicial. En base de datos las fechas se guardan en UTC. Al abrir el formulario, el DataProvider convierte las fechas guardadas en UTC a hora local para mostrarlas correctamente. El grid usa columnas de fecha de Magento y muestra las fechas en hora local.

### 3. Mensajes y CTA por dispositivo

La seccion se divide en dos grupos, **DESKTOP** (pantallas de 768 px o mas) y **MOBILE** (menores a 768 px). Cada grupo tiene hasta 3 tarjetas: **Mensaje A**, **Mensaje B** y **Mensaje C**. Cada tarjeta tiene los mismos tres campos:

| Campo en la tarjeta | Desktop A / B / C | Mobile A / B / C |
|---|---|---|
| Tu mensaje | `rich_text_content`, `desktop_text_content_2`, `desktop_text_content_3` | `mobile_text_content`, `mobile_text_content_2`, `mobile_text_content_3` |
| Texto del boton (opcional) | `desktop_button_text_1..3` | `mobile_button_text_1..3` |
| Enlace del boton (URL) | `desktop_button_link_1..3` | `mobile_button_link_1..3` |

- Solo **Desktop - Mensaje A** es obligatorio.
- Si un mensaje Mobile queda vacio, se usa el mensaje Desktop de la misma letra.
- Los mensajes configurados rotan en la barra segun **Tiempo entre mensajes del carrusel**.

**Texto visible en la barra superior** (`rich_text_content`)

Mensaje principal que vera el cliente (Desktop - Mensaje A).

Admite emojis y otros caracteres de 4 bytes. La tabla se crea/actualiza en `utf8mb4` y el modulo fuerza `SET NAMES 'utf8mb4'` en la sesion de conexion al leer y guardar, para que los emojis no se reemplacen por `????`.

### 4. Boton de accion

**Agregar boton al banner** (`button_enabled`)

Activa o desactiva el boton. Para que se renderice, tambien deben existir `button_text` y una URL valida en `button_link`.

**Texto del boton** (`button_text`)

Texto visible dentro del boton. El frontend lo inserta como texto y genera una sola etiqueta `<a>`.

**URL de destino del boton** (`button_link`)

Enlace al que se enviara al cliente al hacer clic.

Comportamiento implementado:

- URLs absolutas con `http://` o `https://` se conservan sin cambios.
- URLs relativas que empiezan con `/`, por ejemplo `/sucursales`, se resuelven contra el store view actual. En un store bajo `/df/`, el resultado esperado es `/df/sucursales`.
- Anclas que empiezan con `#` se conservan.
- Protocolos inseguros o no permitidos como `javascript:`, `data:` o `vbscript:` no generan link util, por lo que el boton no se muestra.
- URLs protocol-relative como `//dominio.com/ruta` no se tratan como rutas internas.

**Mostrar boton antes del contador** (`button_before`)

Controla el orden visual cuando hay boton y contador:

- Apagado: contador primero y boton despues.
- Encendido: boton primero y contador despues.

### 5. Contador regresivo

**Agregar contador regresivo** (`counter_enabled`)

Activa o desactiva el contador. El contador muestra dias, horas, minutos y segundos restantes.

**Mostrar contador desde** (`start_date_button`)

Fecha y hora local desde la que el contador puede mostrarse. Debe estar dentro del rango de publicacion del banner.

**Contar hasta** (`end_date_button`)

Fecha y hora local hasta la que el contador cuenta. No puede ser posterior a `end_date`.

Si se captura una fecha del contador, tambien debe capturarse la otra. Si el contador esta activo y no se capturan fechas especificas para el contador, usa el rango general del banner.

Si el banner esta vigente pero el contador aun no llega a su fecha de inicio o ya paso su fecha final, el banner puede mostrarse sin contador. El contador fuera de rango no debe aparecer como `00:00:00` ni en desktop ni en mobile.

**Formato del contador (paso 10 de la guia)**

Antes de los campos de formato, el formulario muestra la instruccion del paso 10. Cada campo indica en su etiqueta el texto de muestra que se debe escribir:

| Campo | Escribir | Se aplica a |
|---|---|---|
| Formato de los numeros del contador (`counter_numbers_format`) | `00` | horas, minutos y segundos |
| Formato de las etiquetas del contador (`counter_labels_format`) | `HRS` | HRS, MIN y SEGS |
| Formato de los separadores del contador (`counter_separator_format`) | `:` | separadores |

Si se dejan vacios, el contador conserva su estilo de siempre.

**Importante:** en el Admin el orden es 10-A numeros, 10-B etiquetas, 10-C separadores y, al final, **Texto fijo junto al contador** (`counter_text`). Este ultimo muestra texto fijo (por ejemplo `Termina en:`) y no se actualiza: escribir `00` ahi solo imprime un `00` estatico antes del reloj. Las cifras de horas, minutos y segundos se formatean unicamente con **Formato de los numeros del contador** (`counter_numbers_format`). Si el texto fijo contiene solo cifras o separadores (por ejemplo `00`), el frontend lo ignora.

### 6. Apariencia

Los colores se administran con color pickers en admin y se normalizan antes de guardar. El frontend vuelve a sanearlos antes de enviarlos al JavaScript.

**Fondo de la barra** (`background_color`)

Color de fondo de la barra. Valor por defecto: `#FFFFFF`.

**Texto de la barra** (`text_color`)

Color del mensaje principal y del boton de cerrar. Valor por defecto: `#333333`.

**Fondo del boton** (`button_color_background`)

Color de fondo del boton. Valor por defecto: `#000000`.

**Texto del boton** (`button_color_text`)

Color del texto del boton. Valor por defecto: `#FFFFFF`.

**Fondo del contador** (`counter_background_color`)

Color de fondo del contador. Valor por defecto: `#000000`.

**Texto del contador** (`counter_color_text`)

Color de numeros, separadores y etiquetas del contador. Valor por defecto: `#FFFFFF`.

### 7. Reglas avanzadas

**Ocultar banner en estas URLs** (`banned_urls`)

Permite ocultar el banner en rutas especificas.

Formato implementado actualmente: entradas separadas por coma.

Ejemplo:

```text
/checkout, /cart, /customer/account
```

Tambien se aceptan URLs absolutas `http://` o `https://`; para comparar se usa solo el path. Las rutas relativas deben iniciar con `/`.

Reglas importantes:

- No separar entradas solo con saltos de linea; el parser actual usa comas como separador.
- No dejar comas al final. Un valor como `/checkout,` se rechaza al guardar porque genera una entrada vacia. Si un valor asi ya existiera guardado, la entrada vacia se ignora al evaluar frontend y no provoca ocultamiento global.
- No usar protocolos distintos de `http` o `https`.
- No usar URLs protocol-relative como `//dominio.com/ruta`.
- Si una entrada guardada no es valida, se ignora al evaluar frontend para evitar ocultamientos globales accidentales.

## Textos con formato y emojis (DW-360)
Los campos **Mensaje 1, 2 y 3 (Desktop/Mobile)**, **CTA 1, 2 y 3 (Desktop/Mobile)**, **Texto CTA general**, **Texto fijo junto al contador** y los formatos de **numeros**, **etiquetas** y **separadores** del contador usan el editor de texto de Magento (sin Page Builder). Las URL siguen siendo texto simple.

- Opciones de formato: tipo de letra (fuentes del editor de Magento), tamano, negrita, cursiva, subrayado, color y alineacion, sobre todo el texto o una parte.
- Emojis: permitidos en mensajes y CTA. Se guardan en `utf8mb4` (upgrade `1.0.11` convierte la tabla y la conexion del modulo usa `SET NAMES 'utf8mb4'`). Tambien se permiten en el texto del contador.
- Editor propio (`Ui/Component/Form/Element/Wysiwyg`): `Magezon_PageBuilder` reemplaza por preference el WYSIWYG de Magento y activaba su Page Builder en estos campos. Eso bloqueaba emojis de 4 bytes (🔥, 🎉) con "Please remove invalid characters" y guardaba el shortcode `[mgz_pagebuilder]{json}`, que se veia crudo en la barra. Los campos usan una clase con otro nombre, por lo que la preference no aplica: se muestra el TinyMCE nativo y se permiten emojis de 4 bytes.
- Banners guardados con `[mgz_pagebuilder]`: el data patch `CleanPageBuilderShortcodes` los convierte a HTML limpio al correr `setup:upgrade`. El sanitizer tambien los limpia al publicar y el grid muestra solo texto plano.
- **Beneficio destacado** (1, 2 y 3, Desktop y Mobile) se elimino del formulario y del frontend. Las columnas se conservan en BD sin uso; el contenido anterior debe recapturarse dentro del Mensaje con negritas.
- Seguridad: el HTML se sanea al guardar y otra vez al publicar (`Model/Banner/RichTextSanitizer`). Solo se conservan etiquetas de texto (`p`, `div`, `span`, `strong`, `b`, `em`, `i`, `u`, `s`, `br`, `sub`, `sup`) y estas propiedades: `font-family`, `font-size`, `font-weight`, `font-style`, `text-decoration`, `text-align`, `color`, `background-color`, `line-height`. Todo lo demas (scripts, enlaces, imagenes, atributos) se elimina.
- Tamano maximo de letra: 32px (valores mayores se reducen a 32px para no desbordar la barra).
- Prioridad de color: el color aplicado en el editor gana sobre el color de **Apariencia** solo en el fragmento donde se aplico; el resto del texto usa el color de Apariencia.
- Mensaje Mobile vacio: se usa el copy Desktop **con su formato**.
- Contador: **Texto fijo junto al contador** aparece antes de los numeros (solo si se captura). Los formatos de numeros, etiquetas y separadores funcionan como muestra: se escribe `00`, `HRS` o `:` con el formato deseado y se aplica a horas, minutos y segundos (o a las tres etiquetas y los dos separadores).
- La alineacion es visible cuando el texto ocupa mas de una linea o hay varios parrafos; la barra mantiene el mensaje centrado como grupo.

## Comportamiento en frontend

- El banner solo se muestra si esta activo, dentro de `start_date` / `end_date`, asignado al store actual y permitido para la URL actual.
- El endpoint AJAX usa el store actual del request.
- Si existen varios banners aplicables, pueden mostrarse juntos en la parte superior.
- Los banners asignados especificamente al store actual tienen prioridad visual sobre banners de **All Store Views**.
- En empate de prioridad, el banner con `banner_id` mas alto aparece primero.
- En mobile, multiples banners se apilan calculando la altura real de cada barra.
- Mensaje, contador y CTA se centran en una sola fila. Si falta alguno (texto, botón o contador), el resto se recentra sin dejar huecos. En mobile, si no caben en una línea, el CTA baja centrado y el copy se ajusta en vez de cortarse con "...".
- La barra es más compacta (menos alto y botón de cerrar más pequeño). El carrusel no muestra flechas de navegación.
- La barra ajusta variables CSS para no tapar el header fijo.
- El boton de cerrar se muestra y funciona en mobile.
- El contador se renderiza solo si esta dentro de su propio rango vigente.

## Cierre del banner

Cuando el cliente cierra un banner, `banner.js` guarda un flag en `sessionStorage` con la llave:

```text
leanzote_banner_closed_{bannerId}
```

El cierre dura la sesion actual de la pestana/navegador. Al cerrar la pestana o iniciar una nueva sesion, el banner puede volver a mostrarse si sigue vigente.

El modulo no usa cookies ni `localStorage` para este comportamiento.

## Notas para QA

- Validar banners activos e inactivos manualmente.
- Validar banner vigente, vencido y programado a futuro.
- Validar que las fechas capturadas en admin se reabran igual en formulario y grid.
- Validar que la DB guarde UTC.
- Validar contador vigente, futuro y vencido en desktop y mobile.
- Validar CTA con URL absoluta y relativa en stores con path, por ejemplo `/df/`.
- Validar que protocolos inseguros en `button_link` no rendericen boton.
- Validar asignacion a un store, varios stores y **All Store Views**.
- Validar prioridad entre banners especificos de store y banners globales.
- Validar cierre con `sessionStorage` y que no reaparezca durante la misma sesion.
- Validar `banned_urls` con rutas validas y con entradas invalidas como `/checkout,`.
- Validar que guardar un banner eliminado por otro usuario muestre error y no cree un registro nuevo.
- Validar que un mensaje con emojis se guarde y se muestre correctamente en admin y frontend (no debe quedar `????`).
