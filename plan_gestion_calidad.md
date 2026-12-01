# Plan de Gestión de la Calidad de MediConnect Plus: Sistema Inteligente de Gestión Hospitalaria y Telemedicina

*Actividad 4: modelo de calidad, métricas, estándares, supervisión y análisis post mortem*

| Campo | Respuesta |
|---|---|
| Institución | Universidad de Montemorelos |
| Carrera | Ingeniería en Gestión de Tecnologías de la Información |
| Materia | Ingeniería de Requisitos |
| Docente | Daniel Neri Ramírez |
| Alumno | Diego Iván Torres Salinas |
| Fecha | 1 de diciembre de 2026 |

> 📄 **Relación con el repositorio:** este plan retoma la [guía de análisis de requisitos](guia_actividad_requisitos.md) y los [diagramas](../diagramas/) del proyecto.

---

## Contenido

- [Introducción](#introduccion)
- [Descripción General del Proyecto](#descripcion-general-del-proyecto)
- [a) Selección del Modelo de Calidad](#a-seleccion-del-modelo-de-calidad)
- [b) Métricas para el Proceso de Control](#b-metricas-para-el-proceso-de-control)
- [c) Estándares Aplicables al Proyecto](#c-estandares-aplicables-al-proyecto)
- [d) Importancia de la Supervisión y el Control](#d-importancia-de-la-supervision-y-el-control)
- [e) Análisis Post Mortem del Proyecto](#e-analisis-post-mortem-del-proyecto)
- [f) Conclusión Final del Proyecto](#f-conclusion-final-del-proyecto)
- [Referencias](#referencias)

---

## Introducción

La calidad de un producto de software no aparece al final del desarrollo: es el resultado de decisiones sistemáticas que van desde la definición de requisitos hasta la puesta en operación. Pressman y Maxim (2021) sostienen que la gestión de la calidad abarca un proceso de software eficaz, prácticas de ingeniería sólidas, actividades de control y aseguramiento, y la medición continua que permite saber si el producto cumple lo que se prometió. Con esa perspectiva, el presente documento integra las cuatro actividades del curso: retoma el proyecto seleccionado en la actividad 1, la planificación de la actividad 2 y la implementación de la actividad 3, y cierra el ciclo con un plan formal de gestión de la calidad.

El proyecto es MediConnect Plus, un sistema para una red de salud formada por tres hospitales, diez clínicas y un servicio de telemedicina. Antes del proyecto, la red operaba con sistemas aislados y expedientes en papel, lo que provocaba retrasos en las citas, recetas duplicadas y falta de trazabilidad. El sistema unifica el agendamiento de citas, el expediente clínico único, la consulta presencial y por telemedicina, la receta electrónica vinculada a farmacia, el registro de urgencias sin cita y la auditoría de accesos. Quedaron fuera del alcance la facturación, la nómina, el laboratorio y la hospitalización.

Como el sistema procesa datos personales sensibles de salud, la calidad no se limita a que el software “funcione”. También incluye la confidencialidad de la información, la disponibilidad del servicio en todas las sedes, la protección del paciente frente a errores de prescripción, la trazabilidad de cada acceso al expediente y el cumplimiento del marco regulatorio. El documento se organiza en seis apartados: la selección y justificación del modelo de calidad, las métricas de control, tres estándares aplicables, la supervisión y el control, el análisis post mortem y una conclusión sobre las cuatro actividades.

---

## Descripción General del Proyecto

### Interesados y Requisitos

Durante la elicitación se identificaron seis grupos de interesados. La Dra. Elena Ruiz, directora médica, requiere un expediente único en toda la red, diagnósticos codificados con CIE-11, recetas vinculadas a farmacia y alertas de alergias. Carlos Mendoza, coordinador de recepción y citas, necesita buscar médicos por especialidad, sede y horario, confirmar asistencias, liberar cupos de forma automática y registrar urgencias. La Ing. Mónica Valdés, responsable de seguridad e infraestructura, exige autenticación de doble factor, auditoría inmutable, videollamadas cifradas y cumplimiento normativo. Completan la lista los pacientes, los médicos y enfermeros como usuarios clínicos, y la Dirección de Transformación Digital como patrocinador, interesada en una plataforma web y móvil unificada dentro de presupuesto.

De estas necesidades se obtuvo un catálogo de 17 elementos: nueve requisitos funcionales (RF-01 a RF-09), cuatro no funcionales (RNF-01 a RNF-04), dos restricciones (RES-01 y RES-02) y dos reglas de negocio (RN-01 y RN-02), priorizados con la técnica MoSCoW. La Tabla 1 resume la línea base vigente después de la negociación de requisitos. En esa negociación, RF-03 subió a *Must*, se agregó RF-09 como *Should* y se modificó el texto de RNF-01.

**Tabla 1**

*Línea base de requisitos de MediConnect Plus después de la negociación*

| ID | Requisito (resumen) | Prioridad / ISO 25010 |
|---|---|---|
| RF-01 | Buscar médicos por especialidad, sede y horario; agendar, reprogramar o cancelar citas | Must |
| RF-02 | Registrar signos vitales, diagnóstico, evolución, antecedentes y alergias | Must |
| RF-03 | Emitir receta electrónica con folio único y mostrar stock disponible | Must |
| RF-04 | Alertar y bloquear la receta ante alergia registrada | Must |
| RF-05 | Enlace tokenizado para videoconsulta cifrada | Should |
| RF-06 | Registrar ingresos de urgencia sin cita previa | Must |
| RF-07 | Reasignar automáticamente cupos liberados a la lista de espera | Could |
| RF-08 | Recordatorios por WhatsApp además de correo y SMS | Could |
| RF-09 | Reservar en tiempo real el stock de farmacia al emitir receta | Should (v1.1) |
| RNF-01 | TLS 1.3, AES-256 y 2FA por turno con acceso de emergencia auditado | Must / Seguridad |
| RNF-02 | Búsqueda de disponibilidad ≤ 1.2 s (p95) con 500 usuarios concurrentes | Should / Desempeño |
| RNF-03 | Disponibilidad anual de 99.9 % | Must / Fiabilidad |
| RNF-04 | Auditoría de toda lectura o modificación en almacenamiento WORM | Must / Seguridad |
| RES-01 | Cumplimiento de protección de datos; videollamadas no almacenadas en terminales | Must |
| RES-02 | Diagnósticos codificados exclusivamente con CIE-11 | Must |
| RN-01 | Un único expediente por paciente, válido en todas las sedes | Must |
| RN-02 | Confirmación 24 h antes; sin respuesta en 6 h, el cupo pasa a la lista de espera | Should |

*Nota.* Elaboración propia.

### Arquitectura

Se eligió una arquitectura en capas con servicios por dominio detrás de un API Gateway. La capa de presentación está formada por un portal web y una aplicación móvil que se comunican con el servidor solo mediante HTTPS con TLS 1.3. La capa de acceso concentra el API Gateway, que enruta las solicitudes y aplica la autenticación de doble factor. La capa de lógica contiene cinco servicios: Citas, Clínico, Telemedicina, Notificaciones y Auditoría. La capa de datos se compone de una base de datos clínica cifrada con AES-256 y de un registro de auditoría en almacenamiento WORM (*write once, read many*), en el que la información solo puede anexarse y nunca modificarse ni borrarse. El sistema se integra con la farmacia y con los proveedores de SMS, correo electrónico y WhatsApp.

Este estilo aísla en servicios propios los componentes con exigencias distintas, como la telemedicina cifrada, la auditoría y la integración con farmacia. Así se puede escalar la búsqueda de citas para cumplir RNF-02 y replicar servicios para alcanzar el 99.9 % de disponibilidad de RNF-03. La matriz de trazabilidad elaborada en el análisis asignó cada requisito a por lo menos un componente y verificó que ningún componente quedara sin requisito; esa matriz es la base del control de calidad descrito en este plan.

Para el desarrollo se empleó el marco de trabajo Scrum en seis *sprints* de dos semanas, con un equipo de cuatro integrantes que conservó los roles definidos en el análisis: analista líder, modelador, arquitecto y relator. El alcance de la versión 1.0 incluyó los requisitos *Must* y *Should*, excepto RF-09, que la negociación trasladó a la versión 1.1. Esta organización iterativa condiciona el plan de calidad, porque las actividades de control deben ocurrir dentro de cada *sprint* y no solo al final del proyecto (Schwaber y Sutherland, 2020).

---

## a) Selección del Modelo de Calidad

### Modelos de Calidad Considerados

Un modelo de calidad es un marco de referencia que descompone el concepto abstracto de “calidad” en características observables y medibles. Antes de elegir uno para MediConnect Plus se revisaron los modelos más citados en la literatura de ingeniería de software. El modelo de McCall, propuesto en 1977, organiza once factores en tres perspectivas: operación del producto (corrección, fiabilidad, eficiencia, integridad y usabilidad), revisión del producto (facilidad de mantenimiento, flexibilidad y facilidad de prueba) y transición del producto (portabilidad, reutilización e interoperabilidad). Su aporte histórico fue relacionar factores con criterios y métricas, aunque muchas de esas métricas dependen de listas de verificación subjetivas (Pressman y Maxim, 2021).

El modelo de Boehm, de 1978, propone una jerarquía que parte de la utilidad general del producto y se divide en utilidad tal como está, facilidad de mantenimiento y portabilidad. El modelo FURPS, desarrollado en Hewlett-Packard, clasifica los requisitos en funcionalidad, usabilidad, confiabilidad, rendimiento y soporte, y es práctico para catalogar requisitos no funcionales. Sommerville (2011) señala que estos modelos comparten la idea de que la calidad depende del contexto de uso, pero ninguno se diseñó para tratar la seguridad de la información como un atributo central, algo indispensable en un sistema de salud.

Por último, se analizó la familia de normas SQuaRE (*Systems and software Quality Requirements and Evaluation*), en particular la ISO/IEC 25010, cuya segunda edición se publicó en noviembre de 2023. Esta norma es la evolución de la ISO/IEC 9126 y de la edición de 2011, y es actualmente la referencia internacional para especificar y evaluar la calidad de productos de software.

### Modelo Seleccionado: ISO/IEC 25010:2023

Se seleccionó el modelo de calidad del producto de la norma ISO/IEC 25010:2023. La norma define un modelo aplicable a productos de software y de tecnologías de la información y comunicación, compuesto por nueve características que a su vez se dividen en subcaracterísticas relacionadas con propiedades de calidad del producto (ISO/IEC, 2023). Además, establece que el modelo puede utilizarse para especificar requisitos, identificar criterios de control de calidad, definir criterios de aceptación y establecer medidas de calidad del producto (ISO/IEC, 2023).

#### Justificación de la Selección

La primera razón es la continuidad con el trabajo previo. Durante la clasificación de requisitos, el equipo ya había asignado una categoría ISO 25010 a cada requisito no funcional: RNF-01 y RNF-04 a seguridad, RNF-02 a eficiencia de desempeño y RNF-03 a fiabilidad. Adoptar el mismo modelo en el plan de calidad mantiene un vocabulario común entre la especificación, el control y la aceptación, y evita traducir los requisitos a otro marco a mitad del proyecto.

La segunda razón es la vigencia. Es una norma internacional revisada en 2023, mientras que McCall, Boehm y FURPS tienen varias décadas y no reflejan arquitecturas distribuidas, servicios en la nube ni amenazas de ciberseguridad actuales. La tercera es la cobertura de la seguridad: la característica incluye confidencialidad, integridad, no repudio, responsabilidad, autenticidad y resistencia, que corresponden directamente a RNF-01 (cifrado y 2FA) y a RNF-04 (auditoría inmutable).

La cuarta razón es que la edición 2023 incorporó la característica de protección (*safety*), referida a evitar que el sistema ponga en riesgo la vida, la salud o el patrimonio de las personas. En MediConnect Plus esta característica tiene un requisito concreto: RF-04 obliga a bloquear una receta cuando el fármaco contiene un componente al que el paciente es alérgico. Ningún modelo clásico da un lugar explícito a este tipo de riesgo. La quinta razón es la medibilidad, porque la norma se complementa con la ISO/IEC 25023:2016, que propone medidas cuantitativas para cada característica y facilita construir el sistema de métricas del apartado b (ISO/IEC, 2016).

#### Descripción de las Características del Modelo

La **adecuación funcional** mide el grado en que el producto proporciona funciones que satisfacen necesidades declaradas e implícitas, y se divide en completitud, corrección y pertinencia funcional. En MediConnect Plus se verifica que los nueve requisitos funcionales estén implementados según su prioridad, que la búsqueda de horarios no genere citas duplicadas y que la regla RN-01 garantice un solo expediente por paciente en las trece sedes.

La **eficiencia de desempeño** evalúa el comportamiento temporal, la utilización de recursos y la capacidad. Su requisito principal es RNF-02: la búsqueda de disponibilidad debe responder en 1.2 segundos o menos para el 95 % de las consultas con 500 usuarios concurrentes. A ello se suma la alerta de alergias de RF-04, que debe aparecer en menos de un segundo.

La **compatibilidad** se refiere a la coexistencia y la interoperabilidad con otros sistemas. Es crítica porque el Servicio Clínico consulta el stock de la farmacia (RF-03) y, en la versión 1.1, reservará unidades en tiempo real (RF-09); además, el Servicio de Notificaciones depende de tres canales externos. La **capacidad de interacción**, antes llamada usabilidad, agrupa la facilidad de reconocer si el producto es adecuado, la facilidad de aprendizaje, la operabilidad, la protección contra errores del usuario, el compromiso, la inclusividad, la asistencia al usuario y la autodescripción. Su exigencia más concreta está en RF-06: un recepcionista capacitado debe registrar una urgencia en 60 segundos o menos y en un máximo de tres pantallas.

La **fiabilidad** abarca la ausencia de fallos, la disponibilidad, la tolerancia a fallos y la capacidad de recuperación; su meta es el 99.9 % anual de RNF-03, lo que equivale a menos de nueve horas de interrupción al año para una red que atiende urgencias. La **seguridad** comprende confidencialidad, integridad, no repudio, responsabilidad, autenticidad y resistencia. El cifrado TLS 1.3 y AES-256 protege la confidencialidad, el 2FA por turno garantiza la autenticidad y el log WORM de RNF-04 atiende el no repudio y la responsabilidad, incluso en el acceso de emergencia “romper el cristal” acordado en la negociación.

La **mantenibilidad** se descompone en modularidad, reutilización, analizabilidad, modificabilidad y capacidad de prueba. La arquitectura por servicios favorece la modularidad; prueba de ello es que el cambio de último minuto de RF-08 solo afectó al Servicio de Notificaciones. La **flexibilidad**, que en la edición 2023 sustituye a la portabilidad, considera la adaptabilidad, la escalabilidad, la facilidad de instalación y la capacidad de reemplazo; es relevante para crecer de trece sedes a más y para cambiar de proveedor de mensajería. Por último, la **protección** incluye la restricción operativa, la identificación de riesgos, la operación a prueba de fallos, la advertencia de peligros y la integración segura. La Tabla 2 resume la priorización de estas características.

**Tabla 2**

*Priorización de las características de ISO/IEC 25010:2023 en MediConnect Plus*

| Característica | Prioridad | Requisitos asociados |
|---|---|---|
| Seguridad | Crítica | RNF-01, RNF-04, RES-01 |
| Protección (safety) | Crítica | RF-04, RN-01 (evitar expedientes duplicados o cruzados) |
| Fiabilidad | Crítica | RNF-03 (99.9 % anual) |
| Adecuación funcional | Alta | RF-01 a RF-07, RN-02 |
| Compatibilidad | Alta | RF-03, RF-08, RF-09, RES-02 (CIE-11) |
| Capacidad de interacción | Alta | RF-06 (≤ 60 s, ≤ 3 pantallas), RF-01 |
| Eficiencia de desempeño | Alta | RNF-02 (≤ 1.2 s p95), RF-04 (alerta < 1 s) |
| Mantenibilidad | Media | Servicios desacoplados; pruebas automatizadas |
| Flexibilidad | Media | Escalar por servicio; sustituir proveedores |

*Nota.* Elaboración propia.

```plantuml
@startmindmap
<style>
mindmapDiagram {
  .critica { BackgroundColor #F4B6B6 }
  .alta { BackgroundColor #F9DFA0 }
  .media { BackgroundColor #CDE6C7 }
}
</style>
* ISO/IEC 25010:2023\nMediConnect Plus
** Seguridad <<critica>>
*** Confidencialidad: TLS 1.3, AES-256 (RNF-01)
*** Autenticidad: 2FA por turno (RNF-01)
*** No repudio / responsabilidad: log WORM (RNF-04)
** Protección (safety) <<critica>>
*** Bloqueo por alergias (RF-04)
*** Expediente único (RN-01)
** Fiabilidad <<critica>>
*** Disponibilidad 99.9 % (RNF-03)
** Adecuación funcional <<alta>>
*** RF-01 a RF-07, RN-02
** Compatibilidad <<alta>>
*** Farmacia (RF-03, RF-09)
*** Mensajería (RF-08)
*** CIE-11 (RES-02)
left side
** Capacidad de interacción <<alta>>
*** Urgencia ≤ 60 s, ≤ 3 pantallas (RF-06)
** Eficiencia de desempeño <<alta>>
*** Búsqueda ≤ 1.2 s p95 (RNF-02)
*** Alerta < 1 s (RF-04)
** Mantenibilidad <<media>>
*** Servicios desacoplados
** Flexibilidad <<media>>
*** Escalar por servicio
@endmindmap
```

*Figura 1. Modelo ISO/IEC 25010:2023 aplicado a MediConnect Plus (rojo: crítica; amarillo: alta; verde: media). Elaboración propia.*

#### Complemento del Modelo: Calidad en Uso y Enfoque de Procesos

En su edición de 2011, la ISO/IEC 25010 incluía también un modelo de calidad en uso; en la revisión de 2023 ese modelo pasó a una norma independiente, la ISO/IEC 25019. Para MediConnect Plus se toma de ella la idea de evaluar el producto desde la experiencia real de los usuarios: la eficacia, la eficiencia y la satisfacción de médicos, recepcionistas y pacientes. Por ello, el plan incluye métricas de calidad en uso, como la tasa de éxito en la tarea de agendar una cita y la escala de usabilidad SUS.

Un modelo de producto indica *qué* medir, pero no *cómo* organizar el trabajo para mejorar. Por eso se complementa con el ciclo Planificar-Hacer-Verificar-Actuar (PDCA) difundido por Deming (1986), que también sustenta la norma ISO 9001:2015 (ISO, 2015). En cada *sprint* se planifican los criterios de calidad de las historias, se desarrollan, se verifican con las métricas definidas y se actúa en la retrospectiva para corregir el proceso.

```plantuml
@startuml
left to right direction
rectangle "**Planificar**\nCriterios de aceptación\ny umbrales por historia" as P
rectangle "**Hacer**\nDesarrollo con puertas\nde calidad en CI" as H
rectangle "**Verificar**\nRevisión del sprint\ny métricas" as V
rectangle "**Actuar**\nRetrospectiva y\nacciones de mejora" as A
P --> H
H --> V
V --> A
A --> P
@enduml
```

*Figura 2. Ciclo PDCA aplicado a cada sprint de MediConnect Plus. Elaboración propia.*

---

## b) Métricas para el Proceso de Control

### Enfoque para Seleccionar las Métricas

Medir sin un propósito genera datos que nadie utiliza. Para evitarlo, las métricas de MediConnect Plus se derivaron con el enfoque Objetivo-Pregunta-Métrica (GQM, por sus siglas en inglés), propuesto por Basili et al. (1994). El método parte de un objetivo de calidad, formula preguntas que permiten saber si se está alcanzando y solo entonces define las métricas que responden esas preguntas. Por ejemplo, ante el objetivo “garantizar que todo acceso al expediente quede registrado”, la pregunta es “¿cada operación sobre el expediente produce su registro de auditoría?” y la métrica es la proporción de operaciones con registro completo en el log WORM.

```plantuml
@startuml
skinparam rectangle {
  RoundCorner 10
}
rectangle "**Objetivo**\nGarantizar que todo acceso\nal expediente quede registrado" as G
rectangle "**Pregunta 1**\n¿Cada operación produce\nsu registro de auditoría?" as Q1
rectangle "**Pregunta 2**\n¿Los registros pueden\nalterarse o borrarse?" as Q2
rectangle "**Pregunta 3**\n¿Se revisan a tiempo los\naccesos de emergencia?" as Q3
rectangle "**Métrica**\nRegistros completos /\noperaciones (meta 100 %)" as M1
rectangle "**Métrica**\nIntentos de edición\nrechazados (meta 100 %)" as M2
rectangle "**Métrica**\nAccesos revisados en < 24 h\n(meta 100 %)" as M3
G --> Q1
G --> Q2
G --> Q3
Q1 --> M1
Q2 --> M2
Q3 --> M3
@enduml
```

*Figura 3. Ejemplo de aplicación del enfoque GQM al requisito RNF-04. Elaboración propia.*

El proyecto tiene una ventaja: el análisis formal de requisitos ya produjo criterios de aceptación medibles para RF-04, RNF-04 y RF-06, redactados con el formato Dado-Cuando-Entonces. Estos criterios se convierten directamente en métricas de control, lo que muestra la continuidad entre la ingeniería de requisitos y la gestión de la calidad. Siguiendo la clasificación de Pressman y Maxim (2021) y de Kan (2002), las métricas se agrupan en cuatro categorías: del producto, del proceso, del proyecto y de operación y calidad en uso. Fenton y Bieman (2014) recalcan que toda métrica debe tener una definición operativa precisa, una escala conocida y un responsable de recolectarla.

### Métricas Derivadas de los Requisitos

La Tabla 3 presenta las métricas que verifican directamente los requisitos de mayor riesgo. Son las métricas de aceptación del producto: si alguna no se cumple, la historia de usuario correspondiente no se considera terminada.

**Tabla 3**

*Métricas de aceptación derivadas de los requisitos*

| Requisito | Métrica | Criterio de aceptación |
|---|---|---|
| RF-04 | Tasa de bloqueo correcto y tiempo de alerta | 25/25 recetas con alergia bloqueadas, 0/25 falsos bloqueos, alerta < 1 s |
| RNF-04 | Completitud e inmutabilidad del log | 1 000 operaciones = 1 000 registros con 5 campos; edición o borrado rechazado |
| RF-06 | Tiempo y pantallas para registrar urgencia | ≤ 60 s y ≤ 3 pantallas en 9 de 10 pruebas; 0 expedientes duplicados |
| RNF-02 | Tiempo de respuesta p95 de búsqueda | ≤ 1.2 s con 500 usuarios concurrentes |
| RNF-03 | Disponibilidad anual | ≥ 99.9 % |
| RNF-01 | Accesos de emergencia revisados a tiempo | 100 % revisados por Seguridad en < 24 h |
| RN-02 | Liberación oportuna de cupos | 100 % de cupos sin confirmar liberados a las 6 h del aviso |

*Nota.* Elaboración propia.

### Métricas del Producto

La **densidad de defectos** relaciona el número de defectos confirmados con el tamaño del código, expresado en miles de líneas (KLOC), y permite comparar la calidad entre servicios de distinto tamaño. Se fija un umbral máximo de 1.0 defecto por KLOC al cierre de cada *sprint* y de 0.5 en los servicios Clínico y de Auditoría, por su criticidad. La **complejidad ciclomática**, definida por McCabe (1976), cuenta los caminos linealmente independientes de una función; se establece un máximo de 10, y las funciones que lo superan se refactorizan antes de integrarse.

La **cobertura de pruebas** mide el porcentaje de líneas o ramas ejecutadas por las pruebas automatizadas. Se exige al menos 80 % en el código nuevo y 90 % en las reglas de negocio críticas: la validación de alergias, la liberación de cupos de RN-02 y la vinculación de expedientes de RN-01. El **índice de deuda técnica** y la **duplicación de código** se obtienen con análisis estático en el flujo de integración continua. Finalmente, el **número de vulnerabilidades por severidad**, obtenido con análisis estático de seguridad y pruebas dinámicas con referencia al OWASP Top 10 (OWASP Foundation, 2021), tiene un umbral estricto: cero vulnerabilidades críticas o altas abiertas al liberar una versión.

### Métricas del Proceso

La **eficiencia de remoción de defectos** (DRE) se calcula como E / (E + D), donde E son los defectos encontrados antes de la liberación y D los que encuentran los usuarios después. Pressman y Maxim (2021) la consideran uno de los indicadores más útiles de la eficacia del aseguramiento de la calidad, porque refleja la capacidad del proceso para filtrar errores antes de que lleguen al usuario. La meta es una DRE igual o superior a 90 %.

La **velocidad del equipo** (puntos de historia completados por *sprint*) y la **confiabilidad del compromiso** (puntos terminados entre puntos comprometidos) permiten evaluar la planificación; una confiabilidad menor a 80 % en dos *sprints* consecutivos indica sobrecompromiso o estimaciones deficientes. También se mide la **cobertura de revisión de código**. Para la entrega continua se adoptan dos de las métricas de Forsgren et al. (2018): el **tiempo de entrega de cambios**, desde que se confirma el código hasta que llega a producción, y la **tasa de fallos por cambio**, es decir, el porcentaje de despliegues que provocan un incidente o deben revertirse.

### Métricas del Proyecto

Para el seguimiento de plazo y costo se aplica la gestión del valor ganado descrita por el Project Management Institute (PMI, 2021). El **índice de desempeño del cronograma** (SPI = EV / PV) compara el valor del trabajo realizado con el planificado, y el **índice de desempeño del costo** (CPI = EV / AC) compara el valor ganado con el costo real. Valores menores a 0.9 activan un análisis de causas y un plan de recuperación; esta métrica atiende la expectativa del patrocinador de entregar dentro de presupuesto.

Por la naturaleza de la asignatura se incluyen tres métricas de requisitos. La **volatilidad de requisitos** mide el porcentaje de requisitos agregados, modificados o eliminados respecto de la línea base; en el análisis se modificaron dos requisitos (RNF-01 y RF-03) y se agregaron dos (RF-08 y RF-09), es decir, cuatro cambios sobre una línea base de 16 elementos, lo que da una volatilidad de 25 %, superior al umbral de 15 % por *sprint*. La **cobertura de trazabilidad** mide el porcentaje de requisitos con al menos un caso de prueba asociado, con meta de 100 % para los requisitos *Must*. La **tasa de conformidad con la lista de verificación** mide el porcentaje de requisitos que cumplen los cinco criterios de calidad aplicados en el análisis formal: completo, consistente, verificable, no ambiguo y trazable.

### Métricas de Operación y Calidad en Uso

Una vez desplegado el sistema se monitorean la **disponibilidad** (meta de 99.9 %), el **tiempo medio entre fallos** (MTBF), el **tiempo medio de recuperación** (MTTR, menor a 30 minutos) y el **tiempo de respuesta en el percentil 95**. Desde la perspectiva del usuario se miden la **tasa de éxito en tareas** en pruebas de usabilidad, la puntuación en la escala **SUS** (meta mínima de 70) y dos indicadores ligados al problema original: la tasa de inasistencia a citas, que debe disminuir gracias a la confirmación de RN-02, y el número de recetas duplicadas, que debe tender a cero con la receta electrónica de RF-03.

**Tabla 4**

*Catálogo general de métricas de MediConnect Plus*

| Métrica | Fórmula / definición | Umbral | Frecuencia | Categoría |
|---|---|---|---|---|
| Densidad de defectos | Defectos / KLOC | ≤ 1.0 (≤ 0.5 críticos) | Por sprint | Producto |
| Complejidad ciclomática | Caminos independientes por función | ≤ 10 | Por commit | Producto |
| Cobertura de pruebas | Líneas probadas / líneas totales | ≥ 80 % (90 % críticas) | Por commit | Producto |
| Vulnerabilidades | Hallazgos críticos y altos abiertos | 0 | Por versión | Producto |
| DRE | E / (E + D) | ≥ 90 % | Por versión | Proceso |
| Confiabilidad del compromiso | Puntos terminados / comprometidos | ≥ 80 % | Por sprint | Proceso |
| Tasa de fallos por cambio | Despliegues fallidos / totales | ≤ 15 % | Mensual | Proceso |
| SPI / CPI | EV / PV ; EV / AC | ≥ 0.9 | Por sprint | Proyecto |
| Volatilidad de requisitos | Requisitos cambiados / línea base | ≤ 15 % | Por sprint | Proyecto |
| Trazabilidad | Requisitos con prueba / total | 100 % Must | Por sprint | Proyecto |
| Disponibilidad | Tiempo en servicio / total | ≥ 99.9 % | Mensual | Operación |
| MTTR | Tiempo de recuperación / incidentes | < 30 min | Mensual | Operación |
| SUS | Cuestionario de 10 reactivos | ≥ 70 | Por versión | Calidad en uso |

*Nota.* Elaboración propia.

### Uso de las Métricas en el Control

Las métricas se revisan en tableros visibles para todo el equipo, no de forma aislada. Las métricas de producto se calculan automáticamente en cada integración y funcionan como **puertas de calidad**: si la cobertura baja del umbral o aparece una vulnerabilidad crítica, la integración se rechaza. Las métricas de aceptación de la Tabla 3 se ejecutan como pruebas automatizadas en cada *sprint* en que se modifica el servicio correspondiente. Las de proceso y proyecto se presentan en la revisión y la retrospectiva, y las de operación se vigilan en tiempo real con alertas. Para distinguir la variación normal de los cambios significativos, las series de tiempo se analizan con gráficas de control que muestran la media y los límites superior e inferior, siguiendo la recomendación de Kan (2002) de aplicar el control estadístico de procesos a la calidad del software.

---

## c) Estándares Aplicables al Proyecto

Además del modelo ISO/IEC 25010, se investigaron tres estándares que regulan aspectos complementarios de MediConnect Plus: la gestión de la seguridad de la información, el marco mexicano para sistemas de registro electrónico en salud y el proceso de aseguramiento de la calidad del software.

### Estándar 1: ISO/IEC 27001:2022 — Sistemas de Gestión de Seguridad de la Información

La norma ISO/IEC 27001 establece los requisitos para crear, implementar, mantener y mejorar continuamente un sistema de gestión de seguridad de la información (SGSI). Su versión vigente se publicó en octubre de 2022 y adopta la estructura armonizada de las normas de sistemas de gestión de ISO, lo que facilita integrarla con la ISO 9001 (ISO/IEC, 2022). Los capítulos 4 a 10 exigen comprender el contexto de la organización, obtener el compromiso de la dirección, planificar el tratamiento de riesgos, proveer recursos, operar los controles, evaluar el desempeño y mejorar.

El Anexo A de la edición 2022 contiene 93 controles organizados en cuatro temas: organizacionales, de personas, físicos y tecnológicos, frente a los 114 controles en 14 dominios de la versión de 2013. Entre los controles añadidos en 2022 están la inteligencia de amenazas, la seguridad en servicios en la nube, la codificación segura, la prevención de fuga de datos y el enmascaramiento de datos. La organización selecciona los controles aplicables mediante un análisis de riesgos y los documenta en una Declaración de Aplicabilidad.

Su aplicación a MediConnect Plus es directa. El cifrado TLS 1.3 y AES-256 de RNF-01 corresponde a los controles de uso de criptografía; la autenticación 2FA por turno, al control de autenticación segura; el log WORM de RNF-04, a los controles de registro y protección de registros; y la prohibición de almacenar videollamadas en las terminales de los médicos (RES-01), a los controles de prevención de fuga de datos y de dispositivos de usuario. El acceso de emergencia acordado en la negociación también encaja en este marco: la norma no prohíbe excepciones, pero exige que estén justificadas, registradas y revisadas, tal como establece el nuevo texto de RNF-01.

### Estándar 2: NOM-024-SSA3-2012 — Sistemas de Información de Registro Electrónico para la Salud

La Norma Oficial Mexicana NOM-024-SSA3-2012, *Sistemas de información de registro electrónico para la salud. Intercambio de información en salud*, fue publicada por la Secretaría de Salud en el Diario Oficial de la Federación el 30 de noviembre de 2012 y entró en vigor el 29 de enero de 2013 (Secretaría de Salud, 2012b). Sustituyó a la NOM-024-SSA3-2010, que establecía los objetivos funcionales que debían cumplir los sistemas de expediente clínico electrónico para garantizar la interoperabilidad, el procesamiento, la interpretación, la confidencialidad, la seguridad y el uso de estándares y catálogos de información en salud.

La norma regula los Sistemas de Información de Registro Electrónico para la Salud (SIRES), categoría que comprende el expediente clínico electrónico y otros sistemas que registran información de pacientes. Sus ejes principales son el uso de los catálogos fundamentales de la Secretaría de Salud, las guías de intercambio de información, los mecanismos de seguridad y confidencialidad, y un procedimiento de evaluación de la conformidad que permite certificar los sistemas. Se complementa con la NOM-004-SSA3-2012, *Del expediente clínico*, que define el contenido mínimo y la conservación del expediente (Secretaría de Salud, 2012a).

Para MediConnect Plus esta norma es de cumplimiento obligatorio, porque la red forma parte del sistema de salud mexicano y su expediente único (RN-01) es un SIRES. En términos de calidad, la norma se traduce en requisitos verificables: cada registro debe identificar al profesional que lo realizó, lo que refuerza RNF-04; el expediente debe contener los apartados mínimos de la NOM-004, lo que complementa RF-02; y el intercambio con la farmacia debe apegarse a formatos estandarizados. Un punto que exige atención es RES-02. La CIE-11 es la clasificación más reciente de la OMS, y la Secretaría de Salud, a través de la DGIS y del CEMECE, impulsa su adopción (Organización Panamericana de la Salud [OPS], 2026). Sin embargo, la transición sigue en curso, por lo que el Servicio Clínico debe verificar la correspondencia entre los códigos CIE-11 y los catálogos fundamentales vigentes antes de cualquier intercambio o reporte oficial.

### Estándar 3: IEEE 730-2014 — Procesos de Aseguramiento de la Calidad del Software

El estándar IEEE 730-2014 establece los requisitos para iniciar, planificar, controlar y ejecutar los procesos de aseguramiento de la calidad del software (SQA) en un proyecto de desarrollo o mantenimiento (IEEE, 2014). A diferencia de versiones anteriores, centradas en el contenido de un plan escrito, la edición 2014 se alinea con los procesos del ciclo de vida de la norma ISO/IEC/IEEE 12207 y se enfoca en actividades: implementación del proceso de SQA, aseguramiento del producto y aseguramiento del proceso.

En el aseguramiento del producto, el estándar pide evaluar los planes del proyecto, verificar que el producto cumpla los requisitos y medir sus atributos de calidad. En el aseguramiento del proceso, pide evaluar que los procesos del ciclo de vida, el entorno de trabajo y los proveedores cumplan con lo establecido. Además, exige documentar un Plan de Aseguramiento de la Calidad del Software (SQAP) y mantener registros de las no conformidades y de su resolución.

El presente documento funciona como el SQAP de MediConnect Plus. El modelo de calidad (apartado a) define los atributos del producto, las métricas (apartado b) proporcionan la medición exigida, y la supervisión y el control (apartado d) materializan el aseguramiento del proceso. La matriz de trazabilidad elaborada en el análisis responde a la exigencia de verificar que cada requisito tenga un componente responsable y, con este plan, un criterio de aceptación. El estándar también es compatible con Scrum, porque permite adaptar las actividades de SQA al ciclo de vida elegido siempre que se mantengan la evidencia y la trazabilidad.

**Tabla 5**

*Relación entre los estándares seleccionados y MediConnect Plus*

| Estándar | Ámbito | Requisitos y evidencia |
|---|---|---|
| ISO/IEC 27001:2022 | Gestión de seguridad de la información | RNF-01, RNF-04, RES-01; análisis de riesgos y Declaración de Aplicabilidad |
| NOM-024-SSA3-2012 | Registro electrónico e intercambio en salud | RN-01, RF-02, RES-02; catálogos oficiales e intercambio estandarizado |
| IEEE 730-2014 | Aseguramiento de la calidad del software | Este plan (SQAP), matriz de trazabilidad, registro de no conformidades |

*Nota.* Elaboración propia.

De manera complementaria se consideraron la ISO 9001:2015, como marco general de gestión de la calidad basado en procesos (ISO, 2015), y la guía OWASP Top 10, como referencia de los riesgos de seguridad más comunes en aplicaciones web (OWASP Foundation, 2021). Respecto de RES-01, el interesado de seguridad mencionó HIPAA, que es una regulación de Estados Unidos; para la operación en México, el marco obligatorio es la nueva Ley Federal de Protección de Datos Personales en Posesión de los Particulares, publicada en el DOF el 20 de marzo de 2025 y vigente desde el día siguiente (Cámara de Diputados del H. Congreso de la Unión, 2025). Este hallazgo se registró como una mejora de precisión para RES-01.

---

## d) Importancia de la Supervisión y el Control

### Por Qué Supervisar y Controlar MediConnect Plus

El PMI (2021) describe la supervisión como el seguimiento continuo del desempeño del proyecto y el control como la comparación de ese desempeño con lo planificado para emprender acciones correctivas o preventivas. En un proyecto de software la distinción importa: supervisar sin controlar produce informes que nadie atiende, y controlar sin supervisar obliga a decidir con intuiciones en lugar de datos.

En MediConnect Plus la supervisión pesa más que en un sistema convencional por tres motivos. Primero, los errores tienen consecuencias sobre personas: una receta emitida sin validar alergias o un expediente duplicado en urgencias puede afectar la salud de un paciente, y un acceso indebido vulnera su privacidad. Segundo, el sistema opera en trece sedes y depende de servicios externos (farmacia y mensajería) que el equipo no controla, por lo que solo la vigilancia continua permite detectar a tiempo una integración que falla. Tercero, el marco regulatorio exige evidencia: la NOM-024 y la ISO/IEC 27001 piden demostrar que los controles operan, no solo afirmar que existen.

### Mecanismos de Supervisión

La supervisión se realiza en tres horizontes de tiempo. En el diario, la reunión de quince minutos revela impedimentos y el tablero de integración continua muestra el estado de las puertas de calidad: pruebas, cobertura, complejidad y vulnerabilidades. En el del *sprint*, la revisión con los representantes de los interesados valida que los incrementos cumplan los criterios de aceptación, y la retrospectiva analiza las métricas de proceso. En el del proyecto, se elabora un informe de valor ganado y se realiza una auditoría interna de calidad a la mitad y al final del desarrollo, conforme al aseguramiento del proceso de IEEE 730-2014.

En la operación, el monitoreo automatizado de disponibilidad, tiempo de respuesta y errores genera alertas cuando se rebasa un umbral. El Servicio de Auditoría aporta un mecanismo propio del proyecto: cada acceso de emergencia sin segundo factor genera una tarea de revisión para Seguridad, con un plazo de 24 horas, y la revisión periódica del log WORM permite detectar patrones anómalos, como un usuario que consulta un número inusual de expedientes fuera de su turno.

### Influencia en la Toma de Decisiones para la Mejora

La principal aportación del control es convertir la información en decisiones explícitas. Para cada métrica se definió una regla sencilla: si el valor está dentro del umbral, se mantiene el plan; si se acerca al límite, se analiza la tendencia en la siguiente retrospectiva; y si lo rebasa, se registra una no conformidad con un responsable y una fecha de cierre. La regla evita dos errores frecuentes: reaccionar en exceso a una variación aislada e ignorar un deterioro gradual.

```plantuml
@startuml
start
:Recolectar métrica\n(CI, tablero de sprint o monitoreo);
:Comparar con el umbral definido;
if (¿Dentro del umbral?) then (sí)
  :Mantener el plan;
elseif (¿Cerca del límite?) then (sí)
  :Analizar la tendencia en la\nsiguiente retrospectiva;
else (rebasa)
  :Registrar no conformidad;
  :Asignar responsable y fecha de cierre;
  :Analizar causa raíz (5 porqués);
  :Aplicar acción correctiva o preventiva;
  :Actualizar requisitos o matriz\nde trazabilidad si aplica;
endif
:Documentar la decisión (IEEE 730);
stop
@enduml
```

*Figura 4. Regla de decisión del proceso de control de calidad. Elaboración propia.*

El valor del control se vio desde la etapa de requisitos. La revisión cruzada del catálogo detectó que RF-04 (*Must*) dependía de RF-03, que estaba clasificado como *Should*: si la receta electrónica se posponía, la alerta de alergias no tendría dónde ejecutarse. Sin esa verificación de consistencia, la incongruencia se habría descubierto en la implementación. La decisión fue dividir RF-03 y crear RF-09, lo que dejó la integración más riesgosa para la versión 1.1 sin sacrificar la seguridad del paciente. De igual manera, la revisión de RNF-01 frente a RF-06 reveló que exigir 2FA en cada acceso frenaba la atención de urgencias; la solución de 2FA por turno con acceso de emergencia auditado equilibró ambos objetivos.

La matriz de trazabilidad también sirvió como herramienta de control de cambios. Cuando el coordinador de recepción pidió de último minuto los recordatorios por WhatsApp, el equipo consultó la matriz y comprobó que el cambio solo afectaba al Servicio de Notificaciones y a un proveedor externo. Con esa evidencia se aceptó como RF-08 con prioridad *Could*, sin riesgo para el resto del sistema. Durante el desarrollo, el mismo criterio guió la decisión de mantener RF-08 fuera de la versión 1.0 cuando el SPI se acercó al umbral, porque el correo y el SMS ya cubrían la confirmación de RN-02.

En cada caso, la decisión se tomó con base en evidencia y se comunicó con un argumento verificable. Este es el sentido de la mejora continua de Deming (1986): el control no busca culpables, sino identificar las causas del sistema que producen los resultados y modificarlas. Sin supervisión, estas desviaciones se habrían descubierto al final del proyecto, cuando corregirlas cuesta mucho más.

---

## e) Análisis Post Mortem del Proyecto

### Metodología del Análisis

El análisis post mortem, también llamado retrospectiva de proyecto, es una revisión estructurada que se realiza al cierre para aprender de la experiencia. Kerth (2001) recomienda iniciar con una premisa de seguridad: asumir que cada integrante hizo el mejor trabajo posible con la información, las habilidades y los recursos que tenía en ese momento, lo que permite hablar de los problemas sin buscar culpables. Para estructurar la sesión se siguieron las cinco etapas propuestas por Derby y Larsen (2006): preparar el ambiente, recopilar datos, generar entendimiento, decidir qué hacer y cerrar la retrospectiva.

Los datos provinieron de tres fuentes: el documento de análisis de requisitos con sus negociaciones, las métricas registradas en los seis *sprints* y una encuesta anónima al equipo y a representantes de los interesados. Para generar entendimiento se aplicó la técnica de los cinco porqués a los problemas principales.

### Resultados Cuantitativos

La Tabla 6 compara las metas con los resultados al cierre del proyecto. En general, MediConnect Plus cumplió los criterios de seguridad, protección del paciente y calidad del producto, pero presentó desviaciones en la volatilidad de requisitos y en el alcance de la versión 1.0.

**Tabla 6**

*Comparación entre metas y resultados al cierre del proyecto*

| Indicador | Meta | Resultado | Estado |
|---|---|---|---|
| Requisitos Must implementados | 100 % | 100 % | Cumplido |
| Requisitos Should y Could implementados | Según alcance | RF-05 y RF-07 sí; RF-08 no | Parcial |
| RF-04: bloqueo correcto de recetas | 25/25 y 0/25 | 25/25 y 0/25 | Cumplido |
| RNF-04: registros de auditoría | 1 000/1 000 | 1 000/1 000 | Cumplido |
| RF-06: registro de urgencia | ≤ 60 s en 9/10 | 9/10 (media 48 s) | Cumplido |
| RNF-02: búsqueda p95 | ≤ 1.2 s | 1.05 s | Cumplido |
| SPI acumulado | ≥ 0.90 | 0.91 | Cumplido |
| DRE | ≥ 90 % | 93 % | Cumplido |
| Vulnerabilidades críticas abiertas | 0 | 0 | Cumplido |
| Volatilidad de requisitos | ≤ 15 % | 25 % (análisis) | No cumplido |
| Puntuación SUS | ≥ 70 | 76 | Cumplido |

*Nota.* Elaboración propia.

### Lo Que Funcionó Bien

El primer acierto fue formalizar los requisitos críticos antes de construirlos. Reescribir RF-04, RNF-04 y RF-06 con el formato Dado-Cuando-Entonces eliminó ambigüedades, como la diferencia entre “alertar” y “bloquear” una receta, y produjo criterios de aceptación que se usaron sin cambios como pruebas automatizadas. Esto explica que los tres requisitos se cumplieran a la primera validación. El segundo acierto fue diseñar la seguridad desde la arquitectura: al definir desde el inicio el API Gateway con 2FA, el cifrado y el log WORM, los requisitos de seguridad no se agregaron como parches al final, y no quedaron vulnerabilidades críticas abiertas.

El tercer acierto fue la negociación documentada. Los dos conflictos se resolvieron con opciones explícitas y una justificación verificable, no imponiendo la opinión de un interesado; la solución de 2FA por turno fue aceptada tanto por Seguridad como por la Dirección Médica. El cuarto acierto fue la matriz de trazabilidad: además de confirmar que ningún requisito quedara huérfano, permitió evaluar en minutos el impacto del cambio de WhatsApp. Por último, la separación en servicios aisló los problemas de integración externa en el Servicio de Notificaciones.

### Lo Que No Funcionó Como se Esperaba

El problema más importante fue la volatilidad de requisitos. Sobre el catálogo inicial de 16 elementos se modificaron dos requisitos (RNF-01 y RF-03) y se agregaron dos: RF-09, producto de la negociación, y RF-08, por un cambio de último minuto. Aunque cada cambio estuvo justificado, la volatilidad de 25 % muestra que la primera versión del catálogo no capturó bien las tensiones entre interesados. El segundo problema se detectó en el modelado: la plantilla original del modelo de dominio no tenía clases para la auditoría ni para la lista de espera, aunque RNF-04, RF-07 y RN-02 las requerían, y alergias y diagnósticos estaban como listas de texto que no se podían validar contra catálogos. Se corrigió a tiempo, pero reveló que el modelo no se había contrastado con los requisitos desde el inicio.

El tercer problema fue normativo. RES-01 mencionaba HIPAA, una ley estadounidense, en lugar de nombrar con precisión la legislación mexicana aplicable, y RES-02 exigía CIE-11 sin considerar que la transición nacional sigue en curso y que el intercambio de información en salud debe apegarse a los catálogos fundamentales vigentes. Ambos casos se identificaron al investigar los estándares de este plan. Finalmente, la dependencia de proveedores externos retrasó las pruebas de integración y RF-08 quedó fuera de la versión 1.0, decisión coherente con su prioridad *Could*.

### Análisis de Causa Raíz

Aplicando los cinco porqués a la volatilidad de requisitos se obtuvo la siguiente cadena. Los requisitos cambiaron porque, al confrontarlos, aparecieron conflictos entre seguridad y atención clínica y entre presupuesto y protección del paciente. Esos conflictos no se detectaron antes porque cada interesado se entrevistó por separado y sus necesidades se registraron en paralelo. No hubo una sesión conjunta porque la elicitación se planificó como una serie de entrevistas individuales. La causa raíz fue una técnica de elicitación que no favorecía la detección temprana de conflictos; la negociación los resolvió bien, pero tarde.

Para la omisión de clases en el modelo de dominio, la causa raíz fue partir de una plantilla genérica en lugar de derivar las entidades del catálogo de requisitos. En el problema normativo, la causa fue que la investigación de estándares se hizo hasta la etapa de calidad, cuando debió formar parte de la elicitación de restricciones.

### Lecciones Aprendidas y Acciones de Mejora

De este análisis se derivan acciones concretas para la versión 1.1 y para proyectos futuros, resumidas en la Tabla 7. Cada acción tiene un indicador para verificar su efecto, de modo que el post mortem no termine en una lista de buenas intenciones.

**Tabla 7**

*Plan de acciones derivadas del análisis post mortem*

| Problema | Acción de mejora | Indicador de verificación |
|---|---|---|
| Volatilidad de requisitos | Talleres conjuntos con interesados y revisión cruzada de dependencias antes de fijar prioridades | Volatilidad ≤ 15 % |
| Clases omitidas en el modelo | Derivar el modelo de dominio del catálogo y verificar entidad por requisito | 0 requisitos sin entidad asociada |
| Imprecisión normativa | Revisión legal y normativa en la elicitación de restricciones; precisar RES-01 y RES-02 | Restricciones validadas por Seguridad y Dirección Médica |
| Dependencia de proveedores | Simuladores de servicios externos y trámites tempranos con proveedores | Pruebas de integración sin bloqueos |

*Nota.* Elaboración propia.

En síntesis, el proyecto cumplió sus objetivos de calidad del producto, en especial en seguridad, protección del paciente y desempeño, y la mayoría de sus desviaciones se originó en la etapa de requisitos. Esta conclusión coincide con la observación de Sommerville (2011) de que los errores de requisitos son de los más costosos de corregir, porque se propagan a todas las etapas posteriores.

---

## f) Conclusión Final del Proyecto

A lo largo de las cuatro actividades se desarrolló de forma integral MediConnect Plus. En la primera se seleccionó el proyecto y se definieron el problema, el alcance y los interesados; en la segunda se elaboró la planificación; en la tercera se describió la implementación sobre una arquitectura en capas con servicios por dominio, cifrado de datos, autenticación de doble factor y un registro de auditoría inalterable; y en esta cuarta se formalizó el plan de gestión de la calidad que da sentido a todo lo anterior. En el camino se clasificaron 17 requisitos, se construyeron los diagramas de casos de uso, de dominio y de componentes, se elaboró una matriz de trazabilidad, se negociaron dos conflictos y se formalizaron tres requisitos con criterios de aceptación medibles.

Entre las características más relevantes del proyecto destacan su orientación a la seguridad y a la protección del paciente, su operación en trece sedes con un expediente único, su integración con servicios externos y la necesidad de cumplir un marco regulatorio específico del sector salud. Por esas características, la calidad no podía tratarse como una fase final de pruebas, sino como un conjunto de decisiones presentes en cada etapa: desde la redacción de un requisito no funcional hasta la configuración de una alerta en producción.

Lo que más se me complicó fue resolver los conflictos entre requisitos legítimos. Exigir 2FA en cada acceso es correcto desde la seguridad, y no retrasar una urgencia es correcto desde la medicina; encontrar una solución que respetara ambos objetivos requirió analizar opciones y justificarlas con criterios verificables. También fue difícil traducir conceptos abstractos de calidad en métricas con umbral, fórmula y frecuencia, y descubrir que algunas restricciones, como la mención de HIPAA o la codificación exclusiva con CIE-11, debían ajustarse al contexto normativo mexicano.

Lo que me resultó más fácil fue la clasificación de requisitos y el diseño de la arquitectura. Una vez claros los tipos de requisito y las categorías de ISO 25010, clasificar el catálogo fue un proceso ordenado, y la separación en servicios permitió razonar sobre cada componente de forma independiente. La matriz de trazabilidad, que al principio parecía un trámite, se volvió la herramienta más útil del proyecto, porque conectó requisitos, componentes, pruebas y decisiones de cambio.

El aprendizaje más importante fue comprobar que la calidad empieza en los requisitos. Los requisitos formalizados se cumplieron a la primera validación, mientras que los problemas del proyecto (volatilidad, clases omitidas e imprecisión normativa) nacieron en la elicitación y el análisis. Esto refuerza el propósito de la asignatura de Ingeniería de Requisitos: un requisito ambiguo o incompleto genera retrabajo, retraso y riesgo, por bueno que sea el código. Otro aprendizaje fue que medir solo tiene valor si conduce a decisiones; las métricas sirvieron cuando tuvieron un umbral, un responsable y una acción asociada.

Finalmente, el proyecto me permitió conocer estándares como ISO/IEC 25010, ISO/IEC 27001, NOM-024-SSA3-2012 e IEEE 730, y comprender cómo se complementan: el primero define qué es la calidad del producto, el segundo cómo proteger la información, el tercero qué exige la regulación mexicana de salud y el cuarto cómo asegurar que el proceso produzca un producto de calidad. Estos conocimientos se aplican directamente en la gestión de tecnologías de la información, donde demostrar la calidad con evidencia es tan importante como construir el software.

---

## Referencias

Basili, V. R., Caldiera, G., y Rombach, H. D. (1994). The goal question metric approach. En J. J. Marciniak (Ed.), *Encyclopedia of software engineering* (pp. 528–532). Wiley.

Cámara de Diputados del H. Congreso de la Unión. (2025). *Ley Federal de Protección de Datos Personales en Posesión de los Particulares*. Diario Oficial de la Federación, 20 de marzo de 2025. https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf

Deming, W. E. (1986). *Out of the crisis*. MIT Press.

Derby, E., y Larsen, D. (2006). *Agile retrospectives: Making good teams great*. Pragmatic Bookshelf.

Fenton, N., y Bieman, J. (2014). *Software metrics: A rigorous and practical approach* (3.ª ed.). CRC Press.

Forsgren, N., Humble, J., y Kim, G. (2018). *Accelerate: The science of lean software and DevOps*. IT Revolution Press.

IEEE. (2014). *IEEE standard for software quality assurance processes* (IEEE Std 730-2014). https://doi.org/10.1109/IEEESTD.2014.6835311

ISO. (2015). *Quality management systems — Requirements* (ISO 9001:2015). International Organization for Standardization.

ISO/IEC. (2016). *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Measurement of system and software product quality* (ISO/IEC 25023:2016). International Organization for Standardization.

ISO/IEC. (2022). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022). International Organization for Standardization.

ISO/IEC. (2023). *Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model* (ISO/IEC 25010:2023). International Organization for Standardization. https://www.iso.org/standard/78176.html

Kan, S. H. (2002). *Metrics and models in software quality engineering* (2.ª ed.). Addison-Wesley.

Kerth, N. L. (2001). *Project retrospectives: A handbook for team reviews*. Dorset House.

McCabe, T. J. (1976). A complexity measure. *IEEE Transactions on Software Engineering, SE-2*(4), 308–320. https://doi.org/10.1109/TSE.1976.233837

Organización Panamericana de la Salud. (2026, 21 de abril). *La Secretaría de Salud y la OPS inauguran curso regional sobre CIE-11 para fortalecer las capacidades técnicas de los países de las Américas*. https://www.paho.org/es/noticias/21-4-2026-secretaria-salud-ops-inauguran-curso-regional-sobre-cie-11-para-fortalecer

OWASP Foundation. (2021). *OWASP Top 10:2021*. https://owasp.org/Top10/

Pressman, R. S., y Maxim, B. R. (2021). *Ingeniería del software: Un enfoque práctico* (9.ª ed.). McGraw-Hill.

Project Management Institute. (2021). *Guía de los fundamentos para la dirección de proyectos (Guía del PMBOK)* (7.ª ed.). Project Management Institute.

Schwaber, K., y Sutherland, J. (2020). *La guía Scrum: La guía definitiva de Scrum: Las reglas del juego*. https://scrumguides.org

Secretaría de Salud. (2012a, 15 de octubre). *Norma Oficial Mexicana NOM-004-SSA3-2012, Del expediente clínico*. Diario Oficial de la Federación. https://dof.gob.mx/nota_detalle.php?codigo=5272787&fecha=15/10/2012

Secretaría de Salud. (2012b, 30 de noviembre). *Norma Oficial Mexicana NOM-024-SSA3-2012, Sistemas de información de registro electrónico para la salud. Intercambio de información en salud*. Diario Oficial de la Federación. https://dof.gob.mx/nota_detalle.php?codigo=5280847&fecha=30/11/2012

Sommerville, I. (2011). *Ingeniería de software* (9.ª ed.). Pearson Educación.
