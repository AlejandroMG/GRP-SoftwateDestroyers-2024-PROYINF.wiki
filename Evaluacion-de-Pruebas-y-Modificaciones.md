# Evaluación de las pruebas realizadas.  
### Pruebas de formato:  
Las pruebas estuvieron bien dirigidas en la comprobación de errores como de funcionalidades de la aplicación. Como resultado se pudo identificar cuales eran los formatos de archivos DICOM permitidos y los rechazados, así como también los atributos que se podían comprobar acerca de la cabecera DICOM. Sin embargo se pudo haber expandido este proceso para lograr una completitud en el testeo del sistema, como agregar las pruebas de casos de uso, el uso de casos frontera (como archivos con formato .dcm que en realidad no lo son) y otras que verificasen el flujo correcto del sistema.  
  
### Pruebas de obtención de metadata:  
La prueba de obtención de metadata, fueron útiles para detectar posibles accesos inválidos a valores de un archivo. Este tipo de pruebas también de forma indirecta, resultó de utilidad para detectar archivos DICOM con ciertos problemas o con ciertas cabeceras sin valor, como se nos dio un caso de utilizar un archivo DICOM el cual no tiene un atributo de de id definido. Aún así puede ser mejorada, pues al existir un montón de cabeceras, resulta lento el saber cada resultado correcto de cada archivo DICOM, por lo cual este tipo de prueba queda restringida solo a ciertos parámetros.  
  
# Modificaciones:  
### Herramientas para edición de Imágenes médicas  
Implementamos y separamos las herramientas de edición propuestas en las  HU-600, HU-700, en módulos independientes (un módulo para contraste, otro para negativo, brillo, escala de grises, etc.).
### Rationale: 
Al modularizar las herramientas de edición de imagen, se hará mas fácil implementar futuras funcionalidades o mejoras en estas herramientas, sin escalar el sistema completo.  