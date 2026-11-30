---
materia: Ingeniería de Software 1
unidad: 1
titulo: Ingeniería de Software
tags:
  - facultad/fcefn
  - ingenieria-de-software-1
  - unidad-1
  - teoria
---

> **Materia:** [[00 - Índice - Ingeniería de Software 1|Ingeniería de Software 1]] · **Siguiente:** [[Unidad 2 - Ingeniería de Requisitos|Unidad 2: Ingeniería de Requisitos →]]

# Unidad 1 — Ingeniería de Software

## Definición de Ingeniería de Software y elementos (Boehm)

Es la aplicación práctica del conocimiento científico al diseño y construcción de programas de computadora y a la documentación asociada requerida para desarrollar, operar y mantenerlos. Pressman caracteriza la Ingeniería de Software como una **tecnología multicapa**.

![Tecnología multicapa de la Ingeniería de Software según Pressman: Un enfoque de calidad, Proceso, Métodos y Herramientas](imagenes/u1-01-tecnologia-multicapa-pressman.png)
*Figura 1.1: La Ingeniería de Software como tecnología multicapa (Pressman).*

### Elementos

- **Métodos:** Indican cómo construir técnicamente el software, incluyendo criterios de calidad. Tareas: planificación y estimación de proyectos, análisis de los requerimientos del sistema y del software, diseño de estructuras de datos, etc.
- **Herramientas:** Proveen apoyo a los métodos y constituyen un soporte al desarrollo. Pueden ser manuales, semiautomáticas o totalmente automatizadas. Estas herramientas son informáticas, integran cada uno de los métodos y brindan una solución integral al problema del desarrollo del software (**CASE**).
- **Procesos:** Definen un marco de trabajo, un conjunto de actividades y tareas que se deben establecer para el desarrollo y la entrega efectiva del software. Constituyen el vínculo de unión entre métodos y herramientas. Definen el orden de secuencia en que se deben aplicar los métodos.

---

## Ingeniería de Sistemas e Ingeniería de Software

Es la aplicación de las ciencias matemáticas y físicas para desarrollar sistemas que utilicen económicamente los materiales y fuerzas de la naturaleza para el beneficio de la humanidad. La **Ingeniería de Sistemas** se refiere a todos los aspectos del desarrollo de los sistemas basados en computadora, tanto del hardware como del software y los procesos de diseño y distribución de sistemas (IEEE).

Por otro lado, la **Ingeniería de Software** es una disciplina de la Ingeniería de Sistemas que se ocupa de la aplicación de teorías, métodos y herramientas para hacer que el software funcione y sea de calidad.

---

## Relación entre Ingeniería de Software y Ciencias de la Computación

La **Ciencia de la Computación** se refiere a las teorías y los fundamentos subyacentes en los sistemas de computación.

La **Ingeniería de Software** trata los problemas prácticos del desarrollo de software con las teorías de la ciencia de la computación.

- **Ciencias de la Computación aporta:** teorías y fundamentos de sistemas de computación.
- **Cliente:** trae el problema.
- **Ingeniería de Software:** trata los problemas prácticos del desarrollo de software con las teorías de la ciencia de la computación, desarrollando métodos, herramientas y procedimientos.

![Relación entre Ciencias de la Computación, Cliente e Ingeniería de Software](imagenes/u1-02-relacion-is-ciencias-computacion.png)
*Figura 1.2: Relación entre Ciencias de la Computación, el Cliente y la Ingeniería de Software.*

---

## Personas que participan en el desarrollo de software

- **Cliente:** solicita el software.
- **Desarrollador:** construye el software.
- **Usuario:** usa el software.

El cliente y el usuario son a veces la misma persona, y el desarrollador puede ser una persona o un equipo formado por: analista, diseñador, programador, tester, capacitador, etc.

---

## Etapas de la Ingeniería de Software

1. **Análisis de requisitos:** Se extraen los requisitos. El resultado del análisis de requisitos con el cliente se plasma en el documento *Especificación de Requisitos*.
2. **Especificación:** Tarea de escribir detalladamente el software a ser desarrollado. Los requerimientos/requisitos se suelen especificar en lenguaje natural y se organizan de forma jerárquica.
3. **Diseño y Arquitectura:** Se refiere a determinar cómo funcionará el software de forma general sin entrar en detalles. Se considera el hardware, la red, etc. Se definen las funciones que realizará el sistema y sus modelos utilizando metodologías tradicionales o ágiles.
4. **Programación:** De modelo a código.
5. **Pruebas:** Comprobar los requerimientos del sistema para garantizar el cumplimiento con las especificaciones ya establecidas.
6. **Mantenimiento:** Para corregir un error descubierto o añadir un nuevo requisito (perfectivo, evolutivo, adaptativo).

---

## Actividades de la Ingeniería de Software

- Reutilización de experiencia acumulada de proyectos.
- Producir software de calidad.
- Modelización del software.
- Desarrollo y aplicación de metodologías en sus desarrollos.
- Reutilización de software.
- Gestión de procesos.
- Gestión de proyectos.
- Adoptar un enfoque sistemático para llevar a cabo su trabajo.
- Utilizar las herramientas CASE y técnicas apropiadas.

---

## Principios de la Ingeniería de Software

### Principios de Gestión de Proyectos

- La calidad debe ser siempre lo primero.
- Es posible desarrollar software de alta calidad.
- Priorizar la gestión sobre la tecnología.
- Las personas y el tiempo no son intercambiables.

### Principios Técnicos

- Seleccionar el modelo de ciclo de vida adecuado.
- Entregar lo antes posible.
- Nunca diseñar sin documentación.
- Determinar el problema antes de escribir los requisitos.

### Principios de Actitud y Filosofía Profesional

- Las técnicas son anteriores a las herramientas.
- La gente es la clave del éxito.
- Hacer las cosas bien o no hacerlo.
- Primero hazlo correcto, después hazlo rápido.

---

## Software

Es un conjunto de programas, procedimientos y documentación relacionada asociados con un sistema, especialmente un sistema informático.

### Componentes

- **Programas (Instrucciones):** proporcionan la funcionalidad deseada y el rendimiento cuando se ejecutan.
- **Datos e Información:** incluye los datos e información necesarios para manejar y probar los programas.
- **Documentos:** describen la operación y la documentación asociada.

### Características de un software

- **Mantenible:** El SW puede evolucionar cumpliendo con las especificaciones requeridas.
- **Confiabilidad:** Ante fallos, el SW no debe causar daños.
- **Eficiencia:** El SW no debe desperdiciar recursos del sistema.
- **Utilización adecuada:** El SW utiliza interfaces de usuario y documentación adecuada.

### Tipos de software

| Básica | Estructura | Función | Plataforma de cómputo |
| --- | --- | --- | --- |
| • Productos genéricos<br>• Productos hechos a medida | • Funcionales<br>• Orientados a objetos<br>• Orientados a listas<br>• Orientados a componentes | • Programas de usuario<br>• Librerías<br>• Sistemas de uso genérico: procesadores de texto, SOs y bases de datos<br>• Sistemas basados en Web | • Sistemas embebidos<br>• Sistemas de cómputo distribuido<br>• Sistemas de tiempo real<br>• Sistemas colaborativos |

### Proceso de Desarrollo de Software y Proceso Genérico

Conjunto de actividades necesarias para transformar los requisitos de un usuario en un sistema de software.

> [!note] Aclaración importante
> No es genérico *(tener en cuenta por las dudas)*.

![Flujo del proceso de desarrollo de software: Requerimientos del usuario a Proceso de desarrollo de software a Software](imagenes/u1-03-proceso-desarrollo-software.png)
*Figura 1.3: Transformación de requerimientos del usuario en software mediante el proceso de desarrollo.*

El **Proceso software** establece el marco técnico y de gestión para asignar métodos, herramientas y personas a las tareas a realizar para construir software.

**Proceso de resolución de problemas:**

1. Definir qué hacer — *Análisis de Requisitos / Requerimientos*.
2. Decidir cómo hacerlo — *Diseño del Sistema*.
3. Hacerlo — *Codificación*.
4. Probar el resultado — *Pruebas*.
5. Usar el resultado — *Instalación*.

#### Proceso Genérico: Etapas

1. **Especificación de software:** Se debe definir la funcionalidad y restricciones operacionales que debe cumplir el software; es establecer los requerimientos y restricciones del sistema. Incluye obtención de requisitos y análisis de requisitos.
2. **Diseño del sistema:** Construye el software de acuerdo a la especificación. Incluye diseño preliminar y diseño detallado.
3. **Implementación:** Codificación y tareas relacionadas. **Salida:** código ejecutable.
4. **Validación:** Para asegurar que el software cumpla con lo que quiere el cliente. Pruebas: unitarias, de integración, de sistema.
5. **Instalación:** Entregar el sistema al usuario y asegurar su operacionalidad.
6. **Evolución y Mantenimiento:** Cambiar / adaptar el software según las demandas y reparar fallos en el sistema cuando sean descubiertos.

#### Características del proceso de software

- **Entendible:** Se encuentra el proceso bien definido y es entendible.
- **Visible:** El proceso es visible al exterior.
- **Soportable:** Puede el proceso ser soportado por herramientas CASE.
- **Aceptable:** El proceso es aceptado por aquellos involucrados en él.
- **Confiable:** Los errores del proceso son descubiertos antes de que se conviertan en errores del producto.
- **Robusto:** Puede continuar el proceso a pesar de problemas inesperados.
- **Mantenible:** Puede el proceso evolucionar para cumplir con los objetivos organizacionales.
- **Rapidez:** Qué tan rápido puede producirse el sistema.

---

## Ciclo de Vida

Es un marco de referencia que contiene los procesos, las actividades y las tareas involucradas en el desarrollo, la explotación y el mantenimiento de un producto de software, abarcando la vida del sistema desde la definición de los requisitos hasta la finalización de su uso.

### Modelo de ciclo de vida del software

Define el estado de las fases a través de las cuales pasa a lo largo de su "vida" el software. Ayuda a administrar el progreso del desarrollo. Es una vista de las actividades que ocurren durante el desarrollo de software; intenta determinar el orden de las etapas involucradas y los criterios de transición asociados entre estas etapas.

Las necesidades del usuario están en constante evolución. Según pasa el tiempo, aumentan las expectativas de funcionalidades que el usuario espera del sistema.

![Clasificación de los Modelos de Ciclos de Vida](imagenes/u1-04-clasificacion-modelos-ciclo-vida.png)
*Figura 1.4: Clasificación general de los Modelos de Ciclos de Vida.*

![Evolución de las necesidades del usuario: Funcionalidades vs Tiempo](imagenes/u1-05-evolucion-necesidades-usuario.png)
*Figura 1.5: Crecimiento de las necesidades y expectativas de funcionalidades del usuario a lo largo del tiempo.*

---

### Modelo de Ciclo de Vida en Cascada

Modelo muy simple: el desarrollo de software puede darse a través de una secuencia simple de fases. Cada fase tiene un conjunto de metas bien definidas, y las actividades dentro de una fase contribuyen a la satisfacción de las metas de esa fase.

Las flechas muestran el flujo de información entre las fases. La flecha de avance muestra el flujo normal. Las flechas hacia atrás representan la retroalimentación. Una fase no comienza hasta que termine la fase anterior y el resultado de cada fase es la obtención de documentos aprobados por el usuario o cliente.

![Diagrama del Modelo de Ciclo de Vida en Cascada](imagenes/u1-06-modelo-cascada.png)
*Figura 1.6: Fases y flujo de retroalimentación del Modelo en Cascada.*

#### Características

- Obliga a especificar lo que el sistema debe hacer antes de construir el sistema.
- Obliga a definir cómo van a interactuar los componentes antes de construir tales componentes.
- Permite detectar y resolver desviaciones sobre la planificación inicial.
- Se deben generar documentos que posteriormente pueden utilizarse para la validación y el mantenimiento del sistema.

#### Ventajas

- Las etapas están organizadas de un modo lógico. Si una etapa no puede llevarse a cabo porque faltan decisiones de un nivel más alto, no se puede seguir adelante.
- Cada etapa incluye cierto proceso de revisión, y se necesita una aceptación del producto antes de que la salida de la etapa pueda usarse.

#### Desventajas

- Para que un proyecto tenga éxito, todos los estados deben ser desarrollados.
- Cualquier desarrollo en diferente orden dará un producto de inferior calidad.
- Necesidad de tener los requerimientos al principio.
- Si se han cometido errores en una fase es difícil volver atrás.
- No se tiene el producto hasta el final.

---

### Modelo en Cascada en V

Es un proceso que representa la secuencia de pasos en el desarrollo del ciclo de vida de un proyecto. Resume los pasos principales que hay que tomar en conjunción con las correspondientes entregas de los sistemas de validación. Se describen las actividades y resultados que deben producirse durante el desarrollo del producto.

El **lado izquierdo de la V** representa la descomposición de las necesidades y la creación de las especificaciones del sistema. El **lado derecho de la V** representa la integración de las piezas y su verificación.

Incorpora un enfoque en la verificación y validación temprana para evitar problemas costosos más adelante. Las actividades de validación y verificación se realizan en paralelo con las fases de desarrollo.

- **Nivel 1:** Está orientado al "cliente". El inicio del proyecto y el fin del proyecto constituyen los dos extremos del ciclo.
- **Nivel 2:** Se dedica a las características funcionales del sistema propuesto. Puede considerarse el sistema como una caja negra.
- **Nivel 3:** Define los componentes hardware y software del sistema final, a cuyo conjunto se denomina arquitectura del sistema.
- **Nivel 4:** Es la fase de implementación, en la que se desarrollan los elementos unitarios o módulos.

![Diagrama del Modelo en Cascada en V](imagenes/u1-07-modelo-cascada-en-v.png)
*Figura 1.7: Correspondencia entre fases de especificación/diseño y niveles de prueba en el Modelo en V.*

#### Ventajas

- La relación entre las etapas de desarrollo y los distintos tipos de pruebas facilita la localización de fallos.
- Es un modelo sencillo y de fácil aprendizaje.
- Hace explícito parte de la iteración y trabajo que hay que revisar.
- Especifica bien los roles de los distintos tipos de pruebas a realizar.
- Involucra al usuario en las pruebas.

#### Desventajas

- El cliente debe tener paciencia pues obtendrá el producto al final del ciclo.
- Es difícil que el cliente exponga explícitamente todos los requisitos.
- El producto final obtenido puede que no refleje todos los requisitos del usuario.

---

### Modelo de Ciclo de Vida Prototipo

Consiste en construir un prototipo que ayude a comprender los requisitos del usuario y de ese modo contrarrestar el problema de la congelación de requisitos mal comprendidos. Sigue el ciclo de vida tradicional, solo que su tiempo de desarrollo será bastante más reducido. El usuario, mediante la utilización del prototipo, descubrirá los aspectos o requisitos no captados. *(Nombrar: prototipo evolutivo o desechable).*

![Diagrama del Modelo de Ciclo de Vida Prototipo](imagenes/u1-08-modelo-prototipo.png)
*Figura 1.8: Ciclo del Modelo Prototipo desde la recolección de requisitos hasta el producto de ingeniería.*

#### Características

- El prototipo debe incorporar un subconjunto de las funciones requeridas.
- Una vez creado el prototipo, se lo entrega al cliente para que lo pruebe.

#### Ventajas

- Útil cuando el cliente no puede definir los requisitos detallados.
- Permite probar algoritmos, sistemas operativos e interacción humano-máquina.

#### Desventajas

- Requiere una participación activa del usuario.
- Puede haber falta de experiencia en programación y diseño de interfaces por parte de los analistas.

#### Etapas de la elaboración de prototipos

1. **Identificar requerimientos básicos del usuario:** Se obtienen las necesidades básicas de información sin profundizar.
2. **Desarrollar prototipo inicial:** Se crea una versión preliminar del sistema.
3. **Usar el prototipo:** El cliente interactúa con el prototipo para probarlo.
4. **Revisión y mejora del prototipo:** Se realizan ajustes basados en la retroalimentación del usuario. Si cumple con los requisitos, se convierte en un prototipo operativo. De lo contrario, se mejora y se regresa a la etapa de uso.

#### Tipos de Prototipos

- **Maqueta:** Proporciona una representación visual de entradas y salidas utilizando datos estáticos. Sirve para confirmar las necesidades del usuario, pero puede no ser suficiente para problemas complejos.
- **Prototipo desechable:** Se enfoca en aspectos poco claros del sistema. Se desarrolla rápidamente y se desecha después de obtener retroalimentación. Utiliza datos reales.
- **Prototipo evolutivo:** Se basa en la funcionalidad y el contenido. El primer prototipo muestra aspectos bien comprendidos, y cada versión sucesiva explora nuevas áreas y refina las funciones anteriores.
  - Prototipo parcial del sistema utilizado por el usuario para proporcionar un feedback con los puntos fuertes.

---

### Modelo de Ciclo de Vida Incremental

El proyecto es descompuesto en una serie de incrementos, cada uno de los cuales suministra una porción de la funcionalidad respecto de la totalidad de los requisitos del proyecto. El desarrollo incremental combina elementos del Modelo en cascada con la filosofía interactiva de la construcción de prototipos; permite construir una implementación parcial del sistema global y posteriormente ir aumentando la funcionalidad del sistema.

![Diagrama del Modelo de Ciclo de Vida Incremental](imagenes/u1-09-modelo-incremental.png)
*Figura 1.9: Entregas sucesivas por incrementos a lo largo del tiempo de calendario.*

#### Características

- Permite construir el proyecto en etapas incrementales en donde cada etapa agrega funcionalidad.
- Cada etapa consiste en análisis, diseño, codificación, pruebas y entrega.
- Este producto es más rápido comparado al Modelo Cascada básico.
- Provee visibilidad sobre el progreso a través de sus nuevas versiones.
- Provee retroalimentación de la función.

#### Proceso

- Se inicia con un análisis de requisitos para el sistema completo.
- El proyecto se divide en incrementos, cada uno con sus propios requisitos (análisis), diseño, codificación, pruebas y entrega.
- Se entrega el primer incremento, que suele ser un sistema básico con las funcionalidades más importantes.
- El cliente evalúa el incremento y ofrece retroalimentación.
- Se planifica y desarrolla el siguiente incremento, incorporando la retroalimentación del cliente y nuevas funcionalidades.
- El proceso se repite hasta que se entrega el producto completo.

#### Ventajas

- **Visibilidad del progreso:** La entrega frecuente de incrementos permite al cliente y al equipo de desarrollo tener una visión clara del avance del proyecto.
- **Retroalimentación temprana:** El usuario puede probar el software en etapas tempranas y ofrecer retroalimentación para mejorar el producto.
- **Reducción del riesgo de fracaso:** Al entregar software funcional en incrementos, se reduce el impacto de posibles errores o problemas.
- **Mayor control del proyecto:** Se facilita la gestión del proyecto al dividirlo en partes más pequeñas.
- **Mayor satisfacción del cliente:** El usuario recibe software operativo en etapas tempranas y puede empezar a utilizarlo antes de la finalización del proyecto.

#### Desventajas

- **Dificultad para estimar el costo total:** Puede ser difícil estimar el costo total del proyecto al inicio del desarrollo, ya que los requisitos pueden cambiar a lo largo del proceso.
- **Posible aumento del costo:** La necesidad de realizar pruebas de regresión después de cada incremento puede aumentar el costo total del proyecto.
- **Requiere una planificación exhaustiva:** Es fundamental planificar cuidadosamente cada incremento para asegurar la integración adecuada con el sistema completo.
- **No es adecuado para todos los tipos de sistemas:** Puede no ser adecuado para sistemas transaccionales complejos o sistemas de tiempo real.

#### Comparación con el Modelo Prototipo

- El número y la frecuencia de prototipos operacionales es mayor que el número de versiones del sistema en la aproximación incremental.
- En prototipo el énfasis se pone en la evolución de un modo más continuo hacia una solución; en el modelo incremental se pone atención en el número discreto de versiones del sistema.

---

### Modelo de Ciclo de Vida Iterativo

Basado en el ciclo de vida en cascada, busca reducir el riesgo derivado de la falta de definición o malos entendimientos durante la toma de requisitos. Se planifica un proyecto en distintos bloques temporales a los que se les denomina **iteración**.

En una iteración se repite un determinado proceso de trabajo que brinda un resultado más completo para un producto final, de forma que quien lo utilice reciba beneficios de este proyecto de manera creciente. Cada iteración **no agrega funcionalidad**, sino que en cada iteración **se mejora la funcionalidad**. Se puede utilizar el primer resultado del primer ciclo iterativo.

![Diagrama del Modelo de Ciclo de Vida Iterativo](imagenes/u1-10-modelo-iterativo.png)
*Figura 1.10: Evolución por iteraciones en el Modelo de Ciclo de Vida Iterativo.*

#### Ventajas

- En el desarrollo de este modelo se da retroalimentación muy temprano a los usuarios.
- Permite separar la complejidad del proyecto, gracias a su desarrollo por parte de cada iteración o bloque.
- El producto es consistente y puntual en el desarrollo.
- Los productos desarrollados con este modelo tienen una menor probabilidad de fallar.

#### Desventajas

- Requiere mayores esfuerzos en el equipo de desarrolladores.
- La entrega temprana de proyectos produce la creación de sistemas demasiado simples.

> [!important] Diferencia entre Iterativo e Incremental
> El desarrollo iterativo se basa en el ciclo de vida en cascada y busca **reducir el riesgo** derivado de la falta de definición o malentendidos durante la toma de requisitos. En cada ciclo, se revisa y mejora el producto. A diferencia del modelo incremental, al modelo iterativo **no se le agrega funcionalidad**, sino que en cada iteración se **mejora su funcionalidad**.
>
> Este modelo es adecuado para proyectos donde los requisitos pueden cambiar a lo largo del tiempo o donde se busca obtener retroalimentación temprana del usuario para guiar el desarrollo. **Lo ideal es trabajar con el incremental y el iterativo** para obtener nuevas funcionalidades y a la vez mejorar las anteriores.

---

### Modelo de Ciclo de Vida en Espiral

Modelo de desarrollo de software que combina elementos del modelo de cascada con un enfoque iterativo y un fuerte énfasis en la **gestión de riesgos**. Se representa visualmente como una espiral, donde cada vuelta representa una iteración del proceso de desarrollo, es decir, en cada iteración alrededor de la espiral se van construyendo sucesivas versiones del software, cada vez más completas.

![Diagrama del Modelo de Ciclo de Vida en Espiral](imagenes/u1-11-modelo-espiral.png)
*Figura 1.11: Cuatro cuadrantes y coste acumulativo del Modelo en Espiral.*

#### Características principales del modelo

- Representa un enfoque dirigido por el riesgo para el análisis y estructuración del proceso software.
- Incorpora métodos de proceso dirigidos por las especificaciones y por los prototipos.
- Proporciona una combinación de los modelos existentes para un proyecto dado.
- En cada giro se construye un nuevo modelo del sistema completo.

#### Etapas del modelo en espiral

Cada vuelta de la espiral se divide en cuatro cuadrantes, que representan las siguientes actividades:

1. **Determinar objetivos, alternativas y restricciones — Primer Cuadrante (Superior Izquierdo):** En esta etapa se definen los objetivos de la iteración, se identifican las posibles alternativas de diseño y se establecen las restricciones del proyecto.
2. **Analizar e identificar riesgos — Segundo Cuadrante (Superior Derecho):** Se evalúan las alternativas identificadas en la etapa anterior, se identifican los riesgos potenciales del proyecto y se desarrollan estrategias para mitigarlos. Si se identifica una alta incertidumbre en los requisitos, se puede desarrollar un prototipo para validarlos.
3. **Desarrollar y verificar el producto del siguiente nivel — Tercer Cuadrante (Inferior Derecho):** En este cuadrante se realizan las actividades de desarrollo de software, incluyendo diseño, codificación y pruebas, para crear una versión más completa del software.
4. **Evaluar los resultados y planificar la siguiente fase — Cuarto Cuadrante (Inferior Izquierdo):** Se evalúa la versión del software creada en la iteración anterior, se obtiene retroalimentación del cliente y se planifica la siguiente iteración, teniendo en cuenta los riesgos identificados y las modificaciones sugeridas.

#### Ventajas del modelo

- Incorpora opciones que permiten la reutilización del software existente.
- Se centra en la eliminación de errores y alternativas poco atractivas.
- Integra desarrollo con mantenimiento.

#### Desventajas del modelo

- **Complejidad:** El modelo en espiral puede ser complejo de implementar y gestionar, especialmente en proyectos grandes.
- **Requiere experiencia:** La gestión de riesgos requiere experiencia y conocimiento del equipo de desarrollo para identificar y evaluar los riesgos de forma efectiva.
- **Costoso:** La iteración continua y el análisis de riesgos pueden aumentar el costo del proyecto, especialmente si se gestiona de forma inadecuada.

---

## Metodología de Desarrollo

Conjunto de procedimientos, técnicas, herramientas y soporte documental que ayuda a los desarrolladores a realizar nuevos softwares. Una metodología de desarrollo representa el camino a seguir para desarrollar software de manera sistemática.

Una metodología puede seguir uno o más ciclos de vida. Un ciclo de vida indica **qué** obtener, pero no **cómo**. Una metodología es un conjunto de métodos.

### Diferencias entre Metodología, Ciclo de Vida y Método

- **Metodología:** Es un enfoque general para el desarrollo de software, que abarca el ciclo de vida completo y define los procesos, actividades y herramientas a utilizar.
- **Ciclo de Vida:** Describe las diferentes etapas por las que pasa el software durante su desarrollo, desde la concepción hasta el retiro. Indica "qué" obtener, pero no "cómo".
- **Método:** Es una técnica específica que se utiliza para realizar una actividad particular dentro del proceso de desarrollo.

### Clasificación de las Metodologías

- **Tradicionales o Estructuradas:** Se basan en un enfoque lineal y secuencial, como el Modelo en Cascada.
  - **Orientadas a procesos:** Se centran en los procesos que transforman los datos, como las metodologías de DeMarco, Gane y Sarson, Yourdon.
  - **Orientadas a datos:** Se basan en la definición de las estructuras de datos, como las metodologías de Jackson, Warnier, Warnier-Orr.
  - **Mixtas.**
- **Orientadas a Objetos:** Se basan en el concepto de "objeto", que encapsula datos y comportamiento.
  - **Pesadas.**
  - **Ágiles:** Se basan en un enfoque iterativo e incremental, con una alta colaboración entre el equipo de desarrollo y el cliente.
  - **Para sistemas de tiempo real:** Se enfocan en el desarrollo de software que debe responder a eventos en tiempo real.

### Características Deseables de una Metodología

- **Reglas predefinidas:** Define claramente las etapas, actividades y entregables del proceso de desarrollo.
- **Cobertura total del ciclo de desarrollo:** Abarca todas las etapas del ciclo de vida del software, desde el análisis de requisitos hasta el mantenimiento.
- **Verificaciones intermedias:** Establece puntos de control para verificar el progreso y la calidad del software en diferentes etapas del desarrollo.
- **Planificación y control:** Facilita la planificación y el seguimiento del proyecto, permitiendo la gestión de recursos y la detección temprana de problemas.
- **Comunicación efectiva:** Fomenta la comunicación clara y eficiente entre los miembros del equipo de desarrollo y las partes interesadas del proyecto.
- **Aplicabilidad a diversos proyectos:** Se puede adaptar a diferentes tipos de proyectos y entornos de desarrollo.
- **Facilidad de aprendizaje:** Es fácil de entender e implementar por el equipo de desarrollo.
- **Herramientas CASE.**
- **Fácil formación, etc.**

### El CASE como soporte de las metodologías

Es una herramienta que agrupa una serie de productos destinados a la automatización de producción de software, es decir, el desarrollo asistido de sistemas informáticos. Combina software, hardware y bases de datos de la ingeniería de software.

### Métodos Formales

Es cualquier técnica que trata la construcción y/o el análisis de modelos matemáticos que contribuyen a la automatización del desarrollo de sistemas informativos. Permiten al profesional del software crear una especificación sin ambigüedades que sea más completa y constante que las que se utilizan en los métodos convencionales u orientados a objetos.

#### Campos de aplicación

- **Especificación:** Proceso de describir un sistema y las propiedades que se desea que tenga. La especificación formal se basa en un lenguaje con una sintaxis y una semántica matemáticamente definida.
- **Verificación:** Es el proceso que permite comprobar, en mayor o menor medida, si un sistema cumple las propiedades deseadas en él. Existen 2 aproximaciones:
  - **Comprobación de modelos:** Es una técnica que consiste en construir un método finito de un sistema y comprobar si una determinada propiedad deseada en el sistema se cumple en el modelo.
  - **Pruebas de teoremas:** Es una técnica en la que tanto el sistema como las propiedades en él deseadas se expresan mediante fórmulas en algún tipo de lógica matemática.

---

[[00 - Índice - Ingeniería de Software 1|↑ Volver al Índice]] | [[Unidad 2 - Ingeniería de Requisitos|Unidad 2: Ingeniería de Requisitos →]]
