## Aspectos Trabajados

* **HU-100:** Se cumple con el criterio de aceptación que solicitaba poder tener los archivos agrupados por fecha y región de escaneo. Sin embargo, no se pudieron cumplir algunos criterios relacionados con nuestra implementación de la búsqueda debido al tipo de dato con el que funcionan las etiquetas de los archivos. Esto presentó varias dificultades al aplicar un filtro con una barra de búsqueda.

* **HU-200 (Selección de Cabecera):** Se logró cumplir con los dos primeros criterios de aceptación. El programa permite subir varios archivos y seleccionar uno de ellos con su respectiva información y etiquetas. Similar a lo mencionado en la HU-100, se presentaron dificultades al intentar buscar ciertos tags de un archivo debido al tipo de chequeo que implementamos. Necesita más información específica para lograr una búsqueda exitosa.

* **HU-300 (Interfaz para el Usuario):** Se implementó con éxito una interfaz simple y ordenada. Cumple con los criterios de mostrar la imagen del archivo seleccionado en un tamaño apropiado (y poder verlo en otra ventana). Además, le otorga al usuario la opción de mostrar por pantalla todas las etiquetas asociadas al archivo.

## Objetivos: ¿Se pudo cumplir lo propuesto?

Evaluando cada objetivo por separado:

1. **“El médico capacitado podrá obtener toda la información de la cabecera del archivo DICOM para una visualización completa de los datos.”**
   - Con lo presente en el prototipo, podemos considerar que se cumplió con lo que se propuso. El usuario, después de subir los archivos, tiene acceso inmediato a la imagen, la fecha del archivo y el ID del paciente. Además, con un botón fácil de encontrar, puede revisar todas las etiquetas que contiene el archivo si desea buscar otra información.

2. **“Implementar herramienta de buscador de archivos tipo DICOM para encontrar archivos específicos, mediante filtros como ID de paciente, edad, sexo, parte del cuerpo o fecha de estudio.”**
   - Podemos decir que se cumplió en cierta parte. Podemos aplicar búsqueda por ID de paciente, fecha y nombre del archivo. Sin embargo, con otras etiquetas se presentó un obstáculo que no nos permitía lograr una búsqueda exitosa. Esto se debe a que el tipo de chequeo que hacemos necesita más información de la que tal vez se tenga disponible (se necesita el nombre de la etiqueta y el contenido de esta en el archivo para asegurarse de que caiga dentro del filtro). Por lo tanto, no podemos asegurar que este objetivo se cumplió de la forma que esperábamos. Una alternativa que se podría implementar a futuro, en lugar de utilizar una barra de búsqueda, es usar una lista que colapse y presente varias opciones de etiquetas. Ya usamos ese método en algunas de las otras barras que implementamos.

3. **“Crear una interfaz para la utilización del programa, que permita visualizar los datos generales o los datos requeridos por el usuario.”**
   - Esto se logró con éxito. Tenemos ya implementada una interfaz simple y con indicaciones claras sobre lo que hace cada botón disponible. Permite trabajar con varios archivos a la vez, dejando al usuario con la opción de poder seleccionar un archivo a la vez y obtener su información. Además, es capaz de mostrar tanto la imagen como las etiquetas de un archivo en ventanas separadas por si se necesita.

Tomando todo esto en cuenta, creemos que el proyecto generalmente fue un éxito, ya que logramos levantar un prototipo bien desarrollado y sólido. Sin embargo, el aspecto que presenta más fallas es el que es de mayor utilidad para este programa en particular. Si bien se pueden aplicar algunas búsquedas, el método que implementamos no entregó los resultados que esperábamos ver, y nos faltó revisar algunas alternativas de búsqueda con mayor anticipación para asegurarnos de poder tener esta funcionalidad al mismo nivel de calidad que el resto del software. En el futuro de este proyecto, consideramos explorar otros métodos para aplicar filtros a las etiquetas y, además, pensamos que sería una buena idea implementar otras herramientas de trabajo con imágenes DICOM, como aplicar filtros o presentar vistas en varias dimensiones.

## Puntos que Influyeron en Nuestro Proyecto

1. **Consultas con el cliente:** Desde un principio, buscamos conversar con el cliente para aclarar ciertos puntos sobre el contexto en el proceso de diseño. Esto nos ayudó a definir de mejor manera ciertos aspectos a considerar o excluir en las historias de usuario y en ciertos diseños del prototipo.

2. **Historias de usuario:** Nuestras historias de usuario fueron nuestro principal punto de referencia a la hora de discutir qué opciones se podrían incluir en el prototipo y cómo debían ser implementadas. Gracias al contexto del cliente, pudimos imaginar de mejor manera los escenarios de uso del programa y cómo nosotros, como posibles usuarios, quisiéramos tener ciertas funcionalidades o el diseño del programa.

3. **Mejor planificación:** Al notar los errores que presentaba nuestra barra de búsqueda al intentar aplicar filtros (como que se perdían los archivos DICOM subidos o se necesitaba más información para obtener una búsqueda correcta), creemos que una mejor planificación para probar esta funcionalidad nos hubiera ayudado a corregir errores o explorar alternativas.