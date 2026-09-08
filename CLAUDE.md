# web_maddison — GDP History Explorer

> Protocolo comun de agentes: ver `../../AGENTS.md`. Plan de URLs beta: `../../docs/BETA_VISORS.md`.

## Descripción
Visor interactivo de historia económica basado en datos del Maddison Project y Banco Mundial.
Destino: `gdp-history.github.io`

## Estructura
```
index.html              ← PORTADA V7 (8-IX-2026 noche, ~45 KB): tejido de 8 regiones +
                          mapa mundial por país, enlazados en tiempo (barra de
                          tiempo) y espacio. Sin textos literarios ni panel de
                          leyenda (V7): clave del mapa en una línea, spread bajo
                          el año. Es la entrada. Contrato:
                          06_dev/docs/visores_2026-09/PORTADAS_V7_BRIEF.md
                          (manda sobre PORTADAS_V6_BRIEF.md)
visor.html              ← LA APLICACIÓN (~1,1 MB): CSS, JS y datos, todo inline.
                          No pide nada de css/, js/ ni data/ (comprobado con
                          Playwright el 5-IX-2026; el .gitignore los excluye).
portada/maddison.js     ← datos de la portada (8 regiones), enlazado con ?v=
portada/maddison-countries.js ← PIB pc por país, rejilla de 5 años + 2019 (V6)
portada/world-110m.js   ← TopoJSON 110m, solo `countries` (V6)
build/portada_kit_v6.py ← genera los dos kits V6 desde data/ (no editar los kits a mano)
home.html               ← YA NO EXISTE (hub antiguo; backups en
                          C:/Work/scratch/checkpoint/visores_2026-09/web_maddison_backup/)
css/ js/ data/          ← restos del visor modular. NO los lee nadie. No desplegar.
build/                  ← NO DESPLEGAR. Scripts de construcción (PowerShell, HTML parciales)
R/                      ← NO DESPLEGAR. Scripts R para generar datos desde fuentes originales
pruebas/                ← NO DESPLEGAR. Prototipos (comparative.html, hdi.html)
generate_pop_data.py    ← NO DESPLEGAR. Script Python
transform_hdi.py        ← NO DESPLEGAR. Script Python
```

> **Ojo con el fichero que abres.** Casi todo lo que un agente quiere tocar
> (mapa, globo, gráficos, escalas, leyendas) está en `visor.html`, no en
> `index.html`. Los enlaces de la portada al visor llevan un sello de caché
> `?cb=AAAAMMDDx`: **no uses `?v=`** para eso, porque en el visor `v=` ya
> nombra la vista (`v=map`, `v=trend`, `v=convergence`).

## Stack
- HTML/CSS/JS vanilla + D3.js v7 + TopoJSON + Globe.gl (CDN)
- Fuentes: Fraunces + Geist + Geist Mono (una sola hoja de Google Fonts, ver Paleta)
- Sin npm. Sin build tools frontend.
- Datos pre-generados con R y Python (no se ejecutan en producción)

## Paleta y tipografía (cromo)
> Actualizado 2026-09-06. **Portada de referencia:**
> `07_temp/portadas_visores_2026-09/maddison/V1_the-weave-unravels.html`
> ("The weave unravels"). Cualquier cambio estético del visor debe seguir
> esa portada; no inventar una paleta nueva.

> **Regla V7 (2026-09-08, noche): la paleta del interior es la de la portada.**
> Petición de Juan: «la estética de dentro deberían ajustarla a esto». Desde
> esta fecha el **cromo** del visor (cabecera, pestañas, barras de opciones,
> líneas de tiempo, pie, tarjeta de país, pantalla de carga) va en la **tina**
> de `index.html` (`--vat #101724`, `--vat2`, `--vat3`) con texto **lino**
> (`--linen`, `--linen2`), gris `--muted`, filetes `--hair/--hair2` y acento
> **azafrán** (`--saffron #EBB44F`; hover madder `#E2664A`). Las **láminas**
> (mapa, globo, gráficas, tabla, About) siguen en papel lino, porque las rampas
> del mapa, la trama de «sin dato» y los grises de las gráficas se midieron
> sobre ese papel (ver sección siguiente): papel sobre tina, como la lámina de
> la portada.
>
> **Mecanismo** (bloque `<style>` de `visor.html`): los tokens de trabajo
> `--bg --bgl --cb --cd --cg --cl --warm` valen **papel en `:root`** (valores
> literales: `figureToImage`/exportación PNG y globe.gl los leen de ahí con
> `getPropertyValue`), y la regla `CHROME` los **voltea** a la tina dentro de
> `.app-header .app-footer .loading-screen .timeline-bar .map-subtab-bar
> .analysis-top-bar .chart-options-bar .map-ranking-controls
> #map-view-ranking>div:first-child .map-selected-bar .country-profile`, de modo
> que cada `var(--cg)` inline dentro de una barra oscura se recolorea solo.
> `.profile-chart-section` los devuelve a papel dentro de la tarjeta. `--onwarm`
> es el color del texto sobre un bloque `--warm` (blanco sobre madder tinta en
> papel, tina sobre azafrán en cromo): úsalo siempre en lugar de `#fff`. Si
> añades una barra nueva, añádela a la lista CHROME; si añades un lienzo dentro
> de un contenedor oscuro, copia la regla de `.profile-chart-section`.

Tokens de papel (los que leen las láminas) en `:root` de `visor.html`. La
portada `index.html` tiene los de la tina, y `visor.html` los copia con los
mismos nombres (`--vat`, `--linen`, `--saffron`…):

| token | valor | tinte de la portada |
|---|---|---|
| `--bg` | `#f7f1e3` | lino sin teñir (aclarado) |
| `--bgl` | `#ede4d2` | `--linen` exacto |
| `--cb` | `#d3c8b1` | `--bone` / `--linen2` |
| `--cd` | `#101724` | `--vat` exacto (tinta) |
| `--cg` | `#2c3950` | `--vat3` aclarado |
| `--cl` | `#57616f` | `--muted` oscurecido hasta 4.5:1 |
| `--warm` | `#a8442a` | `--madder` oscurecido hasta 4.5:1 |
| `--saffron` | `#ebb44f` | `--saffron` exacto, SOLO sobre fondo oscuro |
| `--linen` / `--linen2` | `#ede4d2` / `#cfc3ab` | texto sobre la tina (tooltips) |

- `--fd` Fraunces (títulos: logo, h1/h2, nombre de país, título de gráfico)
- `--ff` Geist (interfaz)
- `--fm` Geist Mono (etiquetas versalitas, años, cifras, pestañas, pie)

**NO TOCAR (cromo):** `--c1` (#1e6091), `--c2` (#e63946) y `PALETTE`: son la
codificación de las **series por país** de los gráficos, no cromo, y siguen
como estaban. Los grises de rejilla `#e0e0e0`/`#adb5bd` de los gráficos y el
`#d0d0d0` del tramo "estimado" de las líneas, tampoco se tocaron.

**Las escalas del MAPA sí se tocaron**, el 6-IX-2026: ver la sección siguiente.

Esquinas: `border-radius:0` en toda la interfaz. Única excepción viva: el
punto circular de fiabilidad de `fmtRel()` (50% sobre un dato). Ver el
comentario al final del bloque `<style>`.

`home.html` (hub antiguo) **no** se repintó: sigue con la paleta previa y con
Inter. La portada lo sustituye como entrada.

## Escalas de color del mapa — revisadas el 6 de septiembre de 2026

> **La regla vieja ya no vale.** Hasta esta fecha este fichero decía «NO TOCAR
> … todas las escalas de color de mapas y gráficos». El autor levantó esa regla
> el 6-IX-2026 **para las escalas del mapa** (mapa plano, globo y sus leyendas),
> con el encargo de «ajustar las paletas de los mapas a las portadas y colores
> más agradables en general». Se revisaron y se cambiaron. Aquí están la
> decisión, el criterio y la medida: **si vuelves a tocarlas, remide con el
> mismo método y demuestra que no empeoras ninguna de estas cifras.**

### Criterio
Dos cosas a la vez y en este orden: **(1) que el mapa discrimine** —dos valores
distintos, dos colores distintos— y **(2) que la familia entera respire con la
portada**. Cuando chocaron, ganó (1) (ver «Lo que costó», abajo).

Las dos rampas están teñidas con los tintes de la portada
`07_temp/portadas_visores_2026-09/maddison/V1_the-weave-unravels.html`: lino sin
teñir, azafrán, el verde de East Asia, el pizarra de Eastern Europe y la tina de
índigo. No son los colores de la portada copiados: **conviven** con el lino del
papel y **no repiten `--warm` (#a8442a)**, que es el acento del cromo. El color
de dato más cercano a `--warm` está hoy a ΔE 26,5; antes estaba a 13,9 (el rojo
medio de `RdBu`), que es lo bastante cerca como para que un país pareciera un
botón.

### Qué se cambió (todo en `visor.html`, sección `MAP COLOUR SCALES`)

| | antes | ahora |
|---|---|---|
| secuencial (GDP pc, mapa **y** globo) | `d3.interpolateGnBu` | `RAMP_VAT`, 9 paradas interpoladas en CIELAB |
| divergente (ratio vs benchmark) | `d3.interpolateRdBu` | `RAMP_RATIO`, 11 paradas: azafrán ↔ lino sin teñir ↔ tina |
| dominio per cápita | `[300, 60000]` en el mapa, `[300, 80000]` en el globo | `PC_DOMAIN = [200, 80000]`, uno solo |
| dominio de los ratios | `1/5 … 5×` fijo, el mismo para los tres modos | `ratioDomain()`: leído del registro completo del benchmark elegido |
| sin dato | `#e0e0e0` en el mapa, `#e8e8e8` en el globo | `NO_DATA = #c9c4bc`, uno solo |
| estimación oculta por el filtro «Original» | `#e0e0e0`, **el mismo gris que «sin dato»** | trama a 45° (`url(#hatch-est)`); en el globo, `#b3aea6` plano |
| leyenda | escalones rotulados sobre un relleno continuo; y en modo per cápita **cada escalón llevaba la etiqueta del umbral anterior** | barra continua con muescas, generada por `mapScale()` |
| costuras entre países | `#ffffff` | `#f7f1e3`, el papel |

`mapScale(mode)` es **una sola descripción de cada escala** que leen a la vez el
pintor y la leyenda. Está así a propósito: antes el globo pintaba con dominio
`[300, 80000]` mientras su leyenda imprimía los colores del mapa
(`[300, 60000]`), y las muestras estaban hasta ΔE 8,8 de los polígonos que
decían explicar. **No vuelvas a calcular un color de leyenda a mano.**

### Por qué las paradas están en CIELAB y no son un esquema de d3
Se colocaron a **igual longitud de arco en CIELAB**: cada décima de rampa lleva
hoy el 9–11 % de su distancia de color total. `GnBu` gastaba un 6 % por décima
en su mitad clara y un 12–14 % en la oscura; como casi todos los países de
1750–1900 caen en esa mitad clara, aquellos mapas salían casi monocromos. **Si
sustituyes las paradas, comprueba primero ese perfil.**

### La medida
Tonos perceptualmente distintos = recorrer los países de un año ordenados por
valor y contar una parada nueva cada vez que ΔE76 ≥ 5 respecto de la última
contada. «Aplastados» = % de países que reciben exactamente un color de extremo.
Dicromatismo: Machado et al. (2009), severidad 1,0, aplicado en RGB lineal.

| indicador · año | antes (normal / deuter / protan) | ahora |
|---|---|---|
| GDP pc 1750 | 8 / 6 / 6 tonos, 17,1 % aplastados | **12 / 10 / 10**, 6,0 % |
| GDP pc 1900 | 12 / 11 / 10, 1,5 % | **15 / 14 / 13**, 0 % |
| GDP pc 1950 | 16 / 15 / 14, 0 % | **18 / 17 / 15**, 0 % |
| GDP pc 2024 | 20 / 18 / 18, 5,0 % | **21 / 20 / 18**, 2,2 % |
| ratio vs mundo 2024 | 32 / 30 / 29, 17,9 % | 31 / 29 / 29, **7,3 %** |
| ratio vs UK 1900, 1750 | 7 / 6 / 6, **91,5 % aplastados** | **14 / 14 / 14**, 1,5 % |
| ratio vs Qatar 2024 | 13 / 12 / 12, **77,7 %** | **17 / 16 / 16**, 8,9 % |

Categorías que no son valores, ΔE76 contra el papel `--bg` #f7f1e3: sin dato
9,6 → **16,2**; color de dato más claro 6,0 → **17,3**; la clase «1×» del
divergente 6,8 → **15,2** (1,02:1 → 1,42:1 de contraste: antes un país en la
paridad era literalmente un agujero en el mapa). «Sin dato» y «estimación
oculta» pasan de ΔE 0 —eran el mismo gris— a ΔE 8,1 más una diferencia de
textura. **No hay categoría «cero»**: el visor trata `pc <= 0` como «sin dato».

Texto sobre el mapa, medido sobre píxeles reales con
`06_dev/docs/visores_2026-09/tools/contraste_pixel.py`: título, cifras y claves
de la leyenda **10,38:1** en escritorio y en móvil. La marca de agua del año
(`.map-year-display`, `rgba(16,23,36,.14)` a 46 px) da **1,33:1**: se dejó como
estaba, es decorativa y el año se lee en otros tres sitios, pero **si alguien
quiere arreglarla hacen falta ~0,47 de alfa para llegar a 3:1**, y eso cambia el
aire de la pantalla. La línea «Parity» del gráfico de convergencia sí se
arregló: iba en `#999` (2,53:1) y ahora en `var(--cl)` (5,57:1).

### Lo que costó
No todo mejoró. En «ratio vs media mundial» de 1750 a 1950 la cuenta de tonos
**baja** (1950: 33 → 27) porque la rampa vieja ganaba longitud usando el blanco
del papel en el centro y el casi negro en los extremos. Ese centro blanco era
justamente el defecto: la clase «igual que el mundo» no se veía. Se cambió
longitud de rampa por un neutro visible y por bajar los aplastados de 7,0 % a
1,5 %. Es la única regresión y está aceptada a sabiendas.

### Lo que se decidió NO cambiar, y por qué
- **El dominio per cápita sigue fijo para todos los años.** Un dominio por año
  daría más tonos en 1750, pero el visor compara dos años lado a lado y tiene
  línea de tiempo: con la escala moviéndose, esas dos cosas mienten. Igual con
  los ratios: `ratioDomain()` se calcula **una vez** sobre los 275 años del
  benchmark elegido, nunca año a año, y se cachea.
- **El coroplético nunca pinta un total absoluto**, sólo per cápita o razones de
  per cápita, así que no arrastra el defecto de «los países grandes salen
  oscuros por grandes». `C[iso].t` (PIB total) existe en los datos pero no llega
  a `_getMapColorForYear`. **No lo conectes al mapa**: el total dibujaría el
  tamaño del país, no su riqueza. Si alguna vez hace falta un mapa de totales,
  que sea de símbolos proporcionales, no un coroplético.
- La textura del globo (`earth-water.png` de unpkg) sigue siendo blanca y fría
  contra el lino. Es un recurso externo; cambiarla es otra tarea.

## Reglas para agentes
- **NO modificar `build/`, `R/`, `pruebas/`, `*.py`** sin instrucción explícita — son herramientas de generación de datos
- **NO añadir frameworks ni npm** — debe seguir siendo estático puro
- **El `visor.html` es enorme (1,1 MB)** porque lleva CSS, JS y datos inline. Si se refactoriza, mantener que siga siendo autocontenido: `css/`, `js/` y `data/` están en el `.gitignore` y no viajan al repo público
- **Datos**: los archivos en `data/` se generan desde `R/` y `build/`. No editar datos manualmente.
- **Idioma**: el visor está en inglés. No requiere bilingüe.

## Estado actual
- [x] Visor GDP funcional con globo 3D, mapa, análisis, estadísticas
- [x] Hub/landing en `home.html`
- [x] Datos de GDP, HDI y población integrados

## Pendiente
- [ ] Crear `.gitignore` (excluir `build/`, `R/`, `pruebas/`, `*.py`, `_ul/`)
- [ ] Decidir si `home.html` es la landing principal o si `index.html` (el visor directo) es la entrada
- [ ] Conectar desde la web personal (`docencia.html`) con la URL definitiva de GitHub Pages
- [ ] Revisar que el visor funcione correctamente servido desde GitHub Pages (rutas relativas de datos)
- [ ] Valorar si reducir el tamaño de `index.html` extrayendo CSS/JS a archivos separados
