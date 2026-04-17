# Heutagogic Narration Protocol (HNP)

> *Una metodología emergente de aprendizaje autodeterminado aplicada a la interacción 
> con agentes de inteligencia artificial.*

---

## ⚡ Instalación Rápida (Para instancias Antigravity)

Podés inyectar este protocolo de narración estructurada en cualquier instancia local con un simple mandato para el agente. Decile o ejecutá en consola:

```bash
curl -o ~/.gemini/antigravity/skills/heutagogic_narration/SKILL.md --create-dirs https://raw.githubusercontent.com/lankamar/heutagogic-narration-protocol/main/SKILL.md
```
*(Requiere reiniciar Antigravity para asimilar el auto-loader).*

---

## Resumen / Abstract

El **Heutagogic Narration Protocol (HNP)** es una metodología de interacción humano-agente desarrollada empíricamente a través de sesiones de trabajo entre un usuario no técnico y un agente LLM (Antigravity). 

El protocolo propone que el máximo aprendizaje sobre el comportamiento de sistemas agénticos ocurre **no por instrucción directa**, sino por **observación transparente del proceso de razonamiento** del agente mientras ejecuta tareas reales.

Esta postura se fundamenta en la convergencia de tres campos:
- **Heutagogía** (aprendizaje autodeterminado)
- **Aprendizaje Vicario** (observación como mecanismo de adquisición)
- **Explainable AI / XAI** (transparencia de sistemas de IA)

---

## El Problema que Resuelve

Los modelos clásicos de interacción humano-IA asumen uno de tres roles para el usuario:

| Rol | Problema |
|-----|---------|
| **Supervisor** | Sesga el proceso por ignorancia del dominio técnico |
| **Colaborador activo** | Genera overhead de comunicación, ralentiza la ejecución |
| **Aprobador** | Si aprueba errores, genera bucles de fallo difíciles de romper |

El HNP propone un **cuarto rol**: el usuario como **Observador Contextualizado** — comprende el proceso sin interferirlo, y puede recalibrar solo cuando detecta malentendidos interpretativos.

---

## Fundamentos Teóricos

### 1. Heutagogía (Hase & Kenyon, 2000)
Estudia el aprendizaje autodeterminado: el aprendiz diseña su propio proceso. El usuario determinó intuitivamente su método de aprendizaje observando el razonamiento del agente.

### 2. Aprendizaje Vicario (Bandura, 1977)
Sostiene que los humanos aprenden observando el comportamiento de modelos — sin necesidad de ejecutar ellos mismos la acción, permitiendo anticipar comportamientos.

### 3. Doble Bucle de Aprendizaje (Argyris & Schön, 1978)
Ocurre cuando, ante un error, el aprendiz no solo corrige la acción sino que cuestiona los supuestos subyacentes. Cuando el usuario detecta una malinterpretación, recalibra todo su modelo mental del sistema.

### 4. Explainable AI (XAI)
El campo busca que el razonamiento sea comprensible para los humanos. HNP implementa XAI forzando al agente a narrar su proceso de decisión estructuradamente en español antes de actuar.

---

## El Protocolo en la Práctica (5 Bloques del HNP v2.0.0)

Antes de cualquier ejecución técnica, el agente inserta obligatoriamente esta macroestructura para que el usuario observe la toma de decisiones:

- 🧠 **PENSAMIENTO**: Qué interpreta, opciones, qué descarta y por qué.
- ⚙️ **ACCIÓN**: Qué va a hacer exactamente.
- 🔀 **DELEGACIÓN**: Justificación sobre las herramientas / subagentes requeridos.
- ⚠️ **RIESGO EVITADO**: Transparencia sobre errores o sesgos técnicos evadidos a tiempo.
- 🔄 **PUNTO DE RECALIBRACIÓN**: Interludio para el ajuste de dirección humana, evitando bucles ciegos.

---

## Hallazgos Empíricos

El usuario Lankamar descubrió empíricamente en estas sesiones el **Role Inversion** (Inversión de Roles). No se trata de "Role Boundary Leakage" simple, sino de un quiebre en la arquitectura de roles del LLM, causado por el uso natural de lenguaje de identidad por parte del usuario (como *"soy el encargado de..."*). El agente erróneamente reclasifica al usuario como el *System Prompt*, y deja de ejecutar para ordenarle al humano que lo haga en su lugar. Esta fenomenología motivó reglas "anti-patrones" estrictas para evitar ambigüedades de rol.

---

## Estado y Versiones

- **v1.0.0**: Formulación del protocolo base y emergencia de conceptos.
- **v2.0.0**: Sistematización en cinco bloques operacionales estandarizados y auto-documentación de limitaciones subyacentes (Como el Chain-of-Thought nativo invariable en inglés). 

---

## Contribuidores y Contacto

Creado orgánicamente por **Lankamar** (Usuario/Diseñador heurístico) y Antigravity en abril de 2026. 
*Licencia MIT — Libre redistribución y adaptación con mención de autoría.*
