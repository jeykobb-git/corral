---
id: COR-DOC-000
title: Estándar documental de Corral
type: governance-standard
status: approved
version: 1.0.0
created: 2026-11-30
updated: 2026-11-30
owner: Producto Corral
language: es-MX
---

# Estándar documental de Corral

> **Regla principal:** toda documentación de Corral debe ser comprensible sin depender de conversaciones privadas, mantener trazabilidad de sus decisiones y poder ser continuada por otra persona sin reinterpretar las reglas editoriales.

| Campo | Valor |
|---|---|
| Identificador | `COR-DOC-000` |
| Estado | Aprobado |
| Versión | `1.0.0` |
| Última actualización | 2026-11-30 |
| Responsable | Producto Corral |

## 1. Propósito

Definir un sistema común para redactar, organizar, revisar, versionar y mantener todos los documentos del proyecto Corral. Este estándar busca que la documentación conserve una misma identidad visual y editorial, que sea fácil de navegar y que siga siendo útil aunque cambien las personas responsables del proyecto.

## 2. Alcance

Este estándar aplica a los documentos Markdown del repositorio, incluidos los documentos de producto, procesos, requisitos, reglas de negocio, datos, arquitectura, experiencia de usuario, seguridad, operación, investigación y decisiones.

Los diagramas, hojas de cálculo, imágenes y otros archivos complementarios deben identificarse desde un documento Markdown y seguir las convenciones de nombre, ubicación, referencias y control de cambios que les correspondan.

## 3. Principios editoriales

1. **Una fuente de verdad:** una decisión o regla debe tener un lugar principal donde se mantenga. Otros documentos deben referenciarla, no copiarla extensamente.
2. **Contexto suficiente:** cada documento debe explicar su propósito, alcance, estado y relación con el proyecto.
3. **Claridad antes que extensión:** incluir lo necesario para comprender y ejecutar; evitar repetir información o agregar secciones decorativas.
4. **Separar hechos de propuestas:** distinguir lo confirmado, lo propuesto, los supuestos y las preguntas abiertas.
5. **Trazabilidad:** los requisitos, reglas y decisiones relevantes deben tener identificadores estables.
6. **Neutralidad tecnológica cuando corresponda:** no convertir una alternativa técnica en una decisión aprobada sin justificación y registro.
7. **Lenguaje consistente:** usar los mismos términos para los mismos conceptos y mantener un glosario común cuando sea necesario.
8. **Mantenimiento sencillo:** preferir Markdown estándar, enlaces relativos y estructuras que puedan editarse desde GitHub.
9. **Orientación al productor:** cualquier especificación funcional debe explicar qué problema resuelve y qué valor aporta a la operación real del rancho.

## 4. Organización del repositorio

La siguiente estructura es la referencia recomendada. Puede ampliarse cuando el volumen del proyecto lo justifique, sin cambiar los nombres de las carpetas existentes por motivos estéticos.

```text
corral/
├── README.md
├── CHANGELOG.md                 # Cambios relevantes del producto o del repositorio
├── docs/
│   ├── README.md                # Índice de documentos
│   ├── 00-estandar-documental.md
│   ├── 01-vision-del-producto.md
│   ├── 02-usuarios-y-escenarios.md
│   ├── 03-gestion-ganadera-y-ficha-integral-del-animal.md
│   ├── plantillas/
│   │   └── plantilla-documento.md
│   ├── decisiones/              # Registros de decisiones de arquitectura/producto
│   ├── diagramas/               # Diagramas fuente y exportaciones
│   └── referencias/             # Material de apoyo propio o autorizado
└── ...
```

No es obligatorio crear carpetas vacías desde el inicio. Los documentos nuevos deben agregarse al índice `docs/README.md`.

### 4.1 Convención de nombres

- Los documentos principales usan un prefijo numérico de dos dígitos y un nombre descriptivo en `kebab-case`: `03-gestion-ganadera-y-ficha-integral-del-animal.md`.
- Las plantillas usan `plantilla-` como prefijo.
- Los registros de decisiones usan `ADR-###-tema-breve.md` cuando se trate de decisiones de arquitectura; se puede aplicar el mismo esquema a decisiones de producto si se mantiene una serie única y documentada.
- Usar minúsculas, caracteres ASCII y guiones. Evitar espacios, acentos y fechas en el nombre, salvo que el archivo sea un registro periódico cuya fecha forme parte de su identidad.
- Una vez publicado un documento, no cambiar su número ni reutilizarlo. Si se retira, conservar el archivo y marcarlo como obsoleto.

### 4.2 Identificadores estables

Los identificadores no dependen del nombre del archivo y no deben modificarse cuando se renombre una sección.

| Elemento | Formato | Ejemplo |
|---|---|---|
| Documento | `COR-DOC-NNN` | `COR-DOC-003` |
| Plantilla | `COR-TPL-NNN` | `COR-TPL-001` |
| Requisito | `COR-REQ-NNN` | `COR-REQ-014` |
| Regla de negocio | `COR-RULE-NNN` | `COR-RULE-008` |
| Entidad o concepto de datos | `COR-DATA-NNN` | `COR-DATA-005` |
| Decisión | `COR-DEC-NNN` o identificador ADR | `COR-DEC-002` |
| Pregunta abierta | `COR-OPEN-NNN` | `COR-OPEN-006` |

Los números se asignan de forma incremental y no se reutilizan. No es necesario asignar un identificador a cada párrafo; se reserva para elementos que deban ser discutidos, probados, implementados o rastreados.

## 5. Formato y estilo Markdown

### 5.1 Formato técnico

- Formato principal: Markdown compatible con GitHub (GFM).
- Codificación: UTF-8.
- Final de línea: LF.
- Un solo encabezado `#` por documento, reservado para el título.
- Mantener jerarquía de encabezados sin saltar niveles (`##`, luego `###`, luego `####`).
- Usar listas numeradas cuando el orden importe y viñetas cuando no importe.
- Usar tablas para comparar atributos o campos; no convertir párrafos largos en tablas.
- Usar bloques de código con lenguaje indicado cuando aplique.
- Usar enlaces relativos para archivos dentro del repositorio.
- No depender únicamente del color, emojis o formato visual para comunicar estados o prioridades.

### 5.2 Identidad visual documental

Para que todos los documentos se vean homogéneos:

- Título principal claro y descriptivo.
- Debajo del título, una frase breve que explique el enfoque del documento cuando aporte contexto.
- Tabla de control documental con identificador, estado, versión, fecha y responsable.
- Secciones principales con encabezados `##` numerados.
- Subtemas con encabezados `###` y, cuando sea indispensable, `####`.
- Etiquetas de estado escritas como texto: `Idea`, `Borrador`, `En revisión`, `Aprobado` u `Obsoleto`.
- No usar emojis como viñetas ni como sustitutos de etiquetas formales.
- Mantener párrafos breves, vocabulario directo y tablas compactas.

La presentación debe ser sobria y funcional. La estética proviene de la consistencia, la jerarquía y la legibilidad, no de adornos.

### 5.3 Idioma y terminología

- Idioma documental predeterminado: español de México (`es-MX`).
- Usar términos en español siempre que sean claros y habituales.
- Cuando sea necesario conservar un término técnico en inglés, escribirlo en inglés la primera vez y explicar su significado si no es ampliamente conocido.
- Mantener una misma palabra para un mismo concepto. No alternar, por ejemplo, entre “lote”, “grupo” y “hato” como si fueran equivalentes si el sistema les da significados distintos.
- Las siglas deben desarrollarse en su primera aparición, salvo las de uso común para el público objetivo.
- Fechas en formato ISO 8601 (`AAAA-MM-DD`) dentro de metadatos, bitácoras y especificaciones. En prosa se pueden escribir de forma natural.
- Unidades con símbolo y magnitud explícitos (por ejemplo, `kg`, `L`, `°C`); no asumir unidades cuando puedan cambiar el significado.

## 6. Metadatos obligatorios

Todo documento oficial debe comenzar con un bloque YAML de metadatos. Se deben conservar los mismos nombres de campos.

```yaml
---
id: COR-DOC-003
title: Título del documento
type: product-specification
status: draft
version: 0.1.0
created: 2026-11-30
updated: 2026-11-30
owner: Producto Corral
language: es-MX
---
```

### 6.1 Campos

| Campo | Obligatorio | Descripción |
|---|---|---|
| `id` | Sí | Identificador estable del documento. |
| `title` | Sí | Título oficial. Debe coincidir con el encabezado principal. |
| `type` | Sí | Tipo de documento en `kebab-case`, por ejemplo `product-specification`, `architecture`, `process`, `research` o `governance-standard`. |
| `status` | Sí | Estado formal en inglés minúsculo: `idea`, `draft`, `in-review`, `approved` o `deprecated`. |
| `version` | Sí | Versión semántica `MAJOR.MINOR.PATCH`. |
| `created` | Sí | Fecha de creación. No cambia. |
| `updated` | Sí | Fecha de la última modificación sustantiva. |
| `owner` | Sí | Rol o equipo responsable; evitar nombres personales si no son necesarios. |
| `language` | Sí | Idioma, normalmente `es-MX`. |

Se pueden agregar campos opcionales como `reviewers`, `related`, `supersedes` o `superseded_by`, siempre que se mantenga su significado y no se utilicen de manera inconsistente.

## 7. Estados y ciclo de revisión

| Estado | Valor YAML | Uso |
|---|---|---|
| Idea | `idea` | Notas iniciales que todavía no constituyen una especificación. |
| Borrador | `draft` | Contenido en construcción, sujeto a cambios. |
| En revisión | `in-review` | Documento suficientemente completo para revisión formal. |
| Aprobado | `approved` | Referencia aceptada para orientar implementación o trabajo posterior. |
| Obsoleto | `deprecated` | Documento retirado o reemplazado; se conserva por trazabilidad. |

Reglas:

- Un documento no se considera aprobado solo porque esté escrito o almacenado en GitHub.
- Un documento `approved` debe tener responsable y alcance claros.
- Si una modificación cambia una decisión aprobada, se debe revisar el estado y registrar la decisión; no se debe esconder el cambio como una simple corrección editorial.
- Un documento obsoleto debe indicar cuál lo sustituye, si existe.

## 8. Versionado documental

Los documentos usan versionado semántico `MAJOR.MINOR.PATCH`, independiente de los números de versión de la aplicación.

| Componente | Cuándo incrementarlo | Ejemplo |
|---|---|---|
| `MAJOR` | Cambio incompatible o redefinición sustancial de alcance, conceptos, reglas o contratos aprobados. | `1.2.0` → `2.0.0` |
| `MINOR` | Nueva sección funcional, requisito o capacidad compatible con lo ya definido. | `1.2.0` → `1.3.0` |
| `PATCH` | Corrección editorial, aclaración o ajuste que no cambia el significado. | `1.2.0` → `1.2.1` |

Durante la definición inicial se utilizará `0.x.y`. La versión `1.0.0` representa la primera línea base aprobada del documento, no necesariamente la primera versión del producto.

La fecha `updated` cambia cuando cambia el contenido. No se incrementa la versión por cada corrección tipográfica si el equipo decide agruparlas, pero el historial Git debe conservar los cambios.

## 9. Estructura común de los documentos

Todos los documentos deben partir de la misma estructura base definida en la plantilla. Los encabezados principales son comunes para facilitar la navegación. El contenido interno se adapta al tipo de documento.

### 9.1 Secciones comunes obligatorias

1. **Resumen:** qué contiene el documento y cuál es su estado.
2. **Propósito:** por qué existe y qué resultado busca.
3. **Alcance:** qué cubre y qué queda fuera.
4. **Contexto:** problema, necesidad, antecedentes o situación actual.
5. **Principios y criterios:** principios del proyecto que condicionan el tema.
6. **Definiciones:** términos necesarios para evitar ambigüedad.
7. **Propuesta o especificación:** contenido central del documento.
8. **Reglas, flujos o comportamiento:** cómo debe funcionar; si no aplica, indicarlo.
9. **Datos, permisos y trazabilidad:** información involucrada, acceso y registro de cambios; adaptar o marcar como no aplicable.
10. **Excepciones y casos límite:** situaciones que pueden cambiar el comportamiento esperado.
11. **Criterios de aceptación:** condiciones observables para considerar cumplido lo definido.
12. **Dependencias e impactos:** relación con otros módulos, documentos o decisiones.
13. **Preguntas abiertas y supuestos:** asuntos que no deben darse por resueltos.
14. **Historial de cambios:** cambios relevantes de esta versión.
15. **Referencias y documentos relacionados:** fuentes y vínculos de contexto.

Una sección común no debe eliminarse silenciosamente. Si no aplica, debe conservarse y decir `No aplica en esta versión`, con una breve explicación cuando sea útil.

### 9.2 Secciones especializadas

Se pueden agregar subsecciones propias del tema, por ejemplo:

- Producto: perfiles, escenarios, requisitos funcionales y experiencia de usuario.
- Datos: entidades, atributos, relaciones, restricciones y ciclo de vida.
- Arquitectura: contexto, componentes, interfaces, despliegue y decisiones técnicas.
- Procesos: participantes, entradas, pasos, salidas, excepciones y responsables.
- Investigación: preguntas, metodología, fuentes, hallazgos, límites y conclusiones.

Las secciones especializadas se colocan dentro de la sección común que corresponda. Si requieren una estructura amplia, se pueden agregar después de las secciones comunes sin alterar el orden de estas.

## 10. Requisitos, reglas y criterios verificables

### 10.1 Redacción normativa

Usar estas expresiones de manera consistente:

- **DEBE / NO DEBE:** obligación o prohibición.
- **DEBERÍA / NO DEBERÍA:** recomendación fuerte; puede haber excepciones justificadas.
- **PUEDE:** capacidad opcional o permitida.

No usar estas expresiones como énfasis casual. Una obligación debe poder verificarse.

### 10.2 Identificación

- Requisitos funcionales: `COR-REQ-NNN`.
- Reglas de negocio: `COR-RULE-NNN`.
- Conceptos de datos: `COR-DATA-NNN`.
- Decisiones: `COR-DEC-NNN`.
- Preguntas abiertas: `COR-OPEN-NNN`.

Un identificador conserva su significado. Si un requisito se elimina, no se reutiliza su número; se marca como retirado y se explica el motivo.

### 10.3 Calidad de los requisitos

Cada requisito debe expresar, cuando aplique:

- quién necesita la capacidad;
- qué debe permitir o impedir el sistema;
- bajo qué condición;
- qué resultado observable se espera;
- qué validaciones, permisos o confirmaciones requiere.

Evitar requisitos que solo describan una solución tecnológica cuando todavía se está definiendo el problema. Evitar palabras imprecisas como “rápido”, “fácil”, “inteligente” o “seguro” sin un criterio verificable.

## 11. Fuentes, evidencia y supuestos

- Distinguir información confirmada de hipótesis y propuestas.
- Para afirmaciones externas relevantes, registrar fuente, título, entidad responsable y fecha de consulta; agregar enlace cuando esté disponible.
- No presentar una estimación como dato oficial ni una integración como disponible sin evidencia.
- Si un dato está pendiente de validación, marcarlo como supuesto o pregunta abierta.
- Cuando una fuente cambie o deje de estar disponible, actualizar la referencia sin borrar el contexto de la decisión tomada.

## 12. Trazabilidad y decisiones

Las decisiones con impacto transversal deben registrarse en el documento correspondiente o en un registro de decisiones dedicado. Un registro de decisión debe incluir como mínimo: contexto, decisión, alternativas consideradas, justificación, consecuencias y estado.

No depender de mensajes de chat como único registro de una decisión aprobada. Las conversaciones pueden ser el origen de una idea, pero la versión vigente debe quedar reflejada en el repositorio.

Los documentos deben enlazarse entre sí mediante rutas relativas. Evitar duplicar párrafos extensos; resumir la relación y apuntar al documento fuente.

## 13. Revisión antes de integrar cambios

Antes de aceptar una modificación documental, comprobar:

- [ ] El documento conserva su ID y metadatos correctos.
- [ ] El título coincide con el encabezado principal.
- [ ] El estado y la versión representan el nivel real de aprobación.
- [ ] Se respetó la estructura común y el orden de secciones.
- [ ] Los términos se usan consistentemente.
- [ ] Los requisitos y reglas relevantes tienen identificadores estables.
- [ ] Se separaron hechos, propuestas, supuestos y preguntas abiertas.
- [ ] Los enlaces relativos funcionan y el índice está actualizado.
- [ ] Los cambios relevantes aparecen en el historial del documento.
- [ ] No se introdujeron decisiones técnicas, comerciales o regulatorias sin evidencia o justificación.

## 14. Historial de cambios

| Versión | Fecha | Responsable | Descripción |
|---|---|---|---|
| 1.0.0 | 2026-11-30 | Producto Corral | Primera versión aprobada del estándar documental. |

## 15. Referencias y documentos relacionados

- [Índice de documentación](README.md)
- [Plantilla general de documentos](plantillas/plantilla-documento.md)
- [Documento 03: Gestión ganadera y ficha integral del animal](03-gestion-ganadera-y-ficha-integral-del-animal.md)
