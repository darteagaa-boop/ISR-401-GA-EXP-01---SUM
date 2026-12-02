# GA-SUM-02 · EXP-1: Técnicas de elicitación y herramientas automatizadas de apoyo a la IR

**Asignatura:** ISR-401 · Ingeniería de Requerimientos · UTEQ
**Integrantes:** Arteaga Alava Danela Dayana · Paca Pilataza Luis Alberto · Sánchez Centeno Roselyn Andreina
**Fecha de exposición:** 2 de diciembre de 2026
**Herramientas:** Visual Paradigm Community + Figma Make (plan educativo)
**Caso de demostración:** Sistema de Gestión de Restaurante con IA

## Compilación

| Elemento | Valor |
|---|---|
| Compilador | `pdflatex` (TeX Live 2023 o MiKTeX; también Overleaf con pdfLaTeX) |
| Archivo principal | `main.tex` |
| Bibliografía | `referencias.bib` con BibTeX (estilo `apalike`) |
| Salida | `main.pdf` |

Orden de comandos (desde la carpeta `GA-SUM-02/`):

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Dependencias LaTeX: `beamer`, `inputenc`, `fontenc`, `lmodern`, `graphicx`, `url`, `booktabs`, `array`, `colortbl`, `tikz` (librerías `arrows.meta`, `positioning`, `calc`). Todas vienen en una instalación estándar de TeX Live o MiKTeX.

## Estructura

| Ruta | Contenido |
|---|---|
| `main.tex` | Preámbulo, portada, introducción, conclusiones, referencias y cierre |
| `secciones/01_tecnicas.tex` | Entrevistas, prototipado y cómo se complementan |
| `secciones/02_herramientas.tex` | Visual Paradigm, Figma Make y comparación |
| `secciones/03_demostracion.tex` | Contexto y demostración en vivo |
| `secciones/04_recomendacion.tex` | Recomendación para el PFC |
| `referencias.bib` | Referencias |
| `img/` | Capturas (herramienta, versión y fecha en el pie de cada slide) |
| `demo/` | Entradas y salidas de la demostración, en orden (el modelo se describe en `demo/03_guia_modelo_vp.md`) |
| `video/respaldo_demo.mp4` | Grabación de respaldo de la demostración |
| `main.pdf` | Presentación compilada |

## Flujo de la demostración (`demo/`)

1. `01_entrevista_anonimizada.pdf`: entrevista simulada con el administrador del restaurante.
2. `02_requisitos_candidatos.md`: requisitos extraídos de la entrevista y de la validación.
3. `03_modelo.vpp` y `03_matriz_trazabilidad.csv`: modelo de casos de uso en Visual Paradigm y trazabilidad requisito → caso de uso → pantalla.
4. `04_prompt1.txt`, `04_prompt2.txt`, `04_prototipo_enlace.md`, `04_verificacion.md`: instrucciones a Figma Make, enlace del prototipo y verificación de lo generado.

## Capturas

| Archivo | Herramienta | Versión | Fecha |
|---|---|---|---|
| `img/vp_diagrama.png` | Visual Paradigm Community Edition | Community | 2/12/2026 |
| `img/vp_matriz.png` | Visual Paradigm Community | [completar] | [completar] |
| `img/figma_prototipo_v1.png` | Figma Make | plan educativo | [completar] |
| `img/figma_prototipo_v2.png` | Figma Make | plan educativo | [completar] |
