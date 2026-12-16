---
name: registrar-decision
description: Registra una decisión técnica en docs/decisiones. Usar cuando se elige arquitectura, librería, modelo de datos, integración o convención que afecta a más de un cambio o es costosa de revertir.
---

# Registrar una decisión

1. Revisá `docs/decisiones/` para no duplicar ni contradecir una decisión vigente.
2. Copiá `docs/decisiones/PLANTILLA.md` a `docs/decisiones/AAAA-MM-DD-titulo-corto.md`.
3. Completalo con lo que dijo la persona y lo que muestra el código. Si falta el motivo o las alternativas, preguntá; no los inventes.
4. Si reemplaza a otra decisión, cambiá el estado de la anterior a "Reemplazada por <archivo>". No la borres ni reescribas su contenido.
5. Anotá en el `## Log` del documento del cambio el enlace a la decisión, si hay uno.
