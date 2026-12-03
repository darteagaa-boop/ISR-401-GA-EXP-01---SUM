# GA-SUM-02 · EXP-1: Técnicas de elicitación y herramientas automatizadas de apoyo a la IR

**Asignatura:** ISR-401 · Ingeniería de Requerimientos · UTEQ
**Integrantes:** Arteaga Alava Danela Dayana · Paca Pilataza Luis Alberto · Sánchez Centeno Roselyn Andreina
**Fecha de exposición:** 2 de diciembre de 2026
**Herramientas:** Visual Paradigm Community Edition + Figma Make (plan educativo)
**Caso de demostración:** Sistema de Gestión de Restaurante con IA (PFC)

## Compilación

| Elemento | Valor |
|---|---|
| Compilador | `pdflatex` (TeX Live o MiKTeX; también Overleaf con pdfLaTeX) |
| Archivo principal | `main.tex` |
| Bibliografía | `referencias.bib` con BibTeX (estilo `IEEEtran`) |
| Salida | `main.pdf` |

Orden de comandos (desde la carpeta `GA-SUM-02/`):

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Dependencias LaTeX: `beamer`, `inputenc`, `fontenc`, `lmodern`, `graphicx`, `url`, `booktabs`, `array`, `colortbl`, `tikz` (librerías `arrows.meta`, `positioning`, `calc`) y el estilo BibTeX `IEEEtran`. Todas vienen en una instalación estándar de TeX Live o MiKTeX.

## Estructura

| Ruta | Contenido |
|---|---|
| `main.tex` | Preámbulo, portada, introducción, conclusiones, declaración de uso de IA, referencias IEEE y cierre |
| `secciones/01_tecnicas.tex` | Entrevistas, prototipado y cómo se complementan |
| `secciones/02_herramientas.tex` | Visual Paradigm, matriz de trazabilidad, Figma Make y comparación |
| `secciones/03_demostracion.tex` | Contexto y demostración en vivo |
| `secciones/04_recomendacion.tex` | Recomendación fundamentada para el PFC (razones, riesgo y mitigación) |
| `referencias.bib` | Referencias bibliográficas en formato BibTeX para `IEEEtran` |
| `img/` | Capturas de las herramientas (ver tabla de capturas) |
| `demo/` | Entradas y salidas de la demostración, en orden |
| `video/respaldo_demo.mp4` | Grabación de respaldo de la demostración |
| `main.pdf` | Presentación compilada |

## Flujo de la demostración (`demo/`)

1. `01_entrevista_anonimizada.pdf`: entrevista simulada y anonimizada con el administrador del restaurante, con líneas numeradas.
2. `02_requisitos_candidatos.md`: requisitos candidatos con su línea de origen (`RF-01` a `RF-04` de la entrevista; `RF-05` descubierto con el prototipo; `RNF-01` del análisis del equipo).
3. `03_guia_modelo_vp.md` y `03_matriz_trazabilidad.csv`: especificación del diagrama de casos de uso y trazabilidad requisito → caso de uso → pantalla del prototipo (imagen del diagrama en `img/vp_diagrama.png` e imagen de la matriz en `img/vp_matriz.png`).
4. `04_prompt1.txt`, `04_prompt2.txt`, `04_prototipo_enlace.md`, `04_verificacion.md`: instrucciones a Figma Make, enlace del prototipo y verificación real de v1 y v2.

## Capturas

| Archivo | Herramienta / Origen | Versión | Fecha |
|---|---|---|---|
| `img/vp_diagrama.png` | Visual Paradigm | Community Edition | 2/12/2026 |
| `img/vp_matriz.png` | Imagen generada con Claude a partir del modelo y de `03_matriz_trazabilidad.csv` (no es captura de Visual Paradigm) | Claude Sonnet 5.5 | - |
| `img/figma_prototipo_v1.png` | Figma Make | Plan educativo | 2/12/2026 |
| `img/figma_prototipo_v2.png` | Figma Make | Plan educativo | 2/12/2026 |
