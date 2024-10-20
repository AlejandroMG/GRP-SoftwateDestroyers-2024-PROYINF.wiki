# Concerns:  
  
## 1- Modificabilidad:  
El cliente necesita que la aplicación sea modificable fácilmente para que, en un futuro, pueda agregar nuevas funcionalidades o cambiar la forma en que se visualizan los archivos DICOM ahorrando en costo o tiempo de desarrollo.  

Impacto en decisiones de arquitectura:  
Diseño modular: La aplicación deberá tener sus funciones modularizadas para que sean independientes entre si y los cambios en estas no afecten a todo el código .  

Patrones de diseño: El uso del Patrón Model-View-Controller (MVC) ayudará a mantener una separación entre funcionalidad, interfaz y lógica.  

Diseño actual: En el sistema actual no se usa un patrón de diseño ni se modularizan marcadamente las distintas funciones.  

Cambios a implementar: Debido a lo anterior descrito habrá que implementar estos cambios, asegurándose de que se definan las interfaces correctas según los modelos implementados para reducir la dependencia entre dichos módulos.  
  
  
## 2- Rendimiento:  
Dado a que se necesita poder manejar las imágenes medicas de forma remota y no local, los estudios se han guardado dentro de la base de datos, además teniendo en cuenta de que los estudios DICOM tienen un tamaño voluminoso en términos de almacenamiento, esto generaría demoras en la visualización de las imágenes, afectando directamente el rendimiento.  
  
Decisiones de arquitectura: Para que el usuario pueda visualizar las imágenes medicas, es importante utilizar un gestor de base de datos más complejo como es el caso de MySql, que permite guardar la data en formato binario.  
  
El diseño permite almacenar correctamente los archivos, pero para poder asegurar un mejor rendimiento se debería implementar una limpieza de la base de datos periódica con el fin de mantener un menor tiempo de respuesta ante las consultas.   
  
  
## 3- Exactitud y usabilidad:  Precisión y calidad en la visualización y edición de imágenes.  
Impacto en atributos de calidad: Los radiólogos dependen de la calidad visual de las imágenes DICOM para hacer diagnósticos precisos, lo que significa que la precisión en la visualización y la correcta aplicación de los filtros es crítica.  
  
Decisiones de arquitectura: La selección de bibliotecas para procesar las imágenes (como Pydicom o PIL en Python) debe ser cuidadosa, asegurando que las operaciones como filtros, zoom y mediciones no afecten la integridad de la imagen. Además, se debe implementar un sistema de renderizado eficiente que garantice que no haya pérdida de calidad en la visualización de las imágenes.  