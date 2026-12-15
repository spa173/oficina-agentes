# Oficina de Agentes

**Dale un encargo a Dirección y recibe un plan revisado por varios perfiles de IA.** En vez de pasar el mismo contexto por varios chats, Dirección coordina a los especialistas y reúne sus hallazgos en una sola respuesta.

Una oficina de **31 perfiles y 10 skills** para **Codex, Claude Code, Cursor, OpenCode, GitHub Copilot, Gemini CLI, Antigravity y Windsurf**. La forma de delegar depende del asistente.

[Prueba en un proyecto](#inicio-rápido) · [Guías por asistente](#guías-por-cliente) · [Departamentos](docs/guia-departamentos-y-delegacion.md) · [Diseño web](docs/guia-diseno-web.md)

## Tu primer encargo: revisar un proyecto sin cambiarlo

Después de instalar la oficina, abre un chat nuevo desde la raíz del proyecto y pega esto:

> Actúa como Dirección de la Oficina de Agentes. Pide a Ingeniería y Datos que revise la estructura del proyecto y a QA que proponga cómo comprobar los cambios. Devuélveme los tres próximos pasos, en orden, con los archivos que respaldan cada hallazgo y una comprobación para cada paso. No edites archivos, no instales dependencias ni publiques nada.

**Qué pedirle a la respuesta:** tres prioridades, evidencia del repo y una forma de comprobar cada paso. Si un asistente no puede delegar o comprobar algo, debe decirlo, no simular que otro agente lo hizo.

## Inicio rápido

**Requisitos:** Node.js 22 o posterior y Git. Ejemplo con Codex; los demás asistentes tienen su propia guía abajo.

1. Abre la terminal en la raíz del proyecto de prueba. Revisa qué archivos del proyecto tocaría el instalador:

   ```sh
   npx --yes --package="git+https://github.com/spa173/oficina-agentes.git" -- oficina-agentes install --agent codex --scope project --dry-run
   ```

2. Si el destino es el proyecto correcto y la vista previa no señala conflictos, instala los perfiles solo ahí:

   ```sh
   npx --yes --package="git+https://github.com/spa173/oficina-agentes.git" -- oficina-agentes install --agent codex --scope project
   ```

3. Abre un chat nuevo en Codex desde ese proyecto y prueba el encargo de arriba.

**Cómo revertirlo:** si la instalación modificó archivos, guarda la ruta que devuelve en `backup`. Desde la raíz del mismo proyecto, sustituye `RUTA_DEL_RESPALDO` por esa ruta:

```sh
npx --yes --package="git+https://github.com/spa173/oficina-agentes.git" -- oficina-agentes restore --scope project --backup "RUTA_DEL_RESPALDO"
```

Consulta la [guía de recuperación](docs/recuperacion.md) antes de restaurar si editaste los archivos instalados. Para usar la oficina en todos tus proyectos, revisa la [instalación global](docs/instalacion/codex.md#instalación-global-desde-la-terminal).

### Guías por cliente

Cada guía trae sus propios comandos y un mensaje listo para pegar en el chat del cliente.

| Guía | Opción del instalador | Primer encargo |
|---|---|---|
| [Cursor](docs/instalacion/cursor.md) | `--agent cursor` | `/oficina-agentes` global o `@oficina-agentes` por proyecto |
| [Codex](docs/instalacion/codex.md) | `--agent codex` | Chat principal del proyecto |
| [OpenCode](docs/instalacion/opencode.md) | `--agent opencode` | Selecciona `directora` |
| [Claude Code](docs/instalacion/claude.md) | `--agent claude` | `claude --agent directora` |
| [GitHub Copilot](docs/instalacion/copilot.md) | `--agent copilot` | Selecciona `directora` en VS Code o con `/agent` en la CLI |
| [Gemini CLI](docs/instalacion/gemini.md) | `--agent gemini` | Chat principal, que carga `GEMINI.md` |
| [Antigravity](docs/instalacion/antigravity.md) | `--agent antigravity` | Selecciona `directora` |
| [Windsurf / Cascade](docs/instalacion/windsurf.md) | `--agent windsurf` | Ejecuta el workflow `/oficina-agentes` |

Agrega `--scope global` para instalar en tu perfil de usuario o `--scope project` para el proyecto actual. Usa `--dry-run` para revisar el destino antes de escribir. Consulta las [opciones de instalación](docs/instalacion.md).

La ruta de trabajo es **Dirección → coordinador → especialista**. Gemini CLI realiza los saltos desde el chat principal y Windsurf usa los perfiles como guías del workflow. Elige el modelo en tu cliente. La instalación conserva tu configuración y los permisos de la sesión.

La [guía de departamentos y delegación](docs/guia-departamentos-y-delegacion.md) detalla las rutas, entregables y ejemplos de encargo.

## Cómo está organizada

[Conexiones MCP](docs/connections.md)

La fuente canónica es [`office/registry.json`](office/registry.json): fija identificadores, jerarquía, departamentos, prompts, permisos, skills y capacidades. Los prompts viven en `office/roles/`, los contratos en `office/contracts/` y las políticas en `office/permission-sets/` y `office/capabilities.json`.

`scripts/Build-Office.ps1` genera los perfiles de Codex, OpenCode y Claude Code. El instalador npm reutiliza estos archivos y adapta los roles canónicos para los demás clientes.

| Plataforma | Dirección | Perfiles subordinados |
|---|---|---|
| Codex | El chat principal recibe el bloque administrado de `AGENTS.md`. | 30 subagentes TOML en `.codex/agents/`: cinco coordinadores y veinticinco especialistas. |
| OpenCode | `directora` es el agente primario. | 30 subagentes Markdown en `.opencode/agents/`; 31 archivos contando `directora`. |
| Claude Code | Inicia con `claude --agent directora`. | 30 perfiles subordinados Markdown en `.claude/agents/`, además de `directora`. |

Los archivos generados llevan una cabecera con su origen. Edita `office/` y regenera; las verificaciones detectan cambios manuales en las salidas. La plantilla del bloque de Dirección es `templates/AGENTS-oficina.md`; el generador conserva las instrucciones de `AGENTS.md` fuera de sus marcadores.

## Generar y verificar

Desde la raíz del kit, `npm test` verifica el instalador Node. Con PowerShell 7.4+ y Python 3.11+, comprueba también el registro, los contratos y la instalación histórica:

```powershell
pwsh -NoProfile -File scripts/Build-Office.ps1 -Platform All
pwsh -NoProfile -File scripts/Build-Office.ps1 -Platform All -Check
pwsh -NoProfile -File scripts/Test-Office.Core.ps1
pwsh -NoProfile -File scripts/Test-Office.Skills.ps1
pwsh -NoProfile -File scripts/Test-Office.Install.ps1
pwsh -NoProfile -File scripts/Invoke-TasteAudit.ps1 -Path skills/taste-skill/assets -Profile 3
```

`-Check` detecta cambios en los perfiles generados sin escribir archivos. `Both` conserva su significado anterior de Codex y OpenCode. `All` incluye Claude Code.

`Invoke-TasteAudit.ps1` es la vía soportada por este proyecto para ejecutar el auditor importado: rechaza rutas ausentes y directorios sin HTML/CSS auditable, fuerza salida UTF-8 en Windows y conserva el código de salida del auditor. Usa código `0` para una auditoría limpia, `1` cuando hay errores de Taste y `2` cuando falla el preflight. No invoques `audit_taste.py` directamente en las verificaciones del kit.

Se conservan dos entrypoints con aviso de deprecación:

| Comando heredado | Equivalente canónico |
|---|---|
| `scripts/Test-Equipo.ps1` | `scripts/Test-Office.Core.ps1`; admite `-Section` y ejecuta todo por defecto. |
| `scripts/Build-Codex-Agents.ps1` | `scripts/Build-Office.ps1 -Platform Codex`; admite `-Check`. |

El generador heredado conserva su invocación sin argumentos y su alcance Codex. Ahora produce los treinta subagentes y el bloque de Dirección desde `office/`; ya no consume `codex/roles/`.

## Departamentos

| Coordinador | Especialistas |
|---|---|
| `coord-producto-experiencia` | `producto`, `diseno-web`, `ux-accesibilidad`, `seo-growth`, `data-analytics` |
| `coord-ingenieria-datos` | `arquitectura`, `frontend`, `backend`, `mobile`, `datos-ia`, `integraciones` |
| `coord-calidad-seguridad` | `qa`, `seguridad`, `auditoria`, `rendimiento` |
| `coord-operaciones-entrega` | `devops`, `sre-observabilidad`, `forensics`, `release`, `documentacion` |
| `coord-negocio-gobernanza` | `marketing`, `social-contenido`, `finanzas`, `legal`, `experiencia-cliente` |

`diseno-web` concentra dirección de arte, movimiento e imágenes y utiliza `taste-skill` como autoridad visual. `frontend` usa `frontend-developer` para arquitectura de cliente. El registro declara las skills requeridas; la generación Core no las instala ni confirma conexiones externas. Si falta una capacidad o skill necesaria, el agente debe declararlo y proponer una alternativa verificable.

## Encargos para empezar

- “Directora, analiza este proyecto sin cambiar archivos. Pide a Ingeniería y Datos una revisión de arquitectura y a Calidad y Seguridad los riesgos principales. Reúne evidencia y límites.”
- “Directora, agrega validación al formulario. Revisa las convenciones, encarga la implementación a Ingeniería y Datos y la revisión a Calidad y Seguridad. No publiques.”
- “Directora, prepara primero un plan para la pantalla y su endpoint. Acordemos el contrato y los criterios de aceptación antes de implementar.”

Cada entrega debe distinguir cambios, verificaciones reales, riesgos y pendientes. Publicar, desplegar, usar credenciales o cambiar servicios externos requiere autorización explícita para esa acción.

Si la oficina te sirve, dale una estrella al repositorio. Si encuentras un problema, abre un issue con el entorno, la versión y el comando que ejecutaste, omitiendo credenciales.
