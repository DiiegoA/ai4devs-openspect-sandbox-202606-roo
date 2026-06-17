# ENTREGA — Sesión 02: OpenSpec

## 1. Evidencia: OpenSpec operativo

### `openspec --version`
```
1.4.1
```

### `ls -R openspec/`
```
openspec/:
changes
specs

openspec/changes:
archive

openspec/changes/archive:

openspec/specs:
```

---

## 2. Plantilla de los 3 Pilares

**Micro-tarea:** Instalar y configurar OpenSpec globalmente con mise gestionando Node.js

**Pilar 1 — Herramienta:** Claude Code  
¿Por qué esta y no otra? Es la más completa y se integra directamente en el flujo de trabajo CLI sin necesidad de un IDE adicional. Permite ejecutar los skills `/opsx:*` desde la misma terminal donde se gestiona el proyecto.

**Pilar 2 — Contexto:** Se aportó información sobre el gestor de versiones (mise), la versión mínima de Node requerida (20.19.0), el comando de instalación oficial (`npm install -g @fission-ai/openspec@latest`) y las restricciones operativas (no reinstalar si ya existe, no modificar archivos ajenos al setup). El CLAUDE.md del proyecto ya contenía contexto suficiente sobre el stack, por lo que no fue necesario añadir nada fuera del prompt.  
¿Algo omitido conscientemente? No. Se incluyó todo lo necesario.

**Pilar 3 — Prompt:** Estructurado en 4 secciones numeradas:
- `01 · OUTCOME EXPLÍCITO` — lista ordenada de entregables concretos
- `02 · CRITERIOS DE ÉXITO MEDIBLES` — 6 checks verificables con comandos reales
- `03 · RESTRICCIONES` — condiciones de parada explícitas antes de actuar
- `04 · PERMISO PARA PREGUNTAR` — autorización explícita para pedir aclaraciones ante ambigüedad

El prompt final lanzado:

```
Quiero instalar y configurar OpenSpec globalmente usando `npm install -g @fission-ai/openspec@latest`, gestionando la versión de Node con mise.

01 · OUTCOME EXPLÍCITO (qué entregas)
Al terminar, en este orden:
- mise configurado y verificado (`mise --version`), gestionando Node.js 20.19.0 o superior.
- OpenSpec instalado de forma global con `npm install -g @fission-ai/openspec@latest`.
- OpenSpec inicializado en el directorio del proyecto con `openspec init`.
- Por último, un archivo `mise.toml` en la raíz que fije la versión de Node usada.

02 · CRITERIOS DE ÉXITO MEDIBLES
1. La instalación sigue el método oficial (npm global, sin dependencias extra ni MCP, sin API keys).
2. mise gestiona una versión de Node 20.19.0 o superior.
3. `openspec --version` devuelve una versión válida sin errores.
4. `openspec init` deja la estructura inicial creada y la herramienta de IA configurada.
5. `openspec validate --all` se ejecuta sin errores estructurales.
6. Existe un archivo `mise.toml` en la raíz que fija la versión de Node.

03 · RESTRICCIONES (qué NO hacer)
- Si mise no está disponible, detente y avísame.
- Si no se puede garantizar Node 20.19.0+ vía mise, detente y avísame.
- Si el comando global ya está instalado, no reinstales: solo actualiza con `openspec update`.
- No modifiques ni borres archivos ajenos a mise u OpenSpec.

04 · PERMISO PARA PREGUNTAR (ante ambigüedad)
Si tienes alguna duda con la configuración, pregunta antes de instalar.
```

**Resultado:** Funcionó a la primera. Claude detectó que OpenSpec ya estaba instalado (v1.4.1 = latest), preguntó la herramienta de IA y la versión de Node antes de actuar, y ejecutó `openspec init --tools claude` de forma no-interactiva.  
**Mejora potencial:** Ninguna.

---

## 3. Observaciones de la exploración

1. **`openspec init` acepta `--tools <name>` para ejecución no-interactiva.** El flag permite pasar el nombre de la herramienta (`claude`, `cursor`, `github-copilot`, etc.) directamente, evitando el prompt interactivo. Útil para scripting o CI donde no hay TTY disponible.

2. **`openspec update` requiere un directorio OpenSpec inicializado.** Si se ejecuta en un proyecto sin `openspec/config.yaml`, falla con `Error: No OpenSpec directory found`. El orden correcto es: `init` primero, `update` después. Para actualizar el binario global sin proyecto inicializado, hay que usar `npm install -g @fission-ai/openspec@latest`.

3. **mise resuelve la versión por proyecto desde `mise.toml` local, sobreponiendo la config global.** Al crear `mise.toml` con `node = "24.16.0"` en la raíz del proyecto, `mise list` muestra esa versión ligada al archivo local, mientras que otras herramientas (python) siguen leyendo de `~/.config/mise/config.toml`. Esto garantiza reproducibilidad por repo sin afectar el entorno global.
