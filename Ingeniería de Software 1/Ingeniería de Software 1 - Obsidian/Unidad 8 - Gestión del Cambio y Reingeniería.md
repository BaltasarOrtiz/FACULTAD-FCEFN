---
materia: Ingeniería de Software 1
unidad: 8
titulo: Gestión del Cambio y Reingeniería
tags:
  - facultad/fcefn
  - ingenieria-de-software-1
  - unidad-8
  - gestion-del-cambio
  - mantenimiento
  - reingenieria
  - teoria
---

> **Materia:** [[00 - Índice - Ingeniería de Software 1|Ingeniería de Software 1]] · **Anterior:** [[Unidad 7 - Sistemas de Tiempo Real y Colaborativos|← Unidad 7]]

# Unidad 8 — Gestión del Cambio y Reingeniería

## Conceptualización y Origen de Gestión del Cambio

### Origen de los cambios

- Nuevos negocios o condiciones comerciales.
- Nuevas necesidades del cliente.
- Reorganización, crecimiento o reducción del negocio; restricciones presupuestarias o de planificación.
- Redefinición del sistema o producto.

### Gestión del cambio

Después de que los sistemas hayan sido desarrollados, inevitablemente han de sufrir cambios. Una vez que comienzan a utilizarse surgen nuevos requisitos y los existentes cambian; también aparecen requisitos que no han sido implementados en el sistema entregado. Los cambios en los negocios a menudo generan nuevos requisitos para el software existente.

---

## Procesos de Evolución

El proceso de evolución comienza con la **identificación de los cambios**, que surge de los rumores/pedidos de los usuarios. Luego se realizan **propuestas de cambio** del sistema, las cuales son conductoras de la **evolución de los sistemas** de la organización.

Las propuestas de cambio pueden ser requisitos existentes que no han sido implementados en el sistema entregado, peticiones para nuevos requisitos y reparaciones de errores. Por último, obtenemos el **nuevo sistema**.

![Ciclo del proceso de evolución del software: identificación de cambios, propuestas, proceso de evolución y nuevo sistema](imagenes/u8-01-ciclo-proceso-evolucion.png)
*Figura 8.1: Ciclo general del proceso de evolución del software.*

El proceso evolutivo incluye actividades de análisis de cambios, implementación de los cambios en el sistema y planificación de entrega del sistema al cliente.

Se evalúa el costo e impacto de estos cambios para ver en qué medida se ve afectado el sistema por el cambio y cuánto cuesta implementarlo. El proceso itera con un conjunto de cambios propuestos para la siguiente entrega.

![Flujo detallado del proceso evolutivo: peticiones de cambio, análisis de impacto, planificación de versiones, implementación y entrega](imagenes/u8-02-flujo-analisis-impacto-entrega.png)
*Figura 8.2: Flujo de peticiones de cambio, análisis de impacto, planificación de versiones (reparación de defectos, adaptación de plataforma, perfeccionamiento), implementación y entrega.*

La implementación de los cambios es una iteración del proceso de desarrollo en la que se diseñan, implementan y prueban las revisiones del sistema. Se debe entender cómo está estructurado el programa y cómo realiza su funcionalidad. Se deberá modificar la especificación del sistema, el diseño y la implementación para reflejar los cambios del sistema.

![Flujo de implementación de cambios: cambios propuestos, análisis de requerimientos, actualización de requerimientos y desarrollo de software](imagenes/u8-03-implementacion-cambios.png)
*Figura 8.3: Iteración de implementación de cambios en el proceso de desarrollo.*

---

## Dinámica de Evolución de Sistemas (Las Leyes de Lehman)

Es el estudio de los cambios en los sistemas; a partir del mismo se propusieron las siguientes leyes:

1. **Continuidad del cambio:** Siempre un sistema utilizado en el entorno del mundo real está destinado a cambiar. **Razones:**
   - Nuevas funcionalidades.
   - Defectos en el software.
   - El software debe instalarse en otro sistema operativo.
   - El software necesita ser más eficiente.
2. **Incremento de la complejidad:** Los cambios transforman el software y lo vuelven progresivamente más complejo.
3. **Evolución del sistema:** La evolución es un proceso autorregulado.
4. **Conservación de la estabilidad organizacional:** La carga del desarrollo de cada sistema de software es constante e independiente de los recursos dedicados.
5. **Conservación de la familiaridad:** El incremento de cambios incluidos con cada versión es aproximadamente constante.

---

## Mantenimiento del Software

### Definición

La modificación de un producto software después de su entrega al cliente o usuario para corregir defectos, mejorar el rendimiento u otras propiedades deseables, o para adaptarlo a un cambio de entorno.

### Tipos de Mantenimiento

- **Correctivo:** Tiene por objetivo localizar y eliminar los posibles defectos del software. Un **defecto** es una característica del sistema con el potencial de causar un fallo. Un **fallo** ocurre cuando el comportamiento de un sistema es diferente del establecido en la especificación. *Ejemplo:* procesamiento o salidas incorrectas de un programa.
- **Adaptativo:** Consiste en la modificación de un software debido a cambios en el entorno (hardware o software) en el cual se ejecuta. *Software:* sistema operativo, software de soporte.
- **Perfectivo:** Es el conjunto de actividades para mejorar o añadir nuevas funcionalidades requeridas por el usuario. Tiene doble objetivo: por un lado, la incorporación de nuevas funcionalidades o la modificación de las existentes y, por otro lado, las adaptaciones necesarias para asegurar el rendimiento.
- **Preventivo:** Consiste en la modificación del software para mejorar las propiedades de dicho software (calidad o mantenibilidad) sin alterar sus especificaciones funcionales. Se anticipa a eventuales inconvenientes e identifica riesgos futuros.

### Costos del Mantenimiento — Costo Intangible

- Insatisfacción del cliente cuando no se puede atender en un tiempo aceptable una petición de reparación o modificación que parece razonable.
- Los errores ocultos introducidos al cambiar el software.

### Actividades del Mantenimiento del Software

- **Comprensión del software y de los cambios a realizar:** Para modificar se necesita conocer su funcionalidad y objetivos, su estructura interna y los requisitos de operación.
- **Modificación del software:** Para incorporar los cambios necesarios se deben crear y modificar las estructuras de datos, la lógica de los procesos, las interfaces y la documentación.
- **Realización de pruebas:** Pruebas selectivas que nos permitan comprobar la corrección del software.

### Dificultades del Mantenimiento del Software

- Código heredado.
- Problemas inherentes al mantenimiento del SW.
- Efectos secundarios no previstos ni deseados.

### Soluciones al Mantenimiento de Software (SM)

#### Soluciones de Gestión

- **Mejora de los recursos dedicados al mantenimiento:** Construir un grupo separado de programadores dedicados a mantener el código.
- **Gestión de la calidad:** Utilizar técnicas estándares para la descomposición del software en entidades funcionales y empleo estricto de estándares de documentación del software.
  - **¿Qué es Calidad?** Es la adecuación de un producto o proceso a las especificaciones previamente establecidas. Los métodos para aumentar la calidad, tanto de un producto software como del proceso de su producción, se parecen cada vez más a los empleados en la industria en general: adecuación a estándares preestablecidos, **SQA / QSA** (*Quality Software Assurance*) y **TQ** (*Total Quality*).
- **Gestión estructurada del proceso o de datos:** Para configurar el software, reducir la cantidad de esfuerzo y configurar sus elementos.
- **Organización del equipo humano:** Definir claramente las personas que participarán.
- **Documentación de los cambios:** Número de fallos, lenguaje, fecha, etc.

#### Soluciones Técnicas

- **Reingeniería** — **Redocumentación** — **Reestructuración** — **Ingeniería inversa**.

---

## Reingeniería

Se refiere a la **reimplementación de sistemas heredados para hacerlos más mantenibles**. Este proceso puede incluir:

- Re-documentación del sistema.
- Reorganización y reestructuración del sistema.
- La traducción a un lenguaje de programación más moderno.
- La actualización de la estructura y valores de los datos del sistema.

La funcionalidad del software no se cambia y, normalmente, la arquitectura del sistema también sigue siendo la misma.

![Modelo cíclico de Proceso de Reingeniería](imagenes/u8-04-modelo-proceso-reingenieria.png)
*Figura 8.4: Ciclo del Modelo de Proceso de Reingeniería (Análisis de inventario, Reestructuración de documentos, Ingeniería inversa, Reestructuración de código, Reestructuración de datos e Ingeniería directa).*

### Modelo de Proceso de Reingeniería

#### 1. Análisis de Inventario

Su objetivo principal es identificar y catalogar todos los componentes de software existentes dentro de una organización (tamaño, edad, importancia para el negocio). Este análisis proporciona una visión clara de los activos de software, permitiendo evaluar su estado actual y determinar cuáles necesitan reingeniería.

#### 2. Reestructuración de Documentos

Implica revisar y mejorar la documentación existente del software. Esto incluye manuales de usuario, guías de referencia y cualquier otra documentación técnica relevante. El objetivo es asegurar que toda la información esté actualizada, sea precisa y esté bien organizada, facilitando el mantenimiento y la evolución del software.

#### 3. Ingeniería Inversa

Se utiliza para analizar el software existente y extraer información sobre su diseño y funcionalidad y así crear un modelo en un alto nivel de abstracción. Este proceso ayuda a comprender cómo funciona el software actualmente, proporcionando una base sólida para su reestructuración. La ingeniería inversa puede revelar problemas ocultos y áreas de mejora que no son evidentes desde la documentación o el código fuente original.

#### 4. Reestructuración de Código

Consiste en mejorar la calidad del código fuente de un sistema de software. Este proceso puede incluir la refactorización del código, la eliminación de redundancias, la mejora de la legibilidad y la optimización del rendimiento. El objetivo es hacer que el código sea más fácil de mantener y evolucionar.

#### 5. Reestructuración de Datos

Consiste en mejorar la estructura de datos de un sistema de software. Esto puede incluir la normalización de bases de datos, la optimización de esquemas de datos y la consolidación de datos dispersos. La reestructuración de datos asegura que la información sea coherente, precisa y fácilmente accesible.

#### 6. Ingeniería Directa

Implica la implementación de nuevos componentes o la modificación de los existentes para cumplir con los objetivos de reingeniería. Este paso se basa en la información obtenida de los procesos anteriores y aplica cambios específicos para mejorar el software. La ingeniería directa puede incluir el desarrollo de nuevas funcionalidades, la mejora de la interfaz de usuario y la integración de nuevas tecnologías.

---

[[Unidad 7 - Sistemas de Tiempo Real y Colaborativos|← Unidad 7: Sistemas de Tiempo Real y Colaborativos]] | [[00 - Índice - Ingeniería de Software 1|↑ Volver al Índice]]
