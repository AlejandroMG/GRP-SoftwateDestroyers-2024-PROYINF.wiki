# Concerns:  
  
## 1- Modificabilidad:  
El cliente necesita que la aplicación sea modificable fácilmente para que, en un futuro, pueda agregar nuevas funcionalidades o cambiar la forma en que se visualizan los archivos DICOM ahorrando en costo o tiempo de desarrollo.  
### Explicación e impacto
Impacto en decisiones de arquitectura:  
Diseño modular: La aplicación deberá tener sus funciones modularizadas para que sean independientes entre si y los cambios en estas no afecten a todo el código .  

Patrones de diseño: El uso del Patrón Model-View-Controller (MVC) ayudará a mantener una separación entre funcionalidad, interfaz y lógica.  
### Análisis de diseño 
Diseño actual: En el sistema actual no se usa un patrón de diseño ni se modularizan marcadamente las distintas funciones.  

Cambios a implementar: Debido a lo anterior descrito habrá que implementar estos cambios, asegurándose de que se definan las interfaces correctas según los modelos implementados para reducir la dependencia entre dichos módulos.  
### Trade-off:
Modificabilidad vs Estabilidad:
Diseñar la aplicación para que sea altamente modificable introduce ciertos riesgos en la estabilidad del sistema. Cada cambio que se hace en un módulo puede causar efectos secundarios inesperados como errores en datos o pérdida de estos.
Esto impacta en que es más difícil asegurar el correcto funcionamiento de la aplicación.  
Riesgo: el riesgo principal es que se pierda la estabilidad del sistema en general, y se produzcan errores, bugs en el sistema final 
  
## 2- Rendimiento:  
### Explicación e impacto  
Dado a que se necesita poder manejar las imágenes medicas de forma remota y no local, los estudios se han guardado dentro de la base de datos, además teniendo en cuenta de que los estudios DICOM tienen un tamaño voluminoso en términos de almacenamiento, esto generaría demoras en la visualización de las imágenes, afectando directamente el rendimiento.  
  
Decisiones de arquitectura: Para que el usuario pueda visualizar las imágenes medicas, es importante utilizar un gestor de base de datos más complejo como es el caso de MySql, que permite guardar la data en formato binario.  
### Análisis de diseño:  
El diseño permite almacenar correctamente los archivos, pero para poder asegurar un mejor rendimiento se debería implementar una limpieza de la base de datos periódica con el fin de mantener un menor tiempo de respuesta ante las consultas.   
  
  
## 3- Exactitud y usabilidad:  Precisión y calidad en la visualización y edición de imágenes.  
### Explicación e impacto
Los especialistas médicos a la hora de 
utilizar la aplicación web buscan que esta ofrezca
una serie de funcionalidades que le ayuden en el análisis
de las imágenes medicas. Esto mismo guiado por la idea de 
aumentar los diagnósticos que pueden realizar.
Es por esto que resulta importantísimo para los
especialistas el que el sistema posea una interfaz simple 
de utilizar que les facilite el trabajo y a su vez asegurando
que las distintas funcionalidades brindadas por la aplicación web
cumpla con las expectativas de manipulación y edición
de los archivos DICOM, evitando así posibles errores a la hora de 
realizar diagnósticos. 
 
### Análisis de diseño 
 
Nuestra aplicación brinda al usuario una interfaz intuitiva y
fácil de utilizar con botones llamativos para un rápido 
entendimiento del especialista, a su vez permite la visualización
de los distintos archivos DICOM que se quieran trabajar, herramientas como filtros,
mediciones y ajustes de imagen sean accesibles y fáciles de usar.
Un mal diseño puede generar confusión y errores. 

### Trade-off
Algo importante que se tiene en cuenta para lograr todo esto es el trade-off entre 
el rendimiento y la exactitud/usabilidad, puesto que para brindar herramientas y funcionalidades
precisas como lo pueden ser el zoom y los distintos filtros para el análisis de las 
imágenes medicas, esto requiere un gran procesamiento por lo tanto pasa a llevar también el 
lado del rendimiento, siendo necesario optimizar ciertas operaciones, por lo cual no se puede asegurar
la máxima calidad en cuanto a usabilidad dado que también el rendimiento debe ser asegurado, teniendo que
buscar un equilibrio entre ambos.
  

Usabilidad del sistema para profesionales médicos.   
  
Nuestra aplicación brinda al usuario una interfaz intuitiva y
fácil de utilizar con botones llamativos para un rápido 
entendimiento del especialista, a su vez permite la visualización
de los distintos archivos DICOM que se quieran trabajar, herramientas como filtros,
mediciones y ajustes de imagen sean accesibles y fáciles de usar.
Un mal diseño puede generar confusión y errores.  
  
Por otro lado también buscamos aumentar estas herramientas claves para lo que es 
el análisis de estas imágenes medicas, con funcionalidades como herramientas de medición
y vistas ortogonales de las visualizaciones DICOM.  
  
Algo importante que se tiene en cuenta para lograr todo esto es el trade-off entre 
el rendimiento y la exactitud/usabilidad, puesto que para brindar herramientas y funcionalidades
precisas como lo pueden ser el zoom y los distintos filtros para el análisis de las 
imágenes medicas, esto requiere un gran procesamiento por lo tanto pasa a llevar también el 
lado del rendimiento, siendo necesario optimizar ciertas operaciones, por lo cual no se puede asegurar
la máxima calidad en cuanto a usabilidad dado que también el rendimiento debe ser asegurado, teniendo que
buscar un equilibrio entre ambos.

Así mismo en la usabilidad entran detalles sobre el implementar herramientas mas complejas de análisis pueda
llevar a resultar en una interfaz mas difícil de entender para los distintos usuarios de la aplicación. 

