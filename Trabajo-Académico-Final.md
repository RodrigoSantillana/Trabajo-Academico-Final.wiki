# Satisfacción estudiantil en pregrado: unión de una encuesta en CSV con una base de datos SQLite y análisis con Pandas, Matplotlib, Bokeh y PyGWalker
 
**Universidad Técnica Particular de Loja – Universidad Católica de Santa María**

**Maestría en Inteligencia Artificial Aplicada · Curso: Herramientas para Inteligencia Artificial · Trabajo final**

**Autores:** Wilbert Zevallos Gonzales y Rodrigo Santillana · Arequipa, 2026

**Repositorio:** [RodrigoSantillana/Trabajo-Academico-Final](https://github.com/RodrigoSantillana/Trabajo-Academico-Final) · **Datos:** [Kaggle](https://www.kaggle.com/datasets/rodrisantillana/encuesta-satisfaccion-estudiantil)
 
---
 
## Contenido
 
1. [Introducción](#1-introducción)
2. [Marco teórico de las tecnologías y librerías usadas](#2-marco-teórico-de-las-tecnologías-y-librerías-usadas)
3. [Descripción del dataset usado](#3-descripción-del-dataset-usado)
4. [Descripción de los pasos realizados en el proyecto](#4-descripción-de-los-pasos-realizados-en-el-proyecto)
   - [4.1. Descripción de las visualizaciones generadas](#41-descripción-de-las-visualizaciones-generadas)
5. [Conclusiones](#5-conclusiones)
6. [Bibliografía](#6-bibliografía)
 
---
 
## 1. Introducción
 
La experiencia universitaria comprende mucho más que las actividades realizadas en clase. También incluye aspectos como la organización del plan de estudios, la interacción con los docentes, los recursos disponibles, los servicios de bienestar y la atención de los trámites académicos. Conocer la opinión de los estudiantes sobre estos aspectos permite identificar tanto las fortalezas como las dificultades que podrían pasar desapercibidas en los indicadores administrativos. Por ello, las encuestas de satisfacción representan una herramienta importante para evaluar y mejorar la calidad educativa, ya que permiten conocer cómo perciben los estudiantes los servicios que reciben.

Este proyecto tiene como finalidad analizar los resultados de una encuesta de satisfacción aplicada a estudiantes de pregrado presencial de una universidad peruana durante el semestre 2026-II. La encuesta inicial contenía 8 778 respuestas y 76 preguntas con una escala de valoración del 1 al 5, además de información general de los participantes. Para facilitar el análisis y proteger la identidad de los estudiantes, los datos fueron depurados y organizados en dos fuentes: un archivo CSV con las respuestas y una base SQLite con información del perfil estudiantil. Finalmente, se obtuvo un conjunto de 8 756 registros y 22 variables.

Uno de los principales retos del proyecto consiste en integrar información almacenada en diferentes formatos. El archivo CSV contiene las valoraciones de satisfacción, mientras que la base SQLite organiza los datos de los estudiantes en dos tablas relacionadas. Ambas fuentes utilizan el campo `id_encuestado` como identificador común, lo que permite combinar la información y analizar la satisfacción según el área de conocimiento o el avance en la carrera, verificando previamente la correspondencia entre los registros.

El análisis tiene un enfoque descriptivo y exploratorio. Para ello, se emplean Python, Pandas y consultas SQL, con el propósito de integrar los datos, calcular indicadores y comparar los niveles de satisfacción entre distintas dimensiones y grupos de estudiantes. Asimismo, se utilizan Matplotlib, Bokeh y PyGWalker para representar los resultados mediante gráficos. Todo el procedimiento se encuentra documentado en el notebook `satisfaccion_estudiantil.ipynb`, que puede ejecutarse tanto en Jupyter Lab como en Google Colab, debido a que obtiene los datos desde Kaggle. Es importante señalar que el proyecto no desarrolla modelos predictivos ni busca establecer relaciones de causalidad, sino generar información organizada y reproducible que pueda servir como punto de partida para futuras investigaciones y decisiones de gestión universitaria.

Finalmente, el proyecto considera aspectos relacionados con la protección de datos personales. Debido a que las respuestas contienen opiniones sobre los servicios universitarios y experiencias académicas individuales, es necesario mantener un tratamiento responsable de la información. Por ello, se eliminaron los datos que podrían identificar directamente a los participantes y los resultados se presentan de manera agrupada. De esta forma, se busca aprovechar la información obtenida sin exponer la identidad de los estudiantes ni generar conclusiones individuales sobre ellos, los docentes o las unidades académicas.

### 1.1 Objetivos
 
**Objetivo general.** Integrar y analizar los datos de satisfacción de estudiantes de pregrado que provienen de un archivo CSV y de una base de datos SQLite, usando herramientas de Python, para obtener indicadores y visualizaciones que ayuden a comprender la experiencia estudiantil.
 
**Objetivos específicos.**
 
1. Examinar la estructura y la calidad de las dos fuentes.
2. Relacionar los registros de ambas fuentes mediante un identificador común.
3. Calcular una medida de satisfacción global y clasificarla en niveles.
4. Describir las diferencias de satisfacción según la dimensión evaluada, el área de conocimiento, la etapa de la carrera y la intención de desertar.
 
A partir de esos objetivos el análisis busca responder tres preguntas: ¿qué aspectos de la universidad tienen mayor y menor satisfacción?, ¿cambia la satisfacción según el área de conocimiento y la etapa de la carrera?, y ¿en qué se diferencian los estudiantes que han pensado en dejar sus estudios de los que no?
 
## 2. Marco teórico de las tecnologías y librerías usadas
 
Las herramientas elegidas forman una cadena de trabajo: obtener y leer los datos, guardarlos de forma estructurada, unir las fuentes, analizarlas, graficarlas y publicar los materiales. La ventaja no está solo en cada librería, sino en que funcionan juntas y dejan un registro ejecutable del procedimiento, de modo que cualquier gráfico o conclusión se puede rastrear hasta el código que lo produjo.
 
**Python.** Lenguaje de programación de uso general, muy empleado en análisis de datos por su sintaxis accesible y por la cantidad de librerías especializadas (Python Software Foundation, s. f.-a). En este proyecto permite hacer la lectura, la integración, la transformación y la visualización dentro de un mismo flujo de trabajo.
 
**Jupyter Lab y Google Colab.** Un notebook combina en celdas el código, sus resultados y el texto explicativo, lo que facilita revisar y repetir un análisis (Kluyver et al., 2016; Project Jupyter, s. f.). Jupyter Lab funciona en una computadora o servidor propio, y Google Colab ofrece notebooks en la nube que se usan desde el navegador sin instalar nada (Google, s. f.). Como las celdas dependen de variables y archivos creados en pasos anteriores, el notebook debe ejecutarse en orden; ejecutarlo completo desde el inicio es la forma práctica de comprobar que es reproducible. Para que el mismo archivo funcione en los dos entornos sin cambiar rutas, los datos no se leen desde una carpeta local sino que se descargan al empezar.
 
**Kaggle y kagglehub.** Kaggle es una plataforma para publicar datasets. La librería `kagglehub` descarga un dataset público con una sola instrucción y lo guarda para las siguientes ejecuciones (Kaggle, s. f.). Los tres archivos de entrada están publicados en [Kaggle](https://www.kaggle.com/datasets/rodrisantillana/encuesta-satisfaccion-estudiantil) y el notebook los descarga con `kagglehub.dataset_download`.
 
**Pandas.** Librería para trabajar con datos en tablas. Su estructura principal, el DataFrame, organiza los datos en filas y columnas con nombre y tipo (McKinney, 2010; The pandas development team, s. f.). En el proyecto se usan `read_csv` para leer el CSV, `read_sql` para pasar a un DataFrame el resultado de cada consulta SQL, `isna` y `describe` para revisar vacíos y distribuciones, `merge` para unir los dos datasets, `groupby`, `agg` y `crosstab` para los resúmenes, `apply` para clasificar a cada estudiante y `to_csv` para guardar el dataset final. La calidad de los resultados depende también de tratar bien los tipos de datos: las dimensiones de satisfacción son numéricas, mientras que las respuestas Sí/No y las áreas son categorías. En la unión con `merge`, una clave repetida por error puede multiplicar filas y alterar promedios y conteos; por eso conviene comparar el tamaño de las tablas antes y después de unirlas.
 
**NumPy.** Librería de cálculo con arreglos numéricos sobre la que está construida Pandas (Harris et al., 2020). En el proyecto se usa para crear una columna de 1 y 0 con `np.where` y para ubicar las barras de los gráficos agrupados y apilados con `np.arange` y `np.zeros`.
 
**Bases de datos relacionales, SQL, SQLite y sqlite3.** Una base de datos relacional guarda la información en tablas que se relacionan entre sí. Cada tabla tiene una llave primaria, que identifica cada fila sin repetirse, y puede tener llaves foráneas, que apuntan a la llave primaria de otra tabla e impiden que quede un registro sin su par. SQL es el lenguaje para crear las tablas (`CREATE TABLE`), cargar datos (`INSERT`) y consultarlas (`SELECT`, `JOIN`, `WHERE`, `GROUP BY`). SQLite es un gestor de bases de datos que guarda toda la base en un solo archivo y no necesita un servidor (SQLite, s. f.), lo que permite subirla al repositorio y usarla en Colab sin configuración. El módulo `sqlite3`, incluido en Python, conecta el notebook con ese archivo (Python Software Foundation, s. f.-b). En este proyecto SQLite guarda y relaciona los datos del perfil del estudiante, y Pandas se usa para unir ese perfil con las calificaciones y calcular los indicadores.
 
**Matplotlib.** Librería para gráficos estáticos que permite controlar ejes, títulos, escalas y etiquetas (Hunter, 2007). Se usa para seis gráficos: un histograma, barras simples, agrupadas y apiladas, un mapa de calor y un gráfico de dispersión. Se guardan como imágenes PNG para incluirlas en esta wiki.
 
**Bokeh.** Librería para gráficos interactivos que se ven en el navegador o en el notebook (Bokeh Development Team, s. f.). Toma los datos de un `ColumnDataSource` y, al pasar el cursor sobre una barra, muestra información adicional (*tooltips*) sin cargar la figura de texto. Se usa para dos gráficos: la satisfacción por área y el porcentaje de estudiantes que consideraron desertar según la etapa.
 
**PyGWalker.** Librería que abre un DataFrame de Pandas dentro del notebook en una interfaz parecida a Tableau: se arrastran las columnas a los ejes, al color o a los filtros y el gráfico se arma solo (Kanaries, s. f.). La configuración de los gráficos se guarda en un archivo JSON y se vuelve a cargar. Es útil para cruzar variables y formular nuevas preguntas sin escribir el código de cada gráfico. Se usa para cuatro gráficos, guardados en `graficos_pygwalker.json`.
 
Con cualquiera de las tres librerías, la facilidad para graficar debe ir acompañada de criterio para leer los resultados: hay que saber qué se calculó, qué estudiantes entran en cada comparación y si hay respuestas faltantes. Una diferencia que se ve en un gráfico no implica por sí misma una diferencia estadísticamente significativa ni un efecto causal.
 
**Git y GitHub.** Git es un sistema de control de versiones que registra los cambios en archivos y código. GitHub aloja los repositorios en la web y ofrece una wiki para documentarlos (Chacon y Straub, 2014; GitHub, s. f.). El repositorio del proyecto reúne el dataset inicial, los archivos SQL, la base de datos, el notebook, el dataset final y las imágenes de los gráficos, de modo que otras personas pueden seguir las transformaciones y comprobar los resultados. Esta wiki explica las decisiones y el significado de los resultados.
 
## 3. Descripción del dataset usado
 
### 3.1 Origen, unidad de análisis y preparación
 
La información procede de la encuesta de satisfacción aplicada a los estudiantes de pregrado presencial de una universidad peruana en el semestre 2026-II. La unidad de análisis es la respuesta de cada estudiante, identificada por `id_encuestado`. El material original tenía 8 778 respuestas, 76 preguntas en escala de 1 a 5 y datos de identificación y contexto.
 
Antes del análisis, con un script aparte que no se publica porque trabaja con la encuesta original, se hizo lo siguiente:
 
- Se retiraron el nombre, las fechas y horas de respuesta, la ciudad y la universidad de procedencia, los datos sobre discapacidad y los comentarios de texto libre.
- Se agruparon las 76 preguntas en 12 dimensiones, la edad en 4 rangos, el semestre en 3 etapas y los 34 programas de estudio en 5 áreas de conocimiento.
- Se reemplazó el identificador del formulario por un número asignado al azar.
- Se aplicó el criterio de k-anonimato con k = 5 (Sweeney, 2002) sobre área, sexo, rango de edad, etapa y procedencia: cada combinación de esos cinco datos debe tener al menos 5 estudiantes. En los grupos más pequeños se borró el rango de edad o la etapa (valor `No especificado`) y se retiraron 19 respuestas que seguían siendo identificables. También se eliminaron 3 envíos duplicados (8 778 − 3 − 19 = 8 756).
 
Estas exclusiones se hicieron para proteger los datos y evitar duplicados, no por la calificación que dieron los estudiantes. El k-anonimato protege frente a esos cinco datos, pero no frente a su combinación con otras columnas, así que estas medidas reducen la exposición de información personal sin garantizar un anonimato absoluto.
 
Agrupar las 76 preguntas en dimensiones reduce el cuestionario a un conjunto manejable de temas y facilita la comparación gráfica, pero al trabajar con promedios se pierde el detalle de cada pregunta. Además, las agrupaciones no tienen una validación psicométrica documentada en este proyecto, por lo que deben entenderse como dimensiones operativas del análisis.
 
### 3.2 Dataset 1: `data/respuestas_encuesta.csv` (archivo CSV)
 
Tiene 8 756 filas, una por estudiante, y 15 columnas: el identificador, doce dimensiones de satisfacción y dos respuestas Sí/No.
 
| Columna | Tipo (Pandas) | Contenido | Preguntas agrupadas | Vacíos |
|---|---|---|---|---|
| `id_encuestado` | int64 | Identificador del estudiante, asignado al azar (1 a 8 756, sin repetidos). Une con la base de datos. | - | 0 |
| `plan_estudios` | float64 | Plan de estudios y formación académica | 5 | 0 |
| `evaluacion_aprendizaje` | float64 | Evaluación del aprendizaje y logro del perfil de egreso | 10 | 0 |
| `docentes` | float64 | Plana docente | 7 | 0 |
| `infraestructura` | float64 | Aulas, laboratorios, áreas comunes, limpieza y seguridad | 12 | 0 |
| `recursos_virtuales` | float64 | Aula virtual, conectividad, soporte técnico y biblioteca virtual | 7 | 0 |
| `responsabilidad_social` | float64 | Actividades de responsabilidad social universitaria | 4 | 0 |
| `investigacion_formativa` | float64 | Actividades de investigación formativa | 4 | 0 |
| `bienestar_universitario` | float64 | Servicio social, servicio médico, actividades culturales y deportivas | 11 | 0 |
| `procesos_academicos` | float64 | Matrícula, trámites, horarios, atención administrativa y biblioteca | 9 | 342 |
| `tutoria` | float64 | Tutoría y asesoría | 2 | 0 |
| `comedor` | float64 | Comedor universitario | 3 | 0 |
| `practicas_preprofesionales` | float64 | Prácticas preprofesionales | 2 | 6 890 |
| `realiza_practicas` | str | Si el estudiante está haciendo prácticas (`Si` / `No`) | - | 0 |
| `considero_desertar` | str | Si alguna vez pensó en dejar la carrera (`Si`: 1 114; `No`: 3 898) | - | 3 744 |
 
Cada dimensión es el promedio, de 1 a 5, de las preguntas que la forman, y 5 es la mayor satisfacción. Entre las doce suman las 76 preguntas originales. Como las dimensiones tienen distinto número de preguntas (infraestructura reúne 12, tutoría y prácticas solo 2), un promedio simple de dimensiones da el mismo peso a cada tema y no a cada pregunta.
 
**Datos faltantes.** Ningún vacío se rellenó. Reemplazarlos por cero o por otro valor cambiaría lo que mide la columna, porque el cero ni siquiera pertenece a la escala. Cada caso tiene su propia lectura:
 
- `practicas_preprofesionales`: solo la califican los estudiantes que hacen prácticas (1 866 tienen calificación y 6 890 están vacíos). Su ausencia es esperable, y por eso esta dimensión no entra en la satisfacción global.
- `procesos_academicos`: 342 estudiantes marcaron "No utilizó" en todos los trámites, así que no tienen calificación.
- `considero_desertar`: 3 744 estudiantes (42,8 %) no respondieron. Esa omisión no equivale a un "No". Los porcentajes de deserción se calculan sobre los 5 012 que sí respondieron, y se indica en cada resultado.
 
### 3.3 Dataset 2: `data/encuesta.db` (base de datos SQLite)
 
La base tiene dos tablas con una relación de uno a muchos: un área de conocimiento tiene muchos estudiantes y cada estudiante pertenece a una sola área. Así no se repite el nombre del área en cada registro y el catálogo de áreas se mantiene en un solo lugar. El notebook crea la base con `sql/01_crear_tablas.sql` y la llena con `sql/02_insertar_datos.sql`.
 
```
area_conocimiento (1) ──────< (N) estudiante
   id_area  PK                    id_encuestado  PK
   nombre_area                    sexo, rango_edad, etapa_carrera, es_foraneo
                                  id_area  FK → area_conocimiento.id_area
```
 
**Tabla `area_conocimiento`** (5 filas, catálogo de áreas)
 
| Atributo | Tipo SQL | Restricciones | Descripción |
|---|---|---|---|
| `id_area` | INTEGER | PRIMARY KEY | Código del área (1 a 5) |
| `nombre_area` | TEXT | NOT NULL, UNIQUE | Ciencias de la Salud; Ingenierías y Arquitectura; Ciencias Biológicas y Agrarias; Ciencias Sociales y Humanidades; Ciencias Económicas y Empresariales |
 
**Tabla `estudiante`** (8 756 filas, perfil del estudiante)
 
| Atributo | Tipo SQL | Restricciones | Valores |
|---|---|---|---|
| `id_encuestado` | INTEGER | PRIMARY KEY | 1 a 8 756 |
| `sexo` | TEXT | NOT NULL, CHECK | Mujer; Hombre |
| `rango_edad` | TEXT | NOT NULL, CHECK | 18 o menos; 19 a 21; 22 a 24; 25 o más; No especificado |
| `etapa_carrera` | TEXT | NOT NULL, CHECK | Inicial (semestres I a IV); Intermedia (V a VIII); Final (IX en adelante); No especificado |
| `es_foraneo` | TEXT | NOT NULL, CHECK | Si; No (si viene de otra ciudad) |
| `id_area` | INTEGER | NOT NULL, FOREIGN KEY | 1 a 5. Estudiantes por área: Ingenierías y Arquitectura 2 796; Ciencias de la Salud 2 623; Ciencias Sociales y Humanidades 1 927; Ciencias Biológicas y Agrarias 838; Ciencias Económicas y Empresariales 572 |
 
El valor `No especificado` en la edad y la etapa viene de la anonimización, no de un error de carga. Las restricciones `CHECK` impiden ingresar valores fuera de esas listas y el índice `idx_estudiante_area` acelera las consultas que unen las dos tablas. Agrupar los 34 programas en cinco áreas reduce el riesgo de exponer grupos pequeños, pero deja fuera del análisis las diferencias entre carreras de una misma área.
 
Las variables del perfil cumplen funciones distintas: el sexo y el rango de edad describen al estudiantado, la etapa distingue momentos de la carrera, la procedencia aporta contexto y el área agrupa por disciplina. Ninguna explica por sí misma la satisfacción de un estudiante; sirven para describir patrones y plantear preguntas.
 
### 3.4 Integración y dataset final: `data/dataset_final.csv`
 
El dataset final une el Dataset 1 con el resultado de la consulta `JOIN` a la base de datos mediante `pd.merge(respuestas, perfil, on="id_encuestado")`. Esta función hace por defecto una unión interna, que solo conserva los estudiantes presentes en ambas tablas. Como las tres tienen 8 756 filas, no quedó ningún estudiante fuera.
 
| | Filas | Columnas |
|---|---|---|
| Dataset 1 (CSV) | 8 756 | 15 |
| Dataset 2 (consulta `JOIN` a SQLite) | 8 756 | 6 |
| Unión con `merge` (15 + 6 − 1 identificador compartido) | 8 756 | 20 |
| Dataset final (con dos columnas calculadas) | 8 756 | 22 |
 
El dataset final conserva el nombre del área en lugar de su código, para que las agrupaciones se lean sin consultar el catálogo. Además tiene dos columnas calculadas en el notebook:
 
| Columna | Tipo | Definición |
|---|---|---|
| `satisfaccion_global` | float64 | Promedio, redondeado a dos decimales, de las 11 dimensiones que califica todo estudiante; no incluye prácticas preprofesionales. En los 342 estudiantes sin `procesos_academicos` es el promedio de las otras 10, porque `mean` no toma en cuenta los vacíos. |
| `nivel_satisfaccion` | str | Alta (4 o más), Media (de 3 a menos de 4) y Baja (menos de 3) |
 
La satisfacción global es un resumen descriptivo construido para este trabajo, no una escala con validez o fiabilidad demostradas. Los puntos de corte de los niveles también son una decisión del ejercicio que facilita comunicar los resultados; no son un estándar externo de calidad educativa.
 
## 4. Descripción de los pasos realizados en el proyecto
 
La anonimización descrita en el punto 3.1 se hizo antes del notebook. Los pasos siguientes están en `satisfaccion_estudiantil.ipynb` y se ejecutan en este orden.
 
**Paso 1. Librerías y descarga de los datos.** Se instalan `kagglehub` y `pygwalker`, se importan las librerías y se descargan los tres archivos de entrada: `respuestas_encuesta.csv`, `01_crear_tablas.sql` y `02_insertar_datos.sql`. También se crean las carpetas `data` e `img`, donde se guardan la base, el dataset final y los gráficos.
 
```python
ruta = kagglehub.dataset_download("rodrisantillana/encuesta-satisfaccion-estudiantil")
```
 
**Paso 2. Dataset 1 (CSV).** Se lee el CSV con `pd.read_csv` y se revisan su tamaño (8 756 × 15), sus columnas, sus tipos de dato, el resumen estadístico con `describe` y los vacíos con `isna().sum()`. En este paso aparecen los tres casos de datos faltantes del punto 3.2.
 
**Paso 3. Dataset 2 (SQLite).**
 
- **3.1 Crear la base.** Se crea `data/encuesta.db` con `sqlite3.connect`, se lee `01_crear_tablas.sql` y se ejecuta con `executescript`. El script activa las llaves foráneas (`PRAGMA foreign_keys = ON`), borra las tablas si ya existían y crea las dos tablas con sus llaves y restricciones. Con `sqlite_master` se comprueba que ambas tablas existen.
- **3.2 Ingresar los datos.** Se ejecuta `02_insertar_datos.sql`: primero las 5 áreas y después los 8 756 estudiantes, en bloques de 500 filas por cada `INSERT`. Las áreas van primero porque la llave foránea no acepta un estudiante cuya área todavía no existe.
- **3.3 Comprobar la carga.** Se cuentan 5 áreas y 8 756 estudiantes, se consulta cada tabla por separado (`SELECT * FROM area_conocimiento` y `SELECT * FROM estudiante`) y se ejecuta `PRAGMA foreign_key_check`. No devuelve ninguna fila, lo que confirma que todos los estudiantes tienen un área válida.
- **3.4 Consulta a las dos tablas.** Con un `JOIN` se obtiene cada estudiante con el nombre de su área. Ese DataFrame es el Dataset 2.
 
```python
consulta = """
SELECT e.id_encuestado, e.sexo, e.rango_edad, e.etapa_carrera, e.es_foraneo, a.nombre_area
FROM estudiante AS e
JOIN area_conocimiento AS a ON a.id_area = e.id_area
"""
perfil = pd.read_sql(consulta, conexion)
```
 
- **3.5 Otras consultas.** Se cuentan los estudiantes por área con `GROUP BY` y `COUNT` (de 2 796 en Ingenierías y Arquitectura a 572 en Ciencias Económicas y Empresariales) y se buscan los estudiantes foráneos de un área que se pasa como parámetro (`WHERE a.nombre_area = ?`); para Ciencias de la Salud son 816. El área se pasa como parámetro, y no escrita dentro de la consulta, para evitar errores de comillas y la inyección de SQL. Las seis consultas del notebook están reunidas en `sql/03_consultas.sql`.
 
**Paso 4. Unión de los dos datasets.** Se unen las respuestas y el perfil con `pd.merge(respuestas, perfil, on="id_encuestado")`. Antes de la unión las tablas tienen (8 756, 15) y (8 756, 6), y después (8 756, 20): ningún estudiante se pierde ni se repite.
 
**Paso 5. Columnas nuevas.** Se calcula `satisfaccion_global` y, con una función propia aplicada fila por fila con `apply`, se clasifica en `nivel_satisfaccion`.
 
```python
datos["satisfaccion_global"] = datos[dimensiones].mean(axis=1).round(2)
datos["nivel_satisfaccion"] = datos.apply(calcular_nivel, axis=1)
```
 
**Paso 6. Exploración.** Se revisan los datos con `describe` y `value_counts`, se filtra con dos condiciones a la vez (estudiantes con satisfacción baja en la etapa final) y se agrupa con `groupby` por área, por etapa y sexo, y por área y dimensión. Esta última tabla, de 5 áreas por 11 dimensiones, es la base del mapa de calor.
 
**Paso 7. Dataset final.** Se guarda la tabla unida en `data/dataset_final.csv` (8 756 × 22) con `to_csv`.
 
**Paso 8. Gráficos con Matplotlib.** Se hacen seis gráficos y se guardan como PNG en `img/` con `savefig`. Para el gráfico por etapa se calcula antes, con `pd.crosstab`, el porcentaje de estudiantes de cada nivel de satisfacción en cada etapa. Para el gráfico de intención de desertar se calcula, con `groupby`, el promedio de cada dimensión en el grupo que respondió "Sí" y en el que respondió "No".
 
**Paso 9. Gráficos con Bokeh.** Se hacen dos gráficos de barras interactivos con *tooltips*. Para cada uno se arma primero una tabla resumen y se pasa a un `ColumnDataSource`.
 
**Paso 10. Exploración con PyGWalker.** Se abre el dataset final con `pyg.walk` y se carga la configuración de cuatro gráficos desde `graficos_pygwalker.json`. Antes se renombran las etapas como "1. Inicial", "2. Intermedia" y "3. Final" para que aparezcan en orden. En celdas de texto del notebook quedan los pasos para construir cada gráfico arrastrando las columnas.
 
### 4.1. Descripción de las visualizaciones generadas
 
Los gráficos de Matplotlib son imágenes estáticas. Los de Bokeh y PyGWalker son interactivos: aquí se muestran capturas, y para ver los valores exactos hay que ejecutar el notebook y pasar el cursor sobre el gráfico.
 
**1. Histograma de la satisfacción global (Matplotlib).** Cada barra representa la cantidad de estudiantes cuya satisfacción general se encuentra dentro de un intervalo de 0,2 puntos. Los resultados muestran un promedio de 3,83 y una mediana de 3,88. La mayor parte de las valoraciones se concentra entre 3 y 5 puntos, siendo el intervalo de 4,8 a 5 el que reúne más estudiantes.

Este último resultado evidencia que existe un grupo considerable de estudiantes que otorga puntuaciones cercanas al máximo. Sin embargo, también se observa que 1 163 estudiantes (13,3 %) presentan niveles de satisfacción inferiores a 3, mientras que el 25 % tiene una valoración menor a 3,34. Esto demuestra que el promedio de 3,83 no refleja por sí solo las diferencias existentes entre las opiniones de los estudiantes.
 
![Histograma de la satisfacción global](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/01_histograma_satisfaccion.png)
 
**2. Promedio por dimensión (Matplotlib).** Las 11 dimensiones se presentan ordenadas según su promedio, de menor a mayor. Entre las valoraciones más altas se encuentran el plan de estudios (3,97), los docentes (3,95), la evaluación del aprendizaje y la tutoría (3,91). En cambio, los resultados más bajos corresponden a los procesos académicos (3,54), el comedor (3,58) y el bienestar universitario (3,73).

Estos resultados muestran que los estudiantes tienen una mejor percepción de los aspectos relacionados con la formación académica, como los contenidos, la enseñanza y la evaluación. Por el contrario, los servicios universitarios presentan mayores oportunidades de mejora, especialmente los trámites académicos y el comedor. Además de registrar los promedios más bajos, estas dos dimensiones presentan una mayor dispersión en las respuestas (desviaciones estándar de 1,05 y 1,07, respectivamente, según `describe`), lo que refleja opiniones bastante diferentes entre los estudiantes. Por otro lado, las dimensiones con promedios entre 3,86 y 3,91 muestran resultados muy similares, por lo que las pequeñas diferencias entre sus posiciones no representan cambios importantes.
 
![Promedio por dimensión](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/02_promedio_por_dimension.png)
 
**3. Mapa de calor por área y dimensión (Matplotlib).** Cada celda muestra el promedio de satisfacción de una dimensión en cada área. Los tonos más oscuros de azul representan niveles más altos de satisfacción. El resultado mayor es 4,02, correspondiente a plan de estudios y tutoría en Ciencias Económicas y Empresariales; mientras que el menor es 3,42, registrado en procesos académicos de Ciencias Biológicas y Agrarias.

Al comparar las columnas, se observa que procesos académicos, comedor y bienestar presentan los niveles más bajos en las cinco áreas. Esto sugiere que las dificultades relacionadas con estos servicios son generales y no se concentran en un área específica. Por otro lado, al revisar las filas, Ciencias Biológicas y Agrarias registra el promedio más bajo en 10 de las 11 dimensiones, mientras que Ciencias Económicas y Empresariales obtiene los valores más altos en todas. Las diferencias entre áreas son reducidas en los aspectos académicos, por ejemplo, en plan de estudios los promedios se encuentran entre 3,90 y 4,02, pero aumentan al evaluar los servicios, como ocurre en procesos académicos, cuyos resultados varían entre 3,42 y 3,75.
 
![Mapa de calor por área y dimensión](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/03_mapa_calor_area_dimension.png)
 
**4. Nivel de satisfacción según la etapa de la carrera (Matplotlib).** Cada barra representa el total de estudiantes de cada etapa (100 %) y muestra la distribución de los niveles de satisfacción: bajo (naranja), medio (gris) y alto (azul). En cuanto al nivel bajo de satisfacción, los porcentajes registrados fueron de 10,0 % en la etapa inicial, 15,2 % en la intermedia y 17,0 % en la final. Por otro lado, el nivel alto alcanzó el 46,2 %, 40,1 % y 39,2 %, respectivamente.

El nivel medio presenta una proporción relativamente constante, cercana al 44 % en las tres etapas. Sin embargo, se observa una variación en los niveles extremos de satisfacción: conforme se avanza en la carrera, aumenta el porcentaje de estudiantes con baja satisfacción, mientras que disminuye la proporción de quienes manifiestan una satisfacción alta. La diferencia más notoria se presenta entre la etapa inicial y la intermedia, periodo en el que también se registra un incremento en la intención de abandonar los estudios, como se muestra en el gráfico 8.

Es importante señalar que los resultados corresponden a una encuesta aplicada durante un solo semestre. Por tanto, la comparación se realiza entre grupos de estudiantes que pertenecen a distintas etapas de formación y no representa un seguimiento de los mismos estudiantes a lo largo de su trayectoria universitaria.
 
![Nivel de satisfacción según la etapa](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/04_niveles_etapa_carrera.png)
 
**5. Satisfacción según intención de desertar (Matplotlib).** El análisis considera únicamente a los 5 012 estudiantes que respondieron la pregunta relacionada con la intención de abandonar sus estudios. A partir de sus respuestas, se establecieron dos grupos: 3 898 estudiantes que no habían considerado dejar la carrera (azul) y 1 114 que sí lo habían pensado (naranja). Para cada dimensión se obtuvo el promedio de las calificaciones de los estudiantes pertenecientes a ambos grupos. En el gráfico, los valores promedio se muestran sobre cada barra y las dimensiones se presentan en orden descendente, según la magnitud de las diferencias encontradas.

Los resultados muestran que, en las 11 dimensiones evaluadas, el promedio del grupo que consideró abandonar la carrera fue inferior al del grupo que no tuvo esa intención. Las diferencias oscilan entre 0,38 puntos en infraestructura (3,94 frente a 3,56) y 0,58 puntos en procesos académicos (3,66 frente a 3,09). Cabe precisar que las diferencias se calcularon utilizando los promedios sin redondear.

Este comportamiento evidencia que los estudiantes que contemplaron la posibilidad de desertar presentan menores niveles de satisfacción en todas las dimensiones analizadas, por lo que la percepción desfavorable no se limita a un aspecto específico. Las mayores diferencias se identifican en procesos académicos y tutoría (3,99 frente a 3,45), dimensiones vinculadas con la gestión de los procedimientos académicos y el acompañamiento al estudiante. En contraste, infraestructura registra la brecha más reducida. Una posible explicación es que los espacios físicos y las instalaciones son compartidos por la población estudiantil, mientras que la valoración de los servicios de atención y orientación puede variar según las experiencias individuales de cada estudiante.
 
![Satisfacción según intención de desertar](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/05_dimensiones_desercion.png)
 
**6. Dispersión entre docentes y evaluación del aprendizaje (Matplotlib).** Cada punto del gráfico representa a un estudiante. El eje horizontal muestra la calificación otorgada al desempeño docente, mientras que el eje vertical refleja la valoración de la evaluación del aprendizaje. La distribución de los datos presenta una tendencia diagonal ascendente, con una concentración relativamente estrecha de los puntos. Asimismo, el coeficiente de correlación de Pearson alcanza un valor de 0,87, lo que indica una relación lineal positiva muy fuerte entre ambas dimensiones.

Este resultado sugiere que los estudiantes que tienen una percepción favorable del desempeño de sus docentes también suelen valorar positivamente los procesos de evaluación de sus aprendizajes. Del mismo modo, quienes califican negativamente una de estas dimensiones tienden a mostrar una percepción similar en la otra. Esta asociación podría explicarse porque ambas experiencias forman parte de la interacción académica que el estudiante desarrolla dentro del aula. En consecuencia, resulta conveniente considerar ambas dimensiones de manera conjunta al momento de interpretar los resultados, en lugar de analizarlas como aspectos completamente independientes.
 
![Dispersión docentes y evaluación](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/06_dispersion_docentes_evaluacion.png)
 
**7. Satisfacción global por área (Bokeh).** El gráfico presenta el promedio obtenido por cada área académica, organizado de mayor a menor. Los resultados muestran que Ciencias Económicas y Empresariales alcanza el promedio más elevado, con 3,92 puntos y 572 estudiantes; le siguen Ingenierías y Arquitectura, con 3,87 puntos y 2 796 estudiantes; Ciencias de la Salud, con 3,83 puntos y 2 623 estudiantes; Ciencias Sociales y Humanidades, con 3,78 puntos y 1 927 estudiantes; y, finalmente, Ciencias Biológicas y Agrarias, con 3,73 puntos y 838 estudiantes. Al interactuar con cada barra, es posible visualizar tanto el promedio como la cantidad de estudiantes considerados.

En una escala de 1 a 5, las diferencias entre las áreas son reducidas. La distancia entre el promedio más alto y el más bajo es de apenas 0,19 puntos, cifra inferior a la mitad de la diferencia registrada entre la dimensión mejor y peor valorada (0,43 puntos). Esto sugiere que las variaciones en la satisfacción responden en mayor medida al aspecto evaluado que al área académica a la que pertenece el estudiante. También destaca que Ciencias Económicas y Empresariales, pese a presentar el promedio más alto, cuenta con la menor cantidad de participantes. Por ello, resulta importante considerar el número de estudiantes de cada área al interpretar los resultados, información que se encuentra disponible mediante la función de información emergente.
 
![Satisfacción global por área (Bokeh)](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/07_bokeh_satisfaccion_por_area.png)
 
**8. Porcentaje que pensó en desertar, por etapa (Bokeh).** El gráfico muestra la proporción de estudiantes que manifestaron haber considerado abandonar su carrera, tomando como referencia únicamente a quienes respondieron esta pregunta. En la etapa inicial (semestres I al IV), el porcentaje fue de 19,8 % (386 de 1 947 estudiantes); en la etapa intermedia (semestres V al VIII), alcanzó el 23,7 % (422 de 1 780); mientras que en la etapa final se registró un 23,6 % (299 de 1 265 estudiantes).

Los resultados reflejan un incremento en la intención de abandonar los estudios entre la etapa inicial y la intermedia, seguido de una tendencia prácticamente estable durante la etapa final. Este comportamiento guarda relación con lo observado en el gráfico 4, donde se identifica una mayor proporción de estudiantes con niveles bajos de satisfacción a partir de la etapa intermedia.

Sin embargo, estos resultados deben interpretarse con cautela, debido a que 3 744 estudiantes no respondieron la pregunta sobre la intención de desertar. En consecuencia, los porcentajes obtenidos podrían variar si las respuestas de quienes no participaron presentan una distribución diferente a la de los estudiantes encuestados.
 
![Porcentaje que consideró desertar por etapa (Bokeh)](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/08_bokeh_desercion_por_etapa.png)
 
**9. Satisfacción por etapa y sexo (PyGWalker).** El gráfico presenta los promedios de satisfacción de hombres y mujeres en cada una de las etapas de formación académica. De acuerdo con los resultados obtenidos en el resumen por etapa y sexo del notebook, en la etapa inicial los hombres registran un promedio de 3,96, mientras que las mujeres alcanzan 3,86. En la etapa intermedia, los valores son de 3,79 y 3,77, respectivamente. Finalmente, en la etapa final, los promedios descienden a 3,75 para los hombres y 3,72 para las mujeres.

Los resultados muestran una disminución progresiva de la satisfacción conforme se avanza en las etapas de formación, tanto en hombres como en mujeres. Por tanto, esta tendencia no parece estar asociada directamente al sexo de los estudiantes, sino que se presenta de manera similar en ambos grupos. La diferencia más notoria se observa en la etapa inicial, donde los hombres registran un promedio superior en 0,10 puntos. No obstante, a partir de la etapa intermedia, las valoraciones de ambos grupos son muy cercanas y mantienen diferencias poco significativas en términos descriptivos.
 
![PyGWalker: satisfacción por etapa y sexo](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/09_PyGWalker_grafico1.png)
 
**10. Proporción que pensó en desertar, por área (PyGWalker).** Cada barra representa el total de estudiantes que respondieron la pregunta en cada área académica (100 %), mientras que el segmento verde identifica a quienes manifestaron haber considerado abandonar sus estudios. Los resultados muestran que Ciencias Biológicas y Agrarias presenta la mayor proporción de estudiantes con intención de desertar, aproximándose a un tercio del total. En cambio, Ciencias de la Salud y Ciencias Económicas y Empresariales registran los porcentajes más bajos, ambos inferiores al 20 %.

Al comparar estos resultados con los niveles de satisfacción presentados en el gráfico 7, se observa una tendencia similar, aunque inversa: Ciencias Biológicas y Agrarias, que registra el menor promedio de satisfacción, también presenta la mayor proporción de estudiantes que consideraron abandonar la carrera. Por el contrario, Ciencias Económicas y Empresariales, que obtiene el promedio de satisfacción más alto, se encuentra entre las áreas con menor intención de deserción. Este comportamiento guarda relación con lo identificado en el gráfico 5, donde se evidencia que los estudiantes con menores niveles de satisfacción tienden a presentar una mayor intención de abandonar sus estudios.
 
![PyGWalker: deserción por área](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/10_PyGWalker_grafico2.png)
 
**11. Mapa de calor por área y etapa (PyGWalker).** Cada celda representa el promedio de satisfacción de un área académica en una determinada etapa de formación. De acuerdo con la escala de colores, los tonos amarillos corresponden a valores cercanos a 4,0, mientras que los tonos morados más oscuros representan promedios próximos a 3,6. Se observa que cuatro de las cinco áreas presentan sus tonalidades más claras en la etapa inicial. Por otro lado, el valor más bajo se identifica en la etapa final de Ciencias Sociales y Humanidades.

La distribución de los resultados permite identificar cómo varía la satisfacción entre las distintas etapas y áreas académicas. En la mayoría de los casos, los promedios más elevados corresponden a la etapa inicial, mientras que los colores se vuelven progresivamente más oscuros hacia la etapa final, lo que refleja una disminución en los niveles de satisfacción. Esta tendencia es más pronunciada en Ciencias Sociales y Humanidades. Sin embargo, Ciencias Económicas y Empresariales presenta un comportamiento diferente, ya que su promedio más alto se registra en la etapa final, representada por la celda de tonalidad más clara del gráfico. Estos resultados evidencian que la evolución de la satisfacción no sigue el mismo patrón en todas las áreas académicas.
 
![PyGWalker: mapa de calor área y etapa](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/11_PyGWalker_grafico3.png)
 
**12. Satisfacción con las prácticas preprofesionales por área (PyGWalker).** El gráfico presenta los niveles promedio de satisfacción en la dimensión de prácticas profesionales, considerando exclusivamente a los 1 866 estudiantes que se encontraban realizando estas actividades. Los resultados muestran que los promedios de las distintas áreas académicas se mantienen próximos a 4,0 puntos, destacando Ciencias de la Salud como la única área cuyo valor supera claramente dicho nivel.

En términos generales, la dimensión de prácticas alcanza un promedio de satisfacción de 4,01, posicionándose por encima de las demás dimensiones evaluadas. Asimismo, las diferencias entre las áreas académicas son mínimas, lo que refleja una valoración favorable y relativamente homogénea de esta experiencia. Estos resultados sugieren que los estudiantes que ya participan en actividades vinculadas con el entorno laboral muestran una percepción positiva de sus prácticas profesionales, independientemente del área académica a la que pertenecen.
 
![PyGWalker: prácticas por área](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/12_PyGWalker_grafico4.png)
 
## 5. Conclusiones
 
1. La satisfacción general presenta niveles favorables, aunque existen diferencias entre los estudiantes. El promedio global alcanza 3,83 puntos en una escala de 1 a 5, mientras que el 86,7 % de los encuestados registra niveles medios o altos de satisfacción. Sin embargo, este resultado también incluye a 1 163 estudiantes (13,3 %) que manifiestan una satisfacción baja. Este último grupo requiere especial atención y seguimiento para identificar los aspectos que influyen en su percepción de la experiencia universitaria.

2. Los aspectos académicos reciben mejores valoraciones que los servicios complementarios. Las dimensiones con los promedios más altos son el plan de estudios (3,97) y el desempeño docente (3,95). En contraste, los procesos académicos (3,54), el comedor (3,58) y el bienestar universitario (3,73) presentan las calificaciones más bajas en las cinco áreas académicas. Este comportamiento evidencia que las oportunidades de mejora no se concentran en una facultad específica, sino que corresponden a servicios que requieren acciones de alcance institucional.

3. La satisfacción tiende a disminuir en las etapas más avanzadas de formación. La proporción de estudiantes con satisfacción baja aumenta del 10,0 % en la etapa inicial al 17,0 % en la etapa final. De manera similar, la intención de abandonar los estudios pasa del 19,8 % a aproximadamente el 24 %. Esta tendencia se presenta tanto en hombres como en mujeres, aunque existen diferencias entre las áreas académicas: la disminución es más pronunciada en Ciencias Sociales y Humanidades, mientras que Ciencias Económicas y Empresariales muestra un comportamiento distinto. No obstante, debido a que la encuesta corresponde a un solo semestre, los resultados comparan grupos diferentes de estudiantes y no permiten concluir que la satisfacción de una misma persona disminuya conforme avanza en su carrera.

4. La intención de abandonar los estudios está asociada con menores niveles de satisfacción. Entre los 5 012 estudiantes que respondieron la pregunta sobre deserción, 1 114 (22,2 %) señalaron que habían considerado dejar su carrera. Este grupo presenta promedios inferiores en las 11 dimensiones evaluadas respecto de quienes no manifestaron dicha intención. Las mayores diferencias se encuentran en procesos académicos y tutoría, aspectos relacionados con servicios cuya gestión depende directamente de la universidad. Sin embargo, esta relación es de carácter descriptivo, por lo que no es posible establecer si la insatisfacción conduce a considerar la deserción o si ocurre lo contrario.

5. Las diferencias de satisfacción entre las áreas académicas son reducidas. Los promedios globales se encuentran entre 3,73 y 3,92 puntos, una variación considerablemente menor que la observada entre las distintas dimensiones evaluadas. Destaca Ciencias Biológicas y Agrarias, que presenta los niveles más bajos de satisfacción en la mayoría de las dimensiones y, al mismo tiempo, la mayor proporción de estudiantes que consideraron abandonar sus estudios. Este resultado permite identificar un área que merece especial atención dentro de las acciones de mejora institucional.

6. El desarrollo del proyecto permitió completar las etapas fundamentales de preparación y validación de datos antes de aplicar modelos de análisis. El trabajo comprendió la recopilación de información procedente de diferentes fuentes, la verificación de su consistencia, su transformación y la generación de resultados para su interpretación. La organización del perfil de los estudiantes en SQLite, mediante dos tablas relacionadas, permitió aplicar controles de integridad durante la carga de información, utilizando llaves foráneas, restricciones CHECK y la instrucción foreign_key_check. Posteriormente, con Pandas se realizaron consultas a ambas tablas mediante read_sql, incorporando operaciones JOIN, GROUP BY y consultas parametrizadas. Finalmente, la integración del archivo CSV con la base de datos incluyó una comparación del número de registros antes y después de la unión, con el propósito de comprobar que no se duplicaran ni se perdieran estudiantes durante el proceso.

7. Las herramientas de visualización y publicación facilitaron diferentes formas de explorar y comunicar los resultados. Cada librería utilizada respondió a una necesidad específica: Matplotlib permitió generar los gráficos estáticos incorporados en el informe; Bokeh facilitó la consulta interactiva de valores y cantidades de estudiantes mediante información emergente (tooltip); y PyGWalker permitió explorar relaciones entre variables y reconocer patrones sin necesidad de programar individualmente cada visualización. Entre los hallazgos identificados se encuentra la disminución de la satisfacción según la etapa de formación en las distintas áreas académicas. Por último, la publicación de los datos en Kaggle y del código en GitHub permite disponer de los recursos necesarios para reproducir el análisis en entornos como JupyterLab y Google Colab.
 
## 6. Bibliografía
 
Bokeh Development Team. (s. f.). *Bokeh documentation*. Recuperado el 18 de noviembre de 2026, de https://docs.bokeh.org/
 
Chacon, S., y Straub, B. (2014). *Pro Git* (2.ª ed.). Apress. https://git-scm.com/book
 
GitHub. (s. f.). *About repositories*. Recuperado el 18 de noviembre de 2026, de https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories
 
Google. (s. f.). *Welcome to Colab*. Recuperado el 18 de noviembre de 2026, de https://colab.research.google.com/
 
Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., … Oliphant, T. E. (2020). Array programming with NumPy. *Nature, 585*(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2
 
Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55
 
Kaggle. (s. f.). *kagglehub* [Software]. GitHub. Recuperado el 18 de noviembre de 2026, de https://github.com/Kaggle/kagglehub
 
Kanaries. (s. f.). *PyGWalker* [Software]. GitHub. Recuperado el 18 de noviembre de 2026, de https://github.com/Kanaries/pygwalker
 
Kluyver, T., Ragan-Kelley, B., Pérez, F., Granger, B., Bussonnier, M., Frederic, J., Kelley, K., Hamrick, J., Grout, J., Corlay, S., Ivanov, P., Avila, D., Abdalla, S., Willing, C., y Jupyter Development Team. (2016). Jupyter Notebooks – a publishing format for reproducible computational workflows. En F. Loizides y B. Schmidt (Eds.), *Positioning and power in academic publishing: Players, agents and agendas* (pp. 87–90). IOS Press. https://doi.org/10.3233/978-1-61499-649-1-87
 
McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a
 
Project Jupyter. (s. f.). *Project Jupyter*. Recuperado el 18 de noviembre de 2026, de https://jupyter.org/
 
Python Software Foundation. (s. f.-a). *Python documentation*. Recuperado el 18 de noviembre de 2026, de https://docs.python.org/3/
 
Python Software Foundation. (s. f.-b). *sqlite3 — DB-API 2.0 interface for SQLite databases*. Recuperado el 18 de noviembre de 2026, de https://docs.python.org/3/library/sqlite3.html
 
SQLite. (s. f.). *About SQLite*. Recuperado el 18 de noviembre de 2026, de https://www.sqlite.org/about.html
 
Sweeney, L. (2002). k-anonymity: A model for protecting privacy. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems, 10*(5), 557–570. https://doi.org/10.1142/S0218488502001648
 
The pandas development team. (s. f.). *pandas documentation*. Recuperado el 18 de noviembre de 2026, de https://pandas.pydata.org/docs/
 