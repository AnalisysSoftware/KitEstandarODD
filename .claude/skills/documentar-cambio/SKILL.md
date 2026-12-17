---
name: documentar-cambio
description: Crea, actualiza, retoma o cierra el documento de un cambio en odd/tasks. Usala siempre, aunque la persona no la pida, antes de la primera edición de código de un cambio grande (pantalla o funcionalidad nueva, cambio en la base de datos, integración externa, refactor, o bug que toca varias partes; en la duda, es grande), cuando cambia un requisito, al retomar un cambio en otra conversación y al terminarlo.
---

# Documentar un cambio

Si tu herramienta ya sigue ODD (Gentle-AI o Gentle Shell), usá su documento y aplicá además el paso "Cerrar".

## Crear
Creá `odd/tasks/<nombre-en-kebab-case>.md` a partir de `odd/PLANTILLA.md`, con este orden:

1. Encabezado de 1 o 2 líneas: objetivo, rama (el mismo nombre que el documento) y cómo se prueba.
2. `## Specs`: requisitos `S1`, `S2`... con criterio de aceptación y cómo se comprueba. Copiá textual los mensajes, comandos y ejemplos que dio la persona. No agregues requisitos; lo que supongas, marcalo como supuesto.
3. `## Tasks`: una línea por tarea `T1`, `T2`..., con su `S#`, quién la hace, estado y evidencia o commit.
4. `## Log`: `L1` es el pedido original textual. Después, correcciones con fecha, motivos y resultados.

## Mientras se desarrolla
- Editá solo las líneas que cambian; no reescribas el archivo entero.
- Si cambia un requisito: anotalo en el `Log`, corregí su `S#` y reabrí las tareas afectadas.
- Estados: pendiente, en curso, hecha, bloqueada (con qué espera) o descartada (con el motivo).

## Retomar
Leé el documento completo y compará con el código antes de seguir. No confíes en lo que recuerdes de otra conversación.

## Cerrar
1. Comprobá cada `S#` y anotá el resultado en el `Log`.
2. Actualizá `docs/sistema/<módulo>.md` para que describa el comportamiento que quedó, sin historia del cambio. Si no existe, crealo con `docs/sistema/PLANTILLA.md`.
3. Si hubo una decisión duradera, usá `registrar-decision`.
4. Respondé la lista de cierre de `AGENTS.md` e informá lo que falló o quedó pendiente.
