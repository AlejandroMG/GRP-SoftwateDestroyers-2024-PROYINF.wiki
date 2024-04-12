Diagrama de contexto:

![diagrama de contexto](https://cdn.discordapp.com/attachments/1226258597084921882/1228004401323573280/image.png?ex=662a7738&is=66180238&hm=827cd4148ea7a9b325afe0c891a439e60cdb7c7d24244a9bd9a708a3b072e746&)

Supuestos después de conversar con el cliente:

* Solamente el radiólogo / cardiólogo interactúa directamente con el software. El paciente y/o el centro medico donde se realizan los exámenes nunca manipulan el programa.
* Los archivos DICOM son cargados por los radiólogos / cardiólogos hacia el software, por lo tanto el paciente no se involucra con los archivos.
* Se considerará el análisis de 1 archivo DICOM a la vez.
* Como los usuarios finales solo se encargan de el análisis en base a los datos de estos archivos, no se incluye conceptos como las maquinas de imagenología.