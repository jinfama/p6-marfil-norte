# web_maddison — GDP History Explorer

> Protocolo comun de agentes: ver `../../AGENTS.md`. Plan de URLs beta: `../../docs/BETA_VISORS.md`.

## Descripción
Visor interactivo de historia económica basado en datos del Maddison Project y Banco Mundial.
Destino: `gdp-history.github.io`

## Estructura
```
index.html              ← Visor principal (single-page app, ~1.1 MB, todo inline)
home.html               ← Hub/landing con cards a herramientas (EconHistory Hub)
css/styles.css          ← Estilos del visor modular
js/                     ← Módulos JS: globe, map, analysis, statistics, components
data/                   ← JSON/JS con datos embebidos (GDP, HDI, población, topología)
build/                  ← NO DESPLEGAR. Scripts de construcción (PowerShell, HTML parciales)
R/                      ← NO DESPLEGAR. Scripts R para generar datos desde fuentes originales
pruebas/                ← NO DESPLEGAR. Prototipos (comparative.html, hdi.html)
generate_pop_data.py    ← NO DESPLEGAR. Script Python
transform_hdi.py        ← NO DESPLEGAR. Script Python
```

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

La portada está tejida sobre **tina de índigo** (fondo oscuro). El visor lee
los mismos tintes **sobre el lino crudo** (fondo claro), porque el mapa, el
coroplético y las series se diseñaron para papel claro. Es la misma tela,
del derecho y del revés.

Tokens de cromo en `:root` de `index.html` (bloque `<style>` inline):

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

**NO TOCAR:** `--c1` (#1e6091) y `--c2` (#e63946) y todas las escalas de
color de mapas y gráficos que viven en el JS (coroplético verde-azul, series
por país, grises `#e0e0e0`/`#d0d0d0`/`#adb5bd` de "sin dato" y "estimado").
Son codificación de datos, no cromo.

Esquinas: `border-radius:0` en toda la interfaz. Única excepción viva: el
punto circular de fiabilidad de `fmtRel()` (50% sobre un dato). Ver el
comentario al final del bloque `<style>`.

`home.html` (hub antiguo) **no** se repintó: sigue con la paleta previa y con
Inter. La portada lo sustituye como entrada.

## Reglas para agentes
- **NO modificar `build/`, `R/`, `pruebas/`, `*.py`** sin instrucción explícita — son herramientas de generación de datos
- **NO añadir frameworks ni npm** — debe seguir siendo estático puro
- **El `index.html` es enorme (1.1 MB)** porque incluye CSS y JS inline. Si se refactoriza, mantener que funcione como archivo autocontenido o migrar a módulos en `js/` y `css/`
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
