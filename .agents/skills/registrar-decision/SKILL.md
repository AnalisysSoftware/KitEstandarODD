---
name: registrar-decision
description: Registra una decisión técnica en docs/decisiones. Usala siempre, aunque la persona no la pida, cuando se confirma la elección de lenguaje, framework, librería, base de datos o modelo de datos, autenticación, hosting o despliegue, una integración externa, una arquitectura o una convención de código; también cuando se descarta o reemplaza una decisión anterior. No la uses para detalles que solo afectan a un cambio.
---

# Registrar una decisión

1. Revisá `docs/decisiones/` para no duplicar ni contradecir una decisión vigente.
2. Copiá `docs/decisiones/PLANTILLA.md` a `docs/decisiones/AAAA-MM-DD-titulo-corto.md`.
3. Completalo con lo que dijo la persona y lo que muestra el código. Si falta el motivo o las alternativas, preguntá; no los inventes.
4. Si reemplaza a otra decisión, cambiá el estado de la anterior a "Reemplazada por <archivo>". No la borres ni reescribas su contenido.
5. Anotá en el `## Log` del documento del cambio el enlace a la decisión, si hay uno.
