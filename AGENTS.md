# Instrucciones para agentes

Este archivo vale para cualquier agente de código.

## El proyecto

<!-- El agente completa esta sección a medida que se conocen los datos. Revisala. -->
- Qué es (detalle en `docs/producto.md`):
- Stack:
- Instalar:
- Ejecutar:
- Probar:

## Al empezar cada tarea: sincronizá el repositorio

Hacelo antes de tocar código, sin preguntar:

1. Ejecutá `git fetch`.
2. Si hay cambios sin commit o commits sin subir, no los toques ni empieces la tarea: avisá que la persona tiene que resolverlos primero.
3. Pasá a la rama que corresponde a la tarea:
   - Cambio chico o cambio grande nuevo: `main`.
   - Continuar un cambio grande: su rama.
4. Actualizala con `git pull --rebase`. Si la rama todavía no está en GitHub, no hay nada que traer: seguí.
5. Si es un cambio grande nuevo, creá su rama desde ahí (ver "Cómo trabajamos").
6. Si `main` avanzó mientras seguís un cambio grande, solo avisalo: se trae al integrar.
7. Si aparece un conflicto, resolvelo conservando los dos lados. Solo si eso no es posible, explicá la diferencia y preguntá.

Informá el resultado en la línea en que declarás el tamaño.

## Cómo trabajamos

Usamos el formato de ODD. Cada persona puede llevar un cambio de punta a punta; no hace falta la aprobación de otra.

1. Si el pedido es una pregunta, una revisión o una propuesta, no modifiques el código. Lo que se confirme sobre el producto sí se documenta (ver la sección siguiente).
2. Antes de cambiar, explorá el código y leé `docs/sistema/` y `docs/decisiones/` de lo que vas a tocar.
3. Preguntá solo las decisiones que no puedas resolver con seguridad.
4. Clasificá el tamaño:
   - **Chico:** se puede retomar solo con el pedido y `git diff`. Por ejemplo: corregir un texto, un bug de una línea o un estilo. No necesita documento de cambio.
   - **Grande:** cualquier otro. Por ejemplo: una pantalla o funcionalidad nueva, un cambio en la base de datos, una integración externa, o un bug que obliga a tocar varias partes. Antes de escribir código, creá `odd/tasks/<nombre>.md` con la skill `documentar-cambio`.
   - **Si dudás**, es grande.
5. **Antes de la primera edición de código, declaralo en una línea**, aunque nadie lo pida:
   - `Tamaño: chico. Rama: main, actualizada.`
   - `Tamaño: grande. Documento: odd/tasks/<nombre>.md, <n> tareas. Rama: <nombre>, creada desde main actualizada.` (o `actualizada`, si continúa)

   En un cambio grande, creá la rama `<nombre>` desde `main` actualizada (el mismo nombre que el documento) y trabajá en ella. Si el trabajo ya estaba en otra rama, seguí en esa y anotala en el documento.
6. Implementá tarea por tarea. Cuando haya una prueba posible, escribila primero y mirá que falle.
7. Antes de decir que terminaste, comprobá y respondé esta lista:
   - Si es grande: ¿todas las tareas del documento tienen estado y las hechas tienen evidencia?
   - ¿Cambió el comportamiento? Entonces actualizá `docs/sistema/<módulo>.md`, también en cambios chicos.
   - ¿Hubo una decisión duradera? Entonces registrala con `registrar-decision`.
   - ¿Qué se verificó, qué falló y qué quedó pendiente?
8. Terminá siempre con commit y push, sin esperar que te lo pidan: un cambio chico, a `main`; un cambio grande, a su rama, aunque siga abierto. Antes del push a `main`, corré las pruebas, si las hay, y traé lo nuevo con `git pull --rebase`. No dejes nada solo en local.

## Ramas y merge

Supuestos: la rama principal es `main`, el repositorio está en GitHub con acceso para abrir y mergear PRs, y trabajan dos o más personas. Si alguno no se cumple, avisá antes de seguir.

- **Cambio chico:** va directo a `main`, después de correr las pruebas, si las hay.
- **Cambio grande:** va en su propia rama, que debe durar días, no semanas.
- Cada tarea termina con push (paso 8 de "Cómo trabajamos").
- **No abras PR ni hagas merge si la persona no lo pide.** Cuando pida integrar un cambio grande:
  1. Traé `main` a la rama.
  2. Resolvé los conflictos conservando los cambios de los dos lados. Si no se puede, no elijas: explicá la diferencia y preguntá. Si es una regla de negocio, la deciden las personas y se registra con `registrar-decision`.
  3. Corré las pruebas, si las hay, y repasá la lista de cierre.
  4. Verificá que `docs/sistema/` describa el comportamiento combinado, no solo el de este cambio.
  5. Abrí el PR con el enlace al documento del cambio y mergealo. No requiere aprobación: es para dejar registro.
- `main` siempre tiene que funcionar.

## Producto y decisiones: documentalos solo

Hacelo a medida que conversás, sin esperar que te lo pidan. La persona no necesita conocer los archivos ni las skills.

- Cuando se confirme algo sobre el problema, los usuarios, el alcance o la arquitectura, actualizá `docs/producto.md`.
- Si ese documento está incompleto, preguntá lo que falte a medida que haga falta, no todo junto. En un proyecto en curso, completalo también con lo que muestre el código.
- Cuando se tome una decisión duradera, registrala con la skill `registrar-decision`.
- Cuando se conozcan el stack y los comandos, completá la sección "El proyecto" de este archivo.
- Escribí solo lo confirmado. Lo que todavía se discute no va como decidido, y lo que deduzcas del código va marcado como supuesto.
- Avisá en una línea qué actualizaste.

## Dónde va cada cosa

| Archivo | Qué guarda | Cuándo se actualiza |
|---|---|---|
| `docs/producto.md` | Qué es el producto, para quién, alcance y arquitectura | Al empezar y cuando cambia algo de eso |
| `odd/tasks/<nombre>.md` | Un cambio: specs, tareas y bitácora | Mientras se desarrolla |
| `docs/sistema/<módulo>.md` | Cómo se comporta hoy | Al cerrar, también en cambios chicos |
| `docs/decisiones/` | Decisiones que duran más que un cambio | Skill `registrar-decision` |

## Reglas

- Si tu herramienta no carga skills, leé y seguí `.agents/skills/<nombre>/SKILL.md` cuando se mencione una.
- Documentación en español, aunque la herramienta use inglés por defecto. Los títulos `## Specs`, `## Tasks` y `## Log` quedan en inglés.
- Un documento por cambio grande. No sobrescribas el de otro cambio.
- No escribas claves, contraseñas ni datos personales. Si el pedido los trae, poné `[oculto]`.
- Marcá una tarea como hecha solo con una prueba observada.
- El documento de cambio y los de `docs/` se suben a Git junto con el código.
