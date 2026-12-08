# Plan del Trabajo de Aplicación Profesional (TAP) — Diseño de Modas · IDC 2026

Aplicación web interactiva y **generador de documentos oficiales** para el **Trabajo de Aplicación Profesional (TAP)** del Programa de Estudios de Diseño de Modas del **Instituto de Educación Superior Público «Diseño y Comunicación» (IDC)**, Lima, Perú.

Sitio publicado: <https://uinvestigacion-idc.github.io/JUI_TAP_DisModas/>

---

## Descripción general

`index.html` es una aplicación **single-file** (HTML + CSS + JavaScript embebidos, sin backend ni dependencias npm) que:

1. **Ordena la información normativa, metodológica y de líneas de investigación** del TAP conforme al *Manual para el desarrollo del Trabajo de Aplicación Profesional (TAP) — Diseño de Modas* (IDC, 2026).
2. **Guía el llenado del Plan del TAP** con un formulario oficial validado, **15 casos de simulación** que llenan el formulario como ejemplo, una **guía de escritura en cada campo** y **ayuda contextual mediante cuadros de diálogo emergentes**.
3. **Escribe el Plan en LaTeX**, que el estudiante puede editar, y **lo convierte a Word** (`.docx`) sobre la plantilla institucional `PLANTILLA_TAP_Diseno_Modas_2027-I.docx`, con su portada, estilos, encabezado, pie e índice.
4. **Entrega la plantilla en blanco**: el mismo archivo Word institucional, sin cambios.

> **Naturaleza del documento generado.** El generador produce un **informe preliminar** —un borrador estructurado del Plan— y **no** la versión definitiva del TAP. Descargar el archivo no equivale a haber concluido el Plan: se requiere (1) la confirmación de la Coordinación Académica, y (2) la ampliación y aprobación del docente asesor.

---

## Novedades de diciembre de 2026 (casos, guías de campo y LaTeX)

| Antes | Ahora |
|---|---|
| Un solo ejemplo («Cargar datos de DEMO») | **15 casos de simulación** (2 de la línea A, 11 de la B y 2 de la C; líneas DM-L1, DM-L2, DM-L4 y DM-L5 como principales), tomados de los Word de la carpeta `Simulacion/`, más la demo breve. Al cargar un caso, la página lista lo que falta para que sea un Plan presentable |
| 14 bloques del formulario | **17 pasos**: se agregan resumen y palabras clave, empresa receptora y periodo, realidad problemática, delimitación, hipótesis, operacionalización de variables, antecedentes, bases teóricas, marco conceptual, metodología (seis campos), vinculación con la empresa, apéndices previstos, dedicatoria y agradecimiento |
| Ayuda solo en cuadros de diálogo | **Guía de escritura en 38 campos**: preguntas que el texto debe responder, frase para empezar, regla de extensión, error frecuente y un *prompt* de revisión para un asistente de IA (pide observaciones, no un texto listo) |
| Word armado por código propio | El Plan se escribe en **LaTeX** y se convierte a Word **sobre la plantilla institucional**; el panel «Editar en LaTeX» permite corregir el texto, descargar o cargar un `.tex` y convertirlo |
| Plantilla en blanco generada por la página | El botón descarga **el archivo institucional tal cual** (`PLANTILLA_TAP_Diseno_Modas_2027-I.docx`) |

Los casos son ejemplos de estudio: las empresas, las cifras y los montos son simulados.

---

## Novedades de la versión anterior (migración PAP → TAP)

| Antes (versión PAP) | Ahora (versión TAP) |
|---|---|
| «Plan del Proyecto de Aplicación Profesional (PAP)» | **«Plan del Trabajo de Aplicación Profesional (TAP)»** en título, encabezado, hero, formulario, pie, PWA y documento Word |
| 6 instrumentos normativos | **8 instrumentos**, incluido el Reglamento de uso de IA en trabajos académicos del IDC (2026), arts. 9 y 18-A |
| 10 secciones del Plan | **8 apartados (1.1 a 1.8)** conforme a la Parte I del manual |
| Solo 5 líneas DM | **5 líneas DM (referente temático) + 4 líneas del TAP (A, B, C, D)** con módulos de desempeño, matriz de módulos formativos y tabla de correspondencia |
| Sin sección de IA | **Parte IV completa**: marco AIAS (5 niveles), límite autoral, uso permitido/no permitido por fase, declaración, citación APA 7 de IA, alucinaciones y bitácora de prompts |
| Verbos «Conocimiento → Síntesis» | **«Recordar, Comprender, Aplicar, Analizar, Crear»** con su uso en Diseño de Modas |
| Plan vs. Informe (comparativa simple) | **Partes II y III**: 12 secciones 8.1–8.12, claves por sección, tipos de investigación, metodologías por línea y mapa de extensiones |
| Sin checklist | **Parte VII**: checklist interactivo de Plan, Informe Final y exposición con jurado, minuto a minuto (20:00) y «qué no va en pantalla» |
| Sin requisitos de sustentación | **Parte VIII**: requisitos académicos, documentales, de recursos y lista de verificación previa |
| Ayuda en texto plano (`form-help-tip`) | **24 temas de ayuda en cuadros de diálogo emergentes** + índice general + botón flotante «Guía del formulario» |
| Sin campos de IA | Campos de **uso de IA, nivel AIAS, aprobador, herramientas, fases, finalidad y bitácora de prompts** |

---

## Características principales

### Contenido normativo y metodológico
- **Orientación preliminar** con las tres etapas del flujo institucional de aprobación y la regla operativa del borrador.
- **Marco normativo** (Ley N.° 30512, D.S. N.° 010-2017-MINEDU, RVM N.° 103-2022-MINEDU, Lineamientos Académicos Generales para los IES, APA 7.ª ed., Memorando Múltiple N.° 05/JUI/IDC/2025-II, Reglamento IA IDC 2026 y Reglamento del Estudiante).
- **Líneas transversales institucionales** (6 ejes) con adscripción obligatoria a una o más.
- **Líneas del TAP A–D** con sus módulos de desempeño y módulo formativo asociado, más la **matriz de relación** y la **correspondencia DM → TAP**.
- **Cinco fichas DM** (L1–L5) con sector, producto, materiales/innovaciones/adaptaciones, técnicas, entregables, validación y línea del TAP sugerida.
- **Del Plan al Informe Final**: estructura de 12 secciones (8.1–8.12), claves de contenido y extensión por sección, tipos de investigación (aplicada, I+D, innovación tecnológica), metodologías sugeridas por línea y mapa de extensiones.
- **IA generativa**: condiciones no negociables (transparencia, autoría humana, verificación), marco AIAS, límite autoral en Diseño de Modas, usos permitidos y no permitidos por fase, declaración general y específica, citación APA 7, verificación de alucinaciones y bitácora de prompts.
- **Metodología y APA 7**: métodos hipotético-deductivo, inductivo y análisis-síntesis; citas parentéticas y narrativas; parámetros inamovibles de formato y jerarquía de encabezados (niveles 1–5).
- **Apéndices A–J** en tarjetas flip: A, B y C obligatorios; D, E, F, G, I recomendados; H «si aplica»; J opcional.

### Casos de simulación
- Panel **«Casos de simulación»** al inicio del formulario: una lista con 15 casos y la demo breve, y el botón **«Cargar el caso en el formulario»**.
- Cada caso llena título, resumen, líneas, módulos, problema, objetivos, hipótesis, variables, justificación, marco teórico, metodología, cronograma, presupuesto, vinculación, referencias y apéndices.
- Los casos no traen nombres de integrantes, asesor, semestre ni líneas transversales. Al cargarlos, la página muestra esa lista de pendientes con un enlace a cada campo.
- Desde el aviso se puede **descargar el Word del caso tal como está** (sin exigir los campos obligatorios) o **verlo en LaTeX**.

### Guía de escritura en cada campo
- Debajo de 38 campos hay un desplegable **«Guía para escribir»** con: preguntas que el texto debe responder, frase para empezar, regla del manual u orientación de extensión y error frecuente.
- **«Usar la frase de inicio»** escribe la frase en el campo solo si está vacío.
- **«Copiar prompt de revisión para IA»** copia un pedido de observaciones sobre lo escrito. Si el estudiante lo usa, debe declararlo en el paso 15 y registrarlo en la bitácora del paso 16.
- Formato del texto en los campos largos: cada línea es un párrafo; `- ` inicia una viñeta; `1. ` una lista numerada; dos o más líneas con `|` forman una tabla (la primera es el encabezado); una línea corta terminada en `:` sale como rótulo en negrita.

### Ayuda contextual por cuadros de diálogo emergentes
- **38 temas** de ayuda: los 24 anteriores (título, programa e integrantes, líneas, módulos, asesor, problema, objetivos, justificación, descripción técnica, cronograma, presupuesto, referencias, uso de IA, AIAS y bitácora) y 14 nuevos: casos, formato del texto, resumen, empresa, realidad problemática, delimitación, hipótesis, operacionalización, marco teórico, metodología, vinculación, apéndices, preliminares y LaTeX.
- Cada cuadro reproduce **qué debe contener, ejemplos del manual, reglas y límites, y checklist** del apartado.
- **27 botones `?`** distribuidos en los apartados y campos del formulario, más un botón **«Guía rápida del formulario»** y un botón flotante **«Guía del formulario»** que abre el índice temático.
- Navegación interna **«← Anterior / Índice de ayuda / Entendido»**, cierre con `Esc`, clic en el fondo o botón, **foco accesible** y contención de tabulación.

### Formulario oficial del Plan del TAP
17 pasos con validación en tiempo real:

| N.° | Paso | Contenido | Dónde sale en el Word |
|---|---|---|---|
| 1 | Título y resumen | Título (máx. 25 palabras), resumen (máx. 300 palabras) y palabras clave | 1.1 y 1.2 |
| 2 | Programa de estudios | Carrera bloqueada («Diseño de Modas»), semestre o año de egreso, año de presentación | 2 |
| 3 | Líneas y empresa | Línea DM y su articulación, **línea del TAP (A–D)**, módulos de desempeño, módulo formativo (principal y adicionales), líneas transversales, empresa receptora y periodo de ejecución | 3 |
| 4 | Integrantes | Hasta 4: matrícula, nombres, teléfono y correo | Portada, 2 y firmas |
| 5 | Asesor del proyecto | Nombre y ORCID | Portada y 2 |
| 6 | Formulación del problema | Realidad problemática, problema general, problemas específicos, delimitación y limitaciones | 4, 4.1, 4.2 y 4.3 |
| 7 | Objetivos, hipótesis y variables | Objetivo general y específicos (con aviso de verbos en pasado), hipótesis general y específicas, operacionalización | 5.1 a 5.4 |
| 8 | Justificación | Trascendencia, magnitud, vulnerabilidad y factibilidad | 6 |
| 9 | Marco teórico | Antecedentes, bases teóricas y marco conceptual | 6.1 a 6.3 |
| 10 | Descripción técnica y metodología | Descripción (máx. 300 palabras) y seis campos de metodología: tipo y diseño, población y muestra, técnicas e instrumentos, procedimiento, análisis de datos y aspectos éticos | 7 y 7.3 |
| 11 | Cronograma | Una actividad por línea: `Actividad \| meses` (meses 1 a 5) | 7.1 (Gantt) |
| 12 | Presupuesto | `Categoría \| Descripción \| Cantidad \| Costo` y una línea `TOTAL` | 7.2 |
| 13 | Vinculación con la empresa | Área, contacto, documentos y resultado que recibe la empresa | 7.4 |
| 14 | Referencias y apéndices | Referencias en APA 7 (mínimo 5) y apéndices previstos (`A: texto`) | 8 y 7.5 |
| 15 | Uso de IA generativa (AIAS) | ¿Se usó IA?, nivel AIAS, aprobador, herramientas, fases y finalidad | Declaración de uso de IA |
| 16 | Bitácora de prompts | `fase \| herramienta \| prompt \| resultado \| verificación`, una interacción por línea | Apéndice de bitácora |
| 17 | Dedicatoria y agradecimiento | Opcionales | Páginas preliminares |

Los campos que queden vacíos salen en el Word como indicaciones entre corchetes, en gris y cursiva, para completarlos después.

**Validaciones implementadas:** campos obligatorios con lista de faltantes (título, semestre, línea DM, línea del TAP, módulo formativo, problema general, objetivo general, descripción técnica y uso de IA), al menos una línea transversal, al menos un módulo de desempeño cuando la línea es A, B o C, al menos un integrante, advertencia de verbos en pasado y límites de 25 y 300 palabras.

### Checklist de validación interactivo (Parte VII)
- **53 ítems** con casillas: 14 del Plan del TAP, 16 del Informe Final, 15 de la exposición con jurado y 8 de la lista previa a la sustentación.
- Barras de avance y contador por bloque; estado **«✔ Completo»** al terminar.
- **Persistencia en `localStorage`** (clave `idc_tap_checklist_v1`), independiente del borrador del formulario.
- Incluye el **minuto a minuto (20:00)** de la exposición, «Qué no va en pantalla», el ensayo y la regla de oro.

### Del formulario a LaTeX y de LaTeX a Word
El documento se produce en dos pasos, ambos **en el navegador** y sin servidor:

1. **Formulario → LaTeX.** `tapBuildLatex()` escribe el Plan como un archivo `.tex` completo, con su preámbulo y con comandos propios (`\apartado`, `\subapartado`, `\campo`, `\nota`, `\etiquetado`, `\referencia`, tablas `longtable`).
2. **LaTeX → Word.** `tapLatexADocx()` lee ese LaTeX y escribe el cuerpo del documento dentro de la plantilla institucional, que va incluida en `index.html`. Se conservan sus estilos, numeración, encabezado, pie, logotipo y tamaño de página; solo se reemplaza el contenido.

- **Estructura del Word:** portada, declaración de uso de IA, dedicatoria, agradecimiento, índice, título del Plan con la nota institucional, apartados 1.1 a 8 (con 4.1–4.3, 5.1–5.4, 6.1–6.3 y 7.1–7.5), apéndice de bitácora de prompts (si se llenó) y firmas.
- **Panel «Editar en LaTeX y convertir a Word»:** muestra el `.tex`, permite corregirlo y ofrece *Convertir este LaTeX a Word*, *Descargar .tex*, *Cargar un .tex*, *Copiar* y *Regenerar desde el formulario*. Los cambios hechos en el panel no vuelven al formulario.
- **Índice:** es un campo de Word. Si al abrir el archivo Word pregunta si desea actualizar los campos, se responde «Sí»; si no pregunta, clic derecho sobre el índice y «Actualizar campo».
- **El `.tex` fuera de la página:** trae su preámbulo para abrirlo en un editor de LaTeX y obtener una vista en PDF (el logotipo se toma de `Logo_IDC.png`, en la misma carpeta). El documento que se presenta es el Word.
- **Nombres de archivo:**
  - `Plan_TAP_<LíneaTAP>_<PrimerNombre>.docx` (botón *Generar documento en Word*)
  - `Plan_TAP_<LíneaTAP>_caso_<N>_borrador.docx` (Word de un caso sin completar)
  - `Plan_TAP_<PrimerNombre>.tex` y `.docx` (desde el panel de LaTeX)
  - `PLANTILLA_TAP_Diseno_Modas_2027-I.docx` (plantilla en blanco)

### Otras funciones
- **Demo breve**: el ejemplo anterior de moda sostenible (DM-L1 → línea B, Módulo II, con IA declarada en nivel 3) sigue disponible como primera opción de la lista de casos.
- **Autoguardado de borrador** en `localStorage` (clave `idc_tap_dm_borrador_v1`) con restauración al recargar, incluidos los módulos de desempeño y las líneas transversales.
- **Botón Limpiar formulario** que reinicia campos, integrantes, módulos, transversales y borrador.
- **Gráficos Chart.js**: distribución de hojas por sección del Informe Final (doughnut) e indicadores de calidad TAP estándar vs. de excelencia (radar).
- **PWA instalable** con manifest e *service worker* generados en tiempo de ejecución (iconos `TAP`).

---

## Estructura del proyecto

```
JUI_TAP_DisModas/
├── index.html                              # Aplicación completa (single-file HTML/CSS/JS, ≈ 1 MB)
├── README.md                               # Este documento
├── PLANTILLA_TAP_Diseno_Modas_2027-I.docx   # Plantilla Word institucional (copia de la incluida en index.html)
├── Simulacion/                              # Word de los casos de simulación (fuente de los 15 casos)
├── Logo_IDC.png                            # Logotipo institucional (encabezado, pie y formulario)
├── Logo_IDC - copia.jpg                     # Logotipo alterno (encabezado)
├── Manual_TAP_Disenio_Modas_IDC2026.md      # Manual del TAP en Markdown
├── Manual_TAP_Disenio_Modas_IDC2026.docx    # Manual del TAP en Word
├── Manual_TAP_Disenio_Modas_IDC2026.pdf     # Manual del TAP en PDF
└── Archivos/                                # Materiales de versiones previas (PAP)
    ├── README.md                            # README de la versión PAP (histórico)
    ├── index22.html                         # Versión anterior del index
    ├── index_respaldo_2026-12-08_antes_de_casos_y_latex.html   # index.html tal como estaba antes de esta versión
    └── Manual_PAP_*.{md,docx,pdf,…}         # Manuales PAP previos
```

> Toda la lógica (interfaz, ayuda contextual, guías de campo, validaciones, checklist, LaTeX, conversión a Word y compresión ZIP) está embebida en `index.html`, junto con los 15 casos y la plantilla Word. No requiere servidor backend, instalación ni compilación: basta un navegador moderno. Para publicar basta `index.html`; los demás archivos son fuentes y respaldo.

---

## Mapa de contenido de la página

| N.° | Sección | Parte del manual |
|---|---|---|
| 01 | Presentación institucional y naturaleza del documento generado | Orientación preliminar |
| 02 | Marco normativo (8 instrumentos) | — |
| 03 | Líneas transversales institucionales | 1.3 |
| 04 | Líneas de investigación del TAP (A–D), módulos y matriz | 5.6 – 5.8 |
| 05 | Cómo llenar el formulario del Plan del TAP (1.1 – 1.8) | Parte I |
| 06 | Taxonomía de objetivos (verbos de Bloom) | 1.5 |
| 07 | Justificación del proyecto (4 criterios) | 1.6 |
| 08 | Del Plan al Informe Final (8.1 – 8.12, tipos y metodologías, extensiones) | Partes II y III |
| 09 | Líneas DM del programa (fichas L1–L5) | Parte V |
| 10 | Uso e implementación de la IA generativa en el TAP | Parte IV |
| 11 | Metodología, citas y formato APA 7 | Parte VI |
| 12 | Apéndices obligatorios y recomendados (A–J) | 6.5 |
| 13 | Checklist de validación antes de la entrega | Parte VII |
| 14 | Requisitos para la sustentación del TAP | Parte VIII |
| 15 | Generador del Plan del TAP (formulario + ayuda) | Parte I |

---

## Líneas del TAP y módulos de desempeño

| Línea | Denominación | Módulos de desempeño | Módulo formativo |
|---|---|---|---|
| **A** | Desarrollo de producto y producción textil | 7 módulos (colecciones, fichas técnicas, patronaje y tizado, muestras y prototipos UDP, fitting y control de calidad, compras de insumos, confección y costos) | Módulo I y Módulo III |
| **B** | Innovación y experimentación aplicada | 5 módulos (moda digital, simulación 3D, biomateriales, upcycling, fashion tech y wearables) | Módulo II |
| **C** | Gestión, comunicación y comercialización de moda | 11 módulos (compras internacionales, stock, e-commerce, catálogos, branding, marketing, visual merchandising, styling, audiovisual, contenido digital, coolhunting) | Módulo I y III (énfasis en gestión) |
| **D** | Proyectos interdisciplinarios o especiales | 3 módulos (integración de áreas, disciplinas afines, alcance especial) | Según alcance aprobado por la Coordinación |

**Correspondencia DM → TAP (orientativa):** DM-L1 → B (con producto de A) · DM-L2 → A y B · DM-L3 → A · DM-L4 → C · DM-L5 → B.

---

## Uso

1. **Abrir** `index.html` en el navegador o ingresar al sitio publicado (no requiere servidor).
2. **Recorrer** las secciones 01–14 para conocer la normativa, las líneas y los checklists.
3. **Completar** el formulario en la sección 15 (*Generador del Plan del TAP*):
   - Pulsar los botones **`?`** de cada apartado para abrir los **cuadros de diálogo de ayuda**; el botón flotante **«Guía del formulario»** abre el índice temático.
   - Declarar la **línea del TAP** para que aparezcan los **módulos de desempeño** correspondientes.
   - Marcar **una o más líneas transversales**.
   - Si se usó IA generativa, declarar el **nivel AIAS** y completar herramientas, fases, finalidad y la **bitácora de prompts**.
   - Elegir un **caso de simulación** y pulsar **Cargar el caso en el formulario** para ver un Plan desarrollado; el aviso indica qué falta completar.
   - Abrir la **Guía para escribir** de cada campo antes de redactarlo.
   - Pulsar **Descargar la plantilla en blanco (Word)** si se prefiere trabajar directamente en Word.
4. **Generar** el documento con **Generar documento en Word**; el `.docx` se descarga automáticamente. Para corregir el texto antes de convertirlo, usar **Editar en LaTeX y convertir a Word**.
5. **Verificar** el Plan con el **checklist interactivo** (sección 13) antes de enviarlo.
6. **Instalar** como PWA desde el botón flotante inferior derecho para uso sin conexión.

### Restablecer datos guardados
- Borrador del formulario: `localStorage.removeItem('idc_tap_dm_borrador_v1')`
- Checklist: `localStorage.removeItem('idc_tap_checklist_v1')`
- O usar el botón **Limpiar formulario** para el borrador.

---

## Dependencias externas (CDN)

| Librería | Uso |
|---|---|
| Bootstrap 5.3.3 (CSS y JS) | Rejilla y utilidades de interfaz |
| Chart.js 4.4.4 | Gráficos doughnut y radar |
| Google Fonts (Bricolage Grotesque, Manrope, JetBrains Mono) | Tipografía institucional |

La generación del `.docx` **no** usa librerías externas: se implementa con un empaquetador ZIP propio (`makeZip`) y CRC-32 en JavaScript.

---

## Notas de mantenimiento

| Qué editar | Dónde (en `index.html`) |
|---|---|
| Textos de la ayuda contextual | Objeto `HELP` (24 temas) y `TAP_AYUDA_EXTRA` (14 temas nuevos) |
| Guías de escritura de los campos | Objeto `GUIA` (`t`, `pregs`, `inicio`, `ext`, `error` por campo) |
| Módulos de desempeño por línea y sugerencia de módulo formativo | `MODULOS_TAP` y `MODULO_FORMATIVO_SUGERIDO` |
| Orden y títulos de los apartados del Plan | Función `tapBuildLatex(d)` |
| Textos fijos del Plan (notas, indicaciones entre corchetes, tabla de verbos) | Objeto `TAP_TXT` |
| Formato de cada elemento en el Word (títulos, tablas, notas, portada) | `tapEstilos` y `tapEmitir` |
| Casos de simulación | Bloque `<script type="application/json" id="tapCasosJSON">` (un objeto por caso) y `TAP_MAPA_CASO` (qué dato va a qué campo) |
| Demo breve | Objeto `TAP_DEMO` |
| Plantilla Word | Bloque `<script id="tapPlantillaB64">`: el archivo `.docx` en base64. El botón de plantilla en blanco descarga exactamente ese archivo |
| Campos del formulario | Si se agrega un campo: `tapLeerFormulario()`, `TAP_CAMPOS`, `GUIA` y el guardado de borrador |
| Ítems del checklist | Bloques `.checklist-wrap` con atributos `data-cl` |
| Paleta y estilos | Variables CSS en `:root` y bloque `<style>` |
| Enlaces institucionales | Secciones 01 y 05 (recursos de apoyo del manual) |

**Para cambiar la plantilla Word:** convierta el nuevo `.docx` a base64 y reemplace el contenido del bloque `tapPlantillaB64`. El generador reutiliza los estilos, el encabezado, el pie y las imágenes de la plantilla y escribe el cuerpo con formato propio; si la plantilla nueva cambia de colores o de tipografía en el cuerpo, hay que ajustar también `tapEstilos`.

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("PLANTILLA_TAP_Diseno_Modas_2027-I.docx")) | Set-Clipboard
```

**Recomendación:** cualquier cambio en los requisitos debe contrastarse con `Manual_TAP_Disenio_Modas_IDC2026.md` (o su versión PDF/DOCX) para mantener la trazabilidad con el manual.

---

## Marco normativo aplicado

- **Ley N.° 30512** — Ley de Institutos y Escuelas de Educación Superior (Art. 21: investigación aplicada e innovación como modalidad de titulación).
- **D.S. N.° 010-2017-MINEDU** — Reglamento de la Ley N.° 30512 y sus modificatorias.
- **Resolución Viceministerial N.° 103-2022-MINEDU** — Condiciones Básicas de Calidad (CBC) para los IES Tecnológicos.
- **Lineamientos Académicos Generales para los IES** — Organización curricular, perfiles de egreso y titulación.
- **Normas APA, 7.ª edición** (American Psychological Association, 2020) — Estándar único de citación y referenciación.
- **Memorando Múltiple N.° 05/JUI/IDC/2025-II** — Aprobación de las líneas de investigación institucionales y del catálogo de líneas del TAP.
- **Reglamento de uso de IA en trabajos académicos del IDC (2026)** — Arts. 9 y 18-A: declaración obligatoria, uso filtrado, verificación y revisión de originalidad.
- **Reglamento del Estudiante del IDC** — Consecuencias de la omisión o falsedad de la declaración de uso de IA.

---

## Autoridades institucionales

| Cargo | Nombre |
|---|---|
| Coordinación del Programa de Estudios de Diseño de Modas | Mg. Fany Picón Tejedo · modasjefatura@idc.edu.pe |
| Jefatura de la Unidad de Investigación | Mg. Mario Quiroz Martínez |

---

## Recursos institucionales

- Formulario TAP — Diseño de Modas: <https://uinvestigacion-idc.github.io/JUI_TAP_DisModas/>
- Bibliometría IDC: <https://uinvestigacion-idc.github.io/JUI_BiblioIA/>
- Guía institucional APA 7, IA generativa y declaración de uso: <https://uinvestigacion-idc.github.io/JUI_Decla_IA2026/>

---

## Verificaciones realizadas

- **JavaScript**: `node --check` sobre el script embebido, sin errores de sintaxis.
- **HTML**: balance de etiquetas verificado con analizador estructural, **0 errores**.
- **Referencias internas**: todas las llamadas `onclick` y todas las claves del objeto `HELP` resuelven; ningún `getElementById` apunta a un id inexistente.
- **Documento Word** (diciembre de 2026): los 15 casos, un formulario vacío y uno completo se convirtieron a `.docx`; ZIP íntegro, las 23 partes de la plantilla presentes, XML bien formado, sin relaciones ni anclas sueltas. Un documento se abrió en Microsoft Word: el índice se actualizó con 29 entradas y números de página.
- **Navegador**: carga de casos, guías, panel de LaTeX, generación con y sin campos obligatorios, plantilla en blanco (idéntica byte a byte al archivo institucional), borrador y limpieza, en escritorio y a 375 px de ancho; sin errores en la consola.
- **LaTeX**: revisión estática de los `.tex` generados (llaves, entornos, comandos definidos, caracteres reservados y número de celdas por fila), sin incidencias. **No se compiló con un motor de LaTeX**: antes de recomendar a los estudiantes la vista en PDF, conviene probar un `.tex` en Overleaf.

---

## Compatibilidad

Probado en Chrome 120+, Firefox 121+, Edge 120+ y Safari 17+. Se recomienda un ancho de pantalla de al menos 768 px para la experiencia óptima del formulario; los cuadros de diálogo de ayuda son adaptables a móvil.

---

## Publicación en GitHub Pages

1. Confirmar que `index.html` y `README.md` estén en la raíz de la rama publicada.
2. En el repositorio: **Settings → Pages → Source** (rama y carpeta raíz) y guardar.
3. Verificar el sitio en <https://uinvestigacion-idc.github.io/JUI_TAP_DisModas/>.

---

## Licencia

© 2026 Instituto de Educación Superior Público «Diseño y Comunicación» — Lima, Perú. Todos los derechos reservados.
Uso exclusivo para fines académicos e institucionales del IDC.
