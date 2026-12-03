# PROYECTO INTEGRADOR M1 -- ANALISIS DE CLIENTES DE RESTAURANTES

Descripción del proyecto. -- InsightReach es una empresa de marketing digital especializada en campañas personalizadas para negocios locales. Con el crecimiento de su base de clientes y la expansión a nuevos mercados, la empresa busca optimizar su estrategia de segmentación para mejorar la efectividad de sus campañas.

## Objetivos del proyecto:

-   Explorar y comprender la estructura de datos reales provenientes de fuentes diversas

-   Aplicar técnicas de limpieza y transformación de datos para preparar un dataset para análisis

-   Utilizar librerías de Python como pandas, numpy, Matplotlib y seaborn para realizar análisis exploratorio de datos (EDA)

-   Conectar con una API externa (Yelp) para enriquecer un dataset con información contextual para extraer datos relevantes de páginas web.

-   Interpretar los resultados del análisis para generar recomendaciones accionables

-   Documentar el proceso de análisis de forma clara, estructurada y reproducible

## Herramientas utilizadas

Python, Pandas, NumPy, Matplotlib, Visual Studio Code, Jupyter Notebook, Seaborn, Requests, getpass y Yelp API

## Metodología

### Verificación de datos del dataset de clientes y extracción de datos mediante la API de Yelp

#### Dataset de clientes

La base de datos contiene 30, 000 registros de clientes de diferentes ciudades de Estados Unidos y está dividida en 17 columnas.

Se realizaron los siguientes análisis:

-   De la distribución de las variables, identificando valores nulos, valores negativos, valores extremos e inconsistencias entre variables.

-   La distribución de edades según el estrato socioeconómico, frecuencia de visitas y ciudad de residencia.

-   La relación entre frecuencia de visitas, promedio gasto comida, ingresos mensuales y estrato socioeconómico.

-   La identificación de valores atípicos mediante el rango intercuartílico (IQR).

#### Código API:

-   Se uso getpass para que el usuario ingrese el apikey por pantalla, protegiendo la confidencialidad y evitando la exposicion.

-   Se ejecuto el código prearmado, identificando 20,500 registros de restaurantes.

-   Se extrajo los datos mediante un bucle "while" y la técnica de paginación, obteniendo información de 40 restaurantes por cada solicitud, sumando un total de 240 restaurantes.

-   Los resultados de cada solicitud se almacenaron en una lista para su posterior consolidación en un único DataFrame, facilitando su exploración, limpieza y análisis.

-   Se utilizó pd. json_normalize () para transformar la estructura JSON proporcionada por la API de Yelp en un DataFrame, obteniendo 530 registros, 218 restaurantes únicos y 102 categorías únicas.

-   Se transformaron los valores de la columna "transactions" de listas a cadenas de texto, utilizando comas como separadores, con la finalidad de facilitar la visualización de las modalidades de transacción y la posterior exportación de los datos en formato CSV.

### Limpieza y tratamiento de datos

#### Notebook avance EDA

-   Se utilizo la mediana general de las edades válidas del dataset para la imputación de los valores inválidos y nulos de la columna "edad". Asimismo, se hizo el cambio de tipo de dato float a int.

-   Se imputo los valores negativos de la columna "frecuencia de visitas" con la mediana por estrato socioeconómico, después de realizar un análisis de relación entre ambas variables.

-   Se imputo los valores nulos de la columna "promedio_gasto_comida" con la mediana de las categorías de estrato socioeconómico, por ser menos sensible a los valores extremos.

-   Se imputo la columna "preferencias alimenticias" creando la categoría "No especificado", evitando asignar preferencias alimenticias incorrectas para el consumidor.

-   Se decidió mantener los valores nulos de la columna "teléfono contacto" y "correo electrónico", porque es un dato personal y no puede ser reemplazado.

-   Se creó la columna "estado_contacto" con la finalidad de identificar a los clientes que disponen de al menos un contacto personal registrado, permitiendo evaluar la disponibilidad de información de contacto para futuras campañas de marketing digital.

-   Se realizó el filtrado de ciudad, escogiendo la ciudad de NYC y se reinició el índice para obtener una estructura más ordenada. Contabilizandose 4,769 registros.

#### Notebook Código API

-   Se realizó un análisis de los registros duplicados, verificando que toda la fila contiene la misma información, por lo cual se decidió la eliminación de dichos datos.

-   Se reemplazaron las cadenas vacías de la columna "transactions" por la etiqueta "Sin información", permitiendo conservar los registros sin realizar asignaciones erróneas.

-   Se realizó la homologación de la columna "precio" con las categorías de "estrato socioeconómico" del dataset restaurantes para facilitar la integración de ambas fuentes de datos.

-   Se realizó la corrección del tipo de dato de la columna "review_count" a int y de la columna "rating" a float.

-   Se aplicó el promedio bayesiano para obtener una calificación ponderada de los restaurantes, considerando la calificación original y la cantidad de reseñas. Se utilizó la media de la columna "rating" (4,29) como calificación de referencia general y el percentil 75 de la columna "review_count" (390,75) como parámetro de ponderación.

-   Se realizó la exportación del dataset al notebook Avance EDA.

### Homologación e integración de datos

-   Se creó un diccionario, homologando las "preferencias alimenticias" con los "alias" de los restaurantes obtenidos de la API, permitiendo la integración de ambas fuentes de datos mediante criterios de compatibilidad.

-   Se filtró el restaurante con mayor "rating ponderado" para cada preferencia alimenticia y nivel de precio. Se ordenaron los restaurantes de manera descendente según su calificación ponderada y se conservó únicamente el mejor posicionado de cada combinación.

-   Se realizó la integración de ambos datasets mediante un "left merge", utilizando como criterios de relación las preferencias alimenticias y el estrato socioeconómico de los clientes, previamente homologado con el nivel de precio de los restaurantes. Se utilizó este tipo de integración para conservar todos los registros de clientes, independientemente de la disponibilidad de restaurantes compatibles.

### Sistema de recomendación de restaurantes

-   Se creó una función que permitirá a los clientes consultar los restaurantes disponibles, ingresando por pantalla su preferencia alimenticia, la categoría de precio y la cantidad de restaurantes que desea visualizar.

-   Se realizó un análisis de los restaurantes que fueron categorizados como otros, identificándose categorías como postres y helados, cafeterías y bebidas sin alcohol, bares y bebidas alcohólicas. Basándose en estos criterios se creó una función para recomendar estos restaurantes. Donde el cliente deberá ingresar su edad, escoger entre una de las categorías antes mencionadas, el tipo de precio y la cantidad de restaurantes que desea visualizar. Si el cliente es menor de 21 años y escoge la categoría de bebidas alcohólicas, no podrá visualizar los restaurantes.

## Limitaciones

-   Extracción de datos: La extracción mediante la API de Yelp se limitó a 240 restaurantes solicitados, obteniendo 218 restaurantes únicos, limitando la cobertura de la función de recomendación.

-   Disponibilidad de información: El 43,02 % de los registros extraídos de Yelp no presentaba información sobre el nivel de precio, limitando la cantidad de restaurantes recomendados.
