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

![](https://qph.cf2.quoracdn.net/main-qimg-c60a21383f9c150c890222d248d83337-pjlq)

### ¿Es MongoDB una base de datos SQL o NoSQL?

MongoDB es una base de datos de documentos que ofrece una gran escalabilidad y flexibilidad, y un modelo de consultas e indexación avanzado.MongoDB es una base de datos NoSQL, ya que almacena los datos en un documento ‘.json’, y no en tablas relacionadas entre sí como lo haría una base SQL. Las Bases SQL son óptimas para datos estructurados, mientras que las bases NoSQL son apropiadas para datos estructurados, semiestructurados, y no estructurados. Debido a que las bases NoSQL no tienen un esquema rígido, resultan en una estructura más flexible, capaz de albergar diversos tipos de datos.

![](https://dbaexperts.tech/wp/wp-content/uploads/2022/02/NoSQL4.png)



### ¿Qué es una API?

Las API(application programming interface) son un conjunto de reglas o protocolos que hacen de intermediario entre dos sistemas, lo que permite que una aplicación se comunique con otra y pida datos o acciones específicas.Una API sirve para intercambiar datos entre diferentes tipos de software y así automatizar procedimientos y desarrollar nuevas funcionalidades. Las API permiten compartir solo la información necesaria, manteniendo ocultos otros detalles internos del sistema, lo que ayuda a la seguridad del sistema. Los servidores o dispositivos no tienen que exponer completamente los datos: las API permiten compartir pequeños paquetes de datos, relevantes para la solicitud específica.

![](https://sp-ao.shortpixel.ai/client/to_auto,q_glossy,ret_img,w_950,h_430/https://blog.finerioconnect.com/wp-content/uploads/2020/04/como-funciona-una-api.jpg)

Las API se pueden clasificar por casos de uso: API de datos, API de sistemas operativos, API remotas y API web.


**API de datos (o bases de datos)**: Se utiliza para conectar aplicaciones y sistemas de gestión de bases de datos.


**API del sistema operativo (local)**: Se usa para definir cómo las aplicaciones usan los servicios y recursos del sistema operativo.


**API remotas**: Se utiliza para definir cómo interactúan las aplicaciones en diferentes dispositivos.


**API web**: Se utiliza para permitir la transferencia de datos y funcionalidades a través de Internet mediante el protocolo HTTP.


Hoy en día, la mayoría de las API son API web. Las API web son un tipo de API remota (lo que significa que la API utiliza protocolos para manipular recursos externos) que exponen los datos y la funcionalidad de una aplicación a través de Internet.

Los 4 tipos principales de API son:


**API abiertas**: Las API abiertas son interfaces de programación de aplicaciones de código abierto que se puede acceder con el protocolo HTTP. También conocidas como API públicas, han definido endpoints de API y formatos de solicitud y respuesta.


**API de socios**: Las API de socios conectan a socios comerciales estratégicos. Normalmente, los programadores acceden a estas API en modo de autoservicio a través de un portal público para programadores de API . Aún así, deben completar un proceso de incorporación y obtener credenciales de inicio de sesión para acceder a las API de socios.


**API internas**: Las API internas o privadas permanecen ocultas para los usuarios externos. Estas API privadas no están disponibles para usuarios fuera de la empresa. En cambio, las organizaciones los utilizan para mejorar la productividad y la comunicación entre diferentes equipos de desarrollo internos.


**API compuestas**: Las API compuestas combinan múltiples API de datos o servicios. Permiten a los programadores acceder a varios endpoints en una sola llamada. Las API compuestas son útiles en la arquitectura de microservicios, donde la realización de una única tarea puede requerir información de varias fuentes.

### ¿Qué es Postman?

Postman es una aplicación software que permite a los desarrolladores crear, usar y compartir APIs. Debido a una interfaz intuitiva, facilita y agiliza el proceso de experimentar con APIs.

![](https://voyager.postman.com/illustration/diagram-api-testing-types-postman-illustration.svg)

### ¿Qué es el polimorfismo?

El polimorfismo (muchas formas) en programación hace referencia a aquellos métodos, funciones, u operadores con el mismo nombre que pueden utilizarse en muchos objetos o clases. Es común utilizar el polimorfismo en métodos de clases, dándonos la posibilidad de tener varias clases con un método del mismo nombre.

El polimorfismo también es compatible con la herencia, las clases ‘hijas’ heredarán las propiedades y métodos de la clase ‘padre’. Dado que comparten información al provenir de una misma clase, un método del mismo nombre puede ejecutarse con cada una de ellas. Por supuesto, cada subclase puede disponer de código adicional y exclusivo más allá del que hereda.

![](https://desarrolloweb.com/archivoimg/general/2980.gif)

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

![](https://coderpad.io/wp-content/uploads/2022/05/coderpad-python-magic-methods-cheat-sheet-1024x799.png)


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

