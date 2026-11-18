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
 
La experiencia universitaria no se limita a las clases. También cuentan la claridad del plan de estudios, la relación con los docentes, los recursos disponibles, los servicios de bienestar y la atención en los trámites académicos. Saber cómo valoran los estudiantes cada uno de estos aspectos permite reconocer fortalezas y problemas que, de otro modo, quedarían repartidos entre miles de respuestas individuales. Por eso las encuestas de satisfacción son una fuente útil para el seguimiento y la mejora de la calidad educativa: recogen lo que no muestran los indicadores administrativos. Dos estudiantes con el mismo avance curricular pueden percibir de forma muy distinta la atención que reciben o el acceso a los servicios.
 
Este proyecto analiza la encuesta de satisfacción aplicada a los estudiantes de pregrado presencial de una universidad peruana en el semestre 2026-II. La encuesta original tenía 8 778 respuestas y 76 preguntas en escala de 1 a 5, además de datos de caracterización. Para trabajarla y reducir el riesgo de identificar a las personas, la información se depuró y se separó en dos fuentes: un archivo CSV con las valoraciones de satisfacción y una base de datos SQLite con el perfil de cada estudiante. El conjunto final tiene 8 756 registros y 22 variables.
 
El reto técnico está en relacionar información que viene en formatos distintos. El CSV reúne las calificaciones y SQLite guarda el perfil en dos tablas vinculadas. Como ambas fuentes comparten el identificador `id_encuestado`, es posible estudiar las dimensiones de satisfacción junto con el área de conocimiento o la etapa de la carrera, siempre que se compruebe que los registros se correspondan uno a uno.
 
El trabajo es descriptivo y exploratorio. Con Python, Pandas y consultas SQL se integran las dos fuentes, se construyen indicadores y se comparan la satisfacción entre dimensiones, áreas y perfiles de estudiantes. Los gráficos se hicieron con Matplotlib, Bokeh y PyGWalker. Todo el procedimiento está en un solo notebook, `satisfaccion_estudiantil.ipynb`, que corre igual en Jupyter Lab y en Google Colab porque descarga los datos desde Kaggle. No se entrena un modelo predictivo ni se atribuyen relaciones de causa: el resultado es una base reproducible sobre la que después se pueden plantear preguntas de investigación o herramientas de apoyo a la gestión universitaria.
 
El caso tiene también una dimensión ética. Las respuestas se refieren a servicios de la universidad y a situaciones académicas personales, por lo que la utilidad del análisis debe equilibrarse con una presentación prudente. Por eso se retiraron los datos que permitían identificar a una persona y el análisis se hace siempre por grupos. Los resultados deben leerse dentro del alcance de los datos y no como juicios sobre estudiantes, docentes o unidades académicas.
 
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
 
**1. Histograma de la satisfacción global (Matplotlib).** Cada barra cuenta cuántos estudiantes tienen una satisfacción global dentro de un tramo de 0,2 puntos. El promedio es 3,83 y la mediana 3,88. La mayoría está entre 3 y 5, y la última barra, la de 4,8 a 5, es la más alta del gráfico.
 
Esa última barra muestra que hay un grupo grande de estudiantes que califica casi todo con el máximo. Al otro lado, 1 163 estudiantes (13,3 %) tienen satisfacción baja, por debajo de 3, y una cuarta parte del total está por debajo de 3,34. El promedio de 3,83 junta a grupos muy distintos, por eso no basta con mirarlo solo.
 
![Histograma de la satisfacción global](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/01_histograma_satisfaccion.png)
 
**2. Promedio por dimensión (Matplotlib).** Ordena las 11 dimensiones de menor a mayor promedio. Arriba están el plan de estudios (3,97), los docentes (3,95), la evaluación del aprendizaje y la tutoría (3,91). Abajo están los procesos académicos (3,54), el comedor (3,58) y el bienestar universitario (3,73).
 
Lo que más valoran los estudiantes es lo académico: qué se enseña, quién enseña y cómo se evalúa. Lo que menos valoran son los servicios, sobre todo los trámites y el comedor. Estas dos dimensiones, además de tener los promedios más bajos, son las de opiniones más repartidas (desviación estándar de 1,05 y 1,07 en el resumen con `describe`): hay estudiantes muy conformes y otros muy disconformes. Las dimensiones del medio, de 3,86 a 3,91, están casi empatadas, así que su orden exacto dice poco.
 
![Promedio por dimensión](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/02_promedio_por_dimension.png)
 
**3. Mapa de calor por área y dimensión (Matplotlib).** Cada casilla es el promedio de una dimensión en un área, y el azul más oscuro indica mayor satisfacción. El valor más alto es 4,02 (plan de estudios y tutoría en Ciencias Económicas y Empresariales) y el más bajo, 3,42 (procesos académicos en Ciencias Biológicas y Agrarias).
 
Leído por columnas, procesos académicos, comedor y bienestar son las más claras en las cinco áreas: el problema de los servicios es de toda la universidad y no de un área. Leído por filas, Ciencias Biológicas y Agrarias tiene el promedio más bajo en 10 de las 11 dimensiones y Ciencias Económicas y Empresariales el más alto en todas. En lo académico las áreas se parecen mucho (en plan de estudios van de 3,90 a 4,02), mientras que en los servicios se separan más (en procesos académicos van de 3,42 a 3,75).
 
![Mapa de calor por área y dimensión](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/03_mapa_calor_area_dimension.png)
 
**4. Nivel de satisfacción según la etapa de la carrera (Matplotlib).** Cada barra es una etapa llevada al 100 % y está dividida en los tres niveles: baja (naranja), media (gris) y alta (azul). Tienen satisfacción baja el 10,0 % de los estudiantes de la etapa inicial, el 15,2 % de la intermedia y el 17,0 % de la final; satisfacción alta, el 46,2 %, el 40,1 % y el 39,2 %.
 
La parte gris casi no cambia: alrededor del 44 % en las tres etapas. Lo que cambia son los extremos. En la etapa inicial uno de cada diez estudiantes está insatisfecho y en la final casi uno de cada seis, mientras que los muy satisfechos bajan siete puntos. El cambio más grande ocurre entre la etapa inicial y la intermedia, el mismo momento en que sube la intención de desertar (gráfico 8). Como la encuesta es de un solo semestre, se comparan estudiantes distintos en cada etapa y no a los mismos estudiantes a lo largo de la carrera.
 
![Nivel de satisfacción según la etapa](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/04_niveles_etapa_carrera.png)
 
**5. Satisfacción según intención de desertar (Matplotlib).** Solo entran los 5 012 estudiantes que respondieron la pregunta sobre deserción, separados en dos grupos: 3 898 que no pensaron en dejar la carrera (azul) y 1 114 que sí lo pensaron (naranja). Para cada dimensión se calcula el promedio de cada grupo: se suman las notas de esa dimensión de todos los estudiantes del grupo y se dividen entre el número de estudiantes. Cada barra lleva su promedio escrito y las dimensiones están ordenadas de la diferencia más grande (arriba) a la más pequeña (abajo).
 
En las 11 dimensiones la barra naranja es más corta, con diferencias que van de 0,38 puntos en infraestructura (3,94 frente a 3,56) a 0,58 en procesos académicos (3,66 frente a 3,09; la diferencia se calcula antes de redondear los promedios). Quien pensó en desertar está menos conforme con todo, no con un solo aspecto. Las brechas más grandes están en procesos académicos y tutoría (3,99 frente a 3,45), es decir, en la atención administrativa y en el acompañamiento al estudiante. La más pequeña está en infraestructura; una posible lectura es que las aulas y los edificios son los mismos para todos, mientras que la atención y el acompañamiento dependen de la experiencia de cada estudiante.
 
![Satisfacción según intención de desertar](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/05_dimensiones_desercion.png)
 
**6. Dispersión entre docentes y evaluación del aprendizaje (Matplotlib).** Cada punto es un estudiante: en el eje horizontal está su nota a los docentes y en el vertical su nota a la evaluación del aprendizaje. Los puntos forman una franja angosta en diagonal, y la correlación de Pearson entre las dos dimensiones es 0,87.
 
Cuanto más angosta es la franja, más fuerte es la relación, y aquí es muy fuerte: el estudiante que califica bien a sus docentes casi siempre califica bien la forma en que lo evalúan, y al revés. Para el estudiante las dos cosas son prácticamente lo mismo, lo que vive en el aula. Por eso conviene analizar estas dos dimensiones juntas y no como temas separados.
 
![Dispersión docentes y evaluación](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/06_dispersion_docentes_evaluacion.png)
 
**7. Satisfacción global por área (Bokeh).** Una barra por área, ordenadas de mayor a menor; al pasar el cursor se ve el promedio y el número de estudiantes. Ciencias Económicas y Empresariales tiene 3,92 (572 estudiantes), Ingenierías y Arquitectura 3,87 (2 796), Ciencias de la Salud 3,83 (2 623), Ciencias Sociales y Humanidades 3,78 (1 927) y Ciencias Biológicas y Agrarias 3,73 (838).
 
En la escala de 1 a 5 las barras se ven casi iguales, y es lo correcto: entre la primera y la última área hay 0,19 puntos, menos de la mitad de la distancia entre la mejor y la peor dimensión (0,43). Pesa más el aspecto evaluado que el área del estudiante. El área con el promedio más alto es también la que tiene menos estudiantes, un dato que el *tooltip* ayuda a no perder de vista.
 
![Satisfacción global por área (Bokeh)](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/07_bokeh_satisfaccion_por_area.png)
 
**8. Porcentaje que pensó en desertar, por etapa (Bokeh).** Muestra qué porcentaje de los que respondieron la pregunta pensó en dejar la carrera: 19,8 % en la etapa inicial (386 de 1 947), 23,7 % en la intermedia (422 de 1 780) y 23,6 % en la final (299 de 1 265).
 
El aumento ocurre entre la etapa inicial (semestres I a IV) y la intermedia (V a VIII), y después se mantiene. Coincide con lo que muestra el gráfico 4: desde la etapa intermedia hay más estudiantes insatisfechos. Hay que leerlo con cuidado porque 3 744 estudiantes no respondieron esta pregunta; si ellos piensan distinto, los porcentajes cambiarían.
 
![Porcentaje que consideró desertar por etapa (Bokeh)](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/08_bokeh_desercion_por_etapa.png)
 
**9. Satisfacción por etapa y sexo (PyGWalker).** Para cada etapa muestra el promedio de hombres y mujeres. Según el resumen por etapa y sexo del notebook, en la etapa inicial los hombres tienen 3,96 y las mujeres 3,86; en la intermedia, 3,79 y 3,77; en la final, 3,75 y 3,72.
 
La satisfacción baja con la etapa igual en hombres y en mujeres, así que la caída no se explica por el sexo. La única diferencia visible está en la etapa inicial, donde los hombres empiezan una décima más arriba; desde la etapa intermedia los dos grupos quedan prácticamente iguales.
 
![PyGWalker: satisfacción por etapa y sexo](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/09_PyGWalker_grafico1.png)
 
**10. Proporción que pensó en desertar, por área (PyGWalker).** Cada barra es un área llevada al 100 %, solo con los estudiantes que respondieron la pregunta; la parte verde son los que sí pensaron en desertar. En Ciencias Biológicas y Agrarias la parte verde llega a cerca de un tercio; en Ciencias de la Salud y en Ciencias Económicas y Empresariales es la más corta, por debajo del 20 %.
 
El orden se parece al de la satisfacción del gráfico 7: el área menos satisfecha, Ciencias Biológicas y Agrarias, es la que más pensó en desertar, y la más satisfecha, Ciencias Económicas y Empresariales, de las que menos. Esto coincide con lo que el gráfico 5 muestra a nivel de estudiante: menos satisfacción y más intención de desertar suelen ir juntas.
 
![PyGWalker: deserción por área](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/10_PyGWalker_grafico2.png)
 
**11. Mapa de calor por área y etapa (PyGWalker).** Cada casilla es la satisfacción promedio de un área en una etapa; según la escala, amarillo es cerca de 4,0 y morado oscuro cerca de 3,6. La columna de la etapa inicial es naranja en cuatro de las cinco áreas, y la casilla más oscura es la etapa final de Ciencias Sociales y Humanidades.
 
Este gráfico muestra dónde se produce la caída por etapa del gráfico 4. En la mayoría de áreas la etapa inicial es la más satisfecha y los colores se oscurecen hacia la final; la caída más fuerte está en Ciencias Sociales y Humanidades. La excepción es Ciencias Económicas y Empresariales, donde la etapa final es la casilla más clara del gráfico. La caída, entonces, no ocurre igual en todas las áreas.
 
![PyGWalker: mapa de calor área y etapa](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/11_PyGWalker_grafico3.png)
 
**12. Satisfacción con las prácticas preprofesionales por área (PyGWalker).** Muestra el promedio de la dimensión de prácticas, solo entre los 1 866 estudiantes que las están haciendo. Todas las barras quedan cerca de 4 y la de Ciencias de la Salud es la única que pasa claramente esa línea.
 
Las prácticas tienen un promedio general de 4,01, más alto que cualquiera de las otras dimensiones, y casi no cambian entre áreas. Los estudiantes que ya están en contacto con el trabajo real están conformes con esa experiencia, en cualquier área.
 
![PyGWalker: prácticas por área](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/12_PyGWalker_grafico4.png)
 
## 5. Conclusiones
 
### 5.1 Sobre los resultados
 
1. **La satisfacción general es media-alta, pero no homogénea.** El promedio global es 3,83 sobre 5 y el 86,7 % de los estudiantes tiene satisfacción media o alta. Ese promedio reúne a un grupo grande que califica casi todo con el máximo y a 1 163 estudiantes (13,3 %) con satisfacción baja, que son los que más conviene seguir.
2. **Lo académico se valora mejor que los servicios.** El plan de estudios (3,97) y los docentes (3,95) son las dimensiones mejor calificadas. Los procesos académicos (3,54), el comedor (3,58) y el bienestar universitario (3,73) son las más bajas, y lo son en las cinco áreas. Las mejoras en estos servicios tendrían que plantearse para toda la universidad y no por área.
3. **Los estudiantes de etapas avanzadas están menos satisfechos.** El porcentaje con satisfacción baja pasa de 10,0 % en la etapa inicial a 17,0 % en la final, y el porcentaje que pensó en desertar sube de 19,8 % a cerca de 24 %. El cambio se da igual en hombres y mujeres, pero no en todas las áreas: es más fuerte en Ciencias Sociales y Humanidades y no aparece en Ciencias Económicas y Empresariales. Como la encuesta es de un solo semestre, se comparan grupos distintos de estudiantes y no se puede afirmar que un mismo estudiante pierda satisfacción con los años.
4. **Quienes pensaron en desertar están menos satisfechos con todo.** De los que respondieron, el 22,2 % (1 114 de 5 012) pensó en dejar la carrera, y este grupo califica más bajo las 11 dimensiones. Las diferencias más grandes están en procesos académicos y tutoría, dos servicios que la universidad gestiona directamente. Es una asociación descriptiva: los datos no permiten saber si la insatisfacción lleva a pensar en desertar o al revés.
5. **Entre áreas hay poca diferencia.** Los promedios globales van de 3,73 a 3,92, menos de la mitad de la distancia entre dimensiones. Ciencias Biológicas y Agrarias tiene la satisfacción más baja en casi todas las dimensiones y la mayor proporción de estudiantes que pensaron en desertar.
 
### 5.2 Sobre el proceso y las herramientas
 
6. El proyecto desarrolla una fase que todo trabajo con datos necesita antes de cualquier modelo: obtener información de fuentes distintas, comprobar su consistencia, transformarla y convertirla en resultados que se puedan interpretar. Tener el perfil de los estudiantes en SQLite, en dos tablas relacionadas, hizo que la propia base revisara los datos al cargarlos (llave foránea, restricciones `CHECK` y `foreign_key_check`). Desde Pandas se consultaron las dos tablas con `read_sql`, usando `JOIN`, `GROUP BY` y una consulta con parámetro, y al unir el CSV con la base se comparó el número de filas antes y después para asegurar que no se perdiera ni se repitiera ningún estudiante.
7. Cada librería de gráficos cumplió una función distinta. Matplotlib sirvió para las imágenes de este informe; Bokeh, para consultar con el cursor el valor exacto y el número de estudiantes de cada barra; PyGWalker, para cruzar variables sin programar cada gráfico y encontrar patrones como la caída por etapa en cada área. Publicar los datos en Kaggle y el código en GitHub hace que el análisis se pueda repetir completo en Jupyter Lab o en Google Colab.
 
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
 