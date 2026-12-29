# TrustGuard for Agents

[![Licencia: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Versión](https://img.shields.io/badge/version-0.1-blue.svg)
![UNKNOWN? → fail closed](https://img.shields.io/badge/UNKNOWN%3F_%E2%86%92_fail_closed-red)

**¡Bienvenido!** Si tu agente de IA instala herramientas, paquetes o
modelos en tu nombre, TrustGuard te ofrece una forma sencilla y
auditable de decidir qué entra — y qué se queda fuera. Empieza con la
[guía rápida](#quickstart) más abajo, lee las reglas completas en
[`SPEC.md`](SPEC.md) y adapta el procedimiento a tu propia
configuración. TrustGuard es gratuito y de código abierto bajo la
[licencia MIT](LICENSE).

Un procedimiento de puerta de seguridad fail-closed para
configuraciones de agentes de IA que instalan herramientas, paquetes
y modelos de terceros.

**Idiomas:** [English](README.md) | [Deutsch](README.de.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | **Español** | [Português](README.pt.md) | [Français](README.fr.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

## El problema

Los agentes de IA instalan cada vez más software en nombre de sus
operadores: herramientas de repositorios, paquetes de registros,
pesos de modelos de hubs — a menudo con poco más que un vistazo
rápido a un README. Una sola ejecución de un escáner no es un
procedimiento de aprobación, y «sin hallazgos» no es lo mismo que
«comprobado y seguro».

## La idea

TrustGuard es un **procedimiento**, no un framework ni una pieza de
software. Cada artefacto externo — una herramienta, un repositorio,
un paquete, un modelo local — pasa por un conjunto fijo de etapas
**antes** de ser instalado o ejecutado. Cada etapa produce uno de
cuatro veredictos:

| Veredicto | Significado |
|---|---|
| **PASS** | Todas las etapas obligatorias se ejecutaron, no hay hallazgos críticos abiertos, evidencia documentada. |
| **WARN** | Hallazgos o lagunas con un riesgo limitado y explícitamente nombrado. Usar solo con la aprobación explícita del propietario. |
| **BLOCKED** | Sin licencia, una vulnerabilidad crítica alcanzable, exfiltración de datos sin explicación, una comprobación de riesgo de ejecución fallida — o el propietario dice que no. |
| **UNKNOWN** | Una etapa no se ejecutó, faltaba una herramienta o la fuente no pudo verificarse. |

Tres reglas mantienen unido todo el conjunto:

1. **UNKNOWN es fail-closed.** Nunca se convierte silenciosamente
   en PASS.
2. **El peor estado relevante de una sola etapa decide el veredicto
   global.** Un buen resultado en una etapa nunca borra un BLOCKED
   o un UNKNOWN en otra.
3. **WARN requiere una decisión humana.** Solo el propietario puede
   aprobar un WARN — y una aprobación nunca levanta un BLOCKED ni
   un UNKNOWN.

Cada ejecución de la puerta queda **registrada**: qué se comprobó,
qué versión y hash, cuándo, los resultados por etapa, el veredicto
global y quién lo comprobó.

TrustGuard no sustituye a los escáneres. Orquesta los escáneres de
código abierto existentes y la aprobación humana en un único
procedimiento de decisión auditable.

## Contenido del repositorio

- **`SPEC.md`** — la especificación completa de la puerta: etapas
  0–8, lógica de veredictos, reglas de decisión, requisitos de
  registro, escalado.
- **`templates/adoption-prompt.md`** — una plantilla de prompt para
  copiar y pegar que permite a un segundo agente (o a un agente
  revisor) adoptar la misma puerta en su propio entorno.
- **`templates/gate-log-template.md`** — una plantilla de registro
  vacía para anotar las ejecuciones de la puerta.
- **`examples/synthetic-run.md`** — un ejemplo de ejecución de la
  puerta completamente ficticio, para que puedas ver el formato
  antes de tu primera ejecución real.
- **`LICENSE`** — MIT.

## Quickstart

1. **Lee `SPEC.md`** y decide qué etapas son obligatorias para cada
   clase de artefacto en tu entorno (herramienta, paquete, modelo).
2. **Haz un inventario** de tu entorno: sistema operativo,
   runtimes, escáneres ya disponibles, software ya instalado. Todo
   lo que no puedas verificar empieza como UNKNOWN.
3. **Crea un registro de puerta** usando
   `templates/gate-log-template.md`, en el registro que utilice tu
   configuración.
4. **Verifica tu configuración de escáner** con un ejemplo
   sintético deliberadamente vulnerable antes de confiar en ella
   con candidatos reales.
5. **Ejecuta la puerta sobre todo lo nuevo**, sin excepción —
   incluido cualquier escáner que quieras instalar para ejecutar
   la propia puerta.

Para extender la puerta a otro agente de tu configuración, entrégale
`templates/adoption-prompt.md` con los marcadores rellenados.

## Adaptación

El procedimiento es deliberadamente independiente del entorno. Cada
configuración debe definir por sí misma: las etapas obligatorias por
clase de artefacto, dónde reside el registro de puerta y cómo el
propietario concede (o deniega) una aprobación WARN. Esas decisiones
pertenecen a tus propias notas de operación, no a esta
especificación.

## Licencia

MIT — ver [LICENSE](LICENSE).
