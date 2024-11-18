# Plan de Pruebas
## Prueba Ejecutada
Consiste en una prueba de sobrecarga mediante el uso de Apache JMeter, donde se simuló una subida repentina de usuarios generando solicitudes http, en un corto período de tiempo.
* Se simularon _Http requests_ de múltiples usuarios accediendo al endpoint _visualizar imagen dicom_, constó de la creación y uso de 1000 hilos en 6 segundos.

* Se definió el límite de respuesta para una petición esperado de 1 segundo en el tiempo promedio de respuesta de la API.
Simulación de Carga:

## Pruebas no ejecutadas:
### Prueba de Consulta Masiva a la Base de Datos.  
Busca determinar la rapidez del sistema para responder a múltiples consultas a la base de datos.

Se usará la misma cantidad de hilos y tiempo de la prueba ejecutada para medir el tiempo de respuesta de la bd más el sistema. Luego se ajustará para evaluar el límite donde el tiempo de respuesta disminuye a partir de un tiempo establecido.  

### Prueba de Subida Masiva de Archivos DICOM
Buscará determinar si el sistema es capaz de manejar múltiples solicitudes de subida de archivos DICOM de manera concurrente bajo un tiempo determinado.

Se usará la misma cantidad de hilos y tiempo de la prueba ejecutada para medir el tiempo respuesta al subir los archivos dcm.

# Resultados y Análisis de resultados
## Gráfico 1: Resumen de rendimiento.
Este gráfico de barras muestra los resultados de la media, la mediana, y percentiles (90%, 95%, y 99%) con valores crecientes hasta los 921 ms.
y el tiempo máximo, correspondiente a 1284 ms.
Este porcentaje de error alto indica que la API no pudo mantenerse dentro del tiempo de respuesta esperado en condiciones de alta concurrencia.
![](https://github.com/AlejandroMG/GRP-SoftwateDestroyers-2024-PROYINF/blob/main/dicomviewerdjango/loadtests/Gr%C3%A1fico.png)

## Gráfico 2: Latencia de todos los hilos.
Este gráfico de dispersion muestra la latencia de todos los datos (hilos), asi como desviación, rendimiento, media, mediana.
![](https://github.com/AlejandroMG/GRP-SoftwateDestroyers-2024-PROYINF/blob/main/dicomviewerdjango/loadtests/Graph%20Results.png)

## Gráfico 3: Latencia vs. Timestamp.
Este gráfico busca mostrar cuántas veces la latencia superó el límite de 1 segundo (1000ms).
Se realizó exportando los datos del gráfico de resultados a un csv y graficando con pandas y pyplot.

![](https://github.com/AlejandroMG/GRP-SoftwateDestroyers-2024-PROYINF/blob/main/dicomviewerdjango/loadtests/latencia_vs_timestamp.png)

# Conclusión:
El response time (latencia) esperada, no se alcanza en algunos casos dada la gran cantidad de usuarios haciendo consultas en la app en un corto periodo de tiempo, esto servirá como una estimación de la capacidad para soportar un sobreuso de la app en corto de periodo de tiempo, con el fin de tomar medidas que permitan un bajo tiempo de respuesta en distintos casos.