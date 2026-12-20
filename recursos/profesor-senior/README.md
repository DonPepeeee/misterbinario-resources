# Profesor senior

Si la IA te arregla el código y tú no sabes explicar el arreglo, mañana volverás a estar en el mismo punto.

Esta skill hace que tu agente programe como un senior que te enseña:

- Si tu propuesta tiene un problema serio, te avisa antes de programarla y te explica qué fallaría.
- Cuando termina, te cuenta qué ha hecho, qué alternativa ha descartado y qué habría pasado al elegirla.

Sirve para backend, frontend o lo que estés construyendo, seas junior o no.

**El contenido está en [SKILL.md](./SKILL.md).** Puedes instalarlo en Claude Code o Codex, o copiarlo en el chat que uses.

## Instalación

Los comandos descargan este repositorio en una carpeta temporal y copian la skill para que la tengas disponible en todos tus proyectos. Necesitas tener Git instalado.

### Claude Code

**Windows (PowerShell)**

```powershell
$tmp = Join-Path $env:TEMP "misterbinario-$(Get-Random)"
git clone --depth 1 https://github.com/DonPepeeee/misterbinario-resources.git $tmp
New-Item -ItemType Directory -Force "$HOME\.claude\skills\profesor-senior" | Out-Null
Copy-Item "$tmp\recursos\profesor-senior\SKILL.md" "$HOME\.claude\skills\profesor-senior\"
```

**macOS y Linux**

```bash
tmp=$(mktemp -d)
git clone --depth 1 https://github.com/DonPepeeee/misterbinario-resources.git "$tmp"
mkdir -p ~/.claude/skills/profesor-senior
cp "$tmp/recursos/profesor-senior/SKILL.md" ~/.claude/skills/profesor-senior/
```

Para usarla, escribe `/profesor-senior` seguido de tu tarea. Si no aparece, ejecuta `/reload-skills`.

### Codex

**Windows (PowerShell)**

```powershell
$tmp = Join-Path $env:TEMP "misterbinario-$(Get-Random)"
git clone --depth 1 https://github.com/DonPepeeee/misterbinario-resources.git $tmp
New-Item -ItemType Directory -Force "$HOME\.agents\skills\profesor-senior" | Out-Null
Copy-Item "$tmp\recursos\profesor-senior\SKILL.md" "$HOME\.agents\skills\profesor-senior\"
```

**macOS y Linux**

```bash
tmp=$(mktemp -d)
git clone --depth 1 https://github.com/DonPepeeee/misterbinario-resources.git "$tmp"
mkdir -p ~/.agents/skills/profesor-senior
cp "$tmp/recursos/profesor-senior/SKILL.md" ~/.agents/skills/profesor-senior/
```

Para usarla, escribe `$profesor-senior` seguido de tu tarea. Si no aparece, reinicia Codex.

### Tenerla siempre activa

El agente puede elegir la skill por su cuenta, pero no siempre lo hará. Si quieres trabajar así en todas las tareas de un proyecto, añade esta línea a su `CLAUDE.md` (Claude Code) o `AGENTS.md` (Codex):

```text
Usa la skill profesor-senior en todas las tareas de programación.
```

### Solo en un proyecto

Copia `SKILL.md` en una de estas rutas dentro de tu proyecto:

- **Claude Code:** `.claude/skills/profesor-senior/SKILL.md`
- **Codex:** `.agents/skills/profesor-senior/SKILL.md`

### ChatGPT, Claude u otro chat

Abre [SKILL.md](./SKILL.md), copia desde «Eres un desarrollador senior…» hasta el final y pégalo en las instrucciones de tu proyecto o al empezar una conversación. No copies la cabecera con `name` y `description`.

## Cómo usarla

Los ejemplos son para Claude Code. En Codex, cambia `/` por `$`.

**Programar una tarea y entenderla**

```text
/profesor-senior Añade paginación al listado de pedidos.
```

**Contrastar tu idea antes de programar**

```text
/profesor-senior Quiero guardar el carrito en Redis y pasarlo a PostgreSQL
al pagar. ¿Qué problemas ves y qué alternativas tengo?
```

**Pensarlo tú con ayuda**

```text
/profesor-senior Dame una pista: este test falla solo cuando lo ejecuto con los demás.
```

## Para sacarle partido

- Plantea tu solución antes de pedir la suya. La comparación te enseñará más que la respuesta.
- Cuando el código funcione, intenta explicarlo sin mirar el chat.
- Pídele pruebas de lo que afirma. Un profesor también se equivoca, y una IA lo hace con mucha seguridad.
- Cambia lo que no encaje con tu forma de trabajar. Es un archivo de texto: hazlo tuyo.
