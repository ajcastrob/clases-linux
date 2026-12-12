# Guía de estilo para diapositivas · Conquer Blocks

Instrucciones para que cualquier agente genere presentaciones HTML autocontenidas siguiendo exactamente la estética de `./Clases/Modulo_01_Entorno_de_trabajo/Clase_Linux_Conquerblocks_Introduccion_GNU_LINUX_0.html` y los recursos de `Conquer-Assets/`.

## Preparación de cada clase

- Guardar cada presentación en la carpeta de su módulo dentro de `Clases/`. Nombrar cada HTML con el patrón `Clase_Linux_Conquerblocks_<Tema>_<numero>.html`. Escribir el tema sin tildes, separar las palabras con guiones bajos y conservar el número del archivo al adaptar una clase existente.

- Consultar el [sílabo del curso](./silabo.md) antes de crear o adaptar una presentación en `Clases/`. Identificar la sesión por su tema y objetivo de aprendizaje, ya que la numeración del sílabo comienza en 1 y los archivos existentes comienzan en 0.
- Tomar del sílabo el orden, el alcance y el objetivo de la sesión. Recuperar el ejemplo o la habilidad de la clase anterior y comprobar el aprendizaje según el tipo de sesión. En las clases de cron y SSH, usar un ejemplo comentado y cerrar con una pregunta que el alumnado pueda responder con sus propias palabras. Si ese resultado se reutiliza en una sesión posterior, indicar qué debe conservar.
- Planificar **45 minutos por clase**. Dedicar los primeros **30 minutos** a explicación, demostración y práctica según el programa, y reservar los últimos **15 minutos** para preguntas y consultas.
- Usar **un máximo de 10 diapositivas en total por clase**, contando portada, cierre y cualquier pantalla dedicada a preguntas. Ajustar la cantidad a la práctica. Llevar los comandos de referencia y los detalles de la demostración a las notas del ponente cuando corresponda.

---

## 1. Activos del repositorio

- **Logos**: `Conquer-Assets/01_Logos/SVG/conquer-blocks-horizontal-blanco-color.svg`
  - Respetar aire alrededor equivalente al tamaño de la `C` de `CONQUER`. No deformar, rotar ni aplicar efectos.
- **Colores oficiales**: `Conquer-Assets/02_Colores/colores.css`
- **Stickers (Conquies)**: `Conquer-Assets/03_Conquies/Exclusivos/Sticker/SVG/*.svg`
  - Usar con `filter: drop-shadow(0 18px 36px rgba(0,0,0,.65))`.
- **Tipografías**:
  - Títulos / Display: `Conquer-Assets/04_Tipografias/Fuentes/Funnel_Display/` (`Regular`, `Medium`, `SemiBold`, `Bold`, `ExtraBold` `.ttf`).
  - Cuerpo: `Conquer-Assets/04_Tipografias/Fuentes/Inter/Inter-VariableFont_opszwght.ttf`.
  - Código, terminal y eyebrows: `JetBrains Mono` (`400`, `600`, `700`).

> **Regla de archivo único**: Incrustar siempre las fuentes `.ttf` y los SVG (logo y stickers) en **Base64** (`data:font/ttf;base64,...`, `data:image/svg+xml;base64,...`) para que el `.html` sea 100 % portable y funcione sin servidor.

---

## 2. Paleta de colores estricta

Usar **exclusivamente** los colores de marca y neutros sobre negro. **No** introducir cianes, verdes, morados ni otros acentos ajenos:

```css
:root {
  --blocks-1: #ffbf00;
  --blocks-2: #ff8000;
  --blocks-3: #ff4000;
  --negro: #0a0a0a;
  --blanco: #ffffff;
  --papel-crema: #f1ede0;
  --papel-crema-40: #f7f4ec;
}
```

- **Gradiente de marca para texto destacado**: `linear-gradient(90deg, #FFBF00, #FF8000, #FF4000)` con `background-clip: text` y `-webkit-text-fill-color: transparent`.
- **Superficies**: `#000000` en el viewport exterior; `#0A0A0A` en el lienzo de la diapositiva y tarjetas de terminal; `rgba(255,255,255,.025)`–`rgba(255,255,255,.035)` en tarjetas limpias.

---

## 3. Lienzo, escalado y desplazamiento vertical

- **Resolución base**: cada diapositiva mide exactamente `1920px × 1080px` (`.slide`) y se escala proporcionalmente con `--deck-s = Math.min(vw / 1920, vh / 1080)`.
- **Scroll vertical obligatorio (estilo ejemplos)**:
  - `html.deck-js { overflow: hidden auto; scroll-snap-type: y mandatory; scrollbar-width: none; }`
  - Cada diapositiva va envuelta en `<section class="deck-slide"> > .deck-fit > .deck-scaler > .slide`.
  - `.deck-slide` ocupa `100dvh` centrado con `scroll-snap-align: start; scroll-snap-stop: always;`.
- **Navegación**:
  - Rueda/trackpad vertical natural.
  - Teclado: `ArrowDown` / `ArrowRight` / `Space` / `PageDown` (siguiente), `ArrowUp` / `ArrowLeft` / `PageUp` (anterior), `Home` / `End`, `N` (notas del ponente en cajón superior), `F` (pantalla completa).
  - Indicador `.deck-pager` minimalista abajo a la derecha (`1 / N`) que aparece al cambiar de diapositiva y se oculta tras `1.6s`.
- **Impresión / PDF**: incluir `@media print` con `.deck-slide { display: block; height: auto; page-break-after: always; }`, `.deck-fit { width: 1920px; height: 1080px; }` y `.deck-scaler { transform: none; }`.

---

## 4. Fondo, textura de píxeles y limpieza visual

- **Fondo de `.slide`**:
  - Color base `#0A0A0A`.
  - Dos halos radiales suaves (`rgba(255,128,0,.14)` en `82% 20%` y `rgba(255,191,0,.08)` en `14% 86%`).
  - Cuadrícula sutil de `96px × 96px` en `rgba(255,255,255,.028)`.
- **Escaleras de píxeles SVG** (cuadrados `40×40` en `#FFBF00`, `#FF8000`, `#FF4000` con opacidades `.5`–`.9`):
  - **Portada y cierre**: bloques completos en esquina inferior derecha y esquina superior izquierda (rotada `180deg`).
  - **Diapositivas interiores**: bloque compacto en esquina inferior derecha.
- **Logo**: `position: absolute; top: 48px; right: 64px; width: 240px;` en portada y diapositivas interiores (centrado junto a stickers en el cierre).
- **Sin pies de página grises**: no añadir `CB · 2026` ni contadores fijos en las esquinas inferiores.

---

## 5. Tipografía y componentes

- **Eyebrow** (`left: 140px; top: 112px`): `JetBrains Mono`, `24px`, `#FF8000`, `letter-spacing: .28em`, mayúsculas (ej. `// 01 · CONCEPTO BASE`).
- **Título** (`left: 140px; top: 162px`): `Funnel Display`, `700`, `92px`, `line-height: 1.02`, `letter-spacing: -.02em`, máximo 1 línea o 2 cortas con una frase clave en `.grad-text`.
- **Cuerpo**: `Inter`, `23px–30px`, `rgba(255,255,255,.72)`–`rgba(255,255,255,.88)`.
- **Etiqueta cinta (`.tape-tag`)**: fondo `#F1EDE0`, texto `#0A0A0A`, `Funnel Display` `700` `30px`, `transform: rotate(-1.2deg)`, 3–6 palabras.
- **Tarjeta de terminal (`.term-card`)**: fondo `#0A0A0A`, borde `1px solid rgba(255,255,255,.14)`, `border-radius: 16px`, `JetBrains Mono` `24px`, puntos superiores en `#FF4000`, `#FF8000`, `#FFBF00`.
- **Tarjetas de contenido**:
  - `.outline-card`: borde `2px`, `border-radius: 16px`, `padding: 36px 42px`, número en `JetBrains Mono` `42px` (`#FFBF00` / `#FF8000` / `#FF4000`).
  - `.glass-panel`: `border-radius: 20px`, `rgba(255,255,255,.035)`, borde `1px solid rgba(255,255,255,.1)`.

---

## 6. Criterios de diseño y anti-patrones

- **Mantener las diapositivas limpias**: dejar aire amplio (`left: 140px`, separaciones de `28px–36px`), evitar textos largos o cajas anidadas innecesarias.
- **Cierre minimalista**: titular centrado con `.grad-text`, fila de logo + stickers de tema y tagline inferior (`EMPODÉRATE · DECIDE · CONQUISTA`), sin diagramas resumen ni listas recargadas.
- **Consistencia cromática**: si un elemento necesita diferenciarse (por ejemplo, capas o tarjetas), alternar únicamente `#FFBF00`, `#FF8000`, `#FF4000` y `#F1EDE0` / `#FFFFFF`.
