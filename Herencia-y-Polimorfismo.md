# Herencia y Polimorfismo en Python
## Herencia
La herencia es un proceso mediante el cual se puede crear una clase **hija** que hereda de una clase **padre**, compartiendo sus métodos y atributos. Además de ello, una clase hija puede sobreescribir los métodos o atributos, o incluso definir unos nuevos.
Se puede crear una clase **hija** con tan solo pasar como parámetro la clase de la que queremos heredar. En el siguiente ejemplo vemos como se puede usar la herencia en Python, con la clase Carro que hereda de Transporte. Así de fácil.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-2-bim-Kevinme789/blob/133e16d3bcd4227bccda568e0ce9cb7e262328de/imagenes/herenciaEjemplo1.jpg)

### Una clase puede heredar de varias clases
Es posible tener una clase que herede de varias clases simultáneamente, lo que se conoce como herencia múltiple. La sintaxis para crear una clase con herencia múltiple consiste en especificar varios nombres de clases en los paréntesis después del nombre de la clase **hija**. La clase **hija** hereda atributos y métodos de todas las clases **padre**. Por ejemplo:

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-2-bim-Kevinme789/blob/6f288662a3bd3323cedad98c480839781b09b5a2/imagenes/herenciaEjemplo2.jpg)

### Las clases anidadas
Las clases anidadas son clases que se definen dentro de otras clases. Una clase anidada es una clase completamente funcional que se comporta de la misma manera que cualquier otra clase, pero está «anidada» dentro de otra clase. Las clases anidadas pueden acceder a los atributos y métodos de la clase padre, lo que puede ser útil para organizar el código de manera más clara y eficiente.

Por ejemplo:

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-2-bim-Kevinme789/blob/6f288662a3bd3323cedad98c480839781b09b5a2/imagenes/herenciaEjemplo3.jpg)

En resumen, la herencia en Python te permite aprovechar las habilidades y conocimientos de las clases base para crear nuevas clases. Esto puede ahorrarte tiempo y esfuerzo en la programación, y puede llevarte a tener un programa final exitoso y completo. 

## Bibliografía
Herencia en Python. (n.d.). El Libro De Python. https://ellibrodepython.com/herencia-en-python#extendiendo-y-modificando-m%C3%A9todos

Atareao. (2023, April 5). La herencia en Python o heredar metodos y atributos - atareao con Linux. Atareao Con Linux. https://atareao.es/pyldora/la-herencia-en-python/