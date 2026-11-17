# Satisfacción estudiantil: Pandas, SQLite, Matplotlib, Bokeh y PyGWalker

**Maestría en Inteligencia Artificial Aplicada · Herramientas para Inteligencia Artificial · Trabajo final**
**Autores:** Rodrigo Santillana y Wilbert Zevallos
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

Cada semestre las universidades encuestan a sus estudiantes para saber qué opinan de la enseñanza, los servicios y la infraestructura. Las respuestas salen del formulario en un archivo, y los datos de cada estudiante (área, semestre, procedencia) están guardados en otra base. Para analizarlas primero hay que unir las dos fuentes por un identificador y revisar que no se pierda ningún registro.

En este proyecto usamos la encuesta de satisfacción de pregrado presencial del semestre 2026-II de una universidad peruana. Después de anonimizarla quedaron 8 756 estudiantes. Trabajamos con dos fuentes: un archivo CSV con las respuestas, agrupadas en doce dimensiones, y una base de datos SQLite con el perfil de cada estudiante en dos tablas relacionadas (`area_conocimiento` y `estudiante`). Las unimos por `id_encuestado` en un solo DataFrame de Pandas y con esa tabla buscamos responder tres preguntas:

1. ¿Qué aspectos de la universidad tienen mayor y menor satisfacción?
2. ¿Cambia la satisfacción según el área de conocimiento y la etapa de la carrera?
3. ¿En qué se diferencian los estudiantes que han pensado en dejar sus estudios de los que no?

Primero creamos y cargamos la base de datos, luego la consultamos con SQL, unimos las dos fuentes, calculamos nuevas columnas, exploramos los datos, hicimos los gráficos y guardamos el dataset final. Todo está en un solo notebook, `satisfaccion_estudiantil.ipynb`, que corre igual en Jupyter Lab y en Google Colab porque descarga los datos desde Kaggle. Para los gráficos usamos Matplotlib, Bokeh y PyGWalker.

Además de describir la satisfacción, queríamos dejar una base unida y limpia que más adelante sirva para hacer seguimiento a la satisfacción de cada semestre o para estudiar con más datos la intención de desertar.

## 2. Marco teórico de las tecnologías y librerías usadas

**Python.** Lenguaje de programación de uso general. En análisis de datos se usa mucho porque su sintaxis es sencilla y tiene librerías para leer, transformar y graficar datos (Python Software Foundation, s. f.-a). Todo el proyecto está hecho en Python.

**Jupyter Lab y Google Colab.** Un notebook junta en un mismo documento el código, sus resultados y el texto, así cualquiera puede repetir el análisis paso a paso (Kluyver et al., 2016). Jupyter Lab se instala en la computadora y Google Colab funciona en la nube sin instalar nada (Google, s. f.). Quisimos que el mismo archivo funcionara en los dos, y por eso el notebook no lee los datos de una carpeta de la computadora sino que los descarga al empezar.

**Kaggle y kagglehub.** Kaggle es una plataforma donde se publican datasets. Con la librería `kagglehub` se descarga un dataset público en una sola línea, y los archivos quedan guardados para las siguientes ejecuciones (Kaggle, s. f.). Subimos ahí los tres archivos de entrada (Santillana, 2026) y el notebook los descarga con `kagglehub.dataset_download`.

**Pandas.** Librería para trabajar con tablas. Su estructura principal es el DataFrame, que ordena los datos en filas y columnas con nombre y tipo (McKinney, 2010). Usamos `read_csv` para leer el CSV, `read_sql` para pasar a un DataFrame el resultado de cada consulta SQL, `merge` para unir los dos datasets, `groupby` y `agg` para los resúmenes, `apply` para clasificar a cada estudiante y `to_csv` para guardar el dataset final (The pandas development team, s. f.).

**NumPy.** Librería de cálculo con arreglos numéricos; Pandas está construida sobre ella (Harris et al., 2020). La usamos en dos lugares: `np.where` para crear una columna de 1 y 0, y `np.arange` para ubicar las barras de un gráfico agrupado.

**Bases de datos relacionales, SQL, SQLite y sqlite3.** En una base de datos relacional la información se guarda en tablas. Cada tabla tiene una llave primaria, que identifica cada fila sin repetirse, y puede tener llaves foráneas, que apuntan a la llave primaria de otra tabla e impiden que quede un registro sin su par. Con SQL se crean las tablas (`CREATE TABLE`), se cargan los datos (`INSERT`) y se consultan (`SELECT`, `JOIN`, `WHERE`, `GROUP BY`). SQLite guarda toda la base en un solo archivo y no necesita servidor (SQLite, s. f.), lo que nos permitió subirla al repositorio y usarla en Colab sin configurar nada. El módulo `sqlite3`, que viene con Python, conecta el notebook con ese archivo (Python Software Foundation, s. f.-b).

**Matplotlib.** Librería para gráficos estáticos: histogramas, barras, cajas, dispersión y mapas de calor (Hunter, 2007). La usamos para seis gráficos y los guardamos como imágenes PNG para ponerlos en esta wiki.

**Bokeh.** Librería para gráficos interactivos que se ven en el navegador o en el notebook (Bokeh Development Team, s. f.). Toma los datos de un `ColumnDataSource` y, al pasar el cursor sobre el gráfico, puede mostrar más información (*tooltips*). La usamos para dos gráficos de barras en los que queríamos ver el valor exacto y cuántos estudiantes hay detrás de cada barra.

**PyGWalker.** Librería que abre un DataFrame de Pandas dentro del notebook en una pantalla parecida a Tableau: se arrastran las columnas a los ejes, al color o a los filtros y el gráfico se arma solo (Kanaries Data, s. f.). La configuración de los gráficos se puede guardar en un archivo JSON y volver a cargar. Hicimos cuatro gráficos con esta librería y guardamos su configuración en `graficos_pygwalker.json`.

**Git y GitHub.** Git guarda el historial de cambios de los archivos de un proyecto. GitHub publica esos repositorios en la web y trae una wiki para documentarlos (Chacon y Straub, 2014). En nuestro repositorio están los datasets, los archivos SQL, el notebook, el dataset final, las imágenes de los gráficos y esta wiki.

## 3. Descripción del dataset usado

La encuesta original tenía 8 778 respuestas, 76 preguntas en escala de 1 a 5 y datos personales de los estudiantes. Como tiene información de personas y del funcionamiento de la universidad, la anonimizamos antes de usarla (ver el paso 4.0). Quedaron **8 756 estudiantes**, separados en dos datasets que tienen en común la columna `id_encuestado`.

### 3.1 Dataset 1: `data/respuestas_encuesta.csv` (archivo CSV)

Tiene 8 756 filas, una por estudiante, y 15 columnas. Son las respuestas de la encuesta, ya anonimizadas y publicadas en Kaggle.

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
| `realiza_practicas` | str | Si el estudiante está haciendo prácticas (`Si`: 1 866; `No`: 6 890) | - | 0 |
| `considero_desertar` | str | Si alguna vez pensó en dejar la carrera (`Si`: 1 114; `No`: 3 898) | - | 3 744 |

Cada dimensión es el promedio, de 1 a 5, de las preguntas que la forman, y 5 es la mayor satisfacción. Entre las doce suman las 76 preguntas de la encuesta original.

**Datos faltantes.** No rellenamos ningún vacío. Cada uno tiene una razón, y poner un valor inventado cambiaría lo que mide la columna:

- `practicas_preprofesionales`: solo la califican los 1 866 estudiantes que hacen prácticas. Los 6 890 vacíos son exactamente los que tienen `realiza_practicas = "No"`, y por eso esta dimensión no entra en la satisfacción global.
- `procesos_academicos`: 342 estudiantes marcaron "No utilizó" en todos los trámites, así que no tienen calificación.
- `considero_desertar`: 3 744 estudiantes (42,8 %) no respondieron. Los porcentajes de deserción los calculamos sobre los 5 012 que sí respondieron, y así lo indicamos en cada resultado.

### 3.2 Dataset 2: `data/encuesta.db` (base de datos SQLite)

La base tiene dos tablas con una relación de uno a muchos: un área de conocimiento tiene muchos estudiantes y cada estudiante pertenece a una sola área. El notebook la crea con `sql/01_crear_tablas.sql` y la llena con `sql/02_insertar_datos.sql`.

```
area_conocimiento (1) ──────< (N) estudiante
   id_area  PK                    id_encuestado  PK
   nombre_area                    sexo, rango_edad, etapa_carrera, es_foraneo
                                  id_area  FK → area_conocimiento.id_area
```

**Tabla `area_conocimiento`** (5 filas)

| Atributo | Tipo SQL | Restricciones | Descripción |
|---|---|---|---|
| `id_area` | INTEGER | PRIMARY KEY | Código del área (1 a 5) |
| `nombre_area` | TEXT | NOT NULL, UNIQUE | Ciencias de la Salud; Ingenierías y Arquitectura; Ciencias Biológicas y Agrarias; Ciencias Sociales y Humanidades; Ciencias Económicas y Empresariales |

Estas cinco áreas reemplazan a los 34 programas de estudio de la encuesta original.

**Tabla `estudiante`** (8 756 filas)

| Atributo | Tipo SQL | Restricciones | Valores y frecuencias |
|---|---|---|---|
| `id_encuestado` | INTEGER | PRIMARY KEY | 1 a 8 756 |
| `sexo` | TEXT | NOT NULL, CHECK | Mujer 4 892; Hombre 3 864 |
| `rango_edad` | TEXT | NOT NULL, CHECK | 18 o menos 1 915; 19 a 21 3 756; 22 a 24 1 949; 25 o más 1 070; No especificado 66 |
| `etapa_carrera` | TEXT | NOT NULL, CHECK | Inicial (semestres I a IV) 3 949; Intermedia (V a VIII) 2 989; Final (IX en adelante) 1 778; No especificado 40 |
| `es_foraneo` | TEXT | NOT NULL, CHECK | Si 2 702; No 6 054 (si viene de otra ciudad) |
| `id_area` | INTEGER | NOT NULL, FOREIGN KEY | Ingenierías y Arquitectura 2 796; Ciencias de la Salud 2 623; Ciencias Sociales y Humanidades 1 927; Ciencias Biológicas y Agrarias 838; Ciencias Económicas y Empresariales 572 |

El valor `No especificado` (66 edades y 40 etapas) viene de la anonimización del paso 4.0; no es un error de carga. Los `CHECK` no dejan ingresar valores fuera de esas listas, y el índice `idx_estudiante_area` hace más rápidas las consultas que unen las dos tablas.

### 3.3 Dataset final: `data/dataset_final.csv`

Es la unión del Dataset 1 con el resultado de la consulta `JOIN` a la base de datos (Dataset 2). La hicimos con `pd.merge(respuestas, perfil, on="id_encuestado")`, que por defecto solo deja los estudiantes que están en las dos tablas. Como las tres tienen 8 756 filas, no se quedó ningún estudiante fuera.

| | Filas | Columnas |
|---|---|---|
| Dataset 1 (CSV) | 8 756 | 15 |
| Dataset 2 (consulta `JOIN` a SQLite) | 8 756 | 6 |
| Unión con `merge` | 8 756 | 20 |
| Dataset final (con columnas calculadas) | 8 756 | 22 |

En el dataset final aparece el nombre del área en lugar de su código, y hay dos columnas que calculamos en el notebook:

| Columna | Tipo | Cálculo |
|---|---|---|
| `satisfaccion_global` | float64 | Promedio de las 11 dimensiones que califica todo estudiante (sin prácticas preprofesionales), redondeado a 2 decimales. En los 342 estudiantes sin `procesos_academicos` es el promedio de las otras 10, porque `mean` no toma en cuenta los vacíos. |
| `nivel_satisfaccion` | str | Alta (4 o más), Media (de 3 a menos de 4) y Baja (menos de 3) |

## 4. Descripción de los pasos realizados en el proyecto

### 4.0 Anonimización (antes del notebook)

Antes de publicar los datos los anonimizamos con un script aparte. Ese script no está en el repositorio porque trabaja con la encuesta original.

- Eliminamos el nombre, las fechas y horas de respuesta, la ciudad y la universidad de procedencia, los datos de discapacidad y los comentarios de texto libre.
- Agrupamos las 76 preguntas en 12 dimensiones, la edad en 4 rangos, el semestre en 3 etapas y los 34 programas en 5 áreas.
- Cambiamos el identificador del formulario por un número al azar.
- Aplicamos k-anonimato con k = 5 (Sweeney, 2002) sobre cinco datos: área, sexo, rango de edad, etapa y procedencia. Donde un grupo tenía menos de 5 estudiantes borramos el rango de edad o la etapa (`No especificado`), y retiramos 19 respuestas que aun así quedaban en grupos pequeños. También quitamos 3 envíos duplicados (8 778 − 22 = 8 756).

Así salieron los tres archivos de entrada. En la base publicada revisamos que las 194 combinaciones de esos cinco datos tienen 5 estudiantes o más. El k-anonimato protege solo frente a esos cinco datos; si se cruzan con otras columnas del CSV ya no se cumple, así que no debe leerse como una garantía total de anonimato.

### Pasos del notebook `satisfaccion_estudiantil.ipynb`

**Paso 1. Librerías y descarga de los datos.** Instalamos `kagglehub` y `pygwalker`, importamos las librerías y descargamos los tres archivos: `respuestas_encuesta.csv`, `01_crear_tablas.sql` y `02_insertar_datos.sql`. También creamos las carpetas `data` e `img`, donde se guardan la base, el dataset final y los gráficos.

```python
ruta = kagglehub.dataset_download("rodrisantillana/encuesta-satisfaccion-estudiantil")
```

**Paso 2. Dataset 1 (CSV).** Leímos el CSV con `pd.read_csv` y revisamos su tamaño (8 756 × 15), sus columnas, sus tipos de dato, el resumen con `describe` y los vacíos con `isna().sum()`. Aquí aparecieron los tres casos de datos faltantes del punto 3.1.

**Paso 3. Dataset 2 (SQLite).**

- **3.1 Crear la base.** Creamos `data/encuesta.db` con `sqlite3.connect`, leímos `01_crear_tablas.sql` y lo ejecutamos con `executescript`. El script activa las llaves foráneas (`PRAGMA foreign_keys = ON`), borra las tablas si ya existían y crea las dos tablas con sus llaves y restricciones. Con `sqlite_master` comprobamos que las dos tablas se crearon.
- **3.2 Ingresar los datos.** Ejecutamos `02_insertar_datos.sql`: primero las 5 áreas y después los 8 756 estudiantes, en bloques de 500 filas por cada `INSERT`. Las áreas van primero porque la llave foránea no acepta un estudiante cuya área todavía no existe.
- **3.3 Comprobar la carga.** Contamos 5 áreas y 8 756 estudiantes, consultamos cada tabla por separado (`SELECT * FROM area_conocimiento` y `SELECT * FROM estudiante`) y ejecutamos `PRAGMA foreign_key_check`. No devolvió ninguna fila, lo que quiere decir que todos los estudiantes tienen un área válida.
- **3.4 Consulta a las dos tablas.** Con un `JOIN` trajimos a cada estudiante con el nombre de su área. Ese DataFrame es el Dataset 2.

```python
consulta = """
SELECT e.id_encuestado, e.sexo, e.rango_edad, e.etapa_carrera, e.es_foraneo, a.nombre_area
FROM estudiante AS e
JOIN area_conocimiento AS a ON a.id_area = e.id_area
"""
perfil = pd.read_sql(consulta, conexion)
```

- **3.5 Otras consultas.** Contamos los estudiantes por área con `GROUP BY` y `COUNT` (de 2 796 en Ingenierías y Arquitectura a 572 en Ciencias Económicas y Empresariales). También buscamos los estudiantes foráneos de un área que se pasa como parámetro (`WHERE a.nombre_area = ?`); para Ciencias de la Salud fueron 816. Pasamos el área como parámetro, en vez de escribirla dentro de la consulta, para evitar problemas con las comillas y la inyección de SQL. Las seis consultas del notebook están juntas en `sql/03_consultas.sql`.

**Paso 4. Unión de los dos datasets.** Unimos las respuestas y el perfil con `pd.merge(respuestas, perfil, on="id_encuestado")`. Antes de unir teníamos (8 756, 15) y (8 756, 6), y después (8 756, 20): ningún estudiante se perdió ni se repitió.

**Paso 5. Columnas nuevas.** Calculamos `satisfaccion_global` y, con una función nuestra aplicada fila por fila con `apply`, la clasificamos en `nivel_satisfaccion`.

```python
datos["satisfaccion_global"] = datos[dimensiones].mean(axis=1).round(2)
datos["nivel_satisfaccion"] = datos.apply(calcular_nivel, axis=1)
```

**Paso 6. Exploración.** Revisamos los datos con `describe` y `value_counts`, filtramos con dos condiciones a la vez (estudiantes con satisfacción baja en la etapa final) y agrupamos con `groupby` por área, por etapa y sexo, y por área y dimensión. Con esta última tabla, de 5 áreas por 11 dimensiones, hicimos el mapa de calor.

**Paso 7. Dataset final.** Guardamos la tabla unida en `data/dataset_final.csv` (8 756 × 22) con `to_csv`.

**Paso 8. Gráficos con Matplotlib.** Hicimos seis gráficos y los guardamos como PNG en `img/` con `savefig`.

**Paso 9. Gráficos con Bokeh.** Hicimos dos gráficos de barras interactivos con *tooltips*. Para cada uno armamos primero una tabla resumen y la pasamos a un `ColumnDataSource`.

**Paso 10. Exploración con PyGWalker.** Abrimos el dataset final en PyGWalker con `pyg.walk` y cargamos la configuración de cuatro gráficos desde `graficos_pygwalker.json`. Antes cambiamos el nombre de las etapas a "1. Inicial", "2. Intermedia" y "3. Final" para que salgan en orden. En celdas de texto del notebook dejamos los pasos para armar cada gráfico arrastrando las columnas.

### 4.1. Descripción de las visualizaciones generadas

Los gráficos de Matplotlib son imágenes estáticas. Los de Bokeh y PyGWalker son interactivos: aquí van capturas, y para usarlos hay que ejecutar el notebook.

**1. Histograma de la satisfacción global (Matplotlib).** Cada barra cuenta cuántos estudiantes tienen una satisfacción global dentro de un tramo de 0,2 puntos. El promedio es 3,83 y la barra regular más alta está entre 3,8 y 4,0 (1 010 estudiantes). La última barra, entre 4,8 y 5, es la más alta de todas, con 1 097 estudiantes (12,5 %): de ellos, 469 tienen exactamente 5, es decir, pusieron 5 en todo lo que respondieron, y los otros 628 están entre 4,81 y 4,99.

En la práctica hay dos grupos: la mayoría, que califica alrededor de 4, y un grupo muy satisfecho que pone casi el máximo en todo. Al otro lado, 1 163 estudiantes están por debajo de 3 y 171 por debajo de 2. El promedio de 3,83 junta a todos estos grupos, por eso conviene mirar también cuántos están en cada extremo.

![Histograma de la satisfacción global](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/01_histograma_satisfaccion.png)

**2. Promedio por dimensión (Matplotlib).** Ordena las 11 dimensiones de menor a mayor promedio. Arriba están el plan de estudios (3,97), los docentes (3,95), la evaluación del aprendizaje y la tutoría (3,91). Abajo están los procesos académicos (3,54), el comedor (3,58) y el bienestar universitario (3,73).

Lo que más valoran los estudiantes es lo académico: qué se enseña, quién enseña y cómo se evalúa. Lo que menos valoran son los servicios de apoyo, sobre todo los trámites y el comedor. Entre la primera y la última dimensión hay 0,43 puntos. Las dimensiones del medio (de 3,86 a 3,91) están casi empatadas, así que su orden exacto no dice mucho; lo que sí se distingue con claridad son los dos extremos.

![Promedio por dimensión](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/02_promedio_por_dimension.png)

**3. Mapa de calor por área y dimensión (Matplotlib).** Cada casilla es el promedio de una dimensión en un área, y el azul más oscuro indica mayor satisfacción. El valor más alto es 4,02 (plan de estudios y tutoría en Ciencias Económicas y Empresariales) y el más bajo, 3,42 (procesos académicos en Ciencias Biológicas y Agrarias).

Leído por columnas, procesos académicos, comedor y bienestar son las más claras en las cinco áreas: el problema de los servicios es de toda la universidad y no de un área. Leído por filas, Ciencias Biológicas y Agrarias tiene el promedio más bajo en 10 de las 11 dimensiones. Además, en lo académico las áreas se parecen mucho (en plan de estudios se diferencian solo 0,12 puntos), mientras que en servicios se separan más (en procesos académicos, 0,32).

![Mapa de calor por área y dimensión](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/03_mapa_calor_area_dimension.png)

**4. Diagrama de cajas por etapa de la carrera (Matplotlib).** Cada caja muestra dónde está la mitad central de los estudiantes de esa etapa; la línea naranja es la mediana y los puntos sueltos son casos muy bajos. La mediana baja de 3,94 en la etapa inicial a 3,83 en la intermedia y 3,79 en la final.

Lo más claro no está en la mediana sino en la parte baja de la caja. El borde superior casi no se mueve (de 4,43 a 4,29), pero el inferior baja de 3,46 a 3,17, y el porcentaje de estudiantes con satisfacción menor a 3 pasa de 10,0 % en la etapa inicial a 15,2 % en la intermedia y 17,0 % en la final. No es que todos estén menos satisfechos: lo que crece es el grupo de insatisfechos. Como la encuesta es de un solo semestre, se comparan estudiantes distintos en cada etapa.

![Diagrama de cajas por etapa](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/04_cajas_etapa_carrera.png)

**5. Satisfacción según intención de desertar (Matplotlib).** Compara, dimensión por dimensión, a los 3 898 estudiantes que no pensaron en dejar la carrera (azul) con los 1 114 que sí lo pensaron (naranja). En las 11 dimensiones la barra naranja es más corta, con diferencias que van de 0,38 puntos en infraestructura a 0,58 en procesos académicos.

El que pensó en desertar está menos conforme con todo, no con un solo aspecto. Las brechas más grandes están en procesos académicos (3,09 frente a 3,66) y tutoría (3,45 frente a 3,99), es decir, en la atención administrativa y en el acompañamiento al estudiante, y la más pequeña en infraestructura. Visto desde el otro lado, entre los estudiantes con satisfacción baja el 43,7 % pensó en desertar, frente al 13,4 % de los que tienen satisfacción alta. El gráfico muestra que ambas cosas van juntas, pero no cuál causa a cuál.

![Satisfacción según intención de desertar](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/05_dimensiones_desercion.png)

**6. Dispersión entre docentes y evaluación del aprendizaje (Matplotlib).** Cada punto es un estudiante: en el eje horizontal su nota a los docentes y en el vertical su nota a la evaluación del aprendizaje. Los puntos forman una franja en diagonal, la correlación es 0,87 y el 83 % de los estudiantes da a ambas dimensiones notas que no se diferencian en más de medio punto.

Es el par de dimensiones más relacionado de toda la encuesta. Para el estudiante, el docente y la forma en que lo evalúa son prácticamente lo mismo: lo que vive en el aula. En cambio, el comedor es la dimensión que menos se relaciona con las académicas (0,52 con el plan de estudios): los servicios se califican por separado de la enseñanza.

![Dispersión docentes y evaluación](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/06_dispersion_docentes_evaluacion.png)

**7. Satisfacción global por área (Bokeh).** Una barra por área, ordenadas de mayor a menor; al pasar el cursor se ve el promedio y el número de estudiantes. Ciencias Económicas y Empresariales tiene 3,92 (572 estudiantes), Ingenierías y Arquitectura 3,87 (2 796), Ciencias de la Salud 3,83 (2 623), Ciencias Sociales y Humanidades 3,78 (1 927) y Ciencias Biológicas y Agrarias 3,73 (838).

En una escala de 1 a 5 las barras se ven casi iguales, y es correcto: entre la primera y la última área hay solo 0,19 puntos, menos de la mitad de la distancia entre la mejor y la peor dimensión. Pesa más qué aspecto se evalúa que el área del estudiante. Aun así, Ciencias Biológicas y Agrarias tiene la mayor proporción de estudiantes con satisfacción baja (15,4 %, frente a 11,0 % en Ciencias Económicas y Empresariales).

![Satisfacción global por área (Bokeh)](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/07_bokeh_satisfaccion_por_area.png)

**8. Porcentaje que pensó en desertar, por etapa (Bokeh).** Muestra qué porcentaje de los que respondieron la pregunta pensó en dejar la carrera: 19,8 % en la etapa inicial (386 de 1 947), 23,7 % en la intermedia (422 de 1 780) y 23,6 % en la final (299 de 1 265).

El aumento ocurre entre la etapa inicial (semestres I a IV) y la intermedia (V a VIII), y después se mantiene. Esto coincide con la caída de la satisfacción del gráfico 4. Hay que leerlo con cuidado porque la pregunta la respondió el 49 % de los estudiantes de la etapa inicial y el 71 % de la final; si los que no respondieron piensan distinto, los porcentajes cambiarían.

![Porcentaje que consideró desertar por etapa (Bokeh)](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/08_bokeh_desercion_por_etapa.png)

**9. Satisfacción por etapa y sexo (PyGWalker).** Para cada etapa muestra el promedio de hombres y mujeres. En la etapa inicial los hombres tienen 3,96 y las mujeres 3,86; en la intermedia, 3,79 y 3,77; en la final, 3,75 y 3,72.

La caída por etapa se da igual en hombres y en mujeres, así que no la explica el sexo. La única diferencia que se nota está en la etapa inicial, donde los hombres empiezan una décima más arriba; desde la etapa intermedia los dos grupos quedan prácticamente iguales.

![PyGWalker: satisfacción por etapa y sexo](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/09_PyGWalker_grafico1.png)

**10. Proporción que pensó en desertar, por área (PyGWalker).** Cada barra es un área llevada al 100 %; la parte verde son los que sí pensaron en desertar. Ciencias Biológicas y Agrarias tiene 31,9 % (90 de 282), Ciencias Sociales y Humanidades 24,1 %, Ingenierías y Arquitectura 23,4 %, Ciencias de la Salud 18,9 % y Ciencias Económicas y Empresariales 18,4 %.

El orden se parece al de la satisfacción: el área menos satisfecha (Biológicas y Agrarias) es la que más pensó en desertar, y la más satisfecha (Económicas y Empresariales), la que menos. Pero en Biológicas y Agrarias solo respondió la pregunta un tercio de los estudiantes, frente a la mitad o más en las demás áreas, por lo que su 31,9 % es la cifra menos segura del gráfico.

![PyGWalker: deserción por área](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/10_PyGWalker_grafico2.png)

**11. Mapa de calor por área y etapa (PyGWalker).** Cada casilla es la satisfacción promedio de un área en una etapa; amarillo es más alto y morado más bajo. El valor más alto es la etapa final de Ciencias Económicas y Empresariales (4,04, con 107 estudiantes) y el más bajo, la etapa final de Ciencias Sociales y Humanidades (3,61, con 442).

Este gráfico permite ver dónde ocurre la caída por etapa del gráfico 4. Entre la etapa inicial y la final, Ciencias Sociales y Humanidades baja 0,28 puntos, Ingenierías y Arquitectura 0,20 y Ciencias de la Salud 0,16, mientras que Ciencias Biológicas y Agrarias casi no cambia y Ciencias Económicas y Empresariales sube. La caída general la explican sobre todo tres áreas, y la que más pierde es Ciencias Sociales y Humanidades.

![PyGWalker: mapa de calor área y etapa](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/11_PyGWalker_grafico3.png)

**12. Satisfacción con las prácticas preprofesionales por área (PyGWalker).** Muestra el promedio de la dimensión de prácticas, solo entre los 1 866 estudiantes que las están haciendo. Ciencias de la Salud tiene 4,10 (877 estudiantes), Ciencias Biológicas y Agrarias 3,96 (177), Ciencias Económicas y Empresariales 3,96 (84), Ciencias Sociales y Humanidades 3,94 (531) e Ingenierías y Arquitectura 3,91 (197).

Las prácticas tienen un promedio de 4,01, más alto que cualquiera de las otras dimensiones, y entre áreas las diferencias son pequeñas. Ciencias de la Salud reúne casi la mitad de los practicantes y es donde mejor se califican. En Ingenierías y Arquitectura solo el 7 % de los estudiantes hace prácticas, así que su promedio representa a un grupo pequeño.

![PyGWalker: prácticas por área](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/12_PyGWalker_grafico4.png)

## 5. Conclusiones

**Sobre los resultados**

1. **La satisfacción general es media-alta.** El promedio global es 3,83 sobre 5 y el 86,7 % de los estudiantes tiene satisfacción media o alta. Los 1 163 estudiantes con satisfacción baja (13,3 %) son el grupo al que más convendría hacer seguimiento.
2. **Lo académico se valora mejor que los servicios.** Las dimensiones mejor calificadas son el plan de estudios (3,97) y los docentes (3,95). Las más bajas son los procesos académicos (3,54), el comedor (3,58) y el bienestar universitario (3,73), y se repiten como las más bajas en las cinco áreas. Por eso, las mejoras en estos servicios tendrían que plantearse para toda la universidad y no por área.
3. **Los estudiantes de etapas avanzadas están menos satisfechos.** El promedio pasa de 3,91 en la etapa inicial a 3,73 en la final, y el porcentaje que pensó en desertar sube de 19,8 % a cerca de 24 %. Como la encuesta es de un solo semestre, estamos comparando grupos distintos de estudiantes; no sabemos si un mismo estudiante pierde satisfacción con los años.
4. **Quienes pensaron en desertar están menos satisfechos con todo.** De los que respondieron, el 22,2 % pensó en dejar la carrera, y su satisfacción global es 3,43 frente a 3,92 del resto. Las diferencias más grandes están en procesos académicos y tutoría, dos servicios que la universidad maneja directamente. Esto muestra que las dos cosas van juntas, pero no que una cause la otra.
5. **Entre áreas hay poca diferencia.** Los promedios van de 3,73 a 3,92. Ciencias Biológicas y Agrarias tiene la satisfacción más baja y el mayor porcentaje de estudiantes que pensaron en desertar, pero también es el área donde menos respondieron esa pregunta.

**Sobre las herramientas**

6. Tener el perfil de los estudiantes en SQLite, en dos tablas relacionadas, hizo que la misma base revisara los datos al cargarlos: la llave foránea, los `CHECK` y el `foreign_key_check` nos avisaban de cualquier registro mal ingresado. Desde Pandas consultamos las dos tablas con `read_sql`, usando `JOIN`, `GROUP BY` y una consulta con parámetro. Al unir el CSV y la base con `pd.merge`, comparamos el número de filas antes y después para asegurarnos de no perder estudiantes.
7. Cada librería de gráficos nos sirvió para algo distinto. Matplotlib, para las imágenes de este informe; Bokeh, para ver con el cursor el valor exacto y el número de estudiantes; PyGWalker, para cruzar variables sin escribir el código de cada gráfico. Al subir los datos a Kaggle y descargarlos con `kagglehub`, el mismo notebook funciona en Jupyter Lab y en Google Colab sin cambiar nada.

**Limitaciones**

8. La pregunta sobre deserción tiene 42,8 % de vacíos, y la proporción de quienes respondieron cambia por etapa (de 49 % a 71 %) y por área (de 34 % a 68 %). Los porcentajes de deserción solo hablan de quienes respondieron. Para anonimizar agrupamos las preguntas en dimensiones y los programas en áreas, y eso no permite analizar preguntas o carreras específicas. Además, el análisis es descriptivo: no aplicamos pruebas estadísticas para saber si las diferencias entre grupos son significativas.

**Trabajo futuro**

9. Con la base unida se pueden plantear dos proyectos que no forman parte de este trabajo. El primero es un tablero que muestre cada semestre la satisfacción por dimensión y por área. El segundo es un modelo de alerta temprana que estime qué estudiantes podrían estar pensando en desertar a partir de su perfil y de sus calificaciones. Para ese modelo primero habría que resolver el problema de los estudiantes que no respondieron la pregunta de deserción, y contar con datos de varios semestres para comprobarlo con deserciones reales y no solo con la intención que declaran.

## 6. Bibliografía

Bokeh Development Team. (s. f.). *Bokeh documentation*. Recuperado el 17 de noviembre de 2026, de https://docs.bokeh.org/

Chacon, S., y Straub, B. (2014). *Pro Git* (2.ª ed.). Apress. https://git-scm.com/book

Google. (s. f.). *Google Colaboratory*. Recuperado el 17 de noviembre de 2026, de https://colab.research.google.com/

Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., … Oliphant, T. E. (2020). Array programming with NumPy. *Nature, 585*(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Kaggle. (s. f.). *kagglehub* [Software]. GitHub. Recuperado el 17 de noviembre de 2026, de https://github.com/Kaggle/kagglehub

Kanaries Data. (s. f.). *PyGWalker* [Software]. GitHub. Recuperado el 17 de noviembre de 2026, de https://github.com/Kanaries/pygwalker

Kluyver, T., Ragan-Kelley, B., Pérez, F., Granger, B., Bussonnier, M., Frederic, J., Kelley, K., Hamrick, J., Grout, J., Corlay, S., Ivanov, P., Avila, D., Abdalla, S., Willing, C., y Jupyter Development Team. (2016). Jupyter Notebooks – a publishing format for reproducible computational workflows. En F. Loizides y B. Schmidt (Eds.), *Positioning and power in academic publishing: Players, agents and agendas* (pp. 87–90). IOS Press. https://doi.org/10.3233/978-1-61499-649-1-87

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Python Software Foundation. (s. f.-a). *The Python tutorial*. Recuperado el 17 de noviembre de 2026, de https://docs.python.org/3/tutorial/

Python Software Foundation. (s. f.-b). *sqlite3 — DB-API 2.0 interface for SQLite databases*. Recuperado el 17 de noviembre de 2026, de https://docs.python.org/3/library/sqlite3.html

Santillana, R. (2026). *Encuesta de satisfacción estudiantil* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/rodrisantillana/encuesta-satisfaccion-estudiantil

SQLite. (s. f.). *SQLite documentation*. Recuperado el 17 de noviembre de 2026, de https://www.sqlite.org/docs.html

Sweeney, L. (2002). k-anonymity: A model for protecting privacy. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems, 10*(5), 557–570. https://doi.org/10.1142/S0218488502001648

The pandas development team. (s. f.). *pandas documentation*. Recuperado el 17 de noviembre de 2026, de https://pandas.pydata.org/docs/