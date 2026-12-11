# OO1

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

# Relaciones objetosas

## ¿Qué significa que un objeto conozca a otro?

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

* Objetos de distintas clases son polimórficos con respecto a un mensaje, si todos lo entienden, aún cuando cada uno lo implemente de un modo diferente.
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

# Herencia

## La prueba "es-un" y el principio de sustitución

* Es una manera intuitiva de darse cuenta si una clase debería o no heredar de otra
* Su versión más precisa es el principio de sustitución de Liskov:
    * Si en un programa estamos usando un objeto de una clase X, pero lo reemplazamos por un objeto de cualquiera de las subclases de X, no debería romperse nada.

## super

* Es una pseudo-variable, igual que this.
* Funciona igual que this, es decir, sirve para que el objeto se mande mensajes a sí mismo. La única diferencia es la manera en la que se realiza la búsqueda de métodos.
    * Con this, la búsqueda empieza en la clase de la que es instancia el objeto receptor.
    * Con super, la búsqueda empieza una clase por encima de donde está escrito el super.
* En los constructores se usa también para reutilizar comportamiento de otro constructor. Esto es particular de Java, ya que en este lenguaje no se heredan los constructores.

## Especialización y generalización

* Sacar Cuadrado de Figura sería especialización
* Sacar Figura de Cuadrado y Círculo sería generalización. Suele llevar a una clase abstracta.

## Situaciones de herencia

### Situaciones deseadas

* Subclasificar para especializar
    * Ambas clases concretas
    * La subclase extiende métodos de la superclase para especializarlos, usando super.
* Herencia para especificar
    * La superclase es abstracta, y tiene métodos concretos y abstractos
    * La subclase implementa los métodos abstractos.
* Subclasificar para extender
    * La subclase agrega nuevos métodos que no están en la superclase. Esta última puede ser abstracta o concreta.

### Situaciones no deseadas

* Heredar para construir
    * Hereda comportamiento y estructura, pero cambia el tipo (no-es-un).
    * Un ejemplo sería una pila que hereda de una lista.
    * Si es posible, reemplazar por composición (componer para construir).
* Subclasificar para generalizar (no es lo mismo que generalización)
    * Sucede cuando se crea una subclase que resulta más general que su clase padre. Redefine métodos del padre para aceptar casos más amplios o quitar restricciones.
* Subclasificar para limitar
    * La subclase reimplementa un método para que este deje de funcionar / limitarlo. 
    * Solo tiene sentido si no puedo reordenar la jerarquía (para especializar)
* Herencia indecisa (subclasificación por varianza)
    * Se tiene 2 clases hermanas, pero se usa una como padre de otra en vez de generalizar.

## Resumen de asignación de tipos y method lookup
|  En compilación |  En ejecución |
|---|---|
|  Cada variable tiene un tipo. Se define en su declaración |  Cada objeto es instancia de una clase (eso nunca cambia). Se define al hacer new Clase() |
|  En cada asignación se chequea que el tipo del valor (derecha) sea el mismo o un subtipo del de la variable (izquierda) |  Cuando el objeto recibe un mensaje, el método se comienza a buscar en su clase (binding dinámico). La única excepción es el super. |
|  En cada envío de mensaje se chequea que el tipo de la variable incluya la firma del mensaje |  El tipo de la variable que apunta al objeto "no importa" |

## Visibilidad

* El ocultamiento de información favorece el bajo acoplamiento.
* Las variables de instancia son siempre privadas.
    * Si en una subclase, para extender o especializar, dependo de ese conocimiento, cambio la visibilidad de mis variables a *"protected"*
* En el paradigma OO, una variable protegida puede ser accedida por su clase y sus subclases. Sin embargo, en java, una variable puede ser accedida por su clase, sus subclases, y cualquier otra clase que esté ubicada en el mismo paquete (*package*).

# Testing

* Es asegurarse de que el programa:
    * Hace lo que se espera
    * Lo hace como se espera que lo haga
    * No falla

## ¿De qué tipo son los tests que usamos en OO1?

* Tests funcionales.
    * Porque testean requerimientos funcionales.
* Tests automatizados.
    * No requieren interacción del programador. Es algo que se ejecuta. Es parte del software y un indicador de su calidad.
* Tests de unidad
    * Cada test es sobre una parte mínima del programa. En el caso de objetos, la unidad es el método.

## Tests de unidad

* Hacer un test de unidad en POO consiste en:
    * El objeto se define con cierto estado interno.
    * El objeto, cuando recibe un mensaje para ejecutar un método, recibe también parámetros.
    * Dadas las 2 condiciones descritas, deberíamos saber tanto el valor esperado de retorno del método como el estado interno esperado del objeto (posterior a la ejecución del método).

## Funcionamiento de un Test en jUnit

1. Se listan todos los métodos marcados como @Test de todas las clases.
2. Se elige uno de los test, por ejemplo `calcularEdadTest()` de la clase `PersonaTest`.
3. Se hace `p = new PersonaTest()` (p es un nombre de ejemplo). Esto garantiza la independencia entre test, ya que se crea una nueva instancia por cada @Test.
4. Se ejecuta el @BeforeEach de `PersonaTest`.
5. Al objeto instanciado guardado en `p`, se le envía el mensaje `p.calcularEdadTest()`.
6. Se ejecuta el @AfterEach.
7. Vuelve al paso 2 (ya no va a elegir el mismo test).
* Como nota, el método `assertEquals` es *static* porque funciona como un procedimiento de un lenguaje estructurado. No es un envío de mensaje a un objeto.

## Cobertura

* Para saber cuan completos/integrales son nuestros tests – podemos medirlo de distintas formas:
    * Clases cubiertas, métodos cubiertos, líneas cubiertas.
    * Condicionales (ver que se ejecutaron con true y false).
    * Caminos/branches (ver si pasó por todos lados).
* Como escribir y mantener tests requiere esfuerzo no siempre maximizamos su cobertura. En general, solo elegimos testear métodos que tienen cierta complejidad, evitando testear cosas como *getters*, *setters* y constructores simples. Aunque cabe aclarar que la complejidad de un método es algo subjetivo.

## ¿Qué casos de prueba elegir?

* Un caso de prueba (o condiciones de test) es un conjunto de valores del estado interno del objeto y de parámetros que recibe en el mensaje.
* Como no podemos probar absolutamente todos los casos de prueba posibles, los seleccionamos usando las estrategias de particiones de equivalencia y valores de borde con tres valores.

### Particiones de equivalencia

* Una partición de equivalencia es un conjunto de casos que prueban lo mismo o revelan el mismo bug.
* Asumo que si un ejemplo de una partición pasa el test, los otros también lo harán. Elijo uno.
* Si se trata de valores en un rango, tomo un caso dentro y uno por fuera en cada lado del rango.

### Valores de borde con tres valores

* Cuando tenemos un rango de valores, tomamos los bordes y sus vecinos inmediatos válidos como casos de prueba.
* Por ejemplo, si tenemos un robot que puede estar en posiciones del 0 al 100:
    * Testeamos 0 y 100, porque son los bordes
    * Los vecinos inmediatos del 0 son el -1 y el 1. Tomamos el 1 ya que es el único válido
    * Los vecinos inmediatos del 100 son el 99 y el 101. Tomamos el 99 ya que es el único válido
* Cabe destacar que los valores elegidos dependen del método que se esté probando. Por ejemplo en este caso, para el método `goForwards()` usaríamos el 99 y el 100, y para el `goBackwards()` el 0 y el 1. No tendría sentido probar el `goForwards()` con 0 o 1, porque esos valores comparten la partición de equivalencia que ya se probó con el 99.

# Prototipos

* Es una manera de programar con objetos, pero sin clases.
* En general, se crea un objeto "prototipo", que tiene ciertas propiedades y comportamiento con valores definido. Luego, se crean copias de ese prototipo, y no queda relación desde el prototipo hacia su copia.
* JavaScript (ECMAScript) está orientado a prototipos.
* Todo objeto tiene a algo como prototipo. Si le pedís algo y no lo tiene, se lo pide al prototipo.
* La propiedad `objeto.__proto__` devuelve de qué es prototipo. Dicha propiedad se puede modificar para que nuestro objeto entienda más mensajes.
* En JavaScript, los objetos se crean con sintaxis Json, y tanto los métodos como las propiedades se almacenan en los slots del mismo. Por ejemplo:
```
      nuevoObjeto = {
          nuevaPropiedad : "pepe",
          nuevoMetodo : function() {
              return this.nuevaPropiedad;
          }
      };
```
## Funciones constructoras y .prototype

* Podemos definir funciones constructoras como:
```
function Auto(marca, modelo){
    this.marca = marca;
    this.modelo = modelo;
}
```
* Para crear un objeto con esa función, se hace `const auto1 = new Auto("Toyota", "Corolla")`
* ¿Cómo hacemos para que todos los objetos creados con esa función constructora, se creen en base a un prototipo que nosotros definimos?
* La función constructora tiene una propiedad `.prototype` que dice qué objeto va a usar como prototipo para crear la nueva instancia. Por defecto está vacío, pero podemos agregarle propiedades nosotros. Por ejemplo:
  ```
  Auto.prototype.getMarcaYModelo = function () {
      return `${this.marca} y ${this.modelo}`;
  }
  ```
* Ahora, cuando creamos un auto como por ejemplo: `const auto2 = new Auto("FIAT", "Palio")`
* auto2 tiene como prototipo a un objeto que conoce el método `getMarcaYModelo`, por lo que auto2 también lo entiende. De hecho, cualquier objeto creado con la función constructora definida lo va a entender, porque .prototype es una propiedad de la función constructora. Esto incluye a `auto1`, creado antes de modificar `.prototype`, ya que `.__proto__` en auto1 es un puntero al prototipo guardado en `.prototype`.

# Value Objects

* Son instancias que tienen ciertas características especiales

## Características

* Son inmutables, es decir, el valor de sus atributos no cambia.
* No tienen identificador. Si son iguales, eso implica que todos sus atributos coinciden.

## Implementación

* Todas sus variables de instancia se declaran con *final*.
* El constructor recibe todos sus atributos (pueden realizarse validaciones de parámetros).
* Como son inmutables, no se definen *setters*

## Ejemplos

* Moneda, Rango de fechas, Dirección, Coordenadas GPS, email, etc.

# Diseño

## Modelo de dominio

* Técnicas para identificar clases en un dominio:
|  Categoría de Clase Conceptual  |  Ejemplos |
|---|---|
|  Objeto físico o tangible |  Libro impreso  |
|  Especificación de una cosa |  Especificación del producto, descripción  |
|  Lugar |  Tienda |
|  Transacción |  Compra, pago, cancelación  |
|  Roles de la gente |  Cliente |
|  Contenedor de cosas |  Catálogo de libros, Carrito, Avión  |
|  Cosas en un contenedor |  Libro, Artículo, Pasajero  |
|  Otros sistemas |  Sistema de facturación de AFIP |
|  Hechos |  cancelación, venta, pago |
|  Reglas y políticas |  Política de cancelación |
|  Registros financieros/laborales  |  Factura/ Recibo de compra |
|  Manuales, documentos |  Reglas de cancelación, cambios de categoría de cliente |

* Técnicas para identificar asociaciones entre clases en un dominio:
|  Categoría |  Ejemplo |
|---|---|
|  A es una parte física de B |  Avión – Butaca / Asiento |
|  A es una parte lógica de B |  Etapa de vuelo - Vuelo |
|  A está físicamente contenido en B |  Pasajero - Avión |
|  A está lógicamente contenido en B |  Libro - Catálogo |
|  A es una descripción para B |  EspecificaciónDeProducto - Libro |
|  A es un miembro de B |  Piloto - Aerolínea |
|  A usa o maneja a B |  Cliente - Carrito |
|  A se comunica con B |  Cliente - Librería |
|  A está relacionado con la transacción B |  Cliente - Pago // Cliente - Agregar al carrito |
|  A es una transacción relacionada con otra transacción B |  Pago - Compra |
|  A es dueño de B |  Cliente - Carrito |

## Heurísticas para asignación de responsabilidades

### Responsabilidades de un objeto

* Hacer
    * Hacer algo por sí mismo
    * Iniciar una acción en otros objetos
    * Controlar o coordinar actividades de otros objetos
* Conocer (para hacer)
    * Conocer sus datos privados encapsulados
    * Conocer sus objetos relacionados
    * Conocer cosas derivables o calculables
* Usamos las heurísticas para ver cuáles de esas responsabilidades le asignamos a cada objeto.

### Experto

* Es una heurística que nos dice que deberíamos asignarle una responsabilidad a aquel objeto que tiene la información necesaria para realizar dicha responsabilidad.
* Puede suceder que el experto necesita información de otros objetos que conoce. En ese caso, es un experto en información "parcial".

### Creador

* Nos dice que una clase B debería tener la responsabilidad de crear instancias de una clase A cuando:
    * B es el único que usa objetos de clase A (ningún otro sabe de estos objetos).
    * B contiene objetos de clase A (no es simplemente que los conoce. los objetos A existen como parte de B y no tienen sentido fuera de él).df
    * B tiene los datos para inicializar objetos A (no necesita que se los pasen por parámetro)

### Polimorfismo

* Cuando el comportamiento varía según el tipo, asigne la responsabilidad a los tipos/las clases para las que varía el comportamiento.
* Esto nos permite sustituir objetos que tienen idéntica interfaz.

### "No hables con extraños"

* Evite diseñar objetos que recorren largos caminos de estructura y envían mensajes (hablan) a objetos distantes o indirectos (extraños).
* Dentro de un método de una clase, solo se deberían enviar mensajes a:
    * Self / this.
    * Un parámetro del método.
    * Un objeto asociado a this.
    * Un miembro de una colección que sea atributo de this.
    * Un objeto creado dentro del método.

## Heurísticas para diseño ágil orientado a objetos (S.O.L.I.D)

* Son principios relacionados a las heurísticas previamente mencionadas. Promueven alta cohesión y bajo acoplamiento.

### S. Single-Responsibility Principle

* Una clase debería ser responsable de únicamente una tarea, y ser modificada por una sola razón (alta cohesión).
* El resto de los principios vuelven de alguna forma a este.

### O. Open-Closed Principle

* Entidades de software (clases, módulos, funciones, etc.) deberían ser “abiertas” para extensión, y “cerradas” para modificación.
* Que sean abiertas a extensión significa que es posible añadirles nuevas funcionalidades sin complicaciones.
* Que sean cerradas a modificación significa que, al añadir una nueva funcionalidad, no se debe cambiar el diseño existente.
* Este principio nos da las siguientes prácticas que usamos en OO1:
    * "Todas las variables de instancia deben ser privadas"
    * "Deben evitarse las variables globales"
    * "Deben evitarse variables de instancia que sirvan como identificadores de tipo"

### L. Liskov Substitution Principle

* Ya discutido en la sección "La prueba "es-un" y el principio de sustitución"
* Si un programa utiliza una clase (clase A), y ésta es extendida (clases B, C, D, etc…) el programa tiene que poder utilizar cualquiera de sus subclases y seguir siendo válido.

### I. Interface-Segregation Principle

* Las clases no deberían verse forzadas a depender de interfaces que no utilizan. Cuando creamos interfaces (protocolos) para definir comportamientos, las clases que las implementan, no deben estar forzadas a incluir métodos que no va a utilizar.

### D. Dependency-Inversion Principle

* Los módulos de alto nivel de abstracción no deben depender de los de bajo nivel.
* Las abstracciones no deben depender de detalles. Los detalles deben depender de las abstracciones
* Términos:
    * **Módulos de alto nivel:** se refieren a los objetos que definen qué es y qué hace el sistema.
    * **Módulos de bajo nivel:** no están directamente relacionados con la lógica de negocio del programa (no definen el dominio). Por ejemplo, el mecanismo de persistencia o el acceso a red.
    * **Abstracciones:** se refieren a protocolos (o interfaces) o clases abstractas.
    * **Detalles:** son las implementaciones concretas, (cuál mecanismo de persistencia, etc).