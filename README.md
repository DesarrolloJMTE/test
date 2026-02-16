# Plantilla de presentación Beamer — Formato Energylab

Plantilla LaTeX/Beamer en relación 16:9 con identidad visual Energylab (fondo, logo, colores). Lista para compilar y personalizar.

---

## Contenido del paquete

| Archivo / carpeta | Descripción |
|-------------------|-------------|
| `presentacion_energylab.tex` | Código fuente de la presentación (Beamer). |
| `assets/` | Imágenes del formato: fondo y logo. |
| `README.md` | Este archivo. |
| `.gitignore` | Ignora archivos auxiliares de LaTeX (útil para GitHub). |

---

## Qué es LaTeX y por qué usarlo

**LaTeX** es un sistema de composición de documentos (texto + fórmulas + gráficos). Para presentaciones se usa la clase **Beamer**, que genera PDFs de alta calidad, con buena tipografía y control total del diseño.

- **Ventajas:** reproducible, versionable con Git, sin depender de PowerPoint, mismo resultado en cualquier sistema.
- **Requisito:** tener instalado un compilador LaTeX (TeX Live, MiKTeX o MacTeX).

---

## Requisitos para compilar

- **TeX Live** (Linux), **MacTeX** (macOS) o **MiKTeX** (Windows).
- Paquetes estándar: `beamer`, `graphicx`, `hyperref`, `colortbl`, `booktabs` (vienen con la distribución).

---

## Cómo compilar la plantilla

### En tu computador (terminal)

Desde la carpeta donde está el `.tex`:

```bash
pdflatex presentacion_energylab.tex
```

Si hay referencias cruzadas o enlaces, conviene ejecutar dos veces:

```bash
pdflatex presentacion_energylab.tex
pdflatex presentacion_energylab.tex
```

Se generará `presentacion_energylab.pdf` en la misma carpeta.

### Con latexmk (recomendado)

```bash
latexmk -pdf presentacion_energylab.tex
```

### En Overleaf

1. Entra en [overleaf.com](https://www.overleaf.com).
2. **Nuevo proyecto** → **Subir proyecto** → **Seleccionar archivo .zip**.
3. Sube este mismo paquete (zip con el `.tex` y la carpeta `assets/`).
4. Overleaf usará **pdfLaTeX** por defecto; pulsa **Recompilar** para generar el PDF.

---

## Uso de la plantilla

1. **Título y metadatos**  
   Edita al inicio del `.tex`:
   - `\title{...}`, `\subtitle{...}`, `\author{...}`, `\institute{...}` (por ejemplo fecha o evento).

2. **Diapositivas**  
   - Cada diapositiva va en un bloque `\begin{frame} ... \end{frame}`.
   - Título de la diapositiva: `\frametitle{Título aquí}`.
   - Puedes usar listas (`itemize`, `enumerate`), tablas, `\includegraphics`, bloques `block`, etc.

3. **Imágenes**  
   - Coloca tus imágenes en `assets/` y cárgalas con  
     `\includegraphics[width=...]{assets/nombre_archivo.jpg}`.

4. **Colores Energylab** (ya definidos en la plantilla)  
   - `\textcolor{energylabtitulo}{...}`  
   - `\textcolor{energylabaccent}{...}`  
   - `\textcolor{energylabgreen}{...}`  
   - Otros: `energylabgris`, `energylablink`, `energylabclaro`.

5. **Fondo y logo**  
   - El fondo y el logo se aplican en toda la presentación desde el preámbulo. Para cambiar el fondo, sustituye `assets/fondo-energylab.jpg` (recomendado 16:9 para que no se deforme).

---

## Subir el proyecto a GitHub

Para que el repositorio esté listo para GitHub:

1. **README.md**  
   Este archivo (incluido en el zip como `README.md`) sirve como descripción del repo y de la plantilla.

2. **.gitignore**  
   Incluido en el zip. Evita subir archivos generados por LaTeX:
   - `*.aux`, `*.log`, `*.nav`, `*.out`, `*.snm`, `*.toc`
   - Opcional: `*.pdf` si no quieres versionar el PDF generado.

3. **Estructura mínima del repo**  
   - `presentacion_energylab.tex`  
   - `assets/` (con fondo y logo)  
   - `README.md`  
   - `.gitignore`  

4. **Opcional**  
   - **LICENSE**: añade un archivo `LICENSE` (MIT, CC-BY, etc.) si quieres definir condiciones de uso.

Pasos típicos en GitHub:

1. Crear un repositorio nuevo (vacío) en GitHub.
2. Clonar en tu máquina: `git clone https://github.com/tu-usuario/nombre-repo.git`
3. Copiar dentro del clone los archivos del zip (`.tex`, `assets/`, `README.md`, `.gitignore`).
4. `git add .` → `git commit -m "Plantilla Beamer Energylab"` → `git push origin main`.

A partir de ahí, cualquiera puede clonar el repo, leer el README y compilar la plantilla con `pdflatex presentacion_energylab.tex`.
