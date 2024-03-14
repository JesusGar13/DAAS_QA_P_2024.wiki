
| Nombre medida 1      | 		badges			  |
|----------------------|--------------------------|
| Propósito            |   ¿Se crean insignias para el repositorio  |
| Método de aplicación |   Permite cuantificar el numero de badges  |
| Medición fórmula     |   X = nº de badges creados en el repositorio |
| Interpretación       |   X > 0 A mayor mejor    |
| Tipo escala          |   Ratio                  |
| Tipo medida          |   Cuantitativo.    		  |
| Fuente de medición   |   Documentación oficial de cada herramienta. |



| Nombre medida 2      |Exportación de resultados (csv/html/xml/pdf)|
|----------------------|--------------------------|
| Propósito            |Determinar si la herramienta facilita la exportación de los resultados del análisis en diferentes formatos|
| Método de aplicación |Se verifica si la herramienta admite la exportación de los resultados en uno o más formatos, como PDF, HTML, CSV o XML|
| Medición fórmula     |X = True \|\| X = False|
| Interpretación       |Si X es True, significa que la herramienta permite la exportación de los resultados; si es False, indica que no lo permite.|
| Tipo escala          |La medida utiliza una escala de dos valores: Verdadero y Falso.|
| Tipo medida          |Nominal|
| Fuente de medición   |La información se obtiene de la documentación oficial de cada herramienta|


| Nombre medida 3      |	Lenguajes de programación que soporta  |
|----------------------|--------------------------|
| Propósito            |	¿Con cuantos lenguajes trabaja la herramienta? |
| Método de aplicación |    Contabilizar los lenguajes usados |
| Medición fórmula     |    X nº de lenguajes en uso |
| Interpretación       |    x > 0              |
| Tipo escala          |    Ratio                 |
| Tipo medida          |    Nominal               |
| Fuente de medición   |    Documentación oficial de cada herramienta.|


| Nombre medida 4      | Características		  |
|----------------------|--------------------------|
| Propósito            | Contabilizar el número de características de la regla ISO9126 que la herramienta utiliza |
| Método de aplicación | Se cuentan cuántas características implementa |
| Medición fórmula     | X = nº características |
| Interpretación       | X >= 0, siendo el peor de los casos 0 |
| Tipo escala          | Ratio                    |
| Tipo medida          | Cuantitativo             |
| Fuente de medición   | Documento oficial de la herramienta |


| Nombre medida 5      | Configuración de reglas						  |
|----------------------|--------------------------|
| Propósito            | ¿Permite la configuración de reglas para el análisis?                         |
| Método de aplicación | Probar si la herramienta permite la configuración de las reglas                         |
| Medición fórmula     | X = Si o No                         |
| Interpretación       | X = Si, se puede configurar  X = No, no se puede configurar                         |
| Tipo escala          | 2 valores                         |
| Tipo medida          | Nominal                         |
| Fuente de medición   | Manual de la herramienta                         |


| Nombre medida 6      | Herramienta independiente o solo accesible desde el servicio on cloud						  |
|----------------------|--------------------------|
| Propósito            | ¿Qué tipo de servicio ofrece la herramienta?                         |
| Método de aplicación | Comprobar el tipo de servicio que ofrece: local o remoto                         |
| Medición fórmula     | Local/on cloud                         |
| Interpretación       | Mejor si ofrece ambos servicios                         |
| Tipo escala          | Nominal                         |
| Tipo medida          | 3 valores: local, on cloud, ambas                         |
| Fuente de medición   | Manual de la herramienta                         |

| Nombre medida 7     |Deuda Técnica|
|----------------------|--------------------------|
| Propósito            |Evaluar la cantidad de deuda técnica acumulada en el desarrollo de un producto software|
| Método de aplicación |Analizar el código y sobretodo el proceso de desarrollo para identificar áreas de deuda técnica (Deuda técnica intencionada o no intencionada)|
| Medición fórmula     |X = Sumatoria de las áreas de deuda técnica identificadas|
| Interpretación       |Cuanto mayor sea X, mayor será la cantidad de deuda técnica acumulada, lo que puede afectar la calidad del software y aumentar los costos de mantenimiento en el futuro|
| Tipo escala          |Ratio|
| Tipo medida          |Cuantitativo|
| Fuente de medición   |Mediante el análisis del código y del proceso de desarrollo|

| Nombre medida 8    |Número de métricas que analiza la herramienta|
|----------------------|--------------------------|
| Propósito            |Analizar las distintas métricas de calidad sobre un código que soporta cada herramienta|
| Método de aplicación |Listar el número de métricas de medición de calidad soportadas|
| Medición fórmula     |X = Número de métricas de medición de calidad soportadas|
| Interpretación       |Cuanto mayor sea X, de más metricas de medición de la calidad de un código disponfremos y y mayor será la capacidad de evaluación de la herramienta en términos de calidad del código. |
| Tipo escala          |Ratio|
| Tipo medida          |Cuantitativo|
| Fuente de medición   |Documentación oficial de cada herramienta|