# Motivación de la POO

## Abstracción

* Abstraer es el proceso de identificar y representar los conceptos relevantes de un problema, conservando las propiedades y comportamientos esenciales para nuestro propósito e ignorando los detalles que no son relevantes en ese nivel.
* Abstraer es decidir qué queremos ver como una unidad y qué detalles podemos dejar fuera.

## Cohesión

* Cohesión es el grado en que los elementos agrupados dentro de un módulo están relacionados entre sí y contribuyen a un propósito común.
* La cohesión mide qué tan justificada está la decisión de colocar ciertos elementos juntos dentro de un mismo módulo.
* Un módulo tiene alta cohesión cuando sus partes (datos, operaciones, decisiones, responsabilidades) están estrechamente relacionadas. Tiene baja cohesión cuando reúne elementos que tienen poco que ver entre sí.
* Nuestro objetivo es que los módulos que diseñamos tengan una **alta cohesión**.

## Acoplamiento

* Acoplamiento es el grado de dependencia existente entre módulos.
* El acoplamiento mide cuánto necesita conocer, utilizar o asumir un módulo acerca de otros módulos para poder cumplir su responsabilidad.
* Es imposible que el acoplamiento de todos nuestros módulos sea 0, ya que alguno va a necesitar depender de otro por su naturaleza. Nuestro objetivo es entenderlo y minimizarlo.
    * **La idea es que un módulo X no dependa de un módulo Y en su totalidad. En cambio, depende de los servicios (métodos) que el módulo Y ofrece.**

## Aportes del paradigma de objetos

* Aporta poder de abstracción, alta cohesión y bajo acoplamiento/
* Permite la localidad de cambios. Es decir, que el sistema se pueda extender sin modificar lo que ya funciona.

## Arquitectura en capas

* Cada capa tienen un rol y responsabilidad claro.
* Cada capa depende solo de la capa inmediatamente inferior.
* Cada capa debería saber lo mínimo indispensable respecto a la capa de la que depende.
* Los principios de POO aplican en el diseño de cada capa, y en la relación entre ellas.

### Visualización

* Lógica de presentación (interfaz web, interfaz móvil, API).
* Lógica de aplicación (modelo del dominio, tests). **ESTA CAPA ES EL FOCO DE ESTA MATERIA**.
* Lógica de persistencia.
* Base de datos.

# Conceptos generales de la POO

## ¿Cómo es un sistema orientado a objetos?

* Se puede visualizar como una red o grafo de objetos.
* Toda instrucción se ejecuta dentro de algún objeto.
* No hay un objeto "main".
* Las clases tienen tanto los datos como el cómputo (instrucciones). No es como el enfoque imperativo (Pascal), en la que los tipos de datos (type) se declaraban separados de las instrucciones en sí (programa principal, *procedures*, y *functions*).

## Objetos, clases e instancias

* Un objeto es una abstracción de una entidad del dominio del problema. Ejemplos: Persona, Producto, Cuenta Bancaria, Auto, Plan de Estudios, etc.
* Puede representar también conceptos del espacio de la solución (estructuras de datos, tipos “básicos”, archivos, ventanas, conexiones, iconos, adaptadores, etc.).
* Cuando diseñamos/programamos, describimos clases.
* Cuando se ejecuta el programa tenemos instancias de esas clases. A estas instancias también las llamamos objetos.
* Un objeto tiene:
    * **Conocimiento** (o estado interno): en base a sus relaciones con otros objetos y estado interno.
    * **Comportamiento**: conjunto de mensajes a los que sabe responder.
    * **Identidad**: distingue a un objeto de otro, independientemente de su estado interno.

### Conocimiento

* Un objeto solo puede enviar mensajes a otros que conoce.
* Tipos de conocimiento:
    * Conocimiento interno: variables de instancia y estado del objeto.
    * Conocimiento externo: parámetros que recibe.
    * Conocimiento temporal: variables temporales.
    * Pseudo-variables: this, self, super.
* Un objeto no debería poder acceder al conocimiento interno de otro sin enviarle mensajes. Este principio se llama ocultamiento, y es la razón por la que las variables de instancia se declaran privadas.

### Comportamiento

* El comportamiento de un objeto está dado por el conjunto de mensajes que entiende.

### Método

* Un método es una operación definida en el contexto de una clase. Lo ejecuta una instancia al recibir un mensaje.

## Encapsulamiento y ocultamiento

### Encapsulamiento

* Implica agrupar en un mismo módulo (objeto) los datos y el comportamiento que opera sobre esos datos. Ayuda a obtener alta cohesión.

### Ocultamiento

* Un aspecto dentro del encapsulamiento. Las decisiones de diseño que puedan cambiar (representación interna, estructuras de datos, algoritmos) están protegidas tras interfaces estables. Ayuda a obtener bajo acoplamiento.

## Identidad e igualdad

### Identidad

* Es lo que distingue a una instancia de otra. Se compara con el operador `==`, y se puede pensar como el puntero a la ubicación en memoria de la instancia (porque va a ser distinto para todas las instancias).
* La identidad de un objeto deja de existir cuando el objeto es destruido (garbage collected).
* La identidad de un objeto nunca cambia.
* Dado que las variables son punteros a objetos (identidades), y los objetos se relacionan por variables, no necesito identificadores únicos / claves primarias para mantener relaciones.

### Igualdad

* Cada clase hereda un método equals, que nos dice si una instancia de esa clase es "igual" a otra. Este método heredado se puede redefinir.
* Por ejemplo, imaginemos una clase "Persona":
    * Se puede definir un método equals, que nos dice que si la variable de instancia "DNI" de una persona X es igual a la variable de instancia DNI de una persona Y, entonces el método equals devuelve true.
    * Ambos objetos son "iguales", pero su identidad sigue siendo distinta.

# Diseño (TO-DO)

# Relaciones objetosas

## ¿Qué significa que un objeto conoce a otro?

* Tiene una referencia en una variable de instancia (relación duradera)
* Le llega una referencia como parámetro (relación temporal)
* Lo crea (relación temporal/duradera)
* Lo obtiene enviando mensajes a otros que conoce (relación temporal)

## ¿Por qué motivos un objeto conoce a otro?

* Es su responsabilidad mantener a ese otro objeto en el sistema (tiene un, conoce a).
* Necesita delegarle trabajo (enviarle mensajes)

## this

* Es una pseudo-variable, cuyo valor no se puede cambiar manualmente. Apunta al objeto que ejecuta el método (receptor del mensaje que resultó en la ejecución del método),
* También se usa para desambiguar nombres de parámetros de nombres de variables de instancias (como en los constructores).

## Tipos

* Java tiene tipado estático fuertemente tipado.
    * Se debe declarar un tipo a cada variable.
    * El compilador chequea la correctitud del programa respecto a tipos.
* El tipo de una variable es lo que se escribe en su declaración en el momento que se crea la variable.
    * `Persona p = new Cliente();`
    * El **tipo** de p es Persona, no importa que se le haya asignado un cliente. El tipo de una variable nunca cambia.
* Cuando declaramos el tipo de una variable, el compilador controla que solo “enviemos a esa variable” mensajes acordes a ese tipo. En el ejemplo anterior, el compilador solo permite enviar a través de `p` los mensajes cuyas firmas estén declaradas en `Persona`.
* Cuando asignamos un objeto a una variable, el compilador controla que su clase sea “compatible” con el tipo de la variable.
    * En el ejemplo anterior, si Cliente es subclase de Persona (o la implementa si fuese una interfaz), no habría ningún error de compilación. Si ambos tipos no tuviesen relación, habría un error.
* Si queremos definir un tipo, agregándole implementación, debemos crear una clase. Si solo queremos crear un tipo que entienda una colección de firmas de métodos, sin importar su implementación, debemos crear una interfaz.

## Polimorfismo

* Objetos de distintas clases son polimórficos con respecto a un mensaje, si todos lo entienden, aun cuando cada uno lo implemente de un modo diferente.
* Polimorfismo implica:
    * Un mismo mensaje se puede enviar a objetos de distinta clase.
    * Objetos de distinta clase “podrían” ejecutar métodos diferentes en respuesta a un mismo mensaje. En la práctica esto se ve como 2 métodos con la misma firma y distinto código.
* Cuando dos clases Java implementan una interfaz, se vuelven polimórficas respecto a los métodos de la interfaz.

### Ventajas del polimorfismo

• Permite repartir mejor las responsabilidades (delegar).
• Desacopla objetos y mejora la cohesión (cada cual hace lo suyo).
• Concentra cambios (reduce el impacto de los cambios).
• Permite extender sin modificar (agregando nuevos objetos).
• Lleva a código más genérico y objetos reutilizables.
• Nos permite programar por protocolo, no por implementación.
* Evita preguntar por el tipo del objeto (`if instanceof`) 