# KitEstandarODD

Kit de desarrollo agéntico para equipos de trabajo bajo la metodología Organic Driven Development (ODD).

Define una forma común de documentar, sin importar qué agente de código use cada persona, aunque lo cambie con el tiempo. Cada integrante puede llevar un cambio de punta a punta sin esperar la aprobación de otro.

> Este repositorio es la **fuente del estándar**. No se desarrolla dentro de él: su contenido se copia a cada proyecto.

## Supuestos

La metodología parte de estas condiciones en cada proyecto:

- El repositorio está en GitHub y el agente de código tiene acceso para abrir y mergear PRs.
- La rama principal se llama `main`.
- En cada repositorio trabajan dos o más personas.
- Cada persona usa un agente de código que lee `AGENTS.md` y carga skills.

## Qué contiene

| Ruta | Para qué sirve | ¿Se copia al proyecto? |
|---|---|---|
| `AGENTS.md` | Reglas que sigue cualquier agente | Sí |
| `.agents/skills/` | Skills `documentar-cambio` y `registrar-decision` | Sí |
| `.claude/skills/` | Las mismas skills, para Claude Code | Sí, si alguien lo usa |
| `docs/GUIA-EQUIPO.md` | Guía de uso diario | Sí |
| `docs/producto.md` | Plantilla: qué es el producto, alcance y arquitectura | Sí |
| `docs/sistema/` | Cómo se comporta hoy cada módulo | Sí |
| `docs/decisiones/` | Decisiones que duran más que un cambio | Sí |
| `odd/PLANTILLA.md` | Plantilla del documento de cambio | Sí |
| `odd/tasks/` | Un documento por cada cambio grande | Sí |
| `README.md` | Este archivo | No |

## Cómo funciona

- **Cambio chico** (se puede retomar solo con el pedido y `git diff`): no lleva documento.
- **Cambio grande:** antes de programar, el agente crea `odd/tasks/<nombre>.md` con specs, tareas y bitácora.
- **Al cerrar:** se actualiza `docs/sistema/` si cambió el comportamiento, también en cambios chicos.
- **Sincronización:** cada tarea empieza con el repositorio actualizado y termina con un push: los cambios chicos a `main` y los grandes a su rama.
- **Ramas:** los cambios chicos van directo a `main`; cada cambio grande va en su propia rama y se integra con un PR sin aprobación, solo para dejar registro.
- **Producto y decisiones:** el agente los documenta solo, a medida que se confirman en la conversación.

No hace falta instalar ninguna herramienta adicional ni esperar la aprobación de otra persona.

## Implementación

### 1. Obtener el kit

Descargarlo o clonarlo desde `https://github.com/AnalisysSoftware/KitEstandarODD`, según convenga. Para descargarlo, usar en GitHub el botón **Code → Download ZIP** y descomprimir el archivo.

### 2. Copiar el kit al proyecto

1. Abrir en el Explorador de Windows la carpeta del kit y la carpeta del proyecto.
2. En la carpeta del kit, seleccionar solo estos elementos: `.agents`, `.claude`, `docs`, `odd` y `AGENTS.md`.
3. Copiarlos (Ctrl + C) y pegarlos (Ctrl + V) en la raíz de la carpeta del proyecto.
4. Si Windows avisa que ya hay archivos con el mismo nombre, elegir **Omitir estos archivos**. No elegir **Reemplazar**, porque se perdería el contenido del proyecto.

No copiar `README.md` ni la carpeta `.git`: pertenecen al repositorio del kit.

Después, seguir **A** o **B** según el caso.

### A. Desarrollo nuevo

1. Crear el repositorio del proyecto, clonarlo y copiar el kit (sección "2. Copiar el kit al proyecto").
2. Abrirlo con el agente de código y, si la herramienta lo pide, marcar el proyecto como confiable.
3. Contarle al agente la idea con tus propias palabras y conversar sobre ella. A medida que se confirman cosas, el agente arma la definición del producto y registra las decisiones por su cuenta.
4. Pedir las funcionalidades de a una.
5. Revisar lo que el agente documentó y subirlo junto con el código.

### B. Desarrollo en curso

1. Copiar el kit (sección "2. Copiar el kit al proyecto").
2. Si el proyecto **ya tenía `AGENTS.md`**, no se reemplazó: agregarle las secciones "Cómo trabajamos", "Ramas y merge", "Producto y decisiones", "Dónde va cada cosa" y "Reglas" del `AGENTS.md` del kit, y resolver las instrucciones que se contradigan.
3. Si tiene `CLAUDE.md`, pasar su contenido a `AGENTS.md` y borrarlo. Si hay que conservarlo, su primera línea debe ser `@AGENTS.md`.
4. Abrir el proyecto con el agente y pedirle que lo conozca, sin modificar código. Con eso completa por su cuenta la definición del producto, que conviene **revisar**.
5. Si hay una funcionalidad a medio hacer, contarle qué se está haciendo y qué falta. El agente la documenta antes de continuar y sigue en la rama donde ya estaba.
6. Subir los cambios a `main`.

**No documentar todo el sistema de una vez.** `docs/sistema/` crece a medida que se toca cada módulo.

## Comprobar que funciona

Preguntarle al agente en el proyecto:

> ¿Qué reglas tiene este proyecto y qué skills ves? No modifiques nada.

Debe mencionar la diferencia entre cambios chicos y grandes, que sincroniza el repositorio y declara el tamaño antes de programar, que los cambios grandes van en su propia rama, que documenta el producto y las decisiones mientras conversan, y las skills `documentar-cambio` y `registrar-decision`.

## Uso diario

Ver [`docs/GUIA-EQUIPO.md`](docs/GUIA-EQUIPO.md).

## Cambios en el estándar

Los cambios se proponen y se hacen en este repositorio. Las skills están duplicadas en `.agents/skills/` y `.claude/skills/`: hay que actualizar las dos.

Como al copiar se omiten los archivos existentes, para actualizar un proyecto que ya tiene el kit hay que comparar los archivos modificados y aplicar los cambios a mano.
