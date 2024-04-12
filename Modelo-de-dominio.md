Modelo de dominio:

![](https://media.discordapp.net/attachments/1226258597084921882/1228170311552204810/image.png?ex=662b11bc&is=66189cbc&hm=2d5fb7efe109a0380eb422358be455421b38ca57d5eb8dbe8bd0e8dc19190368&=&format=webp&quality=lossless&width=1896&height=1118)

Supuestos después de conversar con el cliente:

* Solamente el radiólogo / cardiólogo interactúa directamente con el software. El paciente y/o el centro medico donde se realizan los exámenes nunca manipulan el programa.
* Los archivos DICOM son cargados por los radiólogos / cardiólogos hacia el software, por lo tanto el paciente no se involucra con los archivos.
* Se considerará el análisis de 1 archivo DICOM a la vez.
* Como los usuarios finales solo se encargan de el análisis en base a los datos de estos archivos, no se incluye conceptos como las maquinas de imagenología.

Relaciones entre entidades:
1 radiologo / cardiologo realiza la carga de 1 archivo DICOM y aplica / no aplica filtros a la visualización de los datos obtenidos.