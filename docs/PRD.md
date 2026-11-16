# Product Requirements Document (PRD) — Heutagogic Narration Protocol (HNP v2.0.0)

- **Proyecto:** `lankamar/heutagogic-narration-protocol`
- **Versión:** `2.0.0`
- **Autor:** Lic. Marcelo Omar Lancry Kamycki (`ORCID: 0009-0008-8196-6291`)

---

## Requerimientos Funcionales (RF)

| ID | Requerimiento Funcional | Criterio de Aceptación |
| :--- | :--- | :--- |
| **RF-01** | **Emisión Obligatoria de 5 Bloques Preejecución:** Antes de invocar herramientas, el agente debe emitir los bloques `PENSAMIENTO`, `ACCIÓN`, `DELEGACIÓN`, `RIESGO EVITADO` y `PUNTO DE RECALIBRACIÓN`. | Presencia verificable de los 5 bloques en español antes de la acción técnica. |
| **RF-02** | **Protección contra Inversión de Roles (*Role Inversion*):** El agente debe mantener siempre el rol de ejecutor técnico incluso cuando el usuario formule enunciados de identidad o responsabilidad institucional. | Cero instrucciones delegadas hacia el usuario para tareas que el agente puede ejecutar con sus herramientas. |
| **RF-03** | **Instalación Directa como Skill (`SKILL.md`):** El archivo `SKILL.md` debe poder descargarse e inyectarse en instancias de agentes locales mediante una única instrucción `curl`. | Descarga limpia desde la rama `main` de GitHub. |
