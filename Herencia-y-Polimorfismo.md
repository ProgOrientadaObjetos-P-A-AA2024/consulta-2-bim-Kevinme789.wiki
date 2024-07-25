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

## Polimorfismo
El polimorfismo se refiere a la capacidad de utilizar una interfaz única para objetos de diferentes clases. Python permite que diferentes clases tengan métodos con el mismo nombre, pero con implementaciones específicas para cada clase. Esto significa que un método puede comportarse de manera diferente dependiendo del objeto que lo invoque.

![](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-2-bim-Kevinme789/blob/8826639461b9217485015fed868c19b9d026520b/imagenes/polimorfismoEjemplo1.jpg)

En el ejemplo anterior, la función imprimir_informacion_vehiculo puede aceptar cualquier objeto que tenga un método mostrar_informacion, demostrando cómo el polimorfismo permite tratar objetos de diferentes clases de manera uniforme.

La combinación de herencia y polimorfismo en Python facilita la creación de estructuras de código flexibles y extensibles, donde las nuevas funcionalidades pueden ser añadidas o modificadas con facilidad, manteniendo al mismo tiempo la claridad y la cohesión del código.
### Ten en cuenta lo siguiente en cuanto al polimorfismo:
* El polimorfismo es la capacidad de objetos de diferentes clases para responder al mismo mensaje. En otras palabras, dos objetos de diferentes clases pueden tener métodos con el mismo nombre, y ambos métodos pueden ser llamados con el mismo código, dando respuestas diferentes.
* El polimorfismo es una forma de lograr una mayor flexibilidad en nuestro código.
## Bibliografía
Herencia en Python. (n.d.). El Libro De Python. https://ellibrodepython.com/herencia-en-python#extendiendo-y-modificando-m%C3%A9todos

Atareao. (2023, April 5). La herencia en Python o heredar metodos y atributos - atareao con Linux. Atareao Con Linux. https://atareao.es/pyldora/la-herencia-en-python/

Líderes en formación tecnológica, reskilling y upskilling | OpenWebinars. (n.d.). OpenWebinars.net. https://openwebinars.net/blog/python-estructuras-datos-poo/

(26) POO práctico - Polimorfismo con Python | LinkedIn. (n.d.). https://www.linkedin.com/pulse/poo-pr%C3%A1ctico-polimorfismo-con-python-johan-moises-ariza-mahecha/