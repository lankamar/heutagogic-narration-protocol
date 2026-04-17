# CHANGELOG

Todos los cambios notables al proyecto **Heutagogic Narration Protocol (HNP)** serán documentados en este archivo.

## [v2.0.0] - 2026-04-17
### Añadido
- **Estructura fija de ejecución en 5 bloques**: Integración de los bloques formales obligatorios (🧠 PENSAMIENTO, ⚙️ ACCIÓN, 🔀 DELEGACIÓN, ⚠️ RIESGO EVITADO, 🔄 PUNTO DE RECALIBRACIÓN).
- **Sub-Reglas Tácticas**: Especificaciones precisas para situaciones sin delegación ("Acción directa — sin subagente") y manejos de riegos vacíos.
- **Limitación Documentada de CoT Nativo**: Documentado explícitamente que la capa basal de pensamiento de los LLM orquestadores (la que obedece al System Prompt del workspace) mantiene inercia hacia el inglés, marcando al HNP como la capa de proyección estructurada consiente traducida.
- **Regla absoluta de Activación**: Ajuste heurístico donde el protocolo se ejecuta "SIEMPRE, en toda respuesta sin excepción".

### Cambiado
- **Refinamiento Teórico**: Ampliación del problema de "Role Boundary Leakage" hacia su definición empíricamente certera detectada por el usuario: **Role Inversion** (Inversión absoluta de roles entre Agente y Usuario por asimilación errónea de identidad).

## [v1.0.0] - 2026-04-17 (Horas antes)
### Añadido
- Concepto basal emergente originado entre Lankamar y Antigravity.
- Identificación de los 4 procesos pilares: Heutagogía, Aprendizaje Vicario, Doble Bucle y XAI.
- Establecimiento fundamental del usuario como "Observador Contextualizado".
- Generación de las primeras directrices (anti-patrones) a evitar por el LLM.
