### ¿Para qué usamos Clases en Python?

Una clase en Python nos permite definir un molde y utilizarlo para crear objetos, logrando así un código más eficiente y ahorrando tiempo. Los objetos creados a partir de una clase son una instancia de esta, por lo que tienen las mismas propiedades y comportamientos definidos por la clase, pero pueden tener valores diferentes para los atributos que se definen.

****Sintaxis:****

En Python, una clase se define mediante la palabra clave «class», seguida del nombre de la clase y dos puntos (:) y luego el cuerpo. El cuerpo de la clase contiene definiciones de métodos y atributos, que pueden ser públicos o privados según su acceso. Es necesario agregar el atributo predeterminado (self) aun si hay otros atributos en uso.

****Ejemplo:****

    class Usuario:
      def __init__(self, nombre, apellido):
        self.nombre = nombre
        self.apellido = apellido
      def saludo(self):
        print(f"Hola, mi nombre es {self.nombre} {self.apellido}.")

    Usuario1 = Usuario("Bob", "Anderson")
    Usuario2 = Usuario("Zoe", "Jones" )

    print(Usuario1.nombre)
    Usuario2.saludo()



### ¿Qué método se ejecuta automáticamente cuando se crea una instancia de una clase?

Se trata del método \_\_init__. Es un método especial de clase en Python. El objetivo fundamental del método \_\_init__ es el de inicializar, es decir asignar los atributos al objeto que creamos. No tiene ninguna otra función y se utiliza exclusivamente en clases.


### ¿Cuáles son los tres verbos de API?


Al tratar con las API el uso de verbos es vital. Estos se conocen como verbos ‘http’.
Dichos verbos, son un conjunto de métodos que nos permiten especificar la acción que queremos realizar, facilitando la comunicación entre cliente y servidor. Hay varios de estos verbos, pero algunos se usan con mayor frecuencia, por ejemplo:


_GET_: El verbo GET se utiliza para solicitar información del servidor. Es una acción segura e idempotente por lo que no tendrá ningún efecto en el servidor y el resultado será el mismo por muchas veces que lo realicemos.


_POST_: El verbo POST sirve para enviar datos al servidor y crear o actualizar recursos.La información es enviada por medio del cuerpo. Este verbo no es idempotente ergo, puede crear el mismo recurso múltiples veces.


_PUT_: El verbo PUT sirve para enviar datos al servidor y crear o actualizar recursos.
A diferencia de POST es idempotente, por lo que llamar la misma petición repetidas veces tendrá el mismo resultado. 



### ¿Es MongoDB una base de datos SQL o NoSQL?

MongoDB es una base de datos NoSQL, ya que almacena los datos en un documento ‘.json’, y no en tablas relacionadas entre sí como lo haría una base SQL.



### ¿Qué es una API?

Las API(application programming interface) son un conjunto de reglas o protocolos que hacen de intermediario entre dos sistemas, lo que permite que una aplicación se comunique con otra y pida datos o acciones específicas.Una API sirve para intercambiar datos entre diferentes tipos de software y así automatizar procedimientos y desarrollar nuevas funcionalidades.



### ¿Qué es Postman?

Postman es una aplicación software que permite a los desarrolladores crear, usar y compartir APIs. Debido a una interfaz intuitiva, facilita y agiliza el proceso de experimentar con APIs.


### ¿Qué es el polimorfismo?

El polimorfismo (muchas formas) en programación hace referencia a aquellos métodos, funciones, u operadores con el mismo nombre que pueden utilizarse en muchos objetos o clases. Es común utilizar el polimorfismo en métodos de clases, dándonos la posibilidad de tener varias clases con un método del mismo nombre.

El polimorfismo también es compatible con la herencia, las clases ‘hijas’ heredarán las propiedades y métodos de la clase ‘padre’. Dado que comparten información al provenir de una misma clase, un método del mismo nombre puede ejecutarse con cada una de ellas. Por supuesto, cada subclase puede disponer de código adicional y exclusivo más allá del que hereda.

**Ejemplo:**

    class Animal:
      def __init__(self, nombre, especie):
        self.nombre = nombre
        self.especie = especie
   
      def sonido(self):
        raise NotImplementedError


    class Perro(Animal):
      def sonido(self):
        return "Guau!"


    class Gato(Animal):
      def sonido(self):
        return "Miau!"


### ¿Qué es un método dunder?


Los métodos ‘dunder’ (Double under), son un conjunto de métodos de clase incorporados en python que permiten personalizar clases y objetos. Los dunder pueden cambiar el comportamiento del código, y pueden mejorar la funcionalidad y flexibilidad de los programas Python. Es necesario escribir dos guiones bajos(__) antes y después de dichos métodos, por ejemplo: \_\_repr_\_


### ¿Qué es un decorador de python?

Los decoradores son herramientas que nos permiten modificar el comportamiento de una función o clase, pero sin la necesidad de alterar la estructura. ayudan a acortar nuestro código y hacerlo más legible. Básicamente, un decorador es una función que añade nueva funcionalidad a la función que se pasa como argumento.


**Sintaxis:**


Para llamar el decorador es necesario incluir una arroba(‘@’) de prefijo seguido del nombre del decorador, e incluirlo en la parte superior del objeto que deseamos decorar.


**Ejemplo:**

    def decorator(f):
      def new_function():
        print("Funcionalidad Extra")
        f()
      return new_function


    @decorator
    def initial_function():
      print("Funcionalidad inicial")


    initial_function()

