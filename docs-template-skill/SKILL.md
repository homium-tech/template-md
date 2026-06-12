---
name: docs-template
description: Genera la estructura de documentación Markdown de un proyecto (README, CHANGELOG, ROADMAP, CONTRIBUTING, CLAUDE.md, SECURITY, LICENSE y la carpeta docs/ con VISION, ARCHITECTURE, FEATURES, INSTALL, API y ADRs). Úsala siempre que el usuario quiera documentar un proyecto, crear o estructurar archivos .md, generar un README completo, organizar la documentación, arrancar la documentación de un proyecto nuevo, o diga frases como "documenta este proyecto", "crea el README", "estructura de docs", "ordena la documentación", "qué archivos .md necesito". También actívala si menciona changelog, roadmap, archivos de documentación, o cómo organizar los .md de un repo.
---

# Documentación de Proyectos

Esta skill genera una estructura de documentación Markdown consistente y
profesional para cualquier proyecto, partiendo de plantillas probadas.

## Cuándo usarla

Cuando el usuario quiera crear, estructurar u ordenar la documentación de
un proyecto. No esperes a que pida un archivo concreto: si habla de
"documentar el proyecto" o "armar los .md", aplica esta skill.

## Qué incluye la plantilla

Las plantillas están en [`assets/template/`](assets/template/). Cada
archivo trae estructura y placeholders entre `< >` listos para rellenar:

| Archivo | Propósito |
|---------|-----------|
| `README.md` | Puerta de entrada: qué es y cómo arrancar |
| `CHANGELOG.md` | Historial de versiones (Keep a Changelog + SemVer) |
| `ROADMAP.md` | Planes a futuro por fases o trimestres |
| `CONTRIBUTING.md` | Flujo de contribución: ramas, commits, PRs |
| `CLAUDE.md` | Contexto operativo para Claude Code |
| `SECURITY.md` | Política de reporte de vulnerabilidades |
| `CODE_OF_CONDUCT.md` | Normas de la comunidad |
| `LICENSE` | Licencia MIT |
| `docs/VISION.md` | Visión, problema, solución, beneficios |
| `docs/ARCHITECTURE.md` | Diagrama, componentes, stack |
| `docs/FEATURES.md` | Funcionalidades en detalle |
| `docs/INSTALL.md` | Instalación paso a paso |
| `docs/API.md` | Referencia de la API |
| `docs/adr/` | Architecture Decision Records (una por decisión) |

## Workflow

### 1. Entender el proyecto

Antes de copiar nada, identifica:
- **Tipo de proyecto**: personal, open source o de equipo. Determina qué
  archivos incluir (ver tabla de abajo).
- **Qué hace el proyecto**: para rellenar README, VISION y FEATURES con
  contenido real, no placeholders vacíos.
- **Stack y convenciones**: para CLAUDE.md y ARCHITECTURE.

Si el contexto de la conversación ya lo deja claro, no preguntes; usa
esa información. Si falta lo esencial, pregunta solo lo mínimo.

### 2. Seleccionar archivos según el tipo

No todos los proyectos necesitan todos los archivos:

| Archivo | Personal | Open source | Equipo |
|---------|----------|-------------|--------|
| README | ✅ | ✅ | ✅ |
| CHANGELOG | recomendado | ✅ | ✅ |
| CLAUDE.md | si usa IA | opcional | ✅ |
| CONTRIBUTING | ❌ | ✅ | ✅ |
| SECURITY | ❌ | ✅ | ✅ |
| CODE_OF_CONDUCT | ❌ | ✅ | opcional |
| ROADMAP | opcional | recomendado | ✅ |
| docs/ADR | opcional | recomendado | ✅ |

Copia solo los que apliquen; omite el resto.

### 3. Copiar y rellenar

Copia los archivos seleccionados desde `assets/template/` a la raíz del
proyecto del usuario, y reemplaza los placeholders `< >` con la
información real recogida en el paso 1. No dejes placeholders sin
resolver salvo que falte información que solo el usuario tenga.

### 4. Convenciones al escribir los .md

- Un solo `# H1` por archivo (el título); el resto `##` y `###`.
- Una frase por línea o líneas cortas → diffs limpios en Git.
- Enlaces relativos entre documentos, no URLs absolutas.
- Bloques de código siempre con su lenguaje (` ```bash `, ` ```js `).
- Fechas en formato ISO (`AAAA-MM-DD`).

## Notas

- El `CLAUDE.md` no es documentación para humanos, sino contexto para
  Claude Code: stack, convenciones, comandos y restricciones.
- Los ADR se numeran `0001`, `0002`... y no se editan los antiguos: si
  una decisión cambia, se crea uno nuevo que reemplaza al anterior.
- El CHANGELOG y el ROADMAP son los que más se desactualizan; recuérdale
  al usuario mantenerlos vivos.
