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
- "Cerrá el cambio." (verifica y documenta)
- "Integrá el cambio." (trae `main`, resuelve conflictos y mergea con un PR)

## Ramas y merge
Siempre trabajan dos o más personas en cada repositorio. La rama principal es `main` y GitHub está conectado al agente.

**Cambio chico:** directo a `main`, después de correr las pruebas, si las hay.

**Cambio grande:**
1. Al declararlo grande, el agente crea la rama con el nombre del documento (`odd/tasks/login-google.md` → `login-google`).
2. Ramas cortas: días, no semanas.
3. Para cerrar, pedirle al agente "integrá el cambio". El agente:
   1. Trae `main` a la rama.
   2. Resuelve los conflictos conservando los dos lados. Si no puede, explica la diferencia y pregunta. Si es una regla de negocio, la deciden las personas involucradas y se registra la decisión.
   3. Corre las pruebas, si las hay, y repasa la lista de cierre.
   4. Verifica que `docs/sistema/` describa el comportamiento combinado.
4. Abre el PR con el enlace al documento y lo mergea. No requiere aprobación: es para dejar registro.

**Al empezar cada tarea** el agente sincroniza solo: trae lo nuevo de GitHub y se ubica en la rama correcta. Si encuentra cambios locales sin subir, no empieza: cada uno los resuelve por su cuenta.

**Al terminar cada tarea** el agente hace commit y push: un cambio chico, a `main`; un cambio grande, a su rama. Nada queda solo en la computadora.

**Siempre:**
- `main` tiene que funcionar.
- El agente no abre PR ni hace merge si no se lo piden.
- Antes de tocar un módulo que otro está modificando, avisarle.

## Cambiar el estándar
Proponerlo al equipo. Las skills están duplicadas en `.agents/skills/` y `.claude/skills/`: actualizar las dos.
