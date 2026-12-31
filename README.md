# 🌍 Mundo Ranuk v7.0

**Simulación civilizatoria emergente y no-determinista 2D/3D** en un gran mundo expandido (**96×60**) con **estaciones anómalas**, **deterioro arquitectónico y reconstrucción post-guerra**, **clanes sociales**, **comercio pesquero y balanza comercial**, **desigualdad tecnológica por ciudad**, **genética/mutaciones/apareamientos**, **7 tipos de montañas minerales**, **mundo bajo tierra descubrible (Superficie ↔ Subsuelo)**, **mitos/efecto mariposa**, crónica milenaria, menú interactivo en Telegram y Mini App móvil.

> Diseñado para correr 24/7 en local sobre Python estándar (SQLite WAL + SSE) con coste operativo **$0.00**. Verificado con **293 tests automatizados** en pytest.

---

## 🔥 Novedades v7.0

- **Gran Mundo `96×60` con migración sin pérdidas:** expansión automática desde saves `64×40` (centrando el continente histórico e incorporando océanos, archipiélagos y nuevas vetas minerales).
- **Estaciones vivas y anómalas (`sim/ecology.py`):** 4 estaciones base + 6 estaciones propias de Ranuk (*Esporas Luminosas*, *Estío de Ceniza*, *Marea de Bruma Violeta*, *Escarcha de Cristal*, *Espejo Invertido*, *Calma Áurea*) y **frentes progresivos de transformación del mapa** (`avance_bosque`, `desertificacion`, `petrificacion`, `reverdecimiento`, `crecida_oasis`, `cicatriz_guerra`).
- **7 tipos de montañas minerales:** `granito`, `basalto_volcanico`, `hierro_ocre`, `cobre_jade`, `oro_cuarzo`, `cristal_aeter` y `marmol_blanco` con coloración distinta en 3D y efecto real en tecnología, desgaste y minería.
- **Deterioro, pátinas y reconstrucción post-guerra (`sim/architecture.py`):** edad, integridad (`0..100`), condiciones (`impecable` → `envejecido` → `desgastado` → `deteriorado` → `en_obra`), pátinas adquiridas (`musgoso`, `enredaderas`, `ceniciento`, `cristalino`, `dorado`, `encantado`, `torcido`, `renacido`), andamios visibles en 3D y brigadas que reconstruyen zonas destruidas tras las guerras.
- **Genética, mutaciones, fauna marina y apareamientos (`sim/genetics.py`):** genomas heredables y 10 mutaciones para ciudadanos; especies marinas (`cardumen_plata`, `anguila_luminosa`, `cangrejo_coral`, `ballena_bruma`) y bestias oceánicas (`leviatan_abismal`, `kraken_coral`, `serpiente_marina`); apareamiento e **hibridación de especies nuevas**.
- **Clanes, tecnología desigual, pesca, caza y comercio (`sim/clans_economy.py`):** 7+ clanes sociales (constructores, pescadores, mercaderes, mineros, cazadores, sabios, cultos raros), niveles tecnológicos independientes por ciudad (`Primitiva` → `Vanguardia`), pesca con amenazas de leviatán, caza ecológica y mercado dinámico con precios y `balanza_comercial`.
- **Mundo bajo tierra descubrible (`sim/underground.py` + `static/js/v6/underground3d.js`):** mapa subterráneo `96×60` con niebla de guerra real, bocaminas/simas, grutas de cristal, ríos subterráneos, ruinas antiguas, hongos bioluminiscentes, magma y criaturas cavernarias, alternable al instante con `🌍 Sup.` ↔ `🕳️ Sub.` tanto en 2D como en 3D (`/api/underground`).
- **Mitos y Efecto Mariposa (`sim/myths_crosstalk.py`):** leyendas emergentes con efectos reales y cadenas aleatorias que conectan todos los subsistemas entre sí.
- **Suite masiva de pruebas:** 293 tests pasando (`test_simulacion_masiva_v7.py` con 222 casos parametrizados + `test_mundo_v4`, `test_mundo_v5`, `test_geologia_cadenas`, `test_quantum_mitico`).

| Superficie 3D v7.0 (`96×60` + montañas minerales) | Subsuelo 3D descubrible (`underground3d.js`) |
| :---: | :---: |
| ![Superficie 3D v7.0](docs/screenshots/mundo-3d.png) | ![Subsuelo 3D v7.0](docs/screenshots/subsuelo-3d.png) |

---

## 📸 Capturas Adicionales (Año 11,590 · 116 siglos archivados)

| Atlas Vectorial 2D | Mundo 3D (Three.js) |
| :---: | :---: |
| ![Atlas 2D de Mundo Ranuk](docs/screenshots/atlas-2d.png) | ![Vista 3D de Mundo Ranuk](docs/screenshots/mundo-3d.png) |

| Archivo Histórico (`/historia`) | Telegram Mini App 3D (`/miniapp`) |
| :---: | :---: |
| ![Archivo Histórico de Mundo Ranuk](docs/screenshots/archivo-historia.png) | ![Telegram Mini App 3D móvil](docs/screenshots/miniapp-3d.png) |

## 🎮 Motor 3D PBR & Físicas v6.5 Optimizado (`ranuk_world/static/js/v6/`)

- **Optimización extrema para FPS fluidos:** océano animado 100% en GPU (`onBeforeCompile` vertex shader, 0 loops CPU por frame), **partículas `InstancedMesh`** (7 draw calls totales), **caché global de geometrías** (~45 buffers GPU en lugar de ~3,500), **sombras `PCFSoftShadowMap` throttled** (actualizadas cada 5 frames o al mover cámara), LOD por distancia para ciudadanos, etiquetas DOM cada 2 frames y telemetría `window._stats3D()`.
- **Texturas procedurales PBR + IBL (`pbr_textures.js`):** mapas albedo, *bump*, *normal* y *roughness* generados al vuelo (mampostería, tejas, madera, mármol, paja, corteza, follaje, roca montañosa, nieve, adoquines y agua FBM multi-octava) con iluminación ambiental vía `PMREMGenerator` y `ACESFilmicToneMapping`.
- **Terreno continuo y costas secas (`terrain3d.js`):** *heightfield* con clamps estrictos de tierra seca (el mar nunca invade casas ni laderas de montaña), *splat-map* bilinear de biomas, montañas esculpidas, bosques multi-especie sensibles al viento y ríos/caminos adheridos a la pendiente.
- **Modelados PBR & futuro (`models3d.js` + `future_models3d.js`):** castillos, templos con cúpulas `LatheGeometry`, torres, molinos, forjas, mercados, bibliotecas, casas multinivel (`1→4`), **arquetipos futuros** (`reactor`, `biodomo`, `puerto_aereo`, `nexo`/`portal`, `coliseo`, `ruina`), **compositor procedural DNA** para inventos futuros de la IA, y **6 arquetipos 3D de Visitantes de Otro Plano** + fenómenos globales (auroras, vórtices, linternas doradas y anillos de resonancia).
- **Motor de físicas (`physics3d.js`):** campo global de viento, flotabilidad hidrodinámica para barcos (*heave/pitch/roll*), steering fluido (`lerpAngle`, inercia y *banking* en curvas), partículas balísticas con gravedad/rebote real y resortes amortiguados (*pop-in* y ondas sísmicas).
- **Calidad 3D adaptativa:** selector en vivo `✨ Ultra` / `⚡ Alto` / `📱 Fluido` en el dock 3D (guardado en `localStorage`).

---

## ✨ Novedades y Características v5.0

- **Arquitectura modular (`ranuk_world/sim/`):**
  - `ecology.py` — 4 estaciones reales (🌸 Primavera, ☀️ Verano, 🍂 Otoño, ❄️ Invierno) que modulan clima, cosechas y paletas visuales 2D/3D.
  - `society.py` — Interacciones sociales cara a cara con burbujas en vivo (`💬 charla`, `🪙 trueque`, `❤️ romance`, `⚔️ disputa`, `✨ asombro`) y vínculos persistentes.
  - `world_objects.py` — Objetos vivos clickeables persistentes: barcos mercantes, globos aerostáticos, obeliscos rúnicos, géiseres termales, campamentos nómadas y cráteres explorables con expediciones y reliquias.
  - `beings.py` — Manadas cohesionadas, migración estacional de aves y bestias míticas raras con aura dorada.
  - `politics.py` — Estado vivo por ciudad (población local, facción dominante, nivel arquitectónico medio, guerras, visitantes planares y anomalías).
- **Motor emergente no-determinista:** entropía real (CSPRNG), arcos narrativos multi-etapa, eventos lógicos/absurdos/cósmicos, megadesastres naturales, **Visitantes de Otro Plano**, oráculo cuántico Monte Carlo (`quantum_sim.py`), aprendizaje EMA (`aprendizaje.py`) y **El Hacedor** (`demiurge.py`).
- **Libro de Siglos y Crónica Milenaria (`/historia`):** capítulos históricos permanentes (`historia_capitulos`), exportación Markdown `.md`, Salón de Personajes con biografías IA y 5 reportes HTML listos para Telegram (`linea_tiempo`, `milenio` últimos 1,000 años, `autoridad`, `lugares` y `dossier` completo en 3 mensajes).
- **Menú Interactivo de Telegram (`ranuk_world/tg_menu.py`):**
  - **Quick-Dock persistente** (`ReplyKeyboardMarkup`) con acceso directo a `🌍 Menú Mundo`, `📱 Mapa Vivo` (botón nativo `web_app` cuando hay HTTPS), `🔥 Últ. 1000 Años`, `👑 Autoridad`, `🗺 Por Lugar` y `⚡ Poderes`.
  - **Hub inline con 5 sub-vistas** editables *in-place* (`home`, `historia`, `mundo`, `poderes`, `control`).
  - Barra rápida de 1 fila adjunta automáticamente a las alertas importantes.
- **Telegram Mini App (`/miniapp`):** interfaz móvil táctil (pan, pinch-zoom, tap), toggle 2D/3D, validación oficial **HMAC-SHA256** de `initData`, `HapticFeedback`, `BackButton`, y túnel HTTPS opcional supervisado con `cloudflared` + registro automático de `setChatMenuButton`.
- **Supervivencia y Migración de PC (`persistence.py` + `migrate_pc.py`):**
  - Backups automáticos `.ranukworld.json.gz` cada 25 años y al apagar (escritura atómica + SHA-256 + exclusión estricta de claves sensibles).
  - Auto-recuperación automática si la base SQLite falta o se pierde tras un reinicio/migración.
  - Exportación e importación directa desde la web (**Capas → 💾 Backup Portable**) o desde CLI.

---

## 🏗 Arquitectura

```mermaid
flowchart LR
    SIM["Simulacion (Hilo Único)<br/>world.py + sim/*"] --> DB[("SQLite WAL<br/>estado / cronica / historia")]
    SIM --> SSE["HTTP + SSE<br/>server.py :9000"]
    SIM --> BK["Backups Portables<br/>.ranukworld.json.gz"]
    SSE --> UI2D["Atlas 2D<br/>mundo_vector.js + v5_layers.js"]
    SSE --> UI3D["Mundo 3D<br/>mundo3d.js + objects3d/fx3d.js"]
    SSE --> HIST["Archivo Histórico<br/>/historia"]
    SSE --> MINI["Telegram Mini App<br/>/miniapp (HMAC initData)"]
    SSE --> TGM["Menú Interactivo TG<br/>tg_menu.py + Quick-Dock"]
    TGM --> TG["Telegram Bot API"]
    CF["cloudflared HTTPS<br/>tg_webapp.py"] --> MINI
```

---

## 🚀 Inicio Rápido

```bash
git clone https://github.com/RanuK12/mundo-ranuk.git
cd mundo-ranuk
python3 -m ranuk_world.server
```

Luego abrí en tu navegador:
- **Atlas 2D / 3D:** `http://127.0.0.1:9000/`
- **Archivo Histórico:** `http://127.0.0.1:9000/historia`
- **Mini App móvil:** `http://127.0.0.1:9000/miniapp`
- **Estadísticas y gráficos:** `http://127.0.0.1:9000/stats`

### Variables de entorno opcionales

| Variable | Uso |
| :--- | :--- |
| `TG_BOT_TOKEN` | Token del bot de Telegram (requerido solo para envíos/menú/HMAC) |
| `TG_CHAT_ID` | ID del chat privado destinatario |
| `RANUK_WORLD_PUBLIC_URL` | URL HTTPS pública opcional para la Mini App (alternativa a `cloudflared`) |
| `RANUK_WORLD_URL` | Base URL usada por `tg_menu.py` (por defecto `http://127.0.0.1:9000`) |

---

## 🎛 Menú Interactivo de Telegram & Mini App

1. **Enviar el menú completo (Quick-Dock persistente + Hub inline):**
   ```bash
   python3 -m ranuk_world.tg_menu --send-hub --send-dock
   ```
   También disponible desde el panel web en **Telegram → 🎛 Enviar Menú Interactivo + Quick-Dock**.

2. **Activar la Mini App HTTPS (requiere `cloudflared` instalado):**
   - Desde la web: **Telegram → 📱 Telegram Mini App → 🌐 Activar Túnel**.
   - Desde Telegram: tocá **🌐 Activar Mapa Mini App (HTTPS)** en el menú principal.
   - El servidor registra automáticamente el **Menu Button** nativo de Telegram (`setChatMenuButton`) y recuerda si debe auto-arrancar tras un reinicio.

3. **Ejecutar una acción desde bot/CLI:**
   ```bash
   python3 -m ranuk_world.tg_menu --action "mundo:milenio"
   python3 -m ranuk_world.tg_menu --action "mundo:poder:visitante"
   ```

---

## 💾 Migración a Otra PC

```bash
# 1) En la PC actual: exportar bundle portable (sin secretos)
python3 -m ranuk_world.migrate_pc --export Mundo_Ranuk.ranukworld.json.gz

# 2) En la nueva PC: importar el mundo + capítulos + biografías + aprendizaje
python3 -m ranuk_world.migrate_pc --import Mundo_Ranuk.ranukworld.json.gz

# 3) (macOS) Generar el LaunchAgent para arranque automático 24/7
python3 -m ranuk_world.migrate_pc --install-launchd
```

---

## 🔌 Endpoints Principales

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `GET` | `/healthz` | Estado del servidor y tick actual |
| `GET` | `/api/state` | Snapshot completo (mapa, estación, objetos, interacciones, IA) |
| `GET` | `/stream` | Stream SSE en tiempo real |
| `GET` | `/api/resumen?seccion=...` | `linea_tiempo`, `milenio`, `autoridad`, `lugares`, `dossier` |
| `GET` | `/api/history/book` · `/api/history/export.md` | Libro de Siglos y descarga Markdown |
| `POST` | `/api/telegram/menu` | Envía el Quick-Dock/Hub inline o ejecuta un callback `mundo:*` |
| `POST` | `/api/tg/auth` | Validación HMAC-SHA256 de Telegram `initData` |
| `GET/POST` | `/api/tg/webapp/status` · `/api/tg/webapp/tunnel` | Estado y control del túnel HTTPS `cloudflared` |
| `GET/POST` | `/api/backup/status` · `/api/backup/now` · `/api/backup/export` · `/api/backup/import` | Gestión de respaldos portables `.ranukworld.json.gz` |

---

## 🧪 Tests

```bash
pip install -r requirements.txt
pytest ranuk_world/tests/test_mundo_v4.py ranuk_world/tests/test_mundo_v5.py ranuk_world/tests/test_geologia_cadenas.py ranuk_world/tests/test_quantum_mitico.py -q
```

---

## 📄 Licencia

Distribuido bajo licencia **MIT**. Ver [LICENSE](LICENSE).
