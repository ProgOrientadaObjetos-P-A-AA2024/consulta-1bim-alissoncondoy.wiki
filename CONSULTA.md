# Python
## ¿Qué es un constructor en Python?
Los constructores se utilizan para crear instancias sobre los objetos de una clase. La función de los constructores es asignar valores a los elementos de clase cuando se crea un objeto de esa misma clase. Cuando un objeto se crea en Python, se inicializa el python constructor con la siguiente instrucción: def _ _ init_ _ (self).

Se pueden identificar dos categorías de constructores: el constructor por defecto, que no admite la inclusión de argumentos adicionales, y el constructor parametrizado. En este último, el primer parámetro, que siempre es el objeto en sí (self), se proporciona automáticamente. Los demás parámetros son especificados por el usuario o el programador.
## ¿Cómo definir un constructor en Python'
Es muy fácil definir un constructor en Python. Para ello utilizamos la instrucción def _ _ init_ _ (self) y, siguiendo la información brindada sobre el segundo tipo de constructor, lo construimos de la siguiente forma:

                                                               def _ _init_ _ (self, numero):
                                                               if isinstance (numero, int):

                                                               self.valor = numero  

                                                               self.cadena = self.int_a_romano( )

Como puedes observar en la representación anterior, nos encontramos con el método init, que define el constructor de la clase; los dos parámetros, que son el self y el número, y el desarrollo o cuerpo de este constructor
## ¿Qué es la programación orientada a objetos en Python?
Un objeto en Python es una colección única de datos (atributos) y comportamiento (métodos). Puedes pensar en los objetos como cosas reales que te rodean. Por ejemplo, considera las calculadoras.

Como puedes observar, los datos (atributos) son siempre sustantivos, mientras que los comportamientos (método) son siempre verbos.
Esta compartimentación es el concepto central de la programación orientada a objetos. Se construyen objetos que almacenan datos y contienen tipos específicos de funcionalidad.
## ¿Como se usa?
En Python, un objeto es una instancia de una clase. Las clases son como plantillas que definen la estructura y el comportamiento de los objetos. Cuando creas un objeto, estás creando una instancia específica de esa clase, con sus propios datos y métodos.

1. **Definir una clase:** Para crear un objeto en Python, primero debes definir una clase. Una clase es como un plano o un diseño para crear objetos. Define los atributos (variables) y métodos (funciones) que los objetos de esa clase tendrán.
2. **Crear una instancia de la clase:** Una vez que has definido una clase, puedes crear instancias de esa clase. Esto se hace llamando al nombre de la clase seguido de paréntesis (). Este proceso se llama "instanciación". Cada instancia creada será un objeto único con sus propios atributos y métodos.
3. **Acceder a los atributos y métodos del objeto:** Puedes acceder a los atributos y métodos de un objeto utilizando la notación de punto (.). Por ejemplo, si tienes un objeto persona con un atributo nombre, puedes acceder a él escribiendo persona.nombre.
4. **Modificar atributos del objeto:** Los atributos de un objeto pueden ser modificados asignándoles un nuevo valor utilizando la notación de punto (.). Por ejemplo, si quieres cambiar el nombre de una persona, puedes hacerlo asignando un nuevo valor al atributo nombre del objeto persona.
5. **Herencia:** Python admite la herencia, lo que significa que puedes crear nuevas clases basadas en clases existentes. La nueva clase hereda todos los atributos y métodos de la clase base y puede agregar o modificar su propio comportamiento.
## ¿Qué es una lista en Python?
Una lista en Python es un tipo de datos nativos construido dentro del lenguaje de programación Python. Estas listas son similares a matrices (o arrays) que se encuentran en otros lenguajes. Sin embargo, en Python se manejan como variables con muchos elementos. Aun así, las listas se consideran un tipo de datos para guardar colecciones de información.

Python tiene cuatro tipos de datos incorporados que sirven para guardar colecciones de datos: lista, tuple, set y diccionario. Estos tipos difieren en cuanto a función, desempeño y maleabilidad.
## ¿Cómo crear una lista en Python?
Crear una lista en Python es muy simple, y gracias que cuenta con dos alternativas para hacerlo, tenemos mucho más control sobre cómo y dónde es posible generar y gestionar una lista. El primer método para crear una lista en Python es utilizando la notación de corchetes [ ]. Revisemos cómo lograrlo.

> serpList = ["Boa", "Pitón", "Culebra venenosa", "Víbora Rayada"]

Eso es todo, ya que la notación de corchetes es bastante directa: simplemente envuelves el contenido que deseas añadir a tu lista con los corchetes cuadrados. La segunda manera es utilizando el constructor de lista; en este caso, la sintaxis es un poco diferente. Mira este ejemplo.

> serpList = list(("Boa", "Pitón", "Culebra venenosa", "Víbora Rayada"))

En este caso, el resultado de ambas líneas de código equivaldría más o menos al mismo, y sería idéntico en cada aspecto.
## Tupla (tuple)
Las tuplas en Python son un tipo o estructura de datos que permite almacenar datos de una manera muy parecida a las listas, con la salvedad de que son inmutables.
## Crear tupla Python
Las tuplas en Python o tuples son muy similares a las listas, pero con dos diferencias. Son inmutables, lo que significa que no pueden ser modificadas una vez declaradas, y en vez de inicializarse con corchetes se hace con (). Dependiendo de lo que queramos hacer, las tuplas pueden ser más rápidas.
> tupla = (1, 2, 3)
> print(tupla) #(1, 2, 3)

También pueden declararse sin (), separando por , todos sus elementos.

> tupla = 1, 2, 3
> print(type(tupla)) #<class 'tuple'>
> print(tupla)       #(1, 2, 3)

## Bibliografia
https://blog.hubspot.es/website/lista-python

https://ellibrodepython.com/tuplas-python

https://keepcoding.io/blog/como-definir-un-constructor-en-python/#:~:text=La%20funci%C3%B3n%20de%20los%20constructores,_%20init_%20_%20(self).

https://kinsta.com/es/blog/programacion-orientada-objetos-python/#:~:text=Un%20objeto%20en%20Python%20es,calculadora%20puede%20ser%20un%20objeto.