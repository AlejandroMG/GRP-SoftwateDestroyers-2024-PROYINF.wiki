Modelo de dominio:

![](https://media.discordapp.net/attachments/1226258597084921882/1232156334175027251/image.png?ex=6633a342&is=663251c2&hm=f2d572b8c86dd5166ae4606167dfa01ff5b93b525968e8121c2e57061432fea0&=&format=webp&quality=lossless&width=1100&height=586)

Supuestos después de conversar con el cliente:

* Solamente el radiólogo / cardiólogo interactúa directamente con el software. El paciente y/o el centro medico donde se realizan los exámenes nunca manipulan el programa.
* Los archivos DICOM son cargados por los radiólogos / cardiólogos hacia el software, por lo tanto el paciente no se involucra con los archivos.
* Se considerará el análisis de 1 archivo DICOM a la vez.
* Como los usuarios finales solo se encargan de el análisis en base a los datos de estos archivos, no se incluye conceptos como las maquinas de imagenología.

El modelo de dominio se entiende como el contexto exterior de la situación en la cual nuestro software será de utilidad. Es por ello que hemos definido a los pacientes quienes se realizarán diversos estudios los cuales quedarán asociados a un centro medico en donde los cardiologos y radiologos obtendrán los estudios de los pacientes y les darán un diagnostico a ellos. Nuestro software será el intermediario o herramienta principal en la cual los actores se apoyarán para realizar el correcto diagnostico de los estudios que se encuentran en formato de archivo DICOM. Se entiende que un paciente se realizará 1 o varios estudios, 1 o varios estudios quedan asociados a 1 o varios centros medicos que pueden acceder directamente a ellos, así como 1 cardiologo y/o radiologo visualiza 1 o muchos estudios asociados a uno o varios centros medicos. 