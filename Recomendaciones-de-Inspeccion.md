# Refactor:  
Severidad: Alta  
Descripción: La función open_dicom_folder(),presenta una complejidad cognitiva de 20 ptos. lo cual significa el grado de dificultad en entender el flujo de control del código.   
Una alta complejidad es más resulta en que es más difícil de leer, probar y modificar, por lo que se propone refactorizar la función en partes más pequeñas.  

Recomendaciones de SonarCloud:  

Extraer condiciones complejas en una nueva función.  
Los operadores mixtos en una condición aumentarán la complejidad. Extraer la condición en una nueva función con un nombre apropiado reducirá la carga cognitiva.  
Dividir funciones grandes.  
Las funciones grandes pueden ser difíciles de entender y mantener. Si una función hace demasiadas cosas, considere dividirla en funciones más pequeñas y manejables. Cada función debe tener una única responsabilidad.  
Evite la anidación profunda regresando temprano.  
Para evitar la anidación de condiciones, procese los casos excepcionales primero y return temprano.  

Resumen: Se dividira la funcion en partes mas pequeñas y se procesarán datos excepcionales primero.  


# Repeat error message:  
Severidad: Crítica 
Descripción: Este issue que puede parecer inofensivo, a la larga puede generar problemas y dificultad en el mantenimiento del proyecto.  
El repetir constantemente un mensaje es una mala practica, ya que si nuevamente debemos utilizarlo, seguiremos repitiendo cada vez más este mismo 
mensaje, lo que si en algun momento fuera necesario cambiar, se tardaría mucho más de lo esperado, perdiendo tiempo valioso en una mala practica.  

Recomendaciones de SonarCloud:  

Nos recomienda crear una variable por cada tipo de mensaje, de esta forma, cuando el proyecto crezca, solamente añadiremos el nombre de la variable. 
Además si fuera necesario cambiar lo que dice el mensaje, bastaría con cambiar el contenido de esta, haciendo que sea mucho más simple y dando orden
y buena mantenibilidad al proyecto.  

Resumen:  

Se creará una variable que guarde el texto del mensaje, y se seguirá haciendo esta practica por cada mensaje de error utilizado.  