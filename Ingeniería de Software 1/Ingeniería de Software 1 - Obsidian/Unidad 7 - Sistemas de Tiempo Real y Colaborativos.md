---
materia: Ingeniería de Software 1
unidad: 7
titulo: Sistemas de Tiempo Real y Colaborativos
tags:
  - facultad/fcefn
  - ingenieria-de-software-1
  - unidad-7
  - tiempo-real
  - sistemas-colaborativos
  - hrt-hood
  - teoria
---

> **Materia:** [[00 - Índice - Ingeniería de Software 1|Ingeniería de Software 1]] · **Anterior:** [[Unidad 6 - SCRUM|← Unidad 6]] · **Siguiente:** [[Unidad 8 - Gestión del Cambio y Reingeniería|Unidad 8 →]]

# Unidad 7 — Sistemas de Tiempo Real y Colaborativos

## Sistemas Colaborativos

Se define como **sistema colaborativo** a un sistema, aplicación o conjunto de herramientas que cubre necesidades como la **comunicación, colaboración y coordinación**, surgidas en el trabajo colaborativo de dos o más personas, estén o no próximas en el espacio o en el tiempo, proporcionando una interfaz común a un entorno compartido.

También se define como un esfuerzo por comprender la naturaleza y las características del trabajo cooperativo con el objetivo de diseñar tecnologías adecuadas basadas en computador.

### Elementos

- **Rol:** Conjunto de propiedades, conocimientos y responsabilidades que tendrá un usuario en un momento dado.
- **Usuario:** Representa a un usuario dentro del sistema.
- **Objetos Colaborativos:** Son elementos creados por los usuarios que se pueden manipular en forma colaborativa gracias a las herramientas colaborativas que los soportan.
- **Espacio de trabajo colaborativo:** Es donde se lleva a cabo la colaboración y define en parte el estilo de colaboración.
- **Sesión:** Es un período de interacción soportado por un sistema.
- **Herramientas colaborativas:** Son aplicaciones desarrolladas especialmente para ser utilizadas por un grupo de personas.
- **Otros elementos:** Escenario colaborativo, Asociación, Contexto compartido, Telepuntero, Protocolo, etc.

### Ventajas

- Incrementan el acceso a la información.
- Estimulan el trabajo paralelo dentro del grupo.
- Permiten el trabajo anónimo.
- Garantizan resultados de la colaboración.

### Desventajas

- Se generan discusiones incomprensibles.
- Requieren más concentración para el trabajo en grupo.
- Reducen la interacción social.

### Características (Las tres C)

- **Comunicación:** Es el medio en que la información es compartida. Las herramientas pueden ser sincrónicas o asincrónicas.
- **Coordinación:** Se centra en la **organización de la participación de los usuarios** en el proceso colaborativo. Define las actividades que cada usuario puede realizar y en qué momento, evitando conflictos por el acceso a recursos compartidos y mejorando la eficiencia del trabajo en grupo.
- **Colaboración:** Implica el **trabajo conjunto en un entorno compartido**, donde los usuarios pueden acceder, compartir y modificar información de manera conjunta. Esto requiere un contexto compartido actualizado, con notificaciones sobre las acciones de los usuarios.

### Clasificación y ejemplos

#### Según su nivel de integración

- **Sub-Dimensión de Tarea Común:**
  - **Bajo:** Los usuarios realizan tareas en forma independiente.
  - **Alto:** Los usuarios realizan sus tareas en forma conjunta.
- **Sub-Dimensión de Ambiente Compartido:**
  - **Bajo:** Los usuarios colaboran en ambientes independientes.
  - **Alto:** Los usuarios colaboran en un ambiente compartido donde comparten información y se comunican.

#### Según el tiempo y el espacio

![Matriz de clasificación de sistemas colaborativos según tiempo y espacio](imagenes/u7-01-matriz-tiempo-espacio.png)
*Figura 7.1: Clasificación según el tiempo (Tiempo Real / Tiempos Diferentes) y el espacio (En el mismo lugar / A distancia).*

- **Interacción cara a cara:** Se utilizan para soportar las reuniones llamadas tecnologías de aula virtual. Consiste en una habitación con una gran pantalla común conectada a un conjunto de computadoras. Se utiliza para la lluvia de ideas.
- **Interacción sincrónica distribuida:** Diseñada para encuentros donde se hacen discusiones acerca de diseño.
- **Interacción asincrónica:** Permite a los usuarios enviar un mensaje a un grupo identificado unívocamente en el espacio utilizado para discutir acerca de un tema.
- **Interacción asincrónica distribuida:** Permite intercambiar mensajes textuales en forma asincrónica. *Ejemplo:* Correo electrónico.

#### Clasificación según Matriz de Andriessen y ejemplos

| Categoría | Sitio diferente / Tiempo diferente | Sitio diferente / Mismo tiempo | Mismo sitio / Mismo tiempo |
| --- | --- | --- | --- |
| **Sistemas de Comunicación** | Fax, Email | Teléfono | — |
| **Sistemas de compartición de información** | Tableros de noticias digitales | Sistemas de teleconsulta | Sistemas de presentación |
| **Sistemas de cooperación** | Documentos coautor, gestión documental, discusiones | Pizarras compartidas | Sistemas que dan soporte a decisiones en grupo |
| **Sistemas de coordinación** | Calendarios de grupo, sistemas de notificaciones | Sistemas de notificación | Sistemas de soporte de control central y comandos |
| **Sistemas de interacción social** | — | Espacio media, realidad virtual | — |

#### Restrictivo o permisivo

- **Sistemas Colaborativos Restrictivos:** Sistemas que restringen o dirigen el comportamiento de los usuarios, considerados típicamente restrictivos.
  - **Características:** Mantienen un curso de acción posible o deseable que limita las acciones de los usuarios.
  - **Usos comunes:** Habituales en empresas comerciales para organizar y optimizar los circuitos de trabajo.
  - **Interacción de usuarios:** Pueden o no tener instancias de colaboración sincrónica entre los usuarios.
- **Sistemas Colaborativos Permisivos:** Sistemas que permiten a los usuarios realizar sus actividades sin control del sistema.
  - **Características:** Más complejos de desarrollar ya que soportan diversas alternativas de acción de los usuarios y requieren elementos de conocimiento (*awareness*).
  - **Usos comunes:** Utilizados en ámbitos de construcción de conocimiento, como encuentros de usuarios para diseño e investigación.
  - **Interacción de usuarios:** Espacios de colaboración sincrónica donde los usuarios comparten sus conocimientos.

**Ejemplos de herramientas colaborativas:** GitHub, JIRA, Microsoft Teams, etc.

#### Arquitecturas en entornos colaborativos

Definen la **distribución de los componentes del sistema** en las diferentes máquinas que participan en la colaboración:

- **Centralizada:** Todos los usuarios interactúan con un único programa que reside en una máquina central.
- **Replicada:** El programa reside en la máquina de cada usuario y se sincronizan entre sí.
- **Híbridas:** Combinan subarquitecturas centralizadas y distribuidas.

La elección de la arquitectura adecuada depende de factores como la potencia de las máquinas, la velocidad de la red, el número de usuarios y las características de la colaboración.

---

## Sistemas de Tiempo Real

- **Concepto de Aplicación de Tiempo Real:** Son aquellas aplicaciones informáticas en las que la obtención de los resultados está sujeta a restricciones temporales impuestas por el entorno en que se ejecuta.
- **Concepto de Sistema de Tiempo Real:** Son aquellos sistemas que soportan la ejecución de aplicaciones de tiempo real y aseguran el cumplimiento de los requerimientos temporales.

### Características

- **Concurrencia:** Hay varios flujos de control ejecutándose simultáneamente e interaccionando.
- **Interacción con el hardware:** Interactúan directamente con sistemas físicos.
- **Sistemas abiertos:** Su funcionamiento depende de estímulos procedentes del entorno que actúan dando respuesta a un estímulo exterior.
- **Sistemas embebidos:** Se desarrollan en arquitecturas físicas muy variadas, no solo en ordenadores tradicionales.
- **Determinismo temporal:** Conocer exactamente cómo se comporta el entorno del sistema.
- **Comportamiento predecible:** Saber cómo se comporta el sistema de manera que no pueda aparecer ninguna situación que altere el comportamiento temporal.
- **Mantenimiento:** Cualquier cambio requiere una nueva verificación para asegurar la validez del comportamiento.

### Clasificación

Según el **nivel de exigencia temporal**, los sistemas de tiempo real se clasifican en:

- **Críticos:** Aquellos en los que el tiempo de respuesta debe garantizarse a toda costa. Una respuesta tardía puede tener consecuencias fatales:
  - **Sistemas de seguridad críticos:** El fallo puede provocar perjuicio, pérdida de vidas o daños graves al medio ambiente.
  - **Sistemas de misión críticos:** El fallo de funcionamiento puede provocar errores en actividades dirigidas por objetivos.
  - **Sistemas de negocio críticos:** El fallo de funcionamiento puede provocar costos elevados para el negocio que utiliza un sistema de este tipo.
- **Esenciales:** Son aquellos sistemas con restricciones de tiempo en los que una respuesta tardía no produce graves daños.
- **Incrementales:** La calidad de la respuesta obtenida depende del tiempo disponible para su cálculo.
- **No esenciales:** Corresponden con las tareas sin restricciones temporales.

### Comparación de Sistema de Tiempo Real vs. Tiempo Compartido

![Tabla comparativa entre Sistema de Tiempo Real y Sistema de Tiempo Compartido](imagenes/u7-02-comparacion-tiempo-real-vs-compartido.png)
*Figura 7.2: Comparación de factores clave (Capacidad, Reactividad y Sobrecarga) entre Sistemas de Tiempo Real y de Tiempo Compartido.*

### Sistema Estímulo-Respuesta

Es una forma de ver un sistema de tiempo real. Dado un estímulo de entrada, el sistema produce una salida. Se puede definir su comportamiento haciendo una lista de los estímulos recibidos por el sistema, las respuestas asociadas y el tiempo de respuesta.

**Tipos de estímulos:**

- **Periódicos:** Ocurren a intervalos de tiempo predecibles. Son generados por sensores asociados al sistema.
- **Aperiódicos:** Ocurren de forma irregular. Pueden generarse por actuadores o por sensores.

![Diagrama de Sistema Estímulo-Respuesta: Sensores, Sistema de Control de Tiempo Real y Actuadores](imagenes/u7-03-sistema-estimulo-respuesta.png)
*Figura 7.3: Modelo Estímulo-Respuesta con sensores de entrada, Sistema de Control de Tiempo Real y actuadores de salida.*

### Modelado de un Sistema de Tiempo Real

- Especificación, análisis y verificación de los sistemas de tiempo real.
- Programación de los sistemas de tiempo real.
- Sistemas operativos de tiempo real.
- Arquitectura para tiempo real.
- Comunicaciones en tiempo real.

**Ejemplos de Sistemas de Tiempo Real:** Sistemas de aviónica, sistemas de seguridad, equipos de hospitales, sistemas de robótica, etc.

---

### HRT-HOOD (Diseño Jerárquico Orientado a Objetos para Sistemas Críticos de Tiempo Real)

Son aquellos sistemas que soportan la ejecución de aplicaciones de tiempo real y aseguran el cumplimiento de los requerimientos temporales. **HRT-HOOD** es un método de diseño estructurado, basado en objetos, para sistemas de tiempo real en general y estricto en particular. Este método va dirigido u orientado hacia sistemas de tiempo real tanto simples como complejos.

**Proporciona:**

- Reconocer los tipos de actividades/objetos propios de los STR (actividades cíclicas, esporádicas, etc.).
- Integración de paradigmas de planificación con el proceso de diseño.
- Definición de requisitos temporales de los objetos.
- Definición de los requisitos de fiabilidad de cada objeto.
- Definición de la importancia relativa de cada objeto en el sistema.
- Soporte para diferentes modos de operación y uso de objetos controladores de recursos.

#### Objeto Abstracto — Características

- **Compromisos:** Definen las propiedades que se deben ir cumpliendo en el diseño del sistema y que el diseñador no puede modificar en niveles de mayor detalle.
- **Obligaciones:** Aquellos aspectos del diseño que no suponen un compromiso en un determinado nivel se deben asumir como obligaciones en los niveles inferiores.

#### Objeto HOOD — Propiedades

- **Estáticas:** Las interfaces del objeto y los componentes internos que implementan la funcionalidad implicada por las interfaces.
- **Dinámicas:** El efecto sobre los objetos llamados por la invocación de una operación:
  - **Flujo Secuencial:** El control se transfiere a la operación y cuando termina regresa al objeto.
  - **Flujo Paralelo:** Un flujo se activa en la estructura de control de objetos; ante el requerimiento de la operación, la reacción del objeto dependerá del mismo.

#### Sintaxis gráfica de un objeto

![Ejemplo de sintaxis gráfica de un objeto HRT-HOOD con hijos y objeto-tío](imagenes/u7-04-hrt-hood-sintaxis-ejemplo.png)
*Figura 7.4: Ejemplo de descomposición de un objeto HRT-HOOD (`Nombre_del_Objeto`, hijos y `Objeto-Tío`).*

![Estructura general de un objeto HRT-HOOD: Tipo, Operaciones/interfaz, Estructura interna y Objetos utilizados](imagenes/u7-05-hrt-hood-sintaxis-estructura.png)
*Figura 7.5: Estructura gráfica general de un objeto HRT-HOOD y sus tipos (`P` pasivo, `Pr` protegido, `A` activo, `C` cíclico, `S` esporádico).*

**Tipos de Asociaciones o Relaciones entre Objetos:**

![Tipos de asociaciones o relaciones entre objetos en HRT-HOOD](imagenes/u7-06-hrt-hood-asociaciones-objetos.png)
*Figura 7.6: Notación de relaciones entre objetos HRT-HOOD (llamada a una operación, operación implementada con, flujo de información y flujo de una excepción).*

#### Fases o etapas del Proceso HRT-HOOD

![Diagrama de fases o etapas del proceso HRT-HOOD](imagenes/u7-07-hrt-hood-fases-proceso.png)
*Figura 7.7: Flujo de fases del Proceso HRT-HOOD y su realimentación con las restricciones del entorno de ejecución.*

1. **Definición de Requisitos:** El primer paso consiste en el proceso de adquirir todo el conocimiento relevante necesario para producir un modelo de los requerimientos del dominio del problema. Incluye requisitos funcionales, no funcionales, restricciones, suposiciones y dependencias, requisitos comunes, interfaces de usuario, hardware, software y de comunicación.
2. **Diseño de la arquitectura lógica:** Se definen aquellos compromisos para los que no es necesario contemplar las restricciones que impone la plataforma de ejecución (compromisos que implementan requisitos funcionales). El resultado es un conjunto de **objetos terminales**. Notación utilizada para representar los objetos:
   - **Pasivos (`P`):** No controlan cuándo se ejecutan sus operaciones y no invocan operaciones de otros objetos espontáneamente; por tanto, sus operaciones se ejecutan cuando el objeto es invocado.
   - **Activos (`A`):** Pueden controlar cuándo se ejecutan invocaciones de sus operaciones y pueden espontáneamente invocar operaciones en otros objetos.
   - **Protegidos (`Pr`):** Pueden controlar cuándo se llama a sus operaciones, pero ellos no pueden llamar espontáneamente a operaciones de otros objetos.
   - **Cíclicos (`C`):** Representan actividades periódicas; pueden invocar operaciones de otros objetos. Solo pueden contener operaciones que demandan atención inmediata.
   - **Esporádicos (`S`):** Representan actividades esporádicas. Pueden invocar espontáneamente operaciones en otros objetos.
3. **Diseño de la arquitectura física:** Se abordan las obligaciones que devienen de requisitos no funcionales que han quedado pendientes en la fase anterior. Se establecen los mecanismos de validación del modelo que permitan asegurar la correcta operación del sistema tanto en el dominio del tiempo como en el funcional. Su objetivo es relacionar la arquitectura lógica con recursos de ejecución y asegurar el cumplimiento de los requisitos no funcionales. Es un refinamiento de la arquitectura lógica; el desarrollo de ambas etapas será iterativo y concurrente (ambas se desarrollan y refinan en forma paralela).
   - **Objetivos:**
     - Relacionar la arquitectura lógica con los recursos de ejecución.
     - Asignar atributos temporales a los objetos y asegurar el cumplimiento de los requisitos no funcionales.
     - Análisis de plazos de respuesta.
     - Fiabilidad y seguridad.
     - Planificación de la red.
     - Planificación de los procesadores.
   - **Actividades:**
     - Asignar objetos a procesadores.
     - Planificar la red de comunicaciones.
     - Planificar el procesador.
     - Análisis de fiabilidad.
4. **Diseño detallado:** Consiste en diseñar la estructura de módulos del sistema y de efectuar la codificación en un lenguaje de programación. **Ada** permite una codificación sencilla y directa del diseño arquitectónico.

#### Reglas

**De descomposición jerárquica** — Un objeto padre o hijo puede incluir lo mostrado en la tabla:

![Tabla de reglas de descomposición jerárquica Padre/Hijo en HRT-HOOD](imagenes/u7-08-hrt-hood-descomposicion-jerarquica.png)
*Figura 7.8: Reglas de descomposición jerárquica Padre/Hijo para objetos Activo, Cíclico, Esporádico, Protegido y Pasivo.*

**De uso:**

1. Objetos cíclicos y esporádicos no pueden llamar arbitrariamente a operaciones bloqueantes de otros objetos de este tipo.
2. Objetos cíclicos y esporádicos pueden llamar operaciones con el objeto ATC en otros objetos de este tipo.
3. Objetos protegidos no pueden llamar a operaciones bloqueantes en otro objeto.
4. Los objetos pasivos no pueden utilizar (invocar) operaciones restringidas de otros objetos.
5. Entre otros...

> [!info] Herramienta CASE utilizada
> **STOOD FOR HOOD**

---

[[Unidad 6 - SCRUM|← Unidad 6: SCRUM]] | [[00 - Índice - Ingeniería de Software 1|↑ Índice]] | [[Unidad 8 - Gestión del Cambio y Reingeniería|Unidad 8: Gestión del Cambio y Reingeniería →]]
