# Corral

> Asistente inteligente para la gestión integral de ranchos ganaderos.

Corral busca ayudar a los productores a registrar, consultar y organizar la operación de su rancho mediante una experiencia sencilla, principalmente conversacional, y con información estructurada, trazable y útil para tomar decisiones.

Este repositorio concentra la documentación de producto, procesos, reglas de negocio, datos, arquitectura y operación del proyecto. La documentación se mantiene en Markdown para facilitar su lectura, revisión y versionado mediante Git.

## Cómo empezar

1. Lee el [Estándar documental](docs/00-estandar-documental.md). Es la referencia obligatoria para crear o modificar cualquier documento.
2. Usa la [plantilla de documento](docs/plantillas/plantilla-documento.md) como punto de partida.
3. Consulta el [Documento 03: Gestión ganadera y ficha integral del animal](docs/03-gestion-ganadera-y-ficha-integral-del-animal.md), primera especificación funcional desarrollada bajo ese estándar.
4. Revisa el [índice de documentación](docs/README.md) para conocer el contenido y el estado de cada documento.
5. Para solicitar trabajo a un agente, comparte el [contexto del proyecto y la guía de prompts](docs/15-contexto-y-guia-de-prompts-para-agentes.md) junto con un prompt específico y los documentos fuente pertinentes.

## Principios del proyecto

- Resolver problemas reales del productor y facilitar su trabajo.
- Mantener una versión gratuita que sea útil por sí misma.
- No bloquear artificialmente funciones esenciales para forzar una suscripción.
- Diseñar para las condiciones reales del campo, incluida la conectividad limitada.
- Dar prioridad a la calidad, trazabilidad y privacidad de los datos.
- Usar IA como asistente controlado: interpretar y proponer acciones estructuradas, no inventar información ni ejecutar operaciones sensibles sin autorización.
- Introducir complejidad únicamente cuando aporte valor verificable.

## Estado de la documentación

El proyecto se encuentra en etapa de definición. Los documentos marcados como `Borrador` describen propuestas de trabajo y no deben interpretarse como decisiones técnicas o comerciales aprobadas, salvo que una sección lo indique expresamente.

## Contribuciones y cambios

Antes de modificar documentación, consulta el estándar documental. Los cambios deben ser claros, acotados y trazables. Las decisiones que afecten arquitectura, alcance, seguridad, datos, modelo comercial o experiencia del productor deben quedar registradas en el documento correspondiente o en un registro de decisiones.
