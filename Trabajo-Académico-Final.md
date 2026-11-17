# Satisfacción estudiantil: Pandas, SQLite, Matplotlib y Bokeh

**Maestría en Inteligencia Artificial Aplicada · Herramientas para Inteligencia Artificial · Trabajo final
Autores:** Rodrigo Santillana y Wilbert Zevallos

\---

## 1\. Introducción

Las universidades aplican cada semestre encuestas de satisfacción a sus estudiantes para saber cómo valoran la enseñanza, los servicios y la infraestructura. Esas respuestas suelen quedar repartidas en distintos sistemas: el formulario entrega un archivo y los datos del estudiante están en otra base. Para analizarlas hay que juntarlas primero.

En este proyecto trabajamos con la encuesta de satisfacción de pregrado presencial del semestre 2026-II de una universidad peruana, respondida por 8 756 estudiantes. Usamos dos fuentes: un archivo CSV con las respuestas de la encuesta y una base de datos SQLite con el perfil de cada estudiante. Las unimos por el identificador del estudiante en un solo DataFrame de Pandas y, sobre esa tabla, respondimos tres preguntas:

1. ¿Qué aspectos de la universidad tienen mayor y menor satisfacción?
2. ¿Cambia la satisfacción según el área de conocimiento y la etapa de la carrera?
3. ¿En qué se diferencian los estudiantes que han pensado en dejar sus estudios de los que no?

Todo el trabajo está en un solo notebook, `satisfaccion\\\_estudiantil.ipynb`, que funciona igual en Jupyter Lab y en Google Colab porque descarga los datos desde Kaggle. Los gráficos se hicieron con Matplotlib y Bokeh.

## 2\. Marco teórico de las tecnologías y librerías usadas

**Python.** Lenguaje de programación de uso general, muy extendido en ciencia de datos por su sintaxis sencilla y por la cantidad de librerías disponibles para leer, transformar y graficar datos (Python Software Foundation, s. f.-a).

**Jupyter Lab y Google Colab.** Un notebook es un documento que combina celdas de código, sus resultados y texto explicativo, lo que permite repetir un análisis paso a paso (Kluyver et al., 2016). Jupyter Lab es el entorno que se instala en la computadora. Google Colab ofrece notebooks en la nube, sin instalación, con las librerías más comunes ya disponibles (Google, s. f.).

**Kaggle y kagglehub.** Kaggle es una plataforma para publicar y compartir datasets. La librería `kagglehub` descarga un dataset público con una sola instrucción y guarda los archivos en una carpeta local que reutiliza en las siguientes ejecuciones (Kaggle, s. f.). La usamos para que el notebook tenga los datos disponibles tanto en Jupyter Lab como en Colab.

**Pandas.** Librería para trabajar con datos en forma de tabla. Su estructura principal, el DataFrame, organiza los datos en filas y columnas con nombre (McKinney, 2010). Usamos `read\\\_csv` para leer el archivo CSV, `read\\\_sql` para traer los resultados de las consultas SQL, `merge` para unir los dos datasets, `groupby` para resumir por grupos y `to\\\_csv` para guardar el dataset final (The pandas development team, s. f.).

**NumPy.** Librería de cálculo numérico con arreglos de números, sobre la que está construida Pandas (Harris et al., 2020). La usamos para crear columnas con condiciones (`np.where`) y para ubicar las barras en un gráfico de barras agrupadas (`np.arange`).

**SQLite, SQL y sqlite3.** Una base de datos relacional guarda la información en tablas que se relacionan entre sí. Cada tabla tiene una llave primaria, que identifica cada fila sin repetirse, y puede tener llaves foráneas, que apuntan a la llave primaria de otra tabla. SQL es el lenguaje para crear esas tablas (`CREATE TABLE`), cargar datos (`INSERT`) y consultarlas (`SELECT`, `JOIN`, `WHERE`, `GROUP BY`). SQLite es un motor de base de datos que guarda toda la base en un solo archivo y no necesita un servidor (SQLite, s. f.). El módulo `sqlite3`, incluido en Python, conecta el notebook con ese archivo (Python Software Foundation, s. f.-b).

**Matplotlib.** Librería para hacer gráficos estáticos en Python: histogramas, barras, diagramas de cajas, dispersión y mapas de calor, entre otros (Hunter, 2007). Los gráficos se pueden guardar como imagen para usarlos en informes.

**Bokeh.** Librería para gráficos interactivos que se muestran en el navegador o en el notebook. Permite, por ejemplo, ver el valor de una barra al pasar el cursor sobre ella (Bokeh Development Team, s. f.).

**Git y GitHub.** Git es un sistema de control de versiones que registra los cambios de los archivos de un proyecto. GitHub aloja repositorios de Git en la web y ofrece una wiki para documentarlos (Chacon y Straub, 2014).

## 3\. Descripción del dataset usado

La encuesta original tenía 8 778 respuestas, 76 preguntas en escala de 1 a 5 y datos personales de los estudiantes. Como es información sensible sobre la universidad y sobre personas, la anonimizamos antes de usarla (el proceso se describe en el paso 4.0). Quedaron **8 756 estudiantes**, repartidos en dos datasets que se unen por la columna `id\\\_encuestado`.

### Dataset 1: `respuestas\\\_encuesta.csv` (archivo CSV)

8 756 filas (una por estudiante) y 15 columnas.

|Columna|Contenido|
|-|-|
|`id\\\_encuestado`|Identificador del estudiante, asignado al azar. Sirve para unir con la base de datos.|
|`plan\\\_estudios`|Plan de estudios y formación académica (5 preguntas).|
|`evaluacion\\\_aprendizaje`|Evaluación del aprendizaje y logro del perfil de egreso (10 preguntas).|
|`docentes`|Plana docente (7 preguntas).|
|`infraestructura`|Aulas, laboratorios, áreas comunes, limpieza y seguridad (12 preguntas).|
|`recursos\\\_virtuales`|Aula virtual, conectividad, soporte técnico y biblioteca virtual (7 preguntas).|
|`responsabilidad\\\_social`|Actividades de responsabilidad social universitaria (4 preguntas).|
|`investigacion\\\_formativa`|Actividades de investigación formativa (4 preguntas).|
|`bienestar\\\_universitario`|Servicio social, servicio médico, actividades culturales y deportivas (11 preguntas).|
|`procesos\\\_academicos`|Matrícula, trámites, horarios, atención administrativa y biblioteca (9 preguntas).|
|`tutoria`|Tutoría y asesoría (2 preguntas).|
|`comedor`|Comedor universitario (3 preguntas).|
|`practicas\\\_preprofesionales`|Prácticas preprofesionales (2 preguntas).|
|`realiza\\\_practicas`|Si el estudiante está haciendo prácticas: Si / No.|
|`considero\\\_desertar`|Si alguna vez consideró dejar la carrera: Si / No.|

Cada una de las 12 dimensiones es el promedio, de 1 a 5, de las preguntas que la componen; 5 es la mayor satisfacción. Hay datos vacíos en tres columnas, y no los rellenamos porque cambiarían el significado de los datos:

* `practicas\\\_preprofesionales`: solo la calificaron los 1 866 estudiantes que hacen prácticas.
* `considero\\\_desertar`: 3 744 estudiantes no respondieron la pregunta.
* `procesos\\\_academicos`: 342 estudiantes marcaron "No utilizó" en todos los trámites.

### Dataset 2: `encuesta.db` (base de datos SQLite)

La base tiene dos tablas relacionadas. El notebook la crea con dos archivos SQL: `01\\\_crear\\\_tablas.sql` define las tablas y `02\\\_insertar\\\_datos.sql` carga los datos.

|Tabla|Filas|Columnas|
|-|-|-|
|`area\\\_conocimiento`|5|`id\\\_area` (llave primaria), `nombre\\\_area`|
|`estudiante`|8 756|`id\\\_encuestado` (llave primaria), `sexo`, `rango\\\_edad`, `etapa\\\_carrera`, `es\\\_foraneo`, `id\\\_area` (llave foránea)|

* **Áreas de conocimiento:** Ciencias de la Salud, Ingenierías y Arquitectura, Ciencias Biológicas y Agrarias, Ciencias Sociales y Humanidades, y Ciencias Económicas y Empresariales. Reemplazan a los 34 programas de estudio.
* **`rango\\\_edad`:** 18 o menos, 19 a 21, 22 a 24, 25 o más.
* **`etapa\\\_carrera`:** Inicial (semestres I a IV), Intermedia (V a VIII) y Final (IX en adelante).
* **`es\\\_foraneo`:** si el estudiante viene de otra ciudad.

### Dataset final: `dataset\\\_final.csv`

Resulta de unir los dos datasets: 8 756 filas y 22 columnas. Tiene el nombre del área en lugar de su número y dos columnas calculadas en el notebook: `satisfaccion\\\_global` (promedio de las 11 dimensiones que califica todo estudiante) y `nivel\\\_satisfaccion` (Alta, Media o Baja).

Los tres archivos de entrada están publicados en Kaggle: [encuesta-satisfaccion-estudiantil](https://www.kaggle.com/datasets/rodrisantillana/encuesta-satisfaccion-estudiantil).

## 4\. Descripción de los pasos realizados en el proyecto

**4.0 Anonimización (antes del notebook).** Con un script aparte, que no se publica porque trabaja con la encuesta original, hicimos lo siguiente:

* Eliminamos el nombre, las fechas y horas de respuesta, la ciudad y la universidad de procedencia, los datos de discapacidad y los comentarios de texto libre.
* Agrupamos las 76 preguntas en 12 dimensiones, la edad en 4 rangos, el semestre en 3 etapas y los 34 programas en 5 áreas.
* Reemplazamos el identificador del formulario por un número al azar.
* Aplicamos k-anonimato con k = 5 (Sweeney, 2002): cada combinación de área, sexo, rango de edad, etapa y procedencia aparece en al menos 5 estudiantes. Para lograrlo borramos el rango de edad o la etapa en los grupos pequeños y retiramos 19 respuestas, además de 3 envíos duplicados.

El resultado son los tres archivos de entrada: el CSV y los dos archivos SQL.

**Pasos del notebook `satisfaccion\\\_estudiantil.ipynb`:**

1. **Librerías y descarga de los datos.** Importamos las librerías y descargamos desde Kaggle los tres archivos con `kagglehub.dataset\\\_download`. Creamos las carpetas `data` e `img`, donde se guardan los resultados.
2. **Dataset 1 (CSV).** Leímos el CSV con `pd.read\\\_csv` y revisamos su tamaño, sus columnas, sus tipos de dato, su resumen estadístico (`describe`) y sus datos vacíos (`isna().sum()`).
3. **Dataset 2 (SQLite).**

   * 3.1 Creamos el archivo `encuesta.db` y ejecutamos `01\\\_crear\\\_tablas.sql` con `executescript`.
   * 3.2 Cargamos los datos con `02\\\_insertar\\\_datos.sql`.
   * 3.3 Comprobamos la carga: 5 áreas, 8 756 estudiantes y ningún error en la llave foránea (`PRAGMA foreign\\\_key\\\_check`).
   * 3.4 Con una consulta `JOIN` trajimos a cada estudiante con el nombre de su área. Ese resultado es el Dataset 2.
   * 3.5 Hicimos dos consultas más: estudiantes por área (`GROUP BY`) y estudiantes foráneos de un área elegida con un parámetro (`WHERE ... = ?`).
4. **Unión de los dos datasets.** Unimos las respuestas y el perfil con `pd.merge(..., on="id\\\_encuestado")`. Las tres tablas quedaron con 8 756 filas, así que ningún estudiante se perdió.
5. **Columnas nuevas.** Calculamos `satisfaccion\\\_global` como el promedio de las 11 dimensiones. Con una función propia la clasificamos en `nivel\\\_satisfaccion`: Alta (4 o más), Media (de 3 a menos de 4) y Baja (menos de 3).
6. **Exploración.** Resumimos los datos con `describe`, `value\\\_counts`, filtros con varias condiciones y `groupby` por área, etapa y sexo. Armamos una tabla con el promedio de cada dimensión por área.
7. **Dataset final.** Guardamos la tabla unida en `dataset\\\_final.csv`.
8. **Gráficos con Matplotlib.** Seis gráficos, guardados como imagen en la carpeta `img`.
9. **Gráficos con Bokeh.** Dos gráficos de barras interactivos.

### 4.1 Visualizaciones generadas

**Histograma de la satisfacción global (Matplotlib).** Muestra cuántos estudiantes hay en cada nivel de satisfacción global. La mayoría está entre 3 y 5, con un promedio de 3,83 y una mediana de 3,88. El 42,7 % tiene satisfacción alta, el 44,0 % media y el 13,3 % baja. El último intervalo, de 4,8 a 5, es el más alto: reúne a 1 125 estudiantes, 469 de ellos con 5 en todas las dimensiones.

!\[Histograma de la satisfacción global](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/01\_histograma\_satisfaccion.png)

**Promedio por dimensión (Matplotlib, barras horizontales).** Ordena las 11 dimensiones de menor a mayor. Las mejor valoradas son el plan de estudios (3,97) y los docentes (3,95). Las más bajas son los procesos académicos (3,54), el comedor (3,58) y el bienestar universitario (3,73).

!\[Promedio por dimensión](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/02\_promedio\_por\_dimension.png)

**Mapa de calor por área y dimensión (Matplotlib).** Cruza las 5 áreas con las 11 dimensiones; cuanto más oscuro el azul, mayor la satisfacción. El valor más alto es el plan de estudios en Ciencias Económicas y Empresariales (4,02) y el más bajo, los procesos académicos en Ciencias Biológicas y Agrarias (3,42). En todas las áreas, procesos académicos y comedor son las columnas más claras.

!\[Mapa de calor por área y dimensión](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/03\_mapa\_calor\_area\_dimension.png)

**Diagrama de cajas por etapa de la carrera (Matplotlib).** Compara la distribución de la satisfacción global en las tres etapas. La mediana baja de 3,94 en la etapa inicial a 3,83 en la intermedia y a 3,79 en la final, y la caja se alarga hacia abajo: en la etapa final, una cuarta parte de los estudiantes está por debajo de 3,17.

!\[Diagrama de cajas por etapa](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/04\_cajas\_etapa\_carrera.png)

**Satisfacción según intención de desertar (Matplotlib, barras agrupadas).** Compara, dimensión por dimensión, a los 3 898 estudiantes que no consideraron dejar la carrera con los 1 114 que sí lo consideraron. Este segundo grupo califica más bajo todas las dimensiones, entre 0,38 y 0,58 puntos menos. La mayor diferencia está en procesos académicos (3,66 frente a 3,09) y tutoría (3,99 frente a 3,45).

!\[Satisfacción según intención de desertar](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/05\_dimensiones\_desercion.png)

**Dispersión entre docentes y evaluación del aprendizaje (Matplotlib).** Cada punto es un estudiante. Los puntos se concentran en una diagonal: quien califica bien a los docentes también califica bien la evaluación del aprendizaje. La correlación de Pearson entre ambas es 0,87.

!\[Dispersión docentes y evaluación](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/06\_dispersion\_docentes\_evaluacion.png)

**Satisfacción global por área (Bokeh).** Gráfico interactivo: al pasar el cursor sobre cada barra se ven el área, su promedio y el número de estudiantes. Ciencias Económicas y Empresariales tiene el promedio más alto (3,92) y Ciencias Biológicas y Agrarias el más bajo (3,73). La diferencia entre áreas es menor a 0,2 puntos.

!\[Satisfacción global por área (Bokeh)](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/07\_bokeh\_satisfaccion\_por\_area.png)

**Porcentaje que consideró desertar, por etapa (Bokeh).** Gráfico interactivo con el porcentaje de estudiantes que respondieron que sí pensaron en dejar la carrera: 19,8 % en la etapa inicial, 23,7 % en la intermedia y 23,6 % en la final.

!\[Porcentaje que consideró desertar por etapa (Bokeh)](https://raw.githubusercontent.com/RodrigoSantillana/Trabajo-Academico-Final/main/img/08\_bokeh\_desercion\_por\_etapa.png)

Las imágenes de Bokeh son capturas; la versión interactiva se ve al ejecutar el notebook.

## 5\. Conclusiones

1. **La satisfacción general es media-alta.** El promedio global es 3,83 sobre 5, y el 86,7 % de los estudiantes tiene satisfacción media o alta.
2. **Lo académico se valora mejor que los servicios.** El plan de estudios (3,97) y los docentes (3,95) son las dimensiones mejor calificadas. Los procesos académicos (3,54), el comedor (3,58) y el bienestar universitario (3,73) son las más bajas, y son también las tres más bajas en cada una de las cinco áreas.
3. **La satisfacción baja a medida que se avanza en la carrera.** El promedio pasa de 3,91 en la etapa inicial a 3,73 en la final, y la proporción de estudiantes que pensaron en desertar sube de 19,8 % a cerca de 24 % desde la etapa intermedia.
4. **Quien piensa en desertar está menos satisfecho con todo.** El 22,2 % de los que respondieron esa pregunta consideró dejar la carrera, y su satisfacción global es 3,43 frente a 3,92 del resto. Las mayores diferencias están en procesos académicos y tutoría, dos aspectos sobre los que la universidad puede actuar directamente. Es una relación entre variables, no una prueba de causa.
5. **Las diferencias entre áreas son pequeñas.** Van de 3,73 a 3,92, menos de 0,2 puntos.
6. **Sobre las herramientas.** Guardar el perfil en SQLite con dos tablas relacionadas permitió validar la carga con la llave foránea y consultar las dos entidades con `JOIN`. Unir el CSV y la base con `pd.merge` por `id\\\_encuestado` dejó todo el análisis en un solo DataFrame. Matplotlib sirvió para los gráficos del informe y Bokeh para explorar los valores de forma interactiva. Publicar los datos en Kaggle y descargarlos con `kagglehub` hizo que el mismo notebook funcione en Jupyter Lab y en Google Colab sin cambios.

## 6\. Bibliografía

Bokeh Development Team. (s. f.). *Bokeh documentation*. Recuperado el 16 de noviembre de 2026, de https://docs.bokeh.org/

Chacon, S., y Straub, B. (2014). *Pro Git* (2.ª ed.). Apress. https://git-scm.com/book

Google. (s. f.). *Google Colaboratory*. Recuperado el 16 de noviembre de 2026, de https://colab.research.google.com/

Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., … Oliphant, T. E. (2020). Array programming with NumPy. *Nature, 585*(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science \& Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Kaggle. (s. f.). *kagglehub* \[Software]. GitHub. Recuperado el 16 de noviembre de 2026, de https://github.com/Kaggle/kagglehub

Kluyver, T., Ragan-Kelley, B., Pérez, F., Granger, B., Bussonnier, M., Frederic, J., Kelley, K., Hamrick, J., Grout, J., Corlay, S., Ivanov, P., Avila, D., Abdalla, S., Willing, C., y Jupyter Development Team. (2016). Jupyter Notebooks – a publishing format for reproducible computational workflows. En F. Loizides y B. Schmidt (Eds.), *Positioning and power in academic publishing: Players, agents and agendas* (pp. 87–90). IOS Press. https://doi.org/10.3233/978-1-61499-649-1-87

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Python Software Foundation. (s. f.-a). *The Python tutorial*. Recuperado el 16 de noviembre de 2026, de https://docs.python.org/3/tutorial/

Python Software Foundation. (s. f.-b). *sqlite3 — DB-API 2.0 interface for SQLite databases*. Recuperado el 16 de noviembre de 2026, de https://docs.python.org/3/library/sqlite3.html

SQLite. (s. f.). *SQLite documentation*. Recuperado el 16 de noviembre de 2026, de https://www.sqlite.org/docs.html

Sweeney, L. (2002). k-anonymity: A model for protecting privacy. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems, 10*(5), 557–570. https://doi.org/10.1142/S0218488502001648

The pandas development team. (s. f.). *pandas documentation*. Recuperado el 16 de noviembre de 2026, de https://pandas.pydata.org/docs/

