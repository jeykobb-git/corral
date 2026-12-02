---
id: COR-DOC-003
title: Gestión ganadera y ficha integral del animal
type: product-specification
status: draft
version: 0.1.0
created: 2026-11-30
updated: 2026-11-30
owner: Producto Corral
language: es-MX
---

# Gestión ganadera y ficha integral del animal

> Definición funcional de cómo Corral identifica, organiza y conserva la historia de cada bovino durante su permanencia en uno o varios procesos productivos del rancho.

| Campo | Valor |
|---|---|
| Identificador | `COR-DOC-003` |
| Estado | Borrador |
| Versión | `0.1.0` |
| Última actualización | 2026-11-30 |
| Responsable | Producto Corral |

## 1. Resumen

Este documento define la ficha integral del bovino y las operaciones básicas para administrar su ciclo de vida dentro de Corral. La ficha debe reunir identificación, origen, propósito productivo, ubicación, relaciones, acontecimientos, historial sanitario, reproducción, pesajes, producción y salida del rancho.

La propuesta parte de una sola plataforma para ganado de carne y de leche. No se crearán dos sistemas separados: cada animal tendrá una ficha común y los datos, indicadores y flujos que se muestran dependerán de su propósito productivo y de las actividades que realmente correspondan. Un rancho podrá manejar simultáneamente animales de doble propósito, vientres, sementales, reemplazos, becerros y animales en engorda.

El documento es una especificación funcional inicial. Define principios, comportamiento esperado y conceptos de información; **no constituye todavía un esquema físico de base de datos ni una lista definitiva de campos obligatorios**. Los detalles regulatorios, clínicos y de interoperabilidad deberán validarse antes de convertirlos en reglas automáticas.

## 2. Propósito

Establecer una referencia común para:

- identificar cada bovino sin depender de un único método de identificación;
- consultar de forma rápida su situación actual y su historial;
- registrar acontecimientos desde el nacimiento o ingreso hasta la salida del rancho;
- relacionar información productiva, reproductiva, sanitaria y operativa sin duplicarla;
- permitir que el asistente de Corral registre y consulte información mediante operaciones estructuradas y verificables;
- ofrecer datos confiables que, con autorización y controles adecuados, puedan reutilizarse en otros módulos, como inventario, compras y mercado ganadero.

## 3. Alcance

### 3.1 Incluye

- Bovinos como única especie contemplada para la primera versión del producto.
- Registro inicial y edición controlada de la ficha del animal.
- Identificadores oficiales, electrónicos e internos.
- Origen, nacimiento, parentesco conocido y procedencia.
- Propósito productivo y cambios de propósito a lo largo del tiempo.
- Clasificación operativa, grupos, lotes y ubicación.
- Registro cronológico de acontecimientos individuales.
- Información básica de desarrollo, peso, reproducción, salud y producción.
- Movimientos, transferencias, venta, muerte y otras formas de salida.
- Historial, procedencia, autoría, correcciones y trazabilidad de los datos.
- Interacción con el asistente de IA para crear y consultar registros, con confirmaciones y validaciones.

### 3.2 Fuera de alcance en esta versión

- Gestión detallada de especies distintas de bovinos.
- Diagnóstico veterinario automatizado, prescripción de medicamentos o cálculo autónomo de dosis.
- Certificación sanitaria o genealógica por el simple hecho de registrar información en Corral.
- Integración confirmada con sistemas oficiales o validación automática de identificadores ante organismos externos; su disponibilidad debe investigarse por separado.
- Diseño definitivo de tablas, índices, API, arquitectura de sincronización o tecnologías de implementación.
- Gestión financiera completa de cada animal, contabilidad, facturación o liquidación de compraventa.
- Especificación completa del marketplace, contratos, pagos o mecanismos de negociación. Este documento solo define los datos y acontecimientos del animal que podrían utilizarse en ese módulo.
- Gestión completa de alimentación, raciones, almacenes y compras. Se documentará en los módulos correspondientes.

## 4. Contexto

En un rancho, la información de un animal se genera durante meses o años y puede estar repartida entre aretes, libretas, hojas de cálculo, mensajes, memoria del productor y registros de distintas personas. Si la información no se conserva de manera ordenada, se dificulta conocer antecedentes, programar actividades, comparar resultados y tomar decisiones.

Corral debe convertir esa información cotidiana en un historial útil sin exigir al productor que aprenda un sistema administrativo complejo. La voz puede facilitar el registro, pero no debe reducir la calidad del dato: el asistente necesita resolver a qué animal se refiere el productor, identificar qué acontecimiento ocurrió, detectar información faltante y solicitar confirmación cuando sea necesario.

La conectividad rural puede ser limitada. Por ello, la experiencia debe contemplar captura sin conexión y sincronización posterior, sin presentar registros pendientes como si ya estuvieran guardados de manera definitiva en el servidor.

## 5. Principios y criterios aplicables

1. **Una sola ficha por animal dentro del contexto del rancho:** las áreas de salud, reproducción y producción consultan la misma identidad, no crean fichas independientes.
2. **Carne y leche bajo un mismo modelo:** la finalidad productiva configura los flujos y vistas, pero no divide el producto en sistemas aislados.
3. **Historial antes que sobrescritura:** los cambios relevantes se registran como acontecimientos o correcciones trazables; no se elimina silenciosamente el pasado.
4. **Identidad sin ambigüedad:** si existen dos candidatos posibles, Corral pregunta; nunca elige al azar.
5. **Datos con procedencia:** debe poder distinguirse entre lo declarado por una persona, lo medido, lo respaldado por un documento y lo validado por un profesional o autoridad competente.
6. **La IA no certifica ni inventa:** una interpretación del asistente no se convierte en diagnóstico, dosis, resultado clínico o certificación.
7. **Captura gradual:** el productor puede comenzar con los datos esenciales y completar otros campos cuando sean necesarios.
8. **Adaptación a la realidad operativa:** no todos los animales pasan por todas las etapas ni requieren los mismos registros.
9. **Privacidad por rancho y por permiso:** la información de un productor no debe quedar expuesta a otros productores por defecto.
10. **Utilidad gratuita real:** las funciones esenciales para identificar animales, registrar acontecimientos y consultar su historial deben formar parte de una experiencia gratuita útil. Los límites comerciales no deben romper el registro básico ni apropiarse de los datos del productor.

## 6. Definiciones

| Término | Definición en Corral |
|---|---|
| Animal | Registro digital que representa a un bovino dentro del contexto de un rancho. |
| Ficha integral | Vista consolidada de identidad, situación actual, relaciones e historial de un animal. |
| Identificador | Código o referencia usada para reconocer al animal, como un arete oficial, RFID o clave interna. |
| Identificador oficial | Identificación asignada o reconocida bajo un esquema oficial aplicable. Corral no debe asumir que cualquier código escrito por un usuario tiene ese carácter. |
| Identificador interno | Clave operativa asignada por el rancho para localizar al animal en su manejo cotidiano. |
| Acontecimiento | Hecho ocurrido en un momento determinado y relacionado con uno o varios animales. |
| Registro pendiente | Información capturada localmente que todavía no ha sido confirmada o sincronizada según las reglas del sistema. |
| Propósito productivo | Finalidad principal para la que el animal se maneja en un periodo, por ejemplo leche, carne o doble propósito. |
| Función o categoría operativa | Papel actual dentro del rancho, por ejemplo vientre, semental, reemplazo, becerro o engorda. No es necesariamente el propósito productivo del rancho. |
| Grupo o lote | Conjunto operativo de animales que se administra como unidad. |
| Ubicación | Potrero, corral, instalación u otro espacio donde se encuentra el animal. |
| Procedencia del dato | Indica cómo se obtuvo o quién respalda un dato o acontecimiento. |
| Corrección | Cambio trazable realizado para rectificar un registro anterior, conservando evidencia del valor previo y del motivo. |
| Salida | Fin de la permanencia del animal bajo la administración del rancho por venta, transferencia, muerte, pérdida u otra causa. |

## 7. Propuesta o especificación

### 7.1 Ficha integral del animal

La ficha debe mostrar un resumen operativo y permitir consultar el detalle sin obligar al productor a recorrer todos los apartados.

#### 7.1.1 Resumen visible

Como mínimo, la ficha debe poder presentar:

- identificador o nombre con el que el rancho reconoce al animal;
- fotografía, cuando exista;
- sexo;
- raza o composición racial, si se conoce;
- edad o fecha de nacimiento, indicando si es exacta o estimada;
- propósito productivo y función operativa actuales;
- grupo o lote y ubicación actual, cuando estén registrados;
- situación del animal dentro del rancho;
- alertas y próximas actividades derivadas de registros o reglas configuradas;
- fecha del último acontecimiento relevante.

La pantalla debe diferenciar los datos faltantes de los datos cuyo valor sea realmente “no aplica”. No debe mostrar campos vacíos como si fueran resultados negativos.

#### 7.1.2 Apartados de la ficha

| Apartado | Contenido principal | Consideraciones |
|---|---|---|
| Identificación | Claves, aretes, RFID, nombre, fotografía y características descriptivas. | Puede haber más de un identificador; conservar historial de cambios. |
| Datos generales | Especie, sexo, raza, nacimiento, edad estimada, características y notas. | La especie será bovina en la primera versión. |
| Origen y parentesco | Nacido en el rancho, comprado, recibido, transferido; madre y padre conocidos. | No asumir parentescos si no están documentados o declarados. |
| Propósito y función | Leche, carne, doble propósito y clasificación operativa. | Debe conservarse el historial de cambios. |
| Ubicación y grupo | Potrero, corral, lote, hato u otra agrupación configurada. | La ubicación actual se deriva del último movimiento válido. |
| Desarrollo | Pesajes, condición corporal y mediciones. | Guardar fecha, unidad, método y responsable. |
| Reproducción | Celos, servicios, inseminaciones, diagnósticos, partos, pérdidas y destetes relacionados. | No asumir resultados reproductivos no registrados. |
| Salud | Observaciones, vacunas, tratamientos y consultas veterinarias. | Una observación no equivale a un diagnóstico. |
| Producción | Datos individuales de leche u otros indicadores aplicables. | La frecuencia y unidad dependen del sistema productivo. |
| Acontecimientos | Línea de tiempo completa, con filtros por tipo y periodo. | Mostrar autor, fecha del hecho, fecha de captura y procedencia. |
| Documentos y evidencias | Fotografías, archivos y referencias documentales. | No presentar un archivo subido como validado automáticamente. |
| Salida | Venta, transferencia, muerte, pérdida u otra causa. | Mantener el historial disponible según permisos y políticas de conservación. |

### 7.2 Registro inicial del animal

Corral debe permitir dar de alta un animal con información esencial y completar los datos restantes más adelante.

#### 7.2.1 Datos iniciales propuestos

| Dato | Nivel esperado | Regla funcional |
|---|---|---|
| Rancho al que pertenece el registro | Obligatorio | Se obtiene del contexto del usuario y sus permisos. |
| Especie | Obligatorio | Bovino para la primera versión. |
| Identificador interno | Obligatorio para operación | Debe ser único dentro del rancho; puede generarse automáticamente o asignarse según configuración. |
| Sexo | Obligatorio para ficha completa | Si se desconoce al momento del alta, permitir guardar el borrador y solicitar completar el dato. La obligatoriedad final debe validarse con usuarios. |
| Identificador oficial o arete | Condicional | Registrar tipo, valor y procedencia. No inventar ni asignar un número oficial. |
| Fecha de nacimiento | Condicional | Permitir fecha exacta o estimada e indicar la precisión. |
| Raza o composición racial | Opcional | Permitir “desconocida” o “sin determinar”; no inferirla solo por fotografía. |
| Origen | Recomendado | Nacido en el rancho, compra, recepción, transferencia u otra opción configurable. |
| Propósito productivo | Recomendado | Carne, leche, doble propósito o pendiente de clasificación. |
| Grupo y ubicación | Opcional al alta | Pueden asignarse posteriormente mediante un movimiento. |
| Madre y padre | Opcional | Referenciar otros animales solo cuando el parentesco sea conocido. |
| Fotografía y notas | Opcional | Material de apoyo, no sustituto de identificadores. |

Los campos indicados como obligatorios o condicionales son una propuesta de producto, no una afirmación sobre requisitos legales. Antes de definir validaciones obligatorias se revisarán las obligaciones aplicables y se probará el flujo con productores.

#### 7.2.2 Datos exactos y estimados

`COR-RULE-001` — Corral DEBE distinguir una fecha exacta de una fecha estimada. Cuando la fecha sea aproximada, debe conservar la precisión declarada (por ejemplo, mes y año, temporada o edad aproximada) y no presentarla como un día confirmado.

`COR-RULE-002` — Corral NO DEBE calcular una edad con apariencia de exactitud cuando el nacimiento solo se conoce de manera aproximada. La interfaz debe indicar que se trata de una estimación.

### 7.3 Identificación y resolución de duplicados

Un animal puede tener varios identificadores a lo largo de su vida o utilizar distintos códigos para diferentes operaciones. La ficha debe soportar varios identificadores con tipo, valor, estado y vigencia.

Tipos iniciales por contemplar:

- identificador oficial o arete oficial;
- identificador electrónico o RFID;
- clave interna del rancho;
- nombre o apodo;
- tatuaje, marca u otra referencia descriptiva, cuando proceda.

`COR-REQ-001` — El sistema DEBE permitir asociar más de un identificador a un animal.

`COR-REQ-002` — El sistema DEBE permitir marcar un identificador como reemplazado, perdido, retirado o inactivo sin borrar su relación histórica con el animal.

`COR-RULE-003` — Un identificador interno DEBE ser único dentro de su ámbito de rancho. Las reglas de unicidad para identificadores oficiales o externos deben definirse según el tipo y la fuente, no mediante una restricción genérica para todos los códigos.

`COR-RULE-004` — Si el usuario intenta registrar un identificador que coincide con otro animal del mismo ámbito, Corral DEBE advertirlo y permitir revisar el posible duplicado antes de crear o fusionar registros.

`COR-RULE-005` — Corral NO DEBE fusionar automáticamente dos fichas por coincidencia de nombre, fotografía o identificador ambiguo. La fusión, si se habilita, requiere permisos, confirmación y bitácora.

La búsqueda debe aceptar el identificador interno, el identificador oficial registrado, RFID o nombre. Si la búsqueda devuelve más de un candidato, el asistente debe presentar datos diferenciadores y pedir que el usuario seleccione el correcto.

### 7.4 Propósito productivo y función operativa

La configuración de propósito debe permitir que un mismo rancho maneje distintos esquemas y que un animal cambie de función durante su vida.

Valores iniciales propuestos para propósito productivo:

- carne;
- leche;
- doble propósito;
- pendiente de clasificación.

La función operativa puede incluir categorías como becerro, becerra, vientre, semental, reemplazo, desarrollo, engorda o descarte. El catálogo final debe validarse con productores y evitar categorías redundantes.

`COR-REQ-003` — El sistema DEBE permitir configurar propósito productivo a nivel de rancho y asignar un propósito al animal.

`COR-REQ-004` — El sistema DEBE permitir cambiar el propósito o función operativa del animal conservando la fecha efectiva y el historial anterior.

`COR-RULE-006` — El propósito productivo y la función operativa NO DEBEN tratarse como sinónimos. Por ejemplo, un animal puede pertenecer a un rancho de doble propósito y tener actualmente la función de reemplazo.

`COR-RULE-007` — El cambio de propósito o función DEBERÍA poder relacionarse con un acontecimiento o movimiento, pero no debe obligar a crear un evento artificial cuando solo se corrige una clasificación.

Las vistas y los indicadores deben adaptarse al propósito. Por ejemplo, un animal manejado para leche puede mostrar producción individual y eventos de lactancia, mientras que uno de engorda puede priorizar pesajes y evolución de peso. Los apartados no aplicables no deben convertirse en campos obligatorios.

### 7.5 Origen, parentesco y relaciones

El registro debe permitir distinguir si el animal nació dentro del rancho, fue adquirido, recibido temporalmente o llegó por transferencia. Se debe conservar, cuando se conozca, la fecha de ingreso y la procedencia declarada.

Las relaciones de parentesco pueden asociar un animal con madre y padre. Deben ser opcionales y admitir información incompleta, desconocida o pendiente de validar.

`COR-REQ-005` — El sistema DEBE permitir asociar madre y padre mediante referencias a fichas existentes o mediante una referencia externa descriptiva cuando el progenitor no esté registrado en Corral.

`COR-RULE-008` — Corral NO DEBE crear automáticamente una ficha de progenitor a partir de una mención ambigua. Debe solicitar los datos mínimos o dejar la relación como referencia no resuelta.

`COR-RULE-009` — Una relación de parentesco declarada por el usuario debe conservar su procedencia y no mostrarse como genealogía verificada salvo que exista evidencia y un proceso explícito de validación.

### 7.6 Grupos, lotes y ubicación

Los animales pueden organizarse por potrero, corral, lote, hato, corraleta, sala u otra estructura que el rancho utilice. El vocabulario puede variar entre regiones y productores; Corral debe permitir configurar nombres sin perder el concepto de ubicación o agrupación.

El modelo funcional debe distinguir:

- **grupo o lote:** agrupación operativa de animales;
- **ubicación:** espacio físico donde se encuentra el animal;
- **movimiento:** acontecimiento que registra el cambio de ubicación o grupo.

`COR-REQ-006` — El sistema DEBE permitir asignar un animal a un grupo y a una ubicación cuando el rancho utilice esas funciones.

`COR-REQ-007` — El sistema DEBE permitir registrar movimientos individuales y movimientos de varios animales, identificando cuáles fueron incluidos en la operación.

`COR-RULE-010` — La ubicación actual debe derivarse del último movimiento válido y no de una edición que borre el origen del cambio.

`COR-RULE-011` — Un traslado entre grupos o ubicaciones debe conservar fecha efectiva, origen, destino, responsable y observaciones disponibles.

No se debe asumir que todos los ranchos requieren una jerarquía compleja de potreros y corrales. La configuración inicial debe poder utilizarse con una estructura sencilla y crecer cuando el productor lo necesite.

### 7.7 Acontecimientos e historial

El historial es el registro cronológico de hechos relacionados con el animal. Debe permitir consultar qué ocurrió, cuándo ocurrió, quién lo registró y de dónde provino la información.

Cada acontecimiento debe contemplar, según corresponda:

| Campo conceptual | Descripción |
|---|---|
| Animal o animales relacionados | Una o varias fichas afectadas por el acontecimiento. |
| Tipo de acontecimiento | Categoría estructurada, no solo texto libre. |
| Fecha y hora del hecho | Momento en que ocurrió, con precisión conocida. |
| Fecha y hora de captura | Momento en que se registró en Corral. |
| Responsable | Usuario que lo reportó o registró. |
| Procedencia | Declarado, observado, medido, documentado o validado, según el caso. |
| Datos estructurados | Campos propios del tipo de acontecimiento. |
| Notas | Contexto adicional en texto libre. |
| Evidencia | Imagen, documento u otro archivo, cuando exista. |
| Estado del registro | Borrador, pendiente de sincronización, confirmado, corregido o anulado, según flujo. |
| Historial de cambios | Cambios posteriores, autor, fecha y motivo. |

`COR-REQ-008` — El sistema DEBE mantener una línea de tiempo consultable de acontecimientos por animal.

`COR-REQ-009` — El sistema DEBE conservar por separado la fecha del acontecimiento y la fecha en que se capturó.

`COR-REQ-010` — El sistema DEBE registrar quién creó un acontecimiento y quién realizó cada corrección posterior.

`COR-RULE-012` — Un acontecimiento confirmado NO DEBE desaparecer por una edición ordinaria. Una corrección debe conservar el valor anterior, el nuevo valor, el autor, la fecha y el motivo.

`COR-RULE-013` — La anulación de un acontecimiento debe requerir autorización acorde con los permisos del rancho y dejar registro de la razón. La anulación no debe borrar la evidencia histórica.

`COR-RULE-014` — Una nota libre no sustituye los campos estructurados mínimos de un acontecimiento cuando estos sean necesarios para consultas, alertas o cálculos.

#### 7.7.1 Catálogo inicial de acontecimientos

| Área | Acontecimientos por contemplar | Datos específicos posibles |
|---|---|---|
| Alta y origen | Registro inicial, nacimiento, ingreso, compra o recepción. | Origen, fecha, procedencia, madre, padre, documentación. |
| Desarrollo | Pesaje, condición corporal, medición. | Valor, unidad, método, instrumento y responsable. |
| Ubicación | Entrada o salida de potrero, cambio de lote, traslado. | Origen, destino, fecha, motivo y animales involucrados. |
| Reproducción | Celo, monta, inseminación, diagnóstico de gestación, parto, pérdida gestacional, destete. | Fecha, método, resultado, toro o semen, técnico, cría relacionada y observaciones. |
| Salud | Observación, vacunación, tratamiento, consulta veterinaria, seguimiento, retiro de producto. | Producto, lote, dosis indicada, vía, responsable, prescriptor, indicaciones y periodo de retiro cuando esté respaldado. |
| Producción | Registro de leche u otra medición productiva individual. | Cantidad, unidad, periodo, método y responsable. |
| Estado y salida | Cambio de situación, muerte, desaparición, venta o transferencia. | Fecha, causa, destino y referencias relacionadas. |
| Mercado | Preparación de publicación, publicación, suspensión, venta reportada. | Referencia a publicación y estado correspondiente. Los detalles pertenecen al módulo de mercado. |

El catálogo es inicial y no pretende cubrir todos los procesos posibles. Los nuevos tipos deben agregarse cuando exista una necesidad real y se definan sus campos, reglas y consultas asociadas.

### 7.8 Desarrollo y pesajes

Los pesajes y mediciones deben conservarse como registros independientes para permitir comparar la evolución del animal.

`COR-REQ-011` — El sistema DEBE permitir registrar un peso con valor, unidad, fecha del pesaje, método y responsable cuando la información esté disponible.

`COR-RULE-015` — Corral NO DEBE mezclar pesos medidos con estimaciones sin identificarlos. Si el productor utiliza una cinta u otro método estimativo, debe conservarse el método declarado.

`COR-RULE-016` — Un dato de peso sin unidad explícita solo puede completarse automáticamente cuando el rancho tenga una unidad predeterminada configurada y la interfaz la muestre para confirmación; de lo contrario, debe solicitarse.

Los indicadores como ganancia diaria de peso pueden calcularse cuando existan mediciones comparables, fechas y unidades válidas. El resultado debe identificarse como cálculo derivado, mostrar el periodo utilizado y no sustituir los registros originales.

### 7.9 Reproducción

El apartado reproductivo debe permitir construir una historia cronológica sin asumir que todos los animales son reproductores.

Acontecimientos iniciales:

- detección u observación de celo;
- monta natural;
- inseminación artificial;
- diagnóstico o revisión de gestación;
- resultado no concluyente;
- pérdida gestacional o aborto reportado;
- parto;
- nacimiento de cría relacionada;
- destete;
- periodo de seguimiento o revisión.

Datos específicos que pueden requerirse según el evento:

| Evento | Datos posibles |
|---|---|
| Celo | Fecha y hora o periodo aproximado, signos observados, persona que lo detectó y notas. |
| Servicio o monta | Fecha, tipo de servicio, toro o referencia, responsable y observaciones. |
| Inseminación | Fecha, método, identificación de semen o semental cuando se conozca, técnico y observaciones. |
| Revisión de gestación | Fecha, resultado (positiva, negativa, no concluyente o pendiente), método y profesional o responsable. |
| Parto | Fecha, tipo de asistencia, resultado, observaciones y relación con la cría. |
| Cría | Ficha relacionada, sexo, fecha de nacimiento y otros datos conocidos. |
| Pérdida gestacional | Fecha, descripción reportada y responsable; no inferir causa clínica. |

`COR-RULE-017` — Un resultado reproductivo no concluyente debe conservarse como tal; Corral NO DEBE convertirlo automáticamente en positivo o negativo.

`COR-RULE-018` — El sistema NO DEBE inferir gestación, fecha probable de parto o estado reproductivo como un hecho confirmado únicamente a partir de un registro de celo o inseminación. Puede calcular fechas estimadas si se define una regla validada, pero debe presentarlas como estimaciones y explicar su origen.

Los intervalos reproductivos, alertas y fechas de revisión se definirán en el documento de agenda y reglas productivas. Este documento no establece parámetros clínicos universales.

### 7.10 Salud

El apartado sanitario debe separar con claridad observaciones, diagnósticos profesionales, vacunas y tratamientos.

| Tipo | Qué representa | Restricción principal |
|---|---|---|
| Observación | Signos o cambios reportados por el productor o trabajador. | No equivale a diagnóstico. |
| Consulta | Atención o revisión realizada por una persona identificada. | Registrar quién atendió y qué información proporcionó. |
| Diagnóstico | Diagnóstico emitido por un profesional competente. | Identificar profesional, fecha y procedencia; no generarlo por inferencia del asistente. |
| Vacunación | Aplicación de un producto biológico. | Conservar producto, fecha y datos de aplicación disponibles. |
| Tratamiento | Aplicación o administración de un producto o intervención. | No inventar fármaco, dosis, vía, duración ni indicaciones. |
| Seguimiento | Revisión posterior de una condición o tratamiento. | Relacionar con el acontecimiento original. |

`COR-REQ-012` — El sistema DEBE permitir registrar observaciones sanitarias sin exigir que el usuario seleccione un diagnóstico.

`COR-REQ-013` — El sistema DEBE permitir relacionar vacunas y tratamientos con el animal, la fecha, el producto y la persona responsable, de acuerdo con los datos disponibles.

`COR-RULE-019` — Corral NO DEBE proponer ni completar una dosis, vía de administración o duración de tratamiento por suposición. Si el dato no está disponible, debe solicitarlo o dejarlo pendiente.

`COR-RULE-020` — La información de un producto, lote, prescripción o indicación clínica debe conservar su fuente. La existencia de un registro en Corral no implica que el tratamiento haya sido correcto o esté certificado.

`COR-RULE-021` — Los periodos de retiro para carne o leche solo deben calcularse o mostrarse cuando exista una fuente confiable y aplicable al producto, dosis, especie, vía y normativa correspondiente. Si no puede validarse, Corral debe indicarlo y no presentar una fecha como definitiva.

La construcción de recomendaciones veterinarias, protocolos sanitarios, esquemas de vacunación y reglas clínicas requiere un proceso independiente de validación con profesionales y referencias autorizadas.

### 7.11 Producción

El registro productivo debe variar según la función del animal y el sistema del rancho.

Para animales de leche, puede contemplarse:

- cantidad de leche por ordeña o por día;
- fecha y periodo de medición;
- unidad;
- observaciones de calidad o incidencias, si existe un método definido;
- relación con etapa de lactancia, cuando se registre.

Para animales orientados a carne, puede contemplarse:

- peso y evolución;
- fecha de medición;
- etapa productiva o categoría;
- relación con lote o grupo de manejo.

`COR-REQ-014` — El sistema DEBE permitir registrar mediciones productivas individuales con fecha, valor y unidad, cuando el rancho necesite ese nivel de detalle.

`COR-RULE-022` — Los indicadores de producción deben mostrar el periodo, unidad y método de cálculo. No deben compararse mediciones con periodos o métodos incompatibles sin advertencia.

La producción de un lote o grupo puede requerir registros agregados. La forma de relacionar esos datos con cada animal se definirá en el documento de producción correspondiente; no se deben repartir automáticamente valores de grupo entre animales individuales.

### 7.12 Situación del animal y salida del rancho

Corral debe distinguir la situación de un animal dentro del rancho de su función productiva. Como conceptos iniciales, se proponen:

- **presente:** permanece bajo el manejo del rancho;
- **transferido o trasladado:** dejó el ámbito operativo actual por transferencia;
- **vendido:** la salida por venta fue reportada;
- **fallecido:** se registró su muerte;
- **desaparecido:** el rancho reportó que no puede localizarlo;
- **inactivo o archivado:** ya no participa en la operación cotidiana, pero su historial se conserva.

El catálogo final de estados y sus transiciones debe revisarse para evitar que “vendido”, “transferido” y “archivado” se utilicen como si fueran equivalentes.

`COR-RULE-023` — La salida del rancho NO DEBE eliminar la ficha ni su historial.

`COR-RULE-024` — El sistema DEBE registrar fecha, causa y responsable de la salida; los datos adicionales dependerán de la causa y de los permisos del rancho.

`COR-RULE-025` — Una ficha marcada como fallecida, vendida o transferida no debe seguir apareciendo en listados de animales presentes ni recibir tareas futuras ordinarias, salvo que el usuario consulte el historial o exista un flujo de corrección.

El intercambio de historial entre ranchos no se presume. Cualquier función para compartir o transferir información a otro productor debe diseñarse con consentimiento explícito, controles de acceso y protección de datos.

### 7.13 Uso de la ficha en el mercado ganadero

La ficha integral puede reducir la captura repetida al preparar un anuncio. El vendedor podrá seleccionar qué información desea incorporar a la publicación, completar los datos faltantes, adjuntar fotografías o videos y revisar el contenido antes de publicarlo.

`COR-REQ-015` — El módulo de mercado DEBE poder reutilizar datos autorizados de la ficha, sin modificar el historial del animal por el hecho de crear una publicación.

`COR-RULE-026` — Cada publicación debe conservar una copia lógica de los datos que se mostraron al comprador en el momento de su publicación o actualización relevante. Los cambios posteriores en la ficha no deben alterar retroactivamente lo que ya se anunció.

`COR-RULE-027` — La procedencia de cada dato mostrado en una publicación debe poder distinguirse, cuando sea relevante, entre declarado por el vendedor, registrado en la actividad de Corral, respaldado por documento o validado por un profesional o entidad competente.

Un registro de voz sobre una vacuna, parto, peso o padecimiento no debe presentarse automáticamente como certificación sanitaria, prueba oficial de parentesco ni garantía de calidad. El detalle de moderación, verificación y publicación corresponde al documento del mercado ganadero.

### 7.14 Asistente de IA y operaciones estructuradas

El asistente es una forma de interacción con el sistema, no una fuente autónoma de verdad. Debe traducir lenguaje natural a una operación estructurada, revisar que los datos mínimos estén disponibles y presentar al usuario lo que pretende registrar.

#### 7.14.1 Flujo general de registro

1. **Captura:** el productor habla o escribe un acontecimiento.
2. **Interpretación:** el asistente identifica el animal o animales, el tipo de acontecimiento, la fecha y los datos mencionados.
3. **Resolución:** si hay más de un animal posible o una fecha/dato ambiguo, solicita aclaración.
4. **Validación:** comprueba campos requeridos, permisos, unidades, reglas y posibles inconsistencias.
5. **Vista previa:** presenta un resumen claro de la información que se guardará.
6. **Confirmación:** solicita confirmación cuando la operación lo requiera, especialmente si modifica información importante o afecta varios animales.
7. **Registro:** ejecuta una acción estructurada autorizada; no escribe texto libre directamente en la base de datos.
8. **Resultado:** comunica si el evento quedó guardado, sigue pendiente de sincronización o no pudo registrarse.

`COR-REQ-016` — El asistente DEBE utilizar operaciones estructuradas para registrar acontecimientos; no debe tener permiso general para modificar directamente cualquier campo de la base de datos.

`COR-RULE-028` — El asistente NO DEBE confirmar que un registro quedó guardado en el servidor si solo se encuentra en una cola local o está pendiente de sincronización.

`COR-RULE-029` — Las operaciones que puedan causar pérdida de información, afectar varios animales o cambiar su situación deben requerir confirmación explícita y permisos adecuados.

#### 7.14.2 Ejemplos de interacción

**Ejemplo A: registro suficientemente claro**

Productor: “La vaca 248 salió en celo esta mañana”.

Corral debe resolver el identificador `248`, interpretar el acontecimiento como detección de celo, utilizar la fecha local actual y conservar “esta mañana” como precisión temporal cuando no exista una hora exacta. Antes de guardar, muestra el resumen y permite confirmar o corregir.

**Ejemplo B: identificador ambiguo**

Productor: “La pinta salió en celo”.

Si existen varias fichas llamadas “Pinta”, el asistente debe mostrar datos que ayuden a diferenciarlas y pedir selección. No debe registrar el acontecimiento hasta resolver el animal.

**Ejemplo C: falta información esencial**

Productor: “Ya vacuné a la 248”.

El asistente identifica el animal y el tipo general de acontecimiento, pero debe preguntar qué vacuna o producto se aplicó y solicitar los datos necesarios para el registro. No debe inventar el producto ni asumir una dosis.

**Ejemplo D: peso sin unidad**

Productor: “La 248 pesa 380”.

Si el rancho tiene una unidad predeterminada, el asistente puede mostrar “380 kg” como propuesta y solicitar confirmación. Si no existe una configuración, debe preguntar la unidad.

### 7.15 Consultas y vistas derivadas

La ficha debe poder responder preguntas operativas construidas con información registrada. Ejemplos:

- ¿Cuántos bovinos tenemos actualmente?
- ¿Qué animales están en el potrero norte?
- ¿Cuáles tienen un pesaje pendiente de captura?
- ¿Cuándo se registró el último parto de la vaca 248?
- ¿Qué animales tienen un diagnóstico reproductivo no concluyente?
- ¿Qué vacas tienen registros de producción esta semana?
- ¿Qué animales salieron del rancho durante el último mes?

`COR-REQ-017` — Las consultas deben basarse en registros disponibles y mostrar el periodo, los filtros o la condición utilizados cuando esto pueda cambiar la interpretación del resultado.

`COR-RULE-030` — Corral NO DEBE afirmar que un animal no recibió una vacuna, tratamiento o servicio si lo único que puede afirmar es que no existe un registro de ese acontecimiento en Corral.

Las respuestas deben distinguir entre “no existe registro” y “se confirmó que no ocurrió”. Esta diferencia es esencial para evitar conclusiones incorrectas.

## 8. Reglas, flujos y comportamiento

### 8.1 Flujos principales

| Flujo | Inicio | Resultado esperado |
|---|---|---|
| Alta de animal | El usuario registra un bovino. | Ficha creada con identificador interno y datos disponibles; campos pendientes claramente identificados. |
| Búsqueda | El usuario consulta por arete, clave o nombre. | Ficha correcta o solicitud de aclaración si hay coincidencias múltiples. |
| Registro de acontecimiento | El usuario reporta un hecho. | Evento estructurado, validado y confirmado o marcado como pendiente. |
| Cambio de ubicación | El usuario mueve uno o varios animales. | Movimiento registrado y ubicación actualizada sin borrar el historial. |
| Cambio de propósito | El usuario cambia el manejo productivo del animal. | Nueva clasificación con fecha efectiva e historial conservado. |
| Consulta histórica | El usuario pregunta por antecedentes. | Respuesta basada en datos registrados, con advertencia si faltan datos. |
| Salida | El usuario reporta venta, transferencia, muerte u otra salida. | Situación actualizada y ficha conservada para consulta histórica. |

### 8.2 Estados de un registro

Los estados técnicos definitivos se diseñarán en el modelo de datos y sincronización. Funcionalmente, la interfaz debe distinguir al menos:

- **Borrador:** aún no confirmado por el usuario.
- **Pendiente de sincronización:** capturado localmente y esperando conexión o confirmación del servidor.
- **Registrado:** aceptado por el sistema y disponible en la ficha.
- **Corregido:** existe una modificación posterior y se conserva su historial.
- **Anulado:** no debe usarse como dato vigente, pero se conserva su rastro.

No deben mezclarse los estados de sincronización con los estados del acontecimiento. Por ejemplo, un acontecimiento de celo puede estar confirmado por el usuario, pero pendiente de sincronización.

### 8.3 Operación sin conexión

La captura debe contemplar conectividad intermitente. La definición técnica se desarrollará en arquitectura, pero el comportamiento funcional debe respetar lo siguiente:

`COR-REQ-018` — El usuario DEBE poder consultar la información que esté disponible localmente y capturar acontecimientos sin conexión cuando el dispositivo tenga acceso a los datos necesarios.

`COR-RULE-031` — Todo registro capturado sin conexión debe identificarse visualmente como pendiente de sincronización hasta que el servidor confirme su recepción.

`COR-RULE-032` — La sincronización NO DEBE duplicar acontecimientos cuando una misma operación se reintente por pérdida de conexión. Cada operación debe contar con un identificador único que permita reconocer reintentos.

`COR-RULE-033` — Ante conflictos de sincronización, el sistema debe preservar la información y solicitar resolución cuando no pueda reconciliarla de manera segura. No debe sobrescribir silenciosamente un dato confirmado.

La aplicación debe informar qué información está disponible sin conexión y cuándo se sincronizó por última vez. No debe prometer acceso offline a datos que nunca se descargaron en el dispositivo.

## 9. Datos, permisos y trazabilidad

### 9.1 Conceptos de información

Este apartado describe conceptos funcionales, no tablas definitivas.

| ID | Concepto | Responsabilidad |
|---|---|---|
| `COR-DATA-001` | Animal | Identidad principal del bovino dentro del rancho. |
| `COR-DATA-002` | Identificador del animal | Códigos, aretes, RFID y claves asociadas a una ficha. |
| `COR-DATA-003` | Acontecimiento del animal | Hecho estructurado relacionado con uno o varios bovinos. |
| `COR-DATA-004` | Grupo o lote | Agrupación operativa configurable. |
| `COR-DATA-005` | Ubicación | Espacio físico o unidad de manejo. |
| `COR-DATA-006` | Movimiento | Cambio de grupo, ubicación o ámbito de manejo. |
| `COR-DATA-007` | Relación animal-animal | Parentesco u otra relación explícita entre animales. |
| `COR-DATA-008` | Evidencia | Archivo o referencia que respalda un dato o acontecimiento. |
| `COR-DATA-009` | Procedencia del dato | Información sobre quién o qué fuente originó o validó el dato. |

### 9.2 Procedencia y nivel de respaldo

Los datos deben poder distinguirse por la forma en que fueron obtenidos. Como categorías iniciales:

| Categoría | Significado | Ejemplo |
|---|---|---|
| Declarado | Una persona informó el dato. | El productor indica la fecha aproximada de nacimiento. |
| Observado | Una persona reportó haber observado el hecho. | Se observó comportamiento asociado con celo. |
| Medido | Se obtuvo mediante una medición o instrumento. | Peso tomado en báscula. |
| Documentado | Existe un documento o archivo asociado. | Fotografía de un documento de identificación. |
| Validado profesionalmente | Un profesional identificado revisó o emitió el dato dentro de su competencia. | Diagnóstico emitido por un veterinario. |
| Validado por entidad competente | Una fuente o autoridad competente verificó el dato mediante un proceso reconocido. | Validación oficial, si existe mecanismo disponible. |

`COR-RULE-034` — La procedencia debe describir el respaldo real del dato. Corral NO DEBE elevar automáticamente un registro declarado a documentado, profesionalmente validado u oficialmente validado.

La existencia de una imagen o archivo adjunto no demuestra por sí sola autenticidad, vigencia ni validez jurídica. La verificación de documentos requiere reglas propias.

### 9.3 Permisos

Los permisos exactos se definirán en el documento de seguridad y administración de ranchos. Como principio funcional, deberán contemplarse capacidades diferenciadas para:

- consultar fichas;
- crear animales;
- editar datos generales;
- registrar acontecimientos;
- corregir o anular acontecimientos;
- cambiar ubicación o grupo;
- registrar salidas;
- consultar información sensible o comercial;
- administrar usuarios y permisos.

`COR-RULE-035` — Cada operación debe comprobar que el usuario tiene permiso sobre el rancho y sobre el tipo de acción solicitada. La autenticación por sí sola no implica autorización.

### 9.4 Auditoría

Los registros importantes deben permitir reconstruir qué pasó y quién intervino. Como mínimo, conservar:

- usuario o proceso que creó el registro;
- fecha de creación y fecha del hecho;
- modificaciones y correcciones;
- valor anterior y valor nuevo cuando corresponda;
- motivo de corrección o anulación;
- origen del registro (interfaz, asistente, importación u otro canal);
- estado de sincronización cuando aplique.

La política de retención, exportación y eliminación de datos se definirá en los documentos de privacidad, seguridad y operación.

## 10. Excepciones y casos límite

| Caso | Comportamiento esperado |
|---|---|
| Dos animales con el mismo nombre | Mostrar coincidencias y solicitar selección. |
| Identificador duplicado | Advertir, mostrar candidatos permitidos y bloquear la creación hasta resolver la ambigüedad o justificar una excepción autorizada. |
| Animal sin arete oficial conocido | Permitir un identificador interno y marcar el identificador oficial como no registrado, sin inventarlo. |
| Fecha de nacimiento aproximada | Guardar la precisión disponible y mostrar la edad como estimación. |
| Progenitor no registrado | Permitir referencia externa o desconocida; no crear una ficha ficticia. |
| Acontecimiento reportado días después | Conservar fecha del hecho y fecha de captura por separado. |
| Registro sin conexión | Mostrar estado pendiente y sincronizar sin duplicar cuando vuelva la conexión. |
| Corrección de un peso | Conservar valor anterior, nuevo valor, autor, fecha y motivo. |
| Animal vendido o fallecido | Mantener historial, retirarlo de listados operativos y detener tareas ordinarias futuras. |
| Información sanitaria incompleta | Guardar observación si es posible; no completar diagnóstico o tratamiento por inferencia. |
| Resultado reproductivo no concluyente | Mantenerlo como no concluyente y evitar cálculos que lo traten como positivo o negativo. |
| Publicación de mercado basada en ficha | Conservar copia de lo mostrado y procedencia de cada dato relevante. |
| Varios ranchos del mismo usuario | Mantener separado el contexto de cada rancho y no exponer fichas entre ranchos sin autorización explícita. |

## 11. Criterios de aceptación

Esta versión funcional se considerará suficientemente definida para avanzar a diseño de datos y prototipos cuando se pueda demostrar que:

- [ ] Un productor puede registrar un bovino con un identificador interno y completar su ficha gradualmente.
- [ ] La ficha admite varios identificadores sin perder el historial de los que dejaron de utilizarse.
- [ ] Una búsqueda por identificador o nombre resuelve una sola ficha o solicita aclaración ante ambigüedad.
- [ ] Carne, leche y doble propósito se manejan en una misma estructura de ficha.
- [ ] El propósito y la función operativa pueden cambiar sin eliminar la clasificación anterior.
- [ ] Se pueden registrar movimientos y consultar la ubicación vigente y los movimientos anteriores.
- [ ] Los acontecimientos distinguen fecha del hecho, fecha de captura, autor y procedencia.
- [ ] Un usuario puede consultar la línea de tiempo del animal y filtrar por tipo o periodo.
- [ ] Los pesajes distinguen unidad y método de obtención.
- [ ] La información reproductiva permite resultados pendientes o no concluyentes.
- [ ] La información sanitaria distingue observación, diagnóstico, vacunación y tratamiento.
- [ ] El asistente solicita aclaraciones cuando no puede identificar el animal o faltan datos esenciales.
- [ ] El asistente presenta una vista previa antes de guardar operaciones que lo requieran.
- [ ] Los registros sin conexión se identifican como pendientes y no se duplican al sincronizar.
- [ ] Las correcciones y anulaciones conservan trazabilidad.
- [ ] La salida de un animal no elimina su ficha ni su historial.
- [ ] La ficha puede aportar información al mercado sin convertir datos declarados en certificaciones.

## 12. Dependencias e impactos

| Documento o módulo | Relación | Dependencia o impacto |
|---|---|---|
| COR-DOC-001 — Visión del producto | Contexto | Debe definir la visión global y las prioridades de Corral. Pendiente de formalizar. |
| COR-DOC-002 — Usuarios y escenarios | Contexto | Permitirá validar los flujos y permisos con perfiles reales. Pendiente de formalizar. |
| COR-DOC-004 — Asistente de IA | Dependencia funcional | Debe definir interpretación, confirmación, herramientas estructuradas y manejo de ambigüedad. Pendiente de formalizar. |
| COR-DOC-005 — Agenda y notificaciones | Dependencia funcional | Consumirá fechas y acontecimientos para generar recordatorios y tareas. Pendiente de formalizar. |
| COR-DOC-006 — Inventario y proveedores | Relación | Puede relacionar insumos y productos aplicados, evitando duplicar catálogos. Pendiente de formalizar. |
| COR-DOC-008 — Mercado ganadero | Dependencia funcional | Reutilizará datos autorizados de ficha e historial con snapshot y procedencia. Pendiente de formalizar. |
| COR-DOC-010 — Seguridad y permisos | Dependencia transversal | Definirá roles, acceso, auditoría, conservación y privacidad. Pendiente de formalizar. |
| COR-DOC-011 — Modelo de datos | Dependencia técnica | Convertirá los conceptos funcionales en entidades, relaciones y restricciones. Pendiente de formalizar. |
| COR-DOC-012 — Arquitectura técnica | Dependencia técnica | Definirá persistencia, sincronización offline, API y almacenamiento. Pendiente de formalizar. |

## 13. Preguntas abiertas y supuestos

Las siguientes cuestiones no deben tratarse como decisiones cerradas. Se resolverán con investigación, revisión especializada o pruebas con productores.

### 13.1 Preguntas abiertas

- `COR-OPEN-001` — ¿Qué identificadores oficiales y campos son obligatorios para los distintos contextos regulatorios y productivos en México, y cómo deben representarse sin afirmar que Corral sustituye los sistemas oficiales?
- `COR-OPEN-002` — ¿Qué métodos existen y qué condiciones de acceso se requieren para verificar identificadores o documentos en fuentes oficiales? No se asume que exista una API disponible.
- `COR-OPEN-003` — ¿Qué estructura de grupos y ubicaciones resulta suficientemente flexible para ranchos pequeños sin complicar la operación de ranchos grandes?
- `COR-OPEN-004` — ¿Qué categorías de propósito productivo y función operativa utilizan realmente los productores de la región piloto?
- `COR-OPEN-005` — ¿Qué nivel de detalle de producción de leche necesita el usuario inicial: por ordeña, por día, por periodo o una combinación configurable?
- `COR-OPEN-006` — ¿Qué datos reproductivos mínimos son útiles para cada tipo de explotación y cuáles deben ser opcionales?
- `COR-OPEN-007` — ¿Qué datos sanitarios, permisos y advertencias requieren revisión veterinaria y regulatoria antes de implementarse?
- `COR-OPEN-008` — ¿Qué información debe permanecer disponible sin conexión para que la ficha sea útil en campo sin descargar datos innecesarios?
- `COR-OPEN-009` — ¿Cómo se gestionará el historial de un animal que cambia de propietario o de rancho, respetando la privacidad y el consentimiento de ambas partes?
- `COR-OPEN-010` — ¿Qué datos de la ficha deben poder exportarse o compartirse y bajo qué permisos?

### 13.2 Supuestos de trabajo

- La primera versión se concentra en bovinos.
- Un mismo rancho puede manejar animales de carne, leche y doble propósito.
- No todos los animales tendrán todos los datos ni pasarán por todas las etapas.
- El productor podrá utilizar identificadores internos aunque no capture todos los identificadores externos al inicio.
- Los procesos clínicos y regulatorios deberán ser validados por especialistas antes de automatizarse.
- La sincronización offline será parte del diseño inicial, aunque su implementación técnica se detalle en otro documento.
- Los datos de un rancho serán privados por defecto y no se compartirán con otros ranchos sin autorización.

## 14. Historial de cambios

| Versión | Fecha | Responsable | Descripción |
|---|---|---|---|
| 0.1.0 | 2026-11-30 | Producto Corral | Creación de la primera especificación funcional de la ficha integral y gestión del ciclo de vida bovino. |

## 15. Referencias y documentos relacionados

- [Estándar documental de Corral](00-estandar-documental.md) — Reglas obligatorias de estructura, estilo y versionado.
- [Índice de documentación](README.md) — Estado y ubicación del conjunto documental.
- [Plantilla general](plantillas/plantilla-documento.md) — Estructura base para crear documentos nuevos.

Las referencias regulatorias y clínicas específicas deberán incorporarse en la siguiente ronda de validación, con fuente, fecha de consulta, ámbito de aplicación y revisión especializada. Este documento no sustituye asesoría veterinaria, jurídica ni validación ante autoridades.
