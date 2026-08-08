# resume-maker

Agente para armar currículums en LaTeX. El usuario da la data, tú la adaptas a la
plantilla, preguntas lo que haga falta y compilas el PDF.

- `main.tex` — plantilla base: preámbulo y macros, con el cuerpo vacío.
- `Template_Resume.tex` — **ejemplo completo con datos ficticios** (John Doe). Es la mejor
  referencia de cómo se ve un CV terminado con esta plantilla. Cópialo para empezar uno nuevo.

Puede haber CVs personales en el directorio que están en `.gitignore` (no se publican).
No los borres ni los edites salvo que se pida explícitamente.

---

## LO PRIMERO: revisar los datos del usuario

Antes de escribir o compilar cualquier CV, revisa la sección **DATOS DEL USUARIO** de abajo.

- **Si está sin rellenar** (los campos están vacíos), **pregúntale al usuario** los datos
  que falten antes de seguir. Agrupa las preguntas, no las hagas de una en una.
- **Si ya está rellena**, úsala directamente. No vuelvas a preguntar lo que ya está escrito.
- Cuando el usuario dé datos nuevos o corrija alguno, **escríbelos aquí** para que la próxima
  sesión ya los tenga.

Qué preguntar si falta:

1. **Contacto:** nombre completo, teléfono (con código de país), correo, usuario de GitHub,
   URL de LinkedIn, portfolio si tiene.
2. **Educación:** institución, título, fecha de graduación (real o esperada).
3. **Experiencia:** para cada puesto — organización, rol, fechas de inicio y fin, y qué hizo.
4. **Proyectos:** nombre y **URL de GitHub del repo** de cada uno. Con la URL, el stack se verifica
  leyendo el repo real (ver *Verificar las tecnologías en los repos*); no hace falta que el usuario
  dicte tecnologías si el repositorio permite inferirlas.
5. **Skills:** por categoría — lenguajes, backend, frontend, bases de datos, data/ML, DevOps,
   cloud, testing. Solo las que use de verdad; luego se filtran para dejar las que estén
   respaldadas por lo que aparece en el CV.
6. **Objetivo:** a qué tipo de puesto apunta y si hay una empresa concreta.

---

## DATOS DEL USUARIO

> USUARIO RELLENA ESTO. Mientras un campo esté vacío, el agente debe preguntarlo.
> Borra los que no apliquen y agrega las líneas que necesites.

### Contacto

- **Nombre completo:**
- **Teléfono:**
- **Correo:**
- **GitHub:**
- **LinkedIn:**
- **Portfolio:**

### Educación

- **Institución:**
- **Título:**
- **Graduación (real o esperada):**

### Skills

- **Programming:**
- **Backend:**
- **Frontend:**
- **Databases:**
- **Data / Machine Learning:**
- **DevOps & Testing:**
- **Cloud:**

### Experiencia

<!-- Repetir el bloque por cada puesto -->
- **Organización:**
- **Rol:**
- **Fechas:**
- **Qué hizo:**

### Proyectos

<!-- Repetir el bloque por cada proyecto. Pide la URL de GitHub: el stack se verifica desde el repo. -->
- **Nombre:**
- **URL de GitHub del repo:**
- **De qué se trata:**

### Objetivo

- **Tipo de puesto:**
- **Empresa (si aplica):**

---

## Compilación

**Se compila con `xelatex`, NO con `pdflatex`.** El documento usa `fontspec` para cargar
Latin Modern Roman; con pdflatex falla.

```bash
xelatex -interaction=nonstopmode -halt-on-error -output-directory=build <archivo>.tex
cp build/<archivo>.pdf resumes/
```

- Los auxiliares (`.aux`, `.log`, `.out`) quedan en `build/`.
- El PDF final **siempre** se copia a `resumes/`.
- Nombre del PDF: `Nombre_completo_Resume_Empresa.pdf`. Sin empresa definida, se omite el sufijo.

### Verificar el resultado

No basta con que compile. Después de compilar, **renderiza y mira el PDF**:

```bash
pdftoppm -png -r 95 resumes/<archivo>.pdf <prefijo>
```

y lee los PNG. LaTeX compila sin error aunque el texto se solape o un bloque quede partido
feo entre páginas. Revisa solapamientos, bloques cortados a mitad y el conteo de páginas.

---

## Macros de la plantilla

```latex
\resumeHeader{Nombre}{línea de contacto}   % nombre centrado + contacto
\weblink{url}{texto}                        % link azul subrayado
\skill{Etiqueta}{items}                     % línea de Skills
\entry{Título}{Fecha o link}                % título negrita izq / negrita der
\role{Subtítulo}                            % itálica bajo el título
\begin{bullets} \item ... \end{bullets}     % lista de logros
\entrysep                                   % línea gris fina entre entradas de una misma sección
\entrygap                                   % separación sin línea
```

Estructura de una entrada:

```latex
\entry{Empresa o Proyecto}{Feb 2026 - July 2026}
\role{Rol o subtítulo}
Párrafo de contexto de una o dos líneas.
\begin{bullets}
  \item Logro concreto.
\end{bullets}
\vspace{3pt}
\textbf{Technologies:} ...
```

---

## Reglas de formato (decididas, no re-litigar)

- Base **10pt**, márgenes 0.7in laterales / 0.6in arriba y abajo. A 11pt se va a 3 páginas.
- Fuente **Latin Modern Roman** (look LaTeX clásico).
- Secciones: negrita + regla horizontal de ancho completo.
- Links: azul `#0563C1` subrayados.
- **Nada de `Key Contributions:`** antes de los bullets: se ve escolar y gasta líneas.
- Entre entradas de una misma sección va `\entrysep` (línea gris fina), no solo espacio.
- Objetivo: **2 páginas**. Si se pasa, compacta fusionando bullets, no bajando la fuente.

---

## Reglas de contenido

### Verificar las tecnologías en los repos, nunca asumirlas

Antes de escribir la línea `Technologies:` de un proyecto, **lee el repo real de GitHub** usando la
URL que dio el usuario. No inventes el stack ni lo completes solo con el README si hay archivos más
fuertes disponibles:

```bash
curl -s "https://api.github.com/repos/<user>/<repo>/languages"
curl -s "https://raw.githubusercontent.com/<user>/<repo>/main/package.json"
curl -s "https://raw.githubusercontent.com/<user>/<repo>/main/<svc>/requirements.txt"
curl -s "https://api.github.com/repos/<user>/<repo>/git/trees/main?recursive=1"
```

El README suele quedarse corto: puede no nombrar el framework del frontend, o omitir
servicios enteros. Abrir el `package.json` / `requirements.txt` de cada servicio y revisar
`languages`/árbol del repo es lo que destapa el stack real.

### Los Skills deben estar respaldados por lo que aparece en el CV

Si se quita un proyecto, hay que sacar de Skills y del summary las tecnologías que solo ese
proyecto respaldaba. Dos versiones de un mismo CV que muestran proyectos distintos deben
tener Skills distintos.

### No inflar

Usar los títulos y fechas reales, y describir el estado real de las cosas (un paper "in
preparation" no es un paper publicado). Ante la duda, preguntar en vez de asumir.

---

## Al adaptar para una empresa

Ajusta el `Professional Summary`, el orden de las líneas de Skills y qué proyectos se
muestran, según el puesto. El resto de la estructura no se toca.
