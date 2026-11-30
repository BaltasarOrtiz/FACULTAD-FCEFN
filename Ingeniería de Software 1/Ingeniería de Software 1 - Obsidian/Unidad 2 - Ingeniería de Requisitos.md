---
materia: Ingeniería de Software 1
unidad: 2
titulo: Ingeniería de Requisitos
tags:
  - facultad/fcefn
  - ingenieria-de-software-1
  - unidad-2
  - teoria
---

> **Materia:** [[00 - Índice - Ingeniería de Software 1|Ingeniería de Software 1]] · **Anterior:** [[Unidad 1 - Ingeniería de Software|← Unidad 1]] · **Siguiente:** [[Unidad 3 - Conceptos Orientados a Objetos|Unidad 3 →]]

# Unidad 2 — Ingeniería de Requisitos

Es la rama de la Ingeniería de Sistemas que se encarga de la realización de actividades relacionadas con la obtención y especificación de requisitos formales del sistema a desarrollar, interactuando y negociando con el cliente o usuario.

## Definición

> "La ingeniería de requisitos, según Pressman [Pressman 05], es un conjunto de procesos, tareas y técnicas que permiten la definición y gestión de los requisitos de un producto de un modo sistemático."

---

## Importancia

- Permite gestionar las necesidades del proyecto en forma estructurada.
- Mejora la capacidad de predecir cronogramas de proyectos, así como sus resultados.
- Disminuye los costos y retrasos del proyecto.
- Mejora la calidad del software.
- Mejora la comunicación entre equipos.
- Evita rechazos de usuarios finales.

---

## Puntos a considerar durante la Ingeniería de Requisitos

- Objetivos del negocio y ambiente de trabajo.
- Punto de vista de los clientes.
- Barreras de comunicación.
- Evolución e integración del sistema.
- **Documentación de requisitos:** Consiste en capturar, especificar y gestionar los requisitos del software de manera clara, completa y comprensible.

---

## Actividades de Ingeniería en Requisitos

El proceso de Ingeniería de Requisitos (IR) involucra diversas actividades que se aplican de forma iterativa y en un orden adaptable al proyecto. Estas actividades, aunque varían en número y nombre según el tamaño del proyecto y el modelo de desarrollo, se pueden sintetizar en **seis actividades principales**:

### a) Análisis del Problema

- **Objetivo:** **Comprender las necesidades reales del negocio** y proponer una solución general.
- **Pasos:**
  - **Comprender el problema:** Determinar quiénes son los afectados, considerar diferentes perspectivas y explorar diversas soluciones.
  - **Construir un vocabulario común:** Definir los términos clave en un glosario para evitar ambigüedades y facilitar la comunicación.
  - **Identificar a los afectados:** Conocer a todos los involucrados (usuarios, desarrolladores, personal de pruebas, etc.) para considerar sus necesidades.
  - **Definir los límites y restricciones:** Establecer qué se construirá y qué no, considerando restricciones ambientales, presupuestarias, de tiempo, técnicas y de factibilidad.
  - **Realizar un estudio de viabilidad:** Evaluar si el sistema contribuye a los objetivos de la organización, se puede implementar con la tecnología actual y se integra con los sistemas existentes.

### b) Obtención y Análisis de Requisitos

- **Objetivo:** **Recopilar información detallada sobre los requisitos del sistema.**
- **Actividades:**
  - **Descubrimiento de requisitos:** Utilizar técnicas como entrevistas, cuestionarios, casos de uso, etnografía, etc.
  - **Clasificación y organización de requisitos:** Agrupar los requisitos relacionados.
  - **Priorización y negociación de requisitos:** Resolver conflictos entre requisitos mediante la priorización y la negociación.

### c) Evaluación y Negociación

- **Objetivo:** **Asegurar que los requisitos sean adecuados, factibles y cumplan con las expectativas del cliente, en base a un análisis de factibilidad técnica y económica.**
- **Pasos:**
  - **Descubrir problemas potenciales:** Identificar requisitos ambiguos, incompletos o inconsistentes.
  - **Clasificar los requisitos.**
  - **Evaluar factibilidades y riesgos:** Analizar la viabilidad técnica, operativa y económica de los requisitos.
  - **Negociar con flexibilidad para un beneficio mutuo.**

### d) Especificación de Requisitos

- **Objetivo:** **Documentar los requisitos de forma clara, completa y precisa en un documento de Especificación de Requisitos.**
- **Consideraciones:**
  - Este documento describe las funciones, el alcance, los requisitos funcionales y no funcionales del sistema.
  - Sirve como base de comunicación entre clientes, usuarios y desarrolladores.
  - Se debe usar un formato estandarizado para facilitar la lectura y escritura del documento.

### e) Validación de Requisitos

- **Objetivo:** **Verificar que los requisitos documentados sean correctos, completos, consistentes, no ambiguos y cumplan con las necesidades del cliente.**
- **Técnicas:**
  - Inspección.
  - Análisis.
  - Demostración.
  - Pruebas.

### f) Evolución de los Requisitos

- **Objetivo:** **Gestionar los cambios en los requisitos a lo largo del ciclo de vida del proyecto**, ya que los requisitos siempre evolucionan cuando existe una mejor comprensión de las necesidades del cliente o cuando los objetivos de la organización cambian.
- **Causas de cambio:**
  - Nueva comprensión de las necesidades del usuario.
  - Cambios en los objetivos de la organización.
  - Evolución del problema a resolver.
  - Cambios en el entorno empresarial.
- **Actividades:**
  - Establecer políticas de cambio.
  - Guardar el historial de cada requisito.
  - Identificar dependencias entre requisitos.
  - Mantener un control de versiones.

---

## Personal Involucrado

### Roles más importantes en la Ingeniería de Requisitos

- **Usuario final:** Las personas que utilizarán el sistema. Sus principales intereses son la usabilidad, disponibilidad y fiabilidad del sistema.
- **Usuario Líder:** Individuos con un profundo conocimiento del dominio del problema y el ambiente donde se usará el sistema. Proporcionan detalles sobre las interfaces y los procesos específicos.
- **Personal de Mantenimiento:** Responsables de la administración de cambios, la resolución de problemas y la mejora continua del sistema después de su implementación.
- **Desarrolladores, Analistas y Programadores:** Encargados del desarrollo del sistema; interactúan directamente con el cliente para traducir los requisitos en un producto funcional.
- **Personal de Pruebas:** Elaboran y ejecutan pruebas para asegurar que el sistema cumple con los requisitos y las necesidades del cliente.

### Otros roles importantes (según el tamaño del proyecto)

- Administradores de Proyecto.
- Documentadores.
- Diseñadores de Bases de Datos.

> [!info] Stakeholders
> En general, todas las personas involucradas en el desarrollo de un sistema de software se denominan **"stakeholders"**. Son individuos u organizaciones que participan activamente en el proyecto, influyen en los requisitos o se ven afectados por el mismo.

---

## Requisitos

### Definición

Es una descripción de una condición o capacidad que debe cumplir un sistema, ya sea derivada de una necesidad de usuario identificada, o bien estipulada en un contrato, estándar, especificación u otro documento formalmente impuesto al inicio del proceso.

### Niveles de descripción de los requisitos

- **Descripción a nivel de negocio:** Son aquellos que representan objetivos de alto nivel para la organización o el cliente que requiere el producto.
- **Descripción a nivel de usuario:** Los requisitos que describen tareas que los usuarios deben estar en capacidad de cumplir con el producto de software que se está describiendo *(Requisitos del cliente o usuario — Requisitos del desarrollador)*.
- **Descripción a nivel de las tareas:** Describen la funcionalidad necesaria para satisfacer tareas específicas, necesidades operacionales y grupos de usuarios.
- **Descripción a nivel del sistema:** Hacen referencia a la funcionalidad que debe ser construida para que el producto pueda realizar las tareas, en términos de las necesidades del sistema.

**Qué puede describir un requisito:**

- Una facilidad a nivel usuario.
- Una propiedad muy general del sistema.
- Una restricción específica del sistema.
- Una restricción para el desarrollo del sistema.
- Cómo llevar a cabo algún cálculo.

### Tipos de requisitos

#### a) Requisitos Funcionales

- Describen **qué hace el sistema**, es decir, las **funciones y servicios que debe proporcionar**.
- Definen las **transformaciones** que el sistema realiza sobre las entradas para producir salidas.
- Describen las **tareas** que el sistema debe realizar.
- Pueden incluir **restricciones funcionales**, es decir, lo que el sistema **no debe hacer**.

**Ejemplos:**

- *"El sistema debe permitir al usuario registrarse con una dirección de correo electrónico y una contraseña."*
- *"El sistema debe permitir a los usuarios buscar productos por nombre, categoría o precio."*

#### b) Requisitos No Funcionales

- Describen **cómo debe funcionar el sistema**, es decir, las **cualidades y restricciones** que debe cumplir.
- Se relacionan con **atributos de calidad** del sistema, como el rendimiento, la fiabilidad, la seguridad, la usabilidad, el mantenimiento y la portabilidad.
- Definen las **restricciones** del sistema, como la capacidad de almacenamiento, los tiempos de respuesta, los dispositivos de entrada/salida y la representación de datos.

**Ejemplos:**

- *"El sistema debe ser capaz de soportar 1000 usuarios concurrentes."*
- *"El sistema debe ser accesible desde cualquier navegador web moderno."*

#### Clasificación de Requisitos No Funcionales según su Implicancia

- **Requisitos del producto:** Especifican o restringen el comportamiento del software (ej., rendimiento, fiabilidad, seguridad, usabilidad).
- **Requisitos de la organización:** Se derivan de las políticas y procedimientos del cliente y del desarrollador (ej., requisitos de proceso, estándares).
- **Requisitos externos:** Provienen de factores externos al sistema y al desarrollo (ej., regulaciones legales, requisitos éticos).

#### Diferencias en la Expresión de Requisitos

- **Requisitos del Cliente:** Se expresan en **lenguaje natural**, de forma clara y precisa.
- **Requisitos del Desarrollador:** Se expresan con **mayor detalle y formalidad**, utilizando lenguajes de modelado o diagramas.

### Clasificación de requisitos según IEEE

El IEEE define un requisito como **cualquier condición o capacidad que debe estar presente en un sistema para satisfacer un contrato, estándar, especificación u otro documento formal.**

**Tipos de requisitos según el IEEE:**

- **Requisitos de adaptación:** Definen las modificaciones necesarias para adaptar el software a una instalación particular, como los límites de seguridad o datos específicos de la misión.
- **Requisitos de interfaces externos:** Describen en detalle todas las entradas y salidas del sistema, incluyendo interfaces de usuario, hardware, software y comunicación. Especifican el formato de datos, comandos, mensajes y protocolos de red.
- **Requisitos funcionales:** Describen las acciones fundamentales del software, incluyendo la validación de entradas, la secuencia de operaciones, respuestas a situaciones anormales y la relación entre entradas y salidas.
- **Requisitos de ejecución:** Especifican los requisitos estáticos y dinámicos del software o la interacción humana.
  - **Numéricos dinámicos:** número de transacciones, tareas y cantidad de datos a ser procesados.
  - **Numéricos estáticos:** número de terminales, número de usuarios simultáneos, cantidad y tipo de información tratados.
- **Requisitos lógicos de las bases de datos:** Especifican los requisitos de la información almacenada en la base de datos, como la frecuencia de uso, las habilidades de acceso, las relaciones entre entidades de datos y las restricciones de integridad.
- **Requisitos de restricciones de diseño:** Describen los requisitos derivados de estándares o regulaciones existentes.
- **Requisitos relacionados con atributos del sistema:** Se refieren a características como la fiabilidad, disponibilidad, seguridad, mantenimiento y portabilidad del sistema.

### Descripción de Factores Generales

- **Perspectiva del producto:** Relación del producto con otros productos o sistemas.
- **Funciones del producto:** Un índice de las funciones principales del software.
- **Características del usuario:** Descripción general de los usuarios, incluyendo su experiencia y nivel técnico.
- **Restricciones:** Cualquier asunto que limite las opciones del desarrollador, como leyes, limitaciones de hardware o aspectos de seguridad.
- **Asunciones y dependencias:** Factores que pueden afectar a los requisitos, como cambios en la organización.
- **Distribución de requisitos:** Identificación de requisitos que se pueden retrasar a versiones futuras.

### Características de los Requisitos

Las características de un requisito son sus propiedades principales y las más importantes son:

- **Especificados por escrito:** Como un contrato o acuerdo formal.
- **Necesarios:** Su omisión provoca una deficiencia en el sistema.
- **Concisos:** Fáciles de leer y entender.
- **Completos:** Proporcionan suficiente información para su comprensión.
- **Consistentes:** No contradictorios entre sí.
- **No ambiguos:** Tienen una sola interpretación.
- **Verificables:** Se pueden cuantificar y probar para verificar su cumplimiento.
- **Rastreables:** Se puede seguir su evolución a lo largo del desarrollo del proyecto.

### Prioridades en requisitos

Se deben definir prioridades para todos los requisitos:

- **Esencial:** El sistema no tiene sentido sin esa funcionalidad.
- **Importante:** Son significativos, pero el sistema puede vivir sin ellos.
- **Deseables:** "Sería lindo tenerlo", pero no es obligatorio.

---

## Análisis de aspectos generales y específicos para determinar los requisitos

Para determinar los requisitos de un sistema es necesario realizar un análisis exhaustivo que abarque tanto aspectos generales como específicos. Este análisis implica:

1. **Recopilación de información.**
2. **Estudio del sistema.**
3. **Comunicación continua.**

### Aspectos Generales

Se refiere al **contexto** en el que se desenvuelve el sistema y busca **delimitar el ámbito** del mismo:

- **Contexto General:**
  - Ubicar el problema dentro de la organización y su entorno.
  - Identificar aspectos que favorecen, restringen o condicionan la solución (ej., producción, tecnología, mercado, finanzas, métodos de administración).
- **Función Global Específica:**
  - Definir el conjunto de actividades y objetivos del sistema bajo diseño.
- **Entradas y Salidas:**
  - Identificar las principales entradas y salidas que interactúan con otras funciones relevantes.
  - Definir la transformación que realiza la función del sistema para producir salidas a partir de las entradas.
- **Otras Funciones Relacionadas:**
  - Determinar las funciones (internas y externas) que influyen en el sistema, pero que no se pueden controlar.
- **Procesos Afectados por la función:**
  - Explicitar cómo las salidas del sistema impactan los flujos de insumos, productos, dinero y recursos, que a su vez determinan los resultados económicos de la empresa.

### Aspectos Específicos

Se centran en los **detalles del sistema** y cómo se implementará en el ambiente de trabajo:

- **Objetivos del negocio y ambiente de trabajo:**
  - Desglosar los objetivos del negocio en tareas específicas.
  - Describir las tareas y analizar sistemas similares.
  - Identificar los cambios que el nuevo sistema traerá al ambiente de trabajo.
- **Entendimiento del proceso:** Comprender el flujo de trabajo del proceso actual.
- **Identificación de los datos utilizados y la información producida:** Determinar qué datos se usan como entrada, cómo se procesan y qué información se genera como salida del proceso.
- **Determinación del tiempo del proceso y la cantidad:** Analizar la duración y frecuencia de las actividades, así como el volumen de trabajo que manejan.
- **Identificación de controles:** Evaluar los mecanismos de control existentes para asegurar la calidad, seguridad y eficiencia del proceso.

---

## Elicitación de requisitos

Su objetivo principal es **obtener información esencial sobre el sistema a desarrollar**, directamente desde las fuentes que poseen el conocimiento del dominio del problema y las necesidades del usuario.

> "Es el proceso de adquirir ('eliciting', sonsacar) todo el conocimiento relevante necesario para producir un modelo de los requerimientos de un dominio de problema." *(Loucopoulos & Karakostas).*

### Actividades principales en la elicitación de requisitos

- **Identificar todas las fuentes de requisitos:** Usuarios, clientes, expertos del dominio, documentación existente, etc.
- **Adquirir el conocimiento:** Utilizando técnicas como entrevistas, cuestionarios, observación, prototipos, etc.
- **Evaluar la relevancia del conocimiento del problema:** Determinar qué información es crucial para definir los requisitos del sistema.
- **Comprender el significado:** Analizar el impacto del conocimiento adquirido en los requisitos del software.
- **Clasificación y organización de requerimientos.**
- **Priorización y negociación de requerimientos.**
- **Especificación de requerimientos.**

### Modelos en la elicitación de requisitos de software

El modelo se divide en **seis tareas principales**:

1. **Tarea 1 — Obtener información sobre el dominio del problema y el sistema actual:**
   - **Objetivo:** Comprender el contexto del problema, incluyendo el dominio, la organización y la operación actual (si existe un sistema previo).
2. **Tarea 2 — Preparar y realizar las reuniones de elicitación/negociación:**
   - **Objetivo:** Recopilar información directamente de los usuarios y stakeholders clave.
3. **Tarea 3 — Identificar/revisar los objetivos del sistema:**
   - **Objetivo:** Definir los objetivos que se deben alcanzar con el nuevo sistema.
4. **Tarea 4 — Identificar/revisar los requisitos de información:**
   - **Objetivo:** Determinar la información que el sistema debe gestionar y almacenar.
5. **Tarea 5 — Identificar/revisar los requisitos funcionales:**
   - **Objetivo:** Describir las funciones que el sistema debe realizar.
6. **Tarea 6 — Identificar/revisar los requisitos no funcionales:**
   - **Objetivo:** Definir las características de calidad, rendimiento, seguridad, etc. del sistema.

---

## Documento de Especificación de Requisitos

Es un documento **formal y esencial** en el desarrollo de software. Su propósito principal es **comunicar de manera clara y precisa los requisitos del sistema** a todos los involucrados en el proyecto: clientes, administradores, desarrolladores, testers, etc.

Este documento describe:

- **Los servicios y funciones que el sistema debe proporcionar.**
- **Las restricciones bajo las cuales el sistema debe operar** (técnicas, de negocio, legales, etc.).
- **Las propiedades generales del sistema** (por ejemplo, rendimiento, seguridad, usabilidad).
- **Las definiciones de otros sistemas con los cuales el sistema debe integrarse.**
- **Información relevante sobre el dominio de la aplicación.**
- **Restricciones en el proceso de desarrollo.**
- **Restricciones del hardware en que correrá el sistema.**

---

## Técnicas y Herramientas de recolección de datos

### Entrevista

Se utilizan para recabar información en forma verbal, a través de preguntas que propone el analista. Las entrevistas no siempre son la mejor fuente de datos de la aplicación. Además, se deben tener en cuenta los siguientes puntos:

- Recabar datos mediante la entrevista.
- Determinación del tipo de entrevista.
- Selección de entrevistados.
- Realización de la entrevista.
- Problemas fundamentales por los que hay que preocuparse *(entrevistar a las personas equivocadas en el momento equivocado, hacer las preguntas equivocadas y obtener las respuestas equivocadas, y crear fricciones entre ambas partes)*.
- Reglas para hacer entrevistas:
  - Desarrollar un plan global.
  - Asegurarse de contar con aprobación para hablar con los usuarios.
  - Planear la entrevista.

### Cuestionario

Al igual que las entrevistas, deben diseñarse cuidadosamente para una máxima efectividad. Además, se deben tener en cuenta los siguientes puntos:

- Recabar datos mediante cuestionarios.
- Selección de formas para cuestionarios:
  - Cuestionario abierto.
  - Cuestionario cerrado.
  - Etapas en el desarrollo de un cuestionario.
  - Selección de quiénes recibirán el cuestionario.

### Revisión de Registros

En la revisión de registros los analistas examinan datos y descripciones que ya están escritos o registrados en relación con el sistema y los departamentos de usuarios. Aspectos para tener en cuenta:

- Recopilación de datos por medio de la inspección de registros.
- Selección de los registros para revisión.

### Observación

Observar las operaciones le proporciona al analista hechos que no podría obtener de otra forma. Aspectos para tener en cuenta:

- Recopilación de datos mediante la observación.
- Cuándo observar.
- Problemas potenciales.

### Lluvia de Ideas (Brainstorm)

Se busca que los involucrados en un proyecto propongan ideas de forma libre y creativa para identificar problemas y soluciones. Principios de la lluvia de ideas:

- Aplazar el juicio y no realizar críticas.
- Cuantas más ideas se sugieren, mejores resultados se conseguirán.
- La producción de ideas en grupos puede ser más efectiva que la individual.
- Las ideas de una persona serán asociadas de manera distinta por cada miembro, y hará que aparezcan otras por contacto.

### Prototipos

Creación de una versión simplificada del sistema o una parte de él para obtener retroalimentación temprana de los usuarios. Existen principalmente dos tipos de prototipos:

- Prototipo rápido (o *concept prototype*).
- Prototipo evolutivo.

### Casos de Uso

Los casos de uso son una técnica para especificar el comportamiento de un sistema. Permiten describir la posible secuencia de interacciones entre el sistema y uno o más actores, en respuesta a un estímulo inicial proveniente de un actor.

---

[[Unidad 1 - Ingeniería de Software|← Unidad 1: Ingeniería de Software]] | [[00 - Índice - Ingeniería de Software 1|↑ Índice]] | [[Unidad 3 - Conceptos Orientados a Objetos|Unidad 3: Conceptos Orientados a Objetos →]]
