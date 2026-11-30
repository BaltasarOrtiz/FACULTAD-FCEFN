---
materia: Ingeniería de Software 1
unidad: 5
titulo: ICONIX
tags:
  - facultad/fcefn
  - ingenieria-de-software-1
  - unidad-5
  - iconix
  - teoria
---

> **Materia:** [[00 - Índice - Ingeniería de Software 1|Ingeniería de Software 1]] · **Anterior:** [[Unidad 4 - Metodologías Ágiles|← Unidad 4]] · **Siguiente:** [[Unidad 6 - SCRUM|Unidad 6 →]]

# Unidad 5 — ICONIX

**ICONIX** es un proceso simplificado que unifica un conjunto de métodos de orientación a objetos con el objetivo de abarcar todo el ciclo de vida de un proyecto; está adaptado a los patrones de **UML**, dirigido por **casos de uso** y es un proceso **iterativo e incremental**.

ICONIX observa el sistema desde dos puntos de vista: el **modelo estático** y el **modelo dinámico**, que pueden ser desarrollados en forma paralela y recursiva:

- **Modelo estático:** Está formado por el modelo del dominio y diagramas de clases que modelan el funcionamiento del sistema sin interacción con el usuario.
- **Modelo dinámico:** Siempre muestra al usuario interactuando con el sistema, a través de solicitudes (acciones) a las que el sistema presenta alguna respuesta en tiempo de ejecución *(Modelos de CU, Diagramas de Robustez y de Secuencia)*.

---

## Características

- Modelado de Objetos Conducido por Casos de Uso.
- Enfoque Centrado en Datos.
- Basado en Escenarios que Descomponen los Casos de Uso.
- Enfoque Iterativo e Incremental.
- Trazabilidad.
- Uso Directo de UML.

---

## Proceso ICONIX

### Fase 1 — Análisis de Requerimientos

Se centra en comprender en profundidad las necesidades del usuario y el problema que se busca resolver con el software.

Un **requerimiento** define el comportamiento y funcionalidad requerida por el usuario para un sistema. **Tipos:** Funcionales, de datos, de ejecución, de capacidad y de prueba.

#### Identificar objetos del dominio y relaciones de agregación y generalización

El primer paso es comprender el **dominio del problema**, es decir, el conjunto de elementos del mundo real que son relevantes para el sistema.

- **Dominio del problema:** Volumen de información y conceptos que describen el problema y que el sistema deberá resolver.

Este proceso implica:

- **Identificar los objetos:** Se analizan los documentos, se realizan entrevistas con los usuarios y expertos, y se identifican los sustantivos y frases nominales que representan objetos del dominio.
- **Definir las clases:** Se agrupan los objetos con características y comportamientos similares en clases.
- **Establecer relaciones entre clases:** Se identifican las relaciones entre las clases. Estas relaciones pueden ser:
  - **Generalización:** Indica que una clase es una especialización de otra (relación *"es un"*).
  - **Agregación:** Indica que una clase está compuesta por otras (relación *"parte de"*).
- **Asignar atributos a las clases:** Se definen las características (datos) de cada clase.
- **Representar el modelo del dominio en un diagrama:** Se utiliza el diagrama de clases de UML para representar visualmente el modelo del dominio.

**Modelado del dominio:** Describe los objetos que representan al conjunto de cosas del mundo real y conceptos relacionados al problema, para el cual el sistema dará solución. Permite conectar las porciones estáticas y dinámicas del modelo:

- **Objeto.**
- **Clase.**
- **Interfaz:** Vista exterior de una clase; aísla el interior. Es el **qué hace**.
- **Implementación:** Vista interior; **cómo lo hace**.

#### Prototipo rápido

Se crean prototipos rápidos de la interfaz de usuario para cada clase del modelo del dominio. Estos prototipos permiten a los usuarios visualizar cómo se verá y cómo funcionará el sistema, y proporcionar retroalimentación temprana. Su objetivo es determinar y validar requisitos ante el usuario.

#### Identificar casos de uso

Un caso de uso describe una interacción completa entre el usuario y el sistema para lograr un objetivo específico. Se identifican todos los casos de uso del sistema y se escribe un escenario para cada uno. Un escenario describe la secuencia de pasos que se llevan a cabo en el caso de uso, incluyendo las acciones del usuario y las respuestas del sistema.

Se construye el diagrama de CU que reúne actores con CU. Se identifican y analizan tipos de relaciones.

#### Organizar casos de uso en grupos (paquetes)

El sistema se divide en paquetes; cada uno agrupa CU que presentan cierto tipo de relación por sus contextos. Sirve para **maximizar la cohesión interna** dentro de cada paquete y **disminuir el acoplamiento externo** de los paquetes.

#### Asignar requerimientos funcionales a casos de uso y objetos del dominio

Se asegura que todos los requerimientos funcionales del sistema estén cubiertos por los casos de uso. Se busca que un CU contenga un solo requerimiento funcional.

#### HITO — Revisión de Requerimientos (Trazabilidad)

Determinar si el análisis y diseño cumplen con los requerimientos deseados, asegurando que:

- Un CU puede implementar uno o varios requisitos.
- Cada Requisito pertenece a un único CU.

---

### Fase 2 — Análisis y Diseño Preliminar

Se centra en **refinar los casos de uso y el modelo del dominio para crear un diseño robusto del sistema**.

#### Escribir descripciones de casos de uso

Se describe la interacción entre los actores con el sistema, siguiendo un camino básico o alternativo para alcanzar la meta del caso de uso, utilizando un formato claro y centrándose en el **"qué"** y no en el **"cómo"**.

#### Análisis de robustez

Esta técnica es simple y útil: une el análisis al diseño asegurando que el escenario del caso de uso es correcto; al refinar los casos de uso su modelo es sólido. Se dirigen caminos necesarios de acción. Sirve para:

- **Identificar grupos de objetos que realizan el escenario:** Se representan los diferentes tipos de objetos que participan en el caso de uso:
  - **Objetos de límite:** Representan la interfaz del sistema con el usuario (pantallas, formularios, etc.).
  - **Objetos de entidad:** Representan los objetos del dominio del problema.
  - **Objetos de control:** Representan la lógica de negocio y coordinan la interacción entre los objetos de límite y los objetos de entidad.

![Símbolos de los objetos del Diagrama de Robustez: Límite, Entidad y Control](imagenes/u5-01-simbolos-objetos-robustez.png)
*Figura 5.1: Notación gráfica de los tres tipos de objetos en el análisis de robustez (de arriba hacia abajo: Objeto de límite, Objeto de entidad y Objeto de control).*

- **Diagrama de robustez:** Debe representar el camino básico y todos los caminos alternativos en un diagrama. Para qué sirve:
  - **Comprobar la sanidad:** Revisar las ideas de los casos de uso (comportamiento razonable).
  - **Comprobar la entereza:** Asegurar que en los casos de uso se cubra el camino básico y los posibles caminos alternativos.
  - **Descubrir objetos (si son necesarios):** Se debe refinar también continuamente el modelo estático. Los nuevos objetos que se descubren deben llevarse al modelo del dominio, y este también es el tiempo correcto para agregar algunos atributos clave a sus clases más significantes. Ayuda a asegurar que se han identificado la mayoría de las clases del dominio antes de empezar los diagramas de secuencia.
  - **Diseño preliminar:** Los diagramas son la primera vista del nuevo sistema.

![Reglas básicas del Diagrama de Robustez: interacciones permitidas y no permitidas](imagenes/u5-02-reglas-diagrama-robustez.png)
*Figura 5.2: Reglas básicas de interacción entre Actores, Objetos de límite, Objetos de entidad y Controladores (Permitido vs. No permitido).*

#### Actualizar diagramas de clases del dominio

Se pueden **descubrir nuevos objetos o atributos** que no se habían identificado en la fase anterior. Se deben **actualizar los diagramas de clases** del modelo del dominio para reflejar estos cambios.

#### Finalizar diagramas de clases

Una vez que se han analizado todos los casos de uso y se han actualizado los diagramas de clases del dominio, se debe realizar el **Diagrama de Clases** a partir del Modelo del Dominio.

#### HITO — Revisión del Diseño Preliminar

Se realiza para asegurar que se han cumplido los siguientes objetivos:

- **De usuarios hacia sistema:**
  - Haber construido CU que juntos respondan a toda funcionalidad deseada del sistema.
  - Todos los requerimientos funcionales del sistema están cubiertos por casos de uso.
  - Los casos de uso están completos y bien descritos, incluyendo cursos básicos y alternativos.
- **De datos hacia sistema:**
  - Haber obtenido el diagrama de clases con sus atributos (datos) específicos en cuanto al dominio del problema.

---

### Fase 3 — Diseño

Se centra en **asignar el comportamiento del sistema a los objetos del modelo y detallar las interacciones entre ellos**. El objetivo es pasar de un modelo estático a un modelo dinámico que describa cómo funciona el sistema en tiempo de ejecución.

#### Asignar comportamiento

- Se **determina qué objetos son responsables de qué comportamiento** en cada caso de uso.
- Se asigna comportamiento a los objetos fronterizos (de límite), de entidad y de control.

#### Para cada caso de uso

- Identificar mensajes y métodos.
- Dibujar Diagramas de secuencia.
- Actualizar clases.
- *(Opcional)* **Diagramas de colaboración:** Muestra la interacción de un conjunto de objetos en el espacio.
- *(Opcional)* **Diagramas de estados:** Muestran el conjunto de estados por los cuales pasa un objeto durante su vida en una aplicación en respuesta a eventos.

#### Terminar modelo estático

Si no se ha realizado el modelado de la colaboración y estados, ya se ha terminado de actualizar el modelo estático. De lo contrario se pueden haber descubierto:

- Nuevas operaciones en los diagramas de colaboración.
- Nuevos atributos que reflejan los estados que se han analizado en los diagramas de estado.

#### Verificar cumplimiento de requerimientos

A estas alturas ya hemos verificado:

- Diagramas de robustez con el texto de caso de uso.
- Diagramas de secuencia con sus diagramas de robustez.

Es decir, se agrega una medida de convicción de que se está diseñando en contestación a lo que el usuario necesita (reuniendo requisitos).

#### HITO — Revisión Crítica del Diseño

Se llevan a cabo revisiones de los requerimientos especificados con respecto a los CU y la utilización de clases del modelo de dominio, como también evaluaciones finales del diagrama de clases, de colaboración y de estados. Si es necesario, se requiere actualizar los prototipos para que sean validados por el usuario.

---

### Fase 4 — Implementación

Se centra en la **construcción del software, las pruebas y la entrega del sistema final**. Se basa en el diseño detallado realizado en la Fase 3.

#### Producir diagramas necesarios

- **Diagramas de Despliegue:**
  - Muestran la **arquitectura física del sistema**, incluyendo los nodos de hardware (servidores, clientes, etc.) y la distribución del software en estos nodos.
  - Facilitan la **comunicación entre los ingenieros de hardware y software** durante la implementación.
- **Diagramas de Componentes:** Un componente es una unidad modular con interfaces que es reemplazable en su entorno.
  - Representan la **estructura del software en términos de componentes** (módulos, bibliotecas, etc.).
  - Hacen énfasis en la reutilización y encapsulamiento de componentes.
  - **Tipos de componentes:** Despliegue, Producto de Trabajo y Ejecución.

#### Actividades de construcción y verificación

- **Escribir el código.**
- **Pruebas de unidad e integración.**
- **Pruebas de sistema y aceptación basadas en casos de uso.**

#### HITO — Entrega del Sistema

Se entrega el sistema final al cliente o usuario, incluyendo la documentación necesaria (manuales de usuario, documentación técnica, etc.).

---

[[Unidad 4 - Metodologías Ágiles|← Unidad 4: Metodologías Ágiles]] | [[00 - Índice - Ingeniería de Software 1|↑ Índice]] | [[Unidad 6 - SCRUM|Unidad 6: SCRUM →]]
