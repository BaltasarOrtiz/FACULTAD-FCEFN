---
materia: Ingeniería de Software 1
unidad: 3
titulo: Conceptos Orientados a Objetos
tags:
  - facultad/fcefn
  - ingenieria-de-software-1
  - unidad-3
  - teoria
---

> **Materia:** [[00 - Índice - Ingeniería de Software 1|Ingeniería de Software 1]] · **Anterior:** [[Unidad 2 - Ingeniería de Requisitos|← Unidad 2]] · **Siguiente:** [[Unidad 4 - Metodologías Ágiles|Unidad 4 →]]

# Unidad 3 — Conceptos Orientados a Objetos

## Introducción

### ¿Qué es orientado a objetos?

En lugar de ver al software como una secuencia de instrucciones o funciones, lo organiza como una colección de **objetos**. Estos objetos son entidades discretas que encapsulan tanto **datos** (representados por **atributos**) como **comportamiento** (definido por **operaciones**).

**Aspectos fundamentales:** identidad, clasificación, polimorfismo y herencia.

### ¿Qué es el desarrollo orientado a objetos?

Antes de escribir código, se busca comprender el problema y modelarlo en términos de objetos y sus interacciones.

**El objetivo principal es crear un modelo del sistema que sea lo más cercano posible al mundo real**, lo que facilita la comprensión, el mantenimiento y la evolución del software.

### Abstracción

La abstracción es la capacidad de **enfocarse en los aspectos esenciales de una entidad, ignorando los detalles irrelevantes**. Es como crear un "esquema" simplificado de un objeto, resaltando lo que es importante para el problema en cuestión. En el desarrollo de software, la abstracción permite posponer decisiones de diseño e implementación hasta que se tenga una mejor comprensión del problema. Implica centrarse en **QUÉ ES** y **QUÉ HACE** un objeto.

El uso de la abstracción mantiene nuestra libertad de tomar decisiones y permite utilizar el mismo modelo para el análisis, diseño de alto nivel, estructura del programa, base de datos y documentación.

### Encapsulación

La encapsulación, también conocida como **ocultamiento de información**, consiste en **separar los aspectos internos de un objeto de su interfaz externa**. La interfaz externa define cómo otros objetos pueden interactuar con él, mientras que los detalles de implementación internos permanecen ocultos. Esto facilita el mantenimiento y la modificación del código, ya que los cambios en la implementación interna no afectarán a otros objetos que interactúan con él a través de la interfaz. Funciona como una **caja negra**: se sabe qué hace, pero no cómo lo hace.

### Polimorfismo

La decisión del procedimiento que hay que utilizar es realizada implícitamente por cada objeto basándose en su clase. La misma operación tiene comportamientos diferentes dependiendo del objeto que la invoque; es decir, una misma operación puede comportarse de modos distintos en distintas clases de objetos.

### Combinación de datos y comportamiento

La POO permite **combinar datos y comportamiento en una única entidad: el objeto**. Esto contrasta con la programación procedural, que separa los datos de las funciones que los manipulan. Al combinar datos y comportamiento, la POO logra una encapsulación más efectiva y facilita la creación de modelos más cercanos al mundo real.

### Compartir

La **herencia** es un mecanismo clave en la POO que permite **compartir atributos y operaciones entre clases**. Una clase puede heredar características de una clase "padre" (superclase), extendiéndolas o modificándolas según sea necesario. Esto reduce la redundancia en el código y facilita la reutilización.

### Conceptos de modelado

#### El modelado como técnica de diseño

Un **modelo** es una **representación abstracta** de un sistema o parte de un sistema. Los modelos ayudan a comprender el sistema antes de construirlo, facilitando la identificación de problemas y la toma de decisiones de diseño. Proporciona una representación gráfica intuitiva del sistema.

**Objetivos:**

- **Comprender mejor el sistema que estamos desarrollando.**
- **Documentar las decisiones.**
- **Probar una entidad física antes de construirla.**
- **Comunicación con el cliente.**
- **Reducir la complejidad.**

---

## Modelos — Desarrollo Orientado a Objetos

### Modelado de Estructura

Se centra en describir la **estructura estática** de los objetos de un sistema, incluyendo su identidad, relaciones, atributos y operaciones. El objetivo es capturar los conceptos del mundo real relevantes para la aplicación.

#### Objetos

Un **objeto** es una entidad con límites bien definidos y significado dentro del contexto de la aplicación. Promueven la comprensión del mundo real y proporcionan una base práctica para la implementación por computadora.

**Características de los objetos:**

- **Identidad (únicos):** Los datos están cuantificados en entidades discretas y distinguibles, llamadas **OBJETOS**.
- **Clasificación:** Objetos con la misma estructura de datos (atributos) y comportamiento (operaciones) se agrupan para formar una **CLASE**.
- **Polimorfismo:** Una misma operación puede comportarse de modos distintos en distintas clases de objetos.
- **Herencia:** Compartir atributos y operaciones entre clases, tomando como base una relación jerárquica. Esto permite ir refinando en subclases una clase, donde todas las subclases heredan todas y cada una de las propiedades de su superclase.

#### Clases

Una **clase** es una abstracción que describe un grupo de objetos con características comunes: atributos, relaciones y comportamiento.

**Tipos:**

- **Abstracta:** No tiene instancias directas, pero sirve como plantilla para subclases.
- **Concreta:** Clase instanciable, es decir, puede tener instancias directas.

#### Atributos

Los **atributos** son las características que definen un objeto. Se representan como datos almacenados dentro de la clase. Por ejemplo, la clase `Persona` tendría atributos como `nombre` (cadena), `edad` (entero), etc.

#### Operaciones y métodos

Las **operaciones** son acciones, funciones o transformaciones que los objetos de una clase pueden realizar. Por ejemplo, la clase `Cuenta bancaria` tendría operaciones como `depositar` o `retirar`. Un **método** es la implementación específica de una operación para una clase.

#### Diagramas de objetos (Clase e Instancia)

Los **diagramas de objetos** son representaciones gráficas que muestran las clases, objetos y sus relaciones. Existen dos tipos:

- **Diagramas de clases:** Es un esquema, patrón o plantilla para describir muchas instancias de datos posibles; los diagramas de clases describen clases de objetos.
- **Diagramas de instancias:** Describen la forma en que un cierto conjunto de objetos se relaciona entre sí. Un diagrama de instancias describe instancias de objetos.

#### Enlaces y Asociaciones

Un **enlace** es una conexión entre instancias de objetos, por lo que un enlace es una instancia de una asociación. Una **asociación** describe un grupo de enlaces con estructura y semántica común (conexión entre clases).

##### Multiplicidad

Especifica el número de instancias de una clase que pueden estar relacionadas con una única instancia de una clase asociada. La multiplicidad limita el número de objetos relacionados:

- Multiplicidad de **"uno-uno"**.
- Multiplicidad de **"uno-muchos"**.
- Multiplicidad de **"muchos-muchos"**.

##### Roles

Un **rol** es un papel o función que desempeña un extremo de una asociación entre dos clases o entidades.

- Los **"nombres de rol"** son etiquetas únicas que se asignan a estos roles para identificar claramente su función en la relación.
- Los roles permiten visualizar cómo una entidad se relaciona con otra y cómo se puede acceder a través de la asociación.
- Los nombres de rol son opcionales pero útiles para aclarar relaciones.
- Se utilizan en diagramas para mostrar cómo se conectan las clases a través de los roles.

##### Restricciones

Las **restricciones** son reglas que limitan los valores o relaciones entre objetos. Por ejemplo, una restricción podría ser que la edad de una persona debe ser mayor que cero *(restricción entre objetos y entre atributos de un objeto)*.

##### Agregación y Composición

La **agregación** es la relación *"parte-todo"* o *"una-parte-de"* en la cual los objetos que representan los componentes de algo se asocian a un objeto que representa el ensamblaje completo.

- **Agregación simple:** Es una relación débil, en la que las clases secundarias pueden existir independientemente de la principal. Relación todo-parte, contenedor-contenido, conjunto-elemento.
- **Agregación de composición:** Es una relación fuerte, en la que las clases secundarias no pueden existir independientemente de la principal. Agregación en la que las partes nacen y mueren con el todo.

**Tipos de Agregación:**

- **Fija:** Cuando el agregado o superparte tiene una estructura fija y el número y tipo de sus componentes son predefinidos.
- **Variable:** Cuando el agregado tiene un número finito de niveles, pero el número de componentes puede variar.
- **Recursiva:** Cuando el agregado contiene directa o indirectamente una instancia de la misma clase de agregado.

##### Generalización y Herencia

La **generalización** es una relación *"es un"* entre una clase general (superclase) y clases más especializadas (subclases). Los atributos y operaciones comunes a un grupo de subclases se asocian a la superclase y la **herencia** permite que las subclases hereden atributos y operaciones de la superclase. Por ejemplo, `Mamífero` sería una superclase y `Perro` una subclase.

##### Herencia múltiple

La **herencia múltiple** permite que una clase herede características de múltiples superclases. Esto permite mezclar información procedente de dos o más fuentes.

---

### Modelado de Comportamiento e Interacción

Se centra en el **aspecto dinámico** del sistema, es decir, cómo los objetos interactúan entre sí y cómo cambian su estado con el tiempo.

#### Diagramas de estados

Los diagramas de estados representan el **ciclo de vida de un objeto** a través de sus diferentes estados y las transiciones entre ellos. Un estado representa una condición o situación particular en la que un objeto puede encontrarse, mientras que las transiciones son los eventos que provocan el cambio de un estado a otro.

- Un diagrama de estado relaciona **Sucesos** y **Estados**.
- Un Diagrama de Estados describe el comportamiento de **una sola clase de objetos**.
- Cuando un objeto recibe un evento, su estado actual y el evento determinan el próximo estado al que transicionará, y esto se llama una **transición**.

#### Diagramas de secuencia

Los diagramas de secuencia muestran la **interacción entre objetos a lo largo del tiempo**, haciendo énfasis en el orden y el momento en que se intercambian mensajes. Se representan los objetos como líneas verticales y los mensajes como flechas horizontales que fluyen entre ellos.

#### Diagramas de colaboración

Similares a los diagramas de secuencia, también muestran las interacciones entre objetos, pero **enfatizan la estructura de las relaciones** entre los objetos en lugar del orden temporal. Se representan los objetos como nodos y las relaciones como líneas que los conectan, y los mensajes se muestran como etiquetas en las líneas de relación. Estos diagramas son útiles para visualizar la topología de la interacción entre objetos y entender cómo colaboran para lograr un objetivo común.

#### Diagramas de casos de uso

Estos diagramas describen la **funcionalidad del sistema desde la perspectiva del usuario**, mostrando cómo los usuarios (actores) interactúan con el sistema para realizar tareas específicas.

- **Casos de uso:** Representa una **función o tarea específica** que el sistema realiza para un actor. Se representa gráficamente como una elipse que contiene el nombre del caso de uso.
- **Actores:** Representa un **rol o tipo de usuario** que interactúa con el sistema. Pueden ser personas, otros sistemas o incluso dispositivos. Se representan gráficamente como un "monigote" con el nombre del actor debajo.
- **Relaciones en un diagrama de casos de uso:**
  - **Asociación:** Indica que un actor participa en un caso de uso.
  - **Dependencia:** Se utiliza para modelar relaciones de **inclusión** (un caso de uso incluye el comportamiento de otro, *usa*) o **extensión** (un caso de uso extiende el comportamiento de otro).
  - **Generalización:** Se utiliza para modelar relaciones de especialización entre actores o casos de uso.

---

### Modelado Lógico y Físico de Sistemas en la OO

#### Modelado Lógico — Diagrama de Componentes

Se utilizan para representar la **arquitectura lógica** de un sistema, en componentes de software, sus interfaces y las dependencias.

- Los componentes representan todos los tipos de elementos software que entran en la fabricación de aplicaciones informáticas. Un componente de software puede ser un ejecutable, un archivo de datos, etc.
- Las relaciones de dependencia se utilizan en los diagramas de componentes para indicar que un componente utiliza los servicios ofrecidos por otro componente.

#### Modelado Físico — Diagrama de Despliegue

Se utiliza para representar la **arquitectura física** sobre la que un sistema software es desplegado; describe tanto dispositivos físicos como elementos software.

- Se puede describir por medio de **nodos** y **asociaciones**. Los nodos son objetos físicos que existen en tiempo de ejecución y que representan algún tipo de recurso computacional.
- Los nodos se conectan mediante asociaciones de comunicación, que pueden indicar:
  - Algún tipo de ruta de comunicación entre los nodos.
  - Que los nodos intercambian objetos o envían mensajes a través de esta ruta.
- Los nodos son los elementos donde se ejecutan los componentes.

---

## Arquitectura del Software

La **arquitectura del software** define la estructura fundamental de un sistema, incluyendo sus componentes, sus relaciones y los principios que guían su diseño y evolución. También es una forma de representar sistemas complejos mediante el uso de la abstracción. Una buena arquitectura facilita la **comprensión, el desarrollo, el mantenimiento y la evolución del sistema**.

---

[[Unidad 2 - Ingeniería de Requisitos|← Unidad 2: Ingeniería de Requisitos]] | [[00 - Índice - Ingeniería de Software 1|↑ Índice]] | [[Unidad 4 - Metodologías Ágiles|Unidad 4: Metodologías Ágiles →]]
