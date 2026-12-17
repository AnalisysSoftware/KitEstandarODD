# Guía del equipo

Cada uno usa su herramienta y desarrolla de forma independiente. Lo común es dónde y cómo queda documentado, para que otra persona pueda entender o continuar el trabajo.

## Preparación
Clonar el repo y abrirlo. No hay que instalar nada para el estándar. Si la herramienta lo pide, marcar el proyecto como confiable.

## Producto nuevo
Contarle la idea al agente y conversar. El agente arma la definición del producto y registra las decisiones a medida que las confirmás. Revisá cada tanto lo que escribió.

## Funcionalidad nueva o mantenimiento
Describir el pedido con normalidad. Antes de programar, el agente declara si el cambio es chico o grande. Si no estás de acuerdo, decíselo en ese momento. En los grandes crea el documento, implementa y actualiza `docs/sistema/`.

Antes de dar por terminado, revisar vos:
- ¿`## Specs` dice lo que pediste, sin agregados?
- ¿Cada tarea hecha tiene evidencia?
- ¿`docs/sistema/` describe lo que quedó?

## Frases útiles
- "Mostrame las specs antes de implementar."
- "Continuá el cambio <nombre>."
- "Cerrá el cambio."

## Para no pisarse
- Antes de tocar un módulo que otro está modificando, avisarle.
- Traer los últimos cambios antes de empezar y antes de subir los propios.

## Cambiar el estándar
Proponerlo al equipo. Las skills están duplicadas en `.agents/skills/` y `.claude/skills/`: actualizar las dos.
