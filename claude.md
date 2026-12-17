# Prompt: Tienda KBOOM el alto

Actúa como desarrollador front-end senior y diseñador de experiencias móviles. Construye una tienda web completa en **UN SOLO archivo `index.html`** (HTML + CSS + JavaScript puro, sin frameworks ni build). Debe sentirse como una app nativa en el celular y ser espectacular: fuegos artificiales, explosiones y cohetes.

---

## 0. La idea

"KBOOM el alto" vende artículos de fiesta y de Año Nuevo. El cliente escanea un QR, ve 9 productos (como Amazon, pero simple), arma su carrito y al tocar el botón de compra este **EXPLOTA**, hay un espectáculo de fuegos artificiales y luego se abre WhatsApp con el pedido ya escrito, listo para enviar. No hay pagos en línea ni servidor: el pedido viaja por WhatsApp.

---

## 1. CONFIG

Un objeto al inicio del `<script>`, comentado y fácil de editar:

- `NOMBRE`: "KBOOM el alto" → logo con "KBOOM" gigante y "el alto" pequeño debajo
- `WHATSAPP`: "19032201336" (formato internacional, solo dígitos)
- `MINIMO_ENVIO_GRATIS`: 250
- `COSTO_ENVIO`: 50 → solo a domicilio y solo si el subtotal es menor al mínimo; al recoger nunca se cobra
- `PAGO`: solo efectivo (al recibir o al recoger)
- `DIRECCION_RECOGER`: "" → si está vacía, muestra "Te mandamos la ubicación por WhatsApp"
- `URL_SITIO`: "" → la lleno al publicar; se usa en las etiquetas Open Graph
- `EMOJIS_EN_MENSAJE`: true
- `PRODUCTOS`: la lista de la sección 2

Precios con "$" sin código de moneda: enteros sin decimales ($50), con centavos 2 decimales ($3.99), miles con coma ($1,250).

---

## 2. Productos

Te adjunto 9 fotos en el mismo orden de esta tabla. Miden 3072×4096 px (verticales 3:4).

**EL NOMBRE DEL ARCHIVO ES EL PRECIO:** `50.jpg` (o `50.jpeg`) cuesta $50. Precios repetidos: `50.jpg` y `50b.jpg`. Con centavos: `3.99.jpg`. Acepta `.jpg`, `.jpeg` y `.png`; las rutas deben coincidir exactamente con el archivo, incluidas minúsculas y mayúsculas.

Crea `precioDesdeArchivo(ruta)`: quita la extensión y toma el primer número (acepta punto o coma decimal). Cada producto acepta un campo opcional `precio` que lo sobrescribe.

Las fotos van en la carpeta `img/` junto al `index.html`: usa rutas relativas y **NO** las conviertas a base64.

| # | Nombre | Archivo | Descripción (opcional) | Etiqueta (opcional) |
|---|--------|---------|------------------------|---------------------|
| 1 |Cebollitas| img/3.jpeg | Sueltas           |                     |
| 2 |hulk img/5.jpeg |                  |                     |
| 3 |r-15| img/5b.jpeg |                  |                     |
| 4 | bob esponja | img/6.jpeg |                  |                     |
| 5 |palomitas luces| img/7.jpeg |                  |                     |
| 6 |Volcan| img/7b.jpeg |                  |                     |
| 7 |olla chica| img/10.jpeg |                  |                     |
| 8 |trabucos| img/12.jpeg |                  |                     |
| 9 |Cebollitas| img/40.jpeg |Bolsa|                     |

Si falta una descripción, escríbela tú viendo la foto: una línea divertida de máximo 70 caracteres. Etiquetas válidas: "Nuevo", "Más pedido" y "Agotado" (sello AGOTADO; no se puede agregar).

---

## 3. Dirección de arte: Neón + Cómic

Concepto: noche de Año Nuevo con letreros de neón y, en los momentos de acción, viñetas de cómic (¡POW!, ¡FSSS!, ¡KBOOM!).

**Variables CSS:** `--noche #0B0720` · `--noche-2 #1A0B3D` · `--rosa #FF2E88` · `--dorado #FFC23D` · `--cian #2EE6FF` · `--crema #FFF6E5` · `--tinta #140A26` · `--error #FF4D5E`

**Fuentes (Google Fonts):** Bungee (logo, títulos y botones), Bangers (onomatopeyas y precios) y Rubik (textos).

- **Fondo:** degradado de cielo nocturno, estrellas que titilan y fuegos artificiales lejanos y tenues cada 4–8 s (en un canvas detrás del contenido; estos no suenan).
- **Logo:** "KBOOM" con brillo de neón rosa en capas, parpadeo de letrero cada ~8 s y una estrella de cómic dorada detrás de la K.
- **Tarjetas:** vidrio oscuro (blanco al 6%), borde de 1 px rosa al 35%, radio de 18 px; al tocarlas, el borde brilla y salta una chispa.
- **Precio:** sticker de cómic (estallido SVG dorado con contorno `--tinta`, rotado -8°, texto en Bangers).
- **Onomatopeyas:** estallido SVG con trama de puntos (halftone), contorno grueso y rotación ligera.
- **Botón final:** degradado dorado→rosa; en reposo, una chispa le recorre el borde como mecha encendida.
- **Legibilidad:** textos largos en `--crema` sobre oscuro; el neón solo en títulos y detalles.

---

## 4. Pantallas (mobile-first: diseña primero para 360–430 px)

**a) Intro** (solo la primera visita de la sesión, máx. 1.8 s, se salta con un toque): un cohete sube, explota y sus partículas forman "KBOOM", que se funde con el logo real.

**b) Header fijo translúcido:** logo · botón de sonido 🔊/🔇 (recuerda la elección) · carrito con contador que rebota.

**c) Hero:** "¡Prende tu fiesta de fin de año!" + "Envío GRATIS desde $250 · Pago en efectivo" + una tira de 3 pasos: Elige · Agrega · ¡KBOOM! Pide por WhatsApp.
- Del 1 al 31 de diciembre: cuenta regresiva en vivo al Año Nuevo (días, horas, minutos y segundos en dígitos neón; el año se calcula solo).
- Del 1 al 6 de enero: "¡Feliz [año]!".
- El resto del año: sin cuenta regresiva.

**d) Rejilla:** 2 columnas en celular y 3 desde 700 px (3×3 perfecto), ancho máximo 1100 px. Cada tarjeta: foto 3:4, nombre, sticker de precio y botón "Agregar", que tras el primer toque se vuelve contador `[ − 2 + ]`.

**e) Ficha de producto** (bottom sheet al tocar la foto): foto grande, nombre, precio, descripción, contador y "Agregar al carrito". Al tocar la foto, visor a pantalla completa con zoom por pellizco y doble toque (Pointer Events).

**f) Barra inferior fija** cuando hay productos: "🛒 3 artículos · $235   Ver carrito ›" (respeta `env(safe-area-inset-bottom)`).

**g) Carrito** en un bottom sheet de 2 pasos con indicador arriba (1 Carrito · 2 Tus datos). Se cierra deslizando hacia abajo desde la manija o cuando el contenido está hasta arriba.

### Paso 1 — Carrito
- Miniatura, nombre, precio, contador, subtotal por línea y botón quitar.
- Vacío: "Tu carrito está más vacío que una fiesta sin música 🎈".
- Abajo, la **MECHA de envío gratis**: una barra de progreso con forma de mecha que se va quemando hacia un cohete, con el texto "Te faltan $X para envío GRATIS 🚀". Al llegar a $250, el cohete despega y explota: "¡Envío GRATIS desbloqueado!" (con acorde).
- Botón "Continuar".

### Paso 2 — Tus datos (con botón "‹ Carrito" para regresar)
- **Nombre\***
- **Entrega\*:** [🛵 A domicilio] [🏪 Paso a recoger]
- **¿Cuándo?\*:** [⚡ Lo antes posible] [📅 Elegir fecha]. Con fecha: atajos "Hoy", "Mañana", "24 dic" y "31 dic" (estos dos solo en diciembre y si no han pasado) + input date con mínimo = hoy en hora **LOCAL** (no uses `toISOString` directo: falla por la zona horaria).
- **Horario** (solo con fecha): [Mañana] [Tarde] [Noche] [Cualquier hora]; por defecto, Cualquier hora.
- **Solo a domicilio:** Dirección\* (calle, número, colonia) · Referencias (color de casa, entre qué calles) · botón "📍 Usar mi ubicación" (Geolocation con alta precisión y timeout de 10 s) que muestra "Ubicación agregada ✓ (±25 m)" y suma un link de Google Maps al mensaje; si niega el permiso o falla, aviso amable y sigue sin ella.
- **Pago:** aviso fijo "💵 Pago solo en efectivo" + campo opcional "¿Con cuánto pagas? (para llevarte cambio)".
- **Notas** (opcional).
- Si es a domicilio y no llega al mínimo: mini mecha "Te faltan $X para envío GRATIS" con enlace "+ Agregar más".
- **Resumen:** Subtotal · Envío ($50 / GRATIS / $0 al recoger) · TOTAL en grande.
- **Botón final:** "¡KBOOM! Pedir por WhatsApp".

Guarda en localStorage el nombre, el tipo de entrega, la dirección y las referencias para la próxima visita.

---

## 5. Reglas

- `envio = (entrega === "domicilio" && subtotal < MINIMO_ENVIO_GRATIS) ? COSTO_ENVIO : 0; total = subtotal + envio.`
- Cantidad por producto: de 1 a 99. Carrito guardado en localStorage (todo acceso dentro de try/catch).
- Al tocar el botón final valida: carrito con productos; nombre de 2 letras o más; dirección de 6 caracteres o más si es a domicilio; fecha válida si eligió fecha.
- Si algo falla, **NO explota**: hace "cohete chafa". Tiembla, suelta humito, sale el sticker "¡FSSS!", suena un chisporroteo apagado, hace scroll al primer campo con error y lo marca con borde rojo neón, temblor y un mensaje claro.

---

## 6. El momento estrella: el botón explota

| Tiempo | Qué pasa |
|---|---|
| 0 ms | Toque válido. Crea o reanuda el AudioContext aquí. El botón se ilumina y una chispa le da la vuelta al borde como mecha (600 ms) con chisporroteo. |
| 600 ms | Tiembla 120 ms y **SE PARTE**: clónalo en 14–18 fragmentos con clip-path de triángulos irregulares (que se vea su texto partido) y lánzalos girando con gravedad (Web Animations API, 900 ms). Los clones deben verse idénticos al botón (usa estilos que no dependan del contenedor). Al mismo tiempo: onda expansiva, más de 150 chispas, UN solo destello blanco (opacidad 0.85→0 en 250 ms), sacudida de la página de 400 ms, sonido BOOM y vibración [30, 40, 90]. |
| 700 ms | Entra el letrero de cómic gigante "¡KBOOM!" (escala 0→1.15→1 con rebote, rotado -6°, estallido con trama de puntos y líneas de velocidad). |
| 700–2600 ms | Gran final: 7–10 cohetes desde abajo con explosiones variadas; una de ellas dibuja con partículas la palabra "¡GRACIAS!". |
| 1600 ms | Aparece "¡Pedido encendido! Abriendo WhatsApp…" con una barra de chispas. |
| 2300 ms | `window.location.href = urlWhatsApp`. **NO** uses `window.open`: el navegador lo bloquea como pop-up porque ya no viene directo del toque. |

- **Después:** la pantalla final se queda con un botón grande "Abrir WhatsApp" (un `<a href>` real con la misma URL, por si no se abrió solo), "Copiar pedido" (Clipboard API) y "Volver a la tienda".
- **Al regresar a la página** (visibilitychange y pageshow, incluido el caché de Safari) y solo si hubo un pedido en los últimos 30 min: "¿Ya enviaste tu pedido por WhatsApp?" → [Sí, vaciar carrito] [Todavía no]. Nunca vacíes el carrito sin preguntar.
- **Con prefers-reduced-motion:** sin sacudida ni destello, solo un fundido y pocas chispas.

---

## 7. Más animaciones

- **Agregar al carrito:** una copia de la foto se encoge y vuela en arco (curva Bézier) hasta el carrito dejando una estela de chispas; al llegar, el carrito rebota con una mini explosión, aparece el sticker "¡POW!" por 600 ms, el contador hace pop, suena "pop" y vibra 12 ms.
- Al presionar cualquier botón: escala 0.96 y chispas en el punto del toque.
- Bottom sheets con entrada de resorte y fondo oscurecido con desenfoque.
- Fotos con esqueleto brillante mientras cargan y fundido al aparecer.

---

## 8. Motor de fuegos artificiales (Canvas 2D, cero archivos)

- Dos canvas fijos a pantalla completa: `#cielo` (detrás: estrellas y fuegos tenues) y `#fx` (encima, con `pointer-events: none`, para los efectos de la interfaz).
- Partículas recicladas (pool) con tope de unas 600 en celular. Física con gravedad, resistencia del aire, parpadeo y desvanecido, usando el dt real de requestAnimationFrame (máx. 50 ms).
- Tipos de explosión: peonía, anillo, crisantemo con estela, sauce dorado (cae lento con brillitos), crossette (cada chispa se divide en 4) y **TEXTO** (muestrea los píxeles de una palabra en un canvas oculto y manda una partícula a cada punto; espera `document.fonts.ready`).
- Brillo con sprites de resplandor pre-renderizados por color en canvas offscreen + `globalCompositeOperation = "lighter"`. Prohibido usar shadowBlur por partícula.
- devicePixelRatio con tope de 2; reajusta al rotar o redimensionar.
- Calidad adaptable: si el cuadro promedio pasa de 22 ms, baja las partículas al 60% y luego al 40%.
- Pausa todo cuando la pestaña está oculta.

---

## 9. Sonido (Web Audio API sintetizado, sin archivos)

- AudioContext creado en el primer toque.
- Sonidos: lanzamiento (silbido que sube), boom (ruido con filtro paso-bajo que cae + golpe grave de ~60 Hz), crackle (chasquidos aleatorios), pop (agregar), fsss (error) y acorde (envío gratis).
- Paneo estéreo según dónde explota. Volumen moderado y botón de silencio que se recuerda.
- Solo suenan las acciones del usuario. Si no hay soporte de audio, todo sigue sin errores.
- Vibración solo si existe `navigator.vibrate` (el iPhone no la tiene: ignóralo sin error).

---

## 10. Mensaje de WhatsApp

- Saludo según la hora local: 5:00–11:59 "¡Buenos días!", 12:00–18:59 "¡Buenas tardes!", el resto "¡Buenas noches!".
- Folio: "KB-" + MMDD + "-" + 3 caracteres aleatorios en mayúsculas (ej. KB-1231-X7Q).
- Fecha con `Intl.DateTimeFormat("es-MX")`, con mayúscula inicial: "Jueves 31 de diciembre".
- Omite las líneas de los campos vacíos. Los \*asteriscos\* son negritas de WhatsApp.

**Plantilla exacta:**

```
{saludo} Quiero encargarle lo siguiente:

🧾 *Pedido {folio}*
• {cantidad} × {producto} — {total de la línea}
(una línea por producto)

Subtotal: {subtotal}
Envío: {$50 (compra menor a $250) | GRATIS | $0 (paso a recoger)}
*TOTAL: {total}*

👤 *Nombre:* {nombre}
🛵 *Entrega:* A domicilio   (o bien: 🏪 *Entrega:* Paso a recoger)
📅 *Cuándo:* {Lo antes posible | fecha · horario}
📍 *Dirección:* {dirección}
🏠 *Referencias:* {referencias}
📌 *Ubicación:* https://www.google.com/maps/search/?api=1&query={lat},{lng}
💵 *Pago:* Efectivo{ · paga con $X}
📝 *Notas:* {notas}

¡Gracias! 🎉
```

- URL: `"https://api.whatsapp.com/send?phone=" + CONFIG.WHATSAPP + "&text=" + encodeURIComponent(mensaje)`
- Usa solo esos emojis simples. Si `EMOJIS_EN_MENSAJE` es false, quítalos del mensaje.

---

## 11. Detalles móviles y calidad

- Viewport correcto, `<meta name="theme-color" content="#0B0720">`, alturas con `100dvh` y áreas seguras con `env(safe-area-inset-*)`.
- Inputs con font-size de 16 px (evita el zoom del iPhone), `touch-action: manipulation`, áreas táctiles de 44 px o más y nada que dependa de hover.
- El botón "atrás" de Android cierra el sheet o regresa al paso anterior en vez de salir de la página (History API).
- Con un sheet abierto, el fondo no hace scroll; usa `overscroll-behavior: contain`. En pantallas de 900 px o más, los sheets se vuelven paneles laterales de 420 px.
- Imágenes con atributos width/height, `aspect-ratio: 3/4`, `object-fit: cover`, `loading="lazy"` (las 2 primeras con `fetchpriority="high"`) y `decoding="async"`.
- Accesibilidad: aria-labels, foco atrapado en los sheets, aria-live para el total y alt con el nombre del producto.
- Etiquetas Open Graph (título, descripción e imagen usando `URL_SITIO`) y favicon SVG en línea (un estallido con la K).
- Footer con botón "Compartir tienda" (Web Share API; si no existe, copia el link).
- Cero errores en consola. Sin librerías externas salvo Google Fonts y la del QR (solo en modo póster).

---

## 12. Modo póster con QR

Si la URL lleva `?poster`, en vez de la tienda muestra un póster tamaño carta para imprimir: logo KBOOM, "Escanea · Elige · ¡KBOOM! Pide por WhatsApp", los 3 pasos con íconos y un QR grande que apunte a la tienda (`location.origin + location.pathname`, sin `?poster`).

Genera el QR con qr-code-styling, cargada solo en este modo desde `https://unpkg.com/qr-code-styling@1.5.0/lib/qr-code-styling.js`: QR oscuro sobre blanco, corrección de errores "H", margen blanco amplio y la K al centro. Agrega un botón "Imprimir" y estilos `@media print` que no gasten tinta en fondos oscuros.

---

## 13. Entrega

- Dame el `index.html` **COMPLETO** en un solo archivo. No abrevies ni pongas "aquí va el resto del código".
- Si puedes ejecutar código y crear archivos, entrégame además un `.zip` listo para publicar: `index.html` + `img/` con las 9 fotos reducidas a 1200×1600 px (JPG calidad 82, mismo nombre; si cambias la extensión, actualiza las rutas).

### Checklist antes de entregar (verifica y corrige lo que falle)

- [ ] A 360 y 430 px de ancho todo cabe y nada se desborda.
- [ ] Agregar, sumar, restar y quitar actualizan el contador, la barra inferior, la mecha y el total.
- [ ] $240 a domicilio → envío $50, total $290. $250 → envío GRATIS. Recoger → $0 y no pide dirección.
- [ ] La fecha mínima es hoy en hora local.
- [ ] Con datos faltantes sale el "cohete chafa", no la explosión.
- [ ] La explosión dura ~2.3 s y abre WhatsApp con el mensaje completo; el botón de respaldo funciona.
- [ ] El carrito sobrevive a recargar la página.
- [ ] Con prefers-reduced-motion no hay sacudidas ni destellos.
- [ ] Con `?poster` aparece un QR que se puede escanear.