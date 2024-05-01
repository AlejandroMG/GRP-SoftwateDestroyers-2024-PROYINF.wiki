Diagrama de contexto:

![](https://media.discordapp.net/attachments/1226258597084921882/1228181946912473209/image.png?ex=6633ae52&is=66325cd2&hm=11cb59bbc88651ec22abe20cc2c56dbfb7845d199860e5b875d426c1abc31784&=&format=webp&quality=lossless&width=1632&height=680)

Supuestos después de conversar con el cliente:

* Solamente el radiólogo / cardiólogo interactúa directamente con el software. El paciente y/o el centro medico donde se realizan los exámenes nunca manipulan el programa.
* Los archivos DICOM son cargados por los radiólogos / cardiólogos hacia el software, por lo tanto el paciente no se involucra con los archivos.
* Se considerará el análisis de 1 archivo DICOM a la vez.
* Como los usuarios finales solo se encargan de el análisis en base a los datos de estos archivos, no se incluye conceptos como las maquinas de imagenología.

* Explicación:
Para el sistema a implementar, capaz de mostrar información de la cabecera DICOM y sistema de búsqueda. Definimos 2 actores, los cuales son los usuarios finales del sistema, es decir ellos cargan el programa con un archivo DICOM y fija los criterios de visualización para el uso del programa, el cual se encarga de mostrar la información que es solicitada por los radiólogos y los cardiólogos, en base a los criterios planteados en el buscador.