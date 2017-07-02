# Bienvenidos al wiki del DATATHON LATAM 2017!  
Visualización de indicadores de salud en Colombia.
***


## Introducción
El objetivo de este proyecto es generar una visualización que transforme los datos del área de salud de Colombia a algo que genere conocimientos para líderes y ciudadanos. Específicamente, buscamos informar sobre las diferencias en salud a través de los departamentos colombianos. 

## Proceso
Descripción y documentación del proceso.

### Adquisición de Datos
Empezamos por revisar los archivos de datos que fueron compartidos con nosotros por los organizadores del Datathon. Llegamos al sitio web de datos abiertos del gobierno de Colombia, donde pudimos encontrar varios archivos de datos del tema de salud. Usamos la herramienta de datos.gov.co para explorar los conjuntos de datos (datasets), y encontramos que no todos los archivos eran muy informativos. Muchos datasets no tenían información por departamento o municipio, lo cual es muy importante para nuestra propuesta. 

* Dataset seleccionado: Indicadores de Salud

### Pre-procesamiento de Datos
### Herramienta
* R: librerías 
  * ggplot2
  * sp #// spatial data
  * RColorBrewer
  * maptools
  * scales
  * readr
  * data.table
  * Hmisc
  * tidyr
  
### Exploración Inicial:
**Tamaño de tabla de datos:** (2868, 102)  
**Numero de indicadores de salud:** 19  
**Numero de departamentos únicos:** 36 (contando a Colombia y a Bogotá)  
**Numero de municipios únicos:** 1122  

### Exploración de columnas:
Notamos que muchas de las columnas no tenían valores (campos vacíos). Decidimos ignorar las columnas con menos de la mitad de los valores ausentes. Esto nos dejó con las siguientes variables:  

       ['consecutivo', 'idindicador', 'nomindicador', 'idunidad', 'nomunidad',
       'iddepto', 'nomdepto', 'idmpio', 'nommpio', 'yea2005', 'yea2006', 'yea2007',
       'yea2008', 'yea2009', 'yea2010', 'fue2005', 'fue2006', 'fue2007',
       'fue2008', 'fue2009', 'fue2010']

Al analizar estas variables, las definimos de la siguiente manera:
* consecutivo: index
* idindicador: id del indicador de salud
* nomindicador: nombre del indicador de salud
* idunidad: id de la unidad usada para describir al indicador
* nomunidad: nombre de la unidad usada para describir al indicador
* iddepto: id del departamento geográfico
* nomdepto: nombre del departamento geográfico
* idmpio: id del municipio geográfico
* nommpio: nombre del municipio geográfico
* yea2005: valor para el año 2005
* yea2006: valor para el año 2006
* yea2007: valor para el año 2007
* yea2008: valor para el año 2008
* yea2009: valor para el año 2009
* yea2010: valor para el año 2010
* fue2005: fuente del valor para el año 2005
* fue2006: fuente del valor para el año 2006
* fue2007: fuente del valor para el año 2007
* fue2008: fuente del valor para el año 2008
* fue2009: fuente del valor para el año 2009
* fue2010: fuente del valor para el año 2010  

Decidimos que aunque no existían muchos valores ausentes para el 'consecutivo' y las variables de fuente, esas variable no agregaban mucho a nuestro análisis, entonces los sacamos de nuestro dataset. 

### Exploración de departamentos
Notamos algunas ocurrencias extrañas con relación a los departamentos, las cuales exploramos  a continuación.
* Diferencia de nombres: nomdepto. Por cada departamento colombiano, identificado por un 'iddepto' único, existían varias variables de 'nomdepto', ya que los nombres de los departamentos no estaban estandarizados.
* Extranjeros: existia un nomdepto llamado Extranjeros que no corresponde con un departamento colombiano actual.
* Bogotá: La capital de Colombia se presentaba como un departamento en el dataset 
* Sin Informacion / No Definidos: Existia un departamento 'iddepto' == 9, el cual representa datos no definidos por departamentos.
* Colombia: existia una variable entre departamentos que representaba los valores de indicadores por todo el pais. 

### Exploración de indicadores
Los indicadores encontrados en el dataset de Indicadores de Salud son los siguientes:    
* Variables de datos abiertos (19)  
   * ttdiesti: Tasa de mortalidad infantil estimada  
   * ctrmormt: Mortalidad materna a 42 días  
   * caelacex: Duración de la lactancia materna exclusiva en menores de 3 años  
   * pcrparin: Porcentaje partos institucionales  
   * rtrmorpu: Razón de mortalidad materna a 42 días  
   * pbepredc: Prevalencia de desnutrición crónica  
   * ptrldeng: Letalidad de Dengue grave    
   * pbretaia: Porcentaje de brotes de ETA con identificación de agentes patógenos en muestras biológicas alimentos y superficies /ambientales  
   * pcrperca: Porcentaje de partos atendidos por personal calificado  
   * pbehtaco: Porcentaje de población con hipertensión arterial diagnosticada en 2 o más consultas  
   * igrtgfec: Tasa Global de Fecundidad  
   * pbrmivih: Porcentaje de transmisión materno infantil de VIH  
   * ttdnesti: Tasa de mortalidad estimada en menores de 5 años  
   * rgrtgfec: Tasa General de Fecundidad  
   * pcrrncpn: Porcentaje de nacidos vivos con cuatro o más consultas de control prenatal  
   * cgrnacim: Número anual de nacimientos  
   * pbepredg: Prevalencia de desnutrición global  
   * pgeembar: Porcentaje de mujeres de 15 a 19 años alguna vez embarazadas (ya son madres o están embarazadas por primera vez)  
   * paemetmo: Porcentaje de mujeres con uso actual de métodos modernos

Agrupamos los indicadores en cuatro categorias:
1. Infantil
2. Maternidad/Fecundidad
3. Nutrición
4. Otro  

![Tabla Indicadores Categorias](https://github.com/gralgomez/latam_datathlon_2017/blob/master/images/Indicadores_descripcion.gif)

Notamos que no todos los indicadores tenian valores para todos los años, por lo cual decidimos usar solo los indicadores con los cuales podriamos comparar valores a travez de los años. 

### Exploración de relación entre indicadores
 * Alta correlación negativa entre 'ttdiesti' (Tasa de mortalidad infantil estimada) y 'pcrparin' (Porcentaje partos institucionales)
 * Alta correlación positiva entre 'pcrrncpn' (Porcentaje de nacidos vivos con cuatro o más consultas de control prenatal) y 'pcrparin' (Porcentaje partos institucionales)
 * Alta correlación negativa entre 'pcrrncpn' (Porcentaje de nacidos vivos con cuatro o más consultas de control prenatal) y 'ttdiesti'(Tasa de mortalidad infantil estimada), al igual que entre 'pcrrncpn y 'ttdnesti' (Tasa de mortalidad estimada en menores de 5 años)

![Table correlacion indicadores 2010](https://github.com/gralgomez/latam_datathlon_2017/blob/master/images/2010_indicador_corr_by_depto.gif)

### Visualización 
Para la visualización, usamos una libreria del ggplot2 combinada con sp, RColorBrewer, maptools y scales que nos brinda las herramientas necesarias para visualizar el mapa de Colombia, y los departamentos. Los pasos que seguimos fueron:

1. Obtener los datos en formato .shp

`readShapeSpatial('~/GitHub/latam17/.../COL_adm1.shp')`

2. Leer los datos .shp y convertirlos a mapa

`fortify(COL.d.data)`

3. Incluir los valores a visualizar

`merge(COL.d.coord, ind.var9.dep, by = 'id')`

### Visualización - Resultados



![Var ttdiesti](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/var1_dep.png)
![Var ttdiesti](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/mar1_municipalities.png)
![Var ctrmormt](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/Var2_dep.png)
![Var pcrparin](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/Var4_dep.png)
![Var rtrmorpu](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/Var5_dep.png)
![Var pcrperca](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/var9_dep.png)
![Var ttdnesti](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/Var13_dep.png)
![Var pcrrncpn](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/Var15_dep.png)
![Var cgrnacim](https://github.com/gralgomez/latam_datathlon_2017/blob/master/R/Var16_dep.png)








