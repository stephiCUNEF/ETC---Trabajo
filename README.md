# Trabajo 1 - Extracción, Transformación y Carga
Grupo: María del Carmen Muñoz Cabrera y Stephanie Castroni Lorenzo

Pipeline en Databricks que lleva las ventas de una tienda online del Reino Unido, el clima diario de Londres y los festivos del Reino Unido desde sus fuentes hasta tablas bronze y silver, con cuarentena y métricas de calidad antes y después de limpiar.


## Dominio y preguntas

Ventas de Online Retail (UCI): 541.909 líneas de factura del 1 de diciembre de 2010 al 9 de diciembre de 2011. Las preguntas se responderán con SQL en el Trabajo 2:

1. ¿Cuál es el ingreso neto mensual y cuánto difiere del ingreso bruto sin limpiar?
2. ¿Qué 10 productos generan más ingreso en cada trimestre?
3. ¿Qué parte del ingreso viene de clientes identificados y cuál de compras sin cliente, por país?
4. ¿Se venden más o menos unidades los días festivos o con lluvia?
5. ¿Cuánto ingreso corresponde a cada versión de la descripción de un producto?


Hemos usado tres fuentes de datos:

**1. Online Retail (UCI Machine Learning Repository).** Es el dataset principal. Se trata de un Excel con todas las ventas de una tienda online de Reino Unido entre diciembre de 2010 y diciembre de 2011. Tiene licencia CC BY 4.0, así que se puede usar siempre que se cite al autor: Chen, D. (2015). Online Retail. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

**2. Open-Meteo.** De aquí sacamos el tiempo que hizo en Londres cada día del periodo (temperatura media y lluvia). Los datos se piden a su API y llegan en formato JSON. Tienen licencia CC BY 4.0 y la API es gratuita si no se usa con fines comerciales. Como piden, lo citamos así: Weather data by Open-Meteo.com (https://open-meteo.com/).

**3. Nager.Date.** Es una API gratuita que devuelve los festivos de cada país. La usamos para sacar los festivos de Reino Unido de 2010 y 2011, también en JSON. No indica ninguna licencia concreta para los datos, así que nos ceñimos a sus condiciones de uso. https://date.nager.at/

Ninguna de las dos APIs pide clave. Si no responden, el notebook 01 carga las copias que guardamos en la carpeta muestras.



## Cómo ejecutarlo

Hace falta una cuenta de Databricks Free Edition. Nosotras usamos el cómputo Serverless. Los pasos son:

1. Clonar el repositorio en Databricks desde Workspace > Create > Git folder, pegando la URL de este repositorio.
2. Ejecutar el notebook 00_config, que crea el esquema workspace.etl_t1, el volumen raw y las carpetas donde van los ficheros.
3. Subir los ficheros al volumen:
   - En la carpeta online_retail va el Excel de la UCI. Hay que renombrarlo a online_retail.xlsx, porque en el zip viene como "Online Retail.xlsx".
   - En la carpeta open_meteo va el fichero fallback_meteo_londres.json, que está en muestras.
   - Hay que crear una carpeta nager_fallback y meter en ella los dos JSON de festivos de muestras (el de 2010 y el de 2011).
   - La carpeta nager se deja vacía. La rellena el notebook 01 con lo que devuelve la API.
4. Ejecutar en orden los notebooks 01, 02, 03 y 04, cada uno con Run all.

El notebook 01 instala openpyxl, que es lo que necesita pandas para poder leer el Excel.

Ejecutar un notebook dos veces no duplica filas, porque todas las tablas se escriben con overwrite. La única excepción es calidad_metricas, que usa append a propósito para ir guardando las métricas de cada ejecución con su fecha.



## Parámetros

No hay que cambiar nada para ejecutarlo. Los parámetros están al principio de cada notebook:

- El catálogo es workspace y el esquema etl_t1 en todos los notebooks.
- La ruta del volumen es /Volumes/workspace/etl_t1/raw (notebooks 00 y 01).
- Para el clima pedimos los días del 1 de diciembre de 2010 al 9 de diciembre de 2011 (F_INI y F_FIN), que es el mismo periodo que las ventas. Usamos las coordenadas de Londres (51,5074 y -0,1278) y la zona horaria Europe/London. Está en el notebook 01.
- Para los festivos pedimos los años 2010 y 2011 del Reino Unido (ANIOS y PAIS = GB), también en el notebook 01.

  

## Estructura del repositorio

- README.md: este documento.
- .gitignore: evita que se suban datos pesados o credenciales.
- .databricks: un ajuste de Databricks para que se guarden las salidas de los notebooks.
- muestras: copias de las respuestas de las APIs (por ej: el clima de Londres y los festivos de 2010 y 2011), por si las APIs fallan.
- notebooks: los cinco notebooks del pipeline.
  - 00_config: crea el esquema, el volumen y las carpetas.
  - 01_extraccion_bronze: lee el Excel y las APIs y guarda las tablas bronze.
  - 02_perfilado: revisa los datos de bronze y busca los problemas de calidad.
  - 03_transformacion_silver: limpia los datos, separa la cuarentena y guarda las tablas silver.
  - 04_metricas_calidad: compara la calidad de los datos antes y después de limpiarlos.



## Tablas que se crean

Al terminar quedan estas tablas en workspace.etl_t1:

- Bronze: bronze_ventas, bronze_meteo y bronze_festivos.
- Silver: silver_ventas, silver_ventas_cuarentena, silver_meteo y silver_festivos.
- calidad_metricas, que suma 8 filas nuevas cada vez que se ejecuta el notebook 04.

Las cuentas de ventas cuadran. De las 541.909 filas de bronze, quitamos 5.268 que estaban duplicadas, mandamos 3.016 a cuarentena y las 533.625 que quedan están en silver.



## Supuestos y decisiones

- La UCI no dice en qué ciudad está la tienda, así que hemos supuesto que es Londres para el clima y los festivos.
- El Excel tampoco dice en qué zona horaria están las fechas. Las hemos tomado como hora de Londres y además las guardamos pasadas a UTC.
- Casi una de cada cuatro filas (el 24,9 %) no tiene cliente. No las borramos porque son ventas reales, solo las marcamos como compras sin cliente identificado.
- Las cancelaciones (las facturas que empiezan por C) se quedan en silver con la cantidad y el importe en negativo.
- A la cuarentena mandamos, apuntando el motivo, los ajustes contables (facturas que empiezan por A), las filas sin descripción, las que tienen precio 0 o negativo y las que tienen como país "Unspecified" o "European Community".
- Channel Islands se queda sin código de país, porque no se puede saber si se refiere a Jersey o a Guernsey.
- De los 26 festivos solo usamos los 16 que son de todo el Reino Unido o de Inglaterra.



## Uso de IA

Hemos usado Claude (de Anthropic) para que nos propusiera y revisara parte del código. En la memoria explicamos con más detalle qué nos propuso y qué revisamos y cambiamos nosotras.







