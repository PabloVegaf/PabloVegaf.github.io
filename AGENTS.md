# AGENTS.md — PabloVegaf.github.io

Contexto y reglas para cualquier agente (T3 Code, Claude Code, Codex, OpenCode, Kilo…).

## El proyecto

Portfolio personal de Pablo Vega publicado con **GitHub Pages** (`PabloVegaf/PabloVegaf.github.io`, rama `main`). HTML + CSS + JS estáticos, sin build y sin dependencias: se edita y se sube.

- `index.html` — portada.
- `Proyectos.html` — página de proyectos.
- `css/` y `js/` — estilos y lógica (el cambio de idioma ES/EN con banderas está en `js/`).
- `Imagenes/`, `Archivos/`, `Fuentes/` — recursos; los CV en PDF se descargan desde aquí.

## Cómo trabajar

- No hay pipeline de build: cambios a `main` y GitHub Pages publica.
- Cualquier texto va en **ES y EN** en el mismo cambio (las dos versiones viven en el mismo HTML y el botón las intercambia).
- No rompas rutas relativas, enlaces ni las descargas de CV.
- Sin frameworks ni herramientas de build: no añadas lo que no se use aquí.
- Antes de dar algo por hecho, abre el HTML y compruébalo (o una captura).

## Entorno de la máquina (DevServer, CT102)

- Corres en el DevServer (CT102, Debian 12), 192.168.1.105, como usuario `hermes` (uid 1000) en `/home/hermes`. 3 vCPU, 4 GB de RAM.
- `sudo` sin contraseña (`sudo -n apt-get install -y …` funciona) y grupo `docker`.
- Node 24, Python 3 con venv y pip, git, gh (autenticado como PabloVegaf), rg, fdfind, jq, tmux, ffmpeg, imagemagick, sqlite3, go, build-essential.
- Navegador y capturas: `chromium --headless=new --no-sandbox --disable-gpu --screenshot=out.png URL`; Playwright (`npx playwright screenshot URL out.png`); display virtual con `xvfb-run -a …`.
- En este servidor conviven también T3 Code (:3773), HealthTracker (:4321) y el portfolio nuevo (:8080). No los toques si no es tu proyecto.
- Todo es LAN/VPN: no abras puertos a internet.
