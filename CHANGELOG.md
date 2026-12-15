# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

## [Unreleased]

### Added

- **Diagnóstico de presencia**: mientras no te ve, el daemon consulta
  ARP para distinguir si el celu se fue de la WiFi o sigue conectado
  pero no contesta el ping (ahorro de energía), y lo loguea cuando
  cambia. Motivo: el 2026-12-04 el celu dejó de responder 19 min
  estando en casa y se grabaron como eventos reales tus idas y vueltas.

### Changed

- **Logs de presencia más completos**: el diagnóstico ARP corre desde
  el primer ping fallido (no recién al armar), se loguea también "el
  celu no está en la WiFi" (antes nunca aparecía), cuándo vuelve a
  contestar el ping y cuántos minutos estuviste afuera según la red.
  Motivo: el 2026-12-15 el celu tardó ~14 min en reconectarse al
  volver de buscar un pedido y el log no permitía ver por qué.

## [1.0.0] - 2026-11-05

Pasaje a producción: inicio formal del sistema tras semanas de
funcionamiento estable con la cámara real.

### Changed

- `INSTANT_NOTIFY_DELAY_SECONDS`: 45s → 120s (igual a
  `RETURN_GRACE_SECONDS`, a propósito). Con una reconexión real del
  celu de 71s (vista hoy), el margen de 45s no alcanzó y salieron los
  dos avisos de "movimiento" de tu propia llegada (el instantáneo y el
  del hook con foto — comparten la misma constante). Con 120s, las dos
  ventanas se cierran juntas.
- `INSTANT_NOTIFY_DELAY_SECONDS` y `RETURN_GRACE_SECONDS`: 120s → 180s.
  Volver con compras tardó ~150s desde el primer movimiento hasta que
  el celu reconectó al WiFi — superó el margen de 120s y salió un
  aviso de "movimiento" de tu propia llegada (el resto de los clips de
  esa misma vuelta sí se archivaron bien en `probablemente-vos/`).
  Las dos constantes siguen iguales a propósito.

### Added

- **Filtro de auto-exposición** (`EXPOSURE_SHIFT_LEVELS`, default 3).
  Al atardecer la cámara baja el brillo en escalones cada ~60s y cada
  escalón cambiaba ~40% de los píxeles (pared y mesada): por debajo
  del umbral de luz (70%), así que contaba como movimiento. Hubo 9
  falsos positivos en 20 min. Ahora, si la mediana de la diferencia
  entre frames se corre ≥ N niveles, el frame se ignora y se loguea
  (`cambio de exposición`). Validado offline contra 25 clips reales
  etiquetados: 0/9 falsos positivos y 16/16 llegadas detectadas,
  incluso con una racha de 2 frames (más sensible que la real).
  Test sintético nuevo en `tests/test_daemon.py`.
- **`tests/test_daemon.py`**: tests puntuales (sin pytest, asserts
  simples) para los mecanismos de timeout que ya se colgaron alguna
  vez en producción — lectura de frames, limpieza de procesos
  (SIGTERM → SIGKILL) y la decisión del watchdog. Corre solo en CI en
  cada push/PR. No reemplaza pruebas con la cámara real, cubre la
  lógica de los timeouts en aislado.

### Fixed

- **Auditoría completa de llamadas externas sin timeout** (motivada
  por los tres colgados seguidos del detector): encontrado un cuarto
  punto sin cubrir — el `concat` de ffmpeg en `_finalize_event` (arma
  el clip final) no tenía ningún límite de tiempo, en su propio hilo
  (`_event_finalizer`). Un colgado ahí se hubiera llevado puesto el
  armado de clips para toda la sesión. Agregado timeout de 30s. De
  paso, `rclone size` y `rclone link` en el hook tampoco tenían límite
  de red — agregado `--contimeout 20s --timeout 30s` a los dos.

### Added (docs)

- README: nota sobre la integración de ntfy en healthchecks.io — el
  campo "Topic" va solo con el nombre del topic, sin la URL completa
  (rompe la entrega con un 400 si se pone mal), y probarla con "Test!"
  apenas se configura en vez de esperar a un corte real.

### Fixed

- **Detector colgado sin autorecuperarse**: si ffmpeg dejaba de mandar
  frames sin cerrar la conexión (colgado en vez de caído), la lectura de
  frames bloqueaba para siempre — el hilo nunca volvía a chequear
  armado/desarmado ni el apagado, y no había forma de que se recupere
  solo (encontrado en producción: quedó así ~21 h hasta un restart
  manual). Ahora la lectura tiene un timeout (`DETECT_STALL_SECONDS`,
  20 s por defecto): si no llegan datos a tiempo, corta la conexión y
  deja que el reintento con backoff que ya existía haga su trabajo.
- **El detector se volvió a colgar con el fix anterior ya cargado**
  (~18 h hasta el siguiente restart manual). Auditados `_notify`
  (ya no bloqueaba, usa `Popen`), `_probe_detect_height` (ya tenía
  timeout) y los usos de `self.lock` (secciones cortas, sin bloqueos
  adentro) — sin encontrar una segunda causa puntual. Agregada una red
  de seguridad de más alto nivel: un hilo que cada 15s chequea si pasó
  mucho más tiempo del esperado sin frames estando armado (3x
  `DETECT_STALL_SECONDS`) y mata el proceso de ffmpeg del detector a
  la fuerza si es así — no depende de que el hilo trabado coopere,
  solo mira el reloj.
- **Tercera causa encontrada**: `p.wait()` en la limpieza de `_supervise`
  (tras mandar SIGTERM) no tenía timeout — si ffmpeg no moría con
  SIGTERM, esa espera podía ser indefinida, y justo ahí el hilo ya
  había soltado la referencia que el watchdog necesita para actuar
  (quedaba "ciego" en esa ventana). Visto en producción: el proceso
  jamás volvió a "iniciando detector" tras un ciclo, sin que el
  watchdog actuara. Ahora `p.wait()` tiene timeout (10s) y escala a
  SIGKILL si no alcanza, con otro timeout acotado — nunca bloquea para
  siempre. Aplica a segmentador y detector por igual. Probado aislado
  (proceso que ignora SIGTERM escala a SIGKILL en el tiempo acotado).

### Added (docs)

- README: diagrama de secuencia con los dos casos "orgánicos" (evento
  real vs. sos vos volviendo) junto al de auto-armado por presencia,
  complementando el diagrama técnico de arquitectura.

### Fixed

- Carrera entre el pipeline del clip y la reconexión del celu al
  volver: si armar+subir+avisar era más rápido que la presencia
  reconociendo el regreso, el aviso salía igual aunque la ventana de
  "volviste" se activara segundos después. El hook ahora espera
  `INSTANT_NOTIFY_DELAY_SECONDS` desde el motion original antes de
  chequear la ventana, igual que el aviso instantáneo.

### Added

- **Sueño nocturno** (`NIGHTLY_SLEEP_MINUTES`, 0 = desactivado): a
  horario fijo, si está en pausa, le devuelve a la Mac el permiso de
  dormir unos minutos y programa que despierte sola — mitiga el colgado
  de periféricos (Touch Bar) tras uptimes muy largos con
  `disablesleep=1`. Nunca corre si está vigilando. Verifica que el
  despertar quedó agendado antes de dormir (si no, no duerme); un hilo
  aparte reafirma `disablesleep=1` cada 5 min fuera de la ventana como
  red de seguridad. `bin/ojota night-sleep` para probarlo a mano.

### Fixed

- `ojota status`: un fallo transitorio del heartbeat que ya se recuperó
  aparecía bajo "errores". Ahora hay una fila `heartbeat` propia con el
  estado actual (al día / sin conexión desde cuándo) y esas líneas no
  ensucian "errores" ni "mantenimiento".
- `ojota status`: "últimos movimientos" volvía a mostrar solo las líneas
  de detección tras el cambio de log `clip armado` → `video listo`; se
  reconoce el texto viejo hasta que rote el log.

## [0.1.0] - 2026-09-09

Primera versión etiquetada. Funcionando 24/7 como servicio; en etapa de
afinar la detección con uso real.

### Added

- **Daemon de captura y detección** (`bin/ojota-daemon.py`):
  - Segmentador RTSP con `ffmpeg -c copy` a un ring buffer de segmentos
    mpegts (video + audio, sin re-encodear) → pre-captura casi gratis.
  - Detección por diferencia de frames sobre el substream en gris a baja
    resolución y pocos fps (numpy): umbral de área, mínimo de frames,
    warm-up y descarte de cambios de luz.
  - Armado de clips mp4 con pre/post-captura vía `concat`.
  - Subida en vivo (`LIVE_UPLOAD`): armado, el ring buffer se copia a
    `gdrive:.../live/` en continuo (retención ~3 min, borrado permanente).
    Cubre el caso de que se lleven la Mac en medio de un evento. Aviso
    instantáneo al detectar, sin esperar la subida del clip.
  - Estado en `config/profile` (`armado` / `desarmado`): armado = captura
    + detección + subida + notificaciones; desarmado = frena los dos
    ffmpeg, solo siguen los chequeos de salud. Comandos `ojota salir` /
    `ojota volver` (alias `armar` / `desarmar`).
  - **Auto-armado por presencia**: el daemon pinguea `PHONE_IP`; sin
    respuesta por `PRESENCE_AWAY_MINUTES` → armado, al volver → desarmado.
    `ojota salir` a mano deja `config/manual-hold` para que la presencia
    no lo desarme. Cero apps en el celular. Al volver, los clips de
    los últimos `RETURN_GRACE_SECONDS` (sos vos entrando) van a
    `probablemente-vos/` sin notificar (no se borran).
    (Un canal de control por ntfy para geofence se implementó y luego se
    quitó por simplicidad; queda en el historial.)
  - Supervisión de subprocesos con backoff exponencial y alerta de
    cámara caída.
  - Log rotativo; credenciales redactadas en el log.
  - Rutas derivadas de la ubicación del repo (sin paths absolutos).
- **Subida y notificaciones**:
  - `bin/ojota-clip-hook.sh`: por cada clip, sube a Google Drive con
    reintentos, verifica el tamaño y solo entonces borra el local; si
    falla lo deja en `pending/`. Notifica por ntfy.sh (hora, frame del
    clip y link a Drive) respetando una ventana de silencio que agrupa
    avisos seguidos sin frenar la grabación.
  - `bin/ojota-notify.sh`: helper de notificación push (ntfy).
  - Daemon: alertas de prioridad alta — cámara sin señal (con aviso al
    recuperarse) y "muchos eventos" (`EVENT_BURST_COUNT` en
    `EVENT_BURST_MINUTES`). Hilo que reintenta las subidas pendientes.
- **`bin/ojota`**: comando de control — `salir` / `volver` (alias `armar`
  / `desarmar`), `status`, `start` / `stop` / `restart`, `logs`,
  `test-notify`, `prune`, `backup-config`, `install` / `uninstall`.
- **Mantenimiento (daemon)**: retención de clips en Drive cada
  `RETENTION_CHECK_HOURS`, backup de `config/` a `config-backup/` al
  arrancar y cada 7 días, y heartbeat opcional (`HEARTBEAT_URL`) para
  detectar cortes de luz que apaguen la Mac.
- **Servicio (LaunchDaemon)**: `deploy/com.nanotaboada.ojota.plist` +
  `bin/ojota install` / `uninstall` — corre a nivel sistema (arranca sin
  login) **como root** (obligatorio en macOS Sequoia: un daemon que baja a
  un usuario queda bloqueado por Local Network Privacy y no llega a la
  cámara). `install` copia la config de rclone a `config/rclone.conf`.
  `KeepAlive` reinicia solo ante crash; apagado interrumpible (~0.6 s).
- **Calibración** (`bin/ojota-tune.py`): muestra el % de cambio por frame
  en vivo para ajustar los umbrales.
- **Configuración** (`config/ojota.conf.example`): todos los parámetros
  documentados en un solo archivo; los secretos van en `config/ojota.conf`
  (no versionado).
- **Documentación**: `README.md` (arquitectura en Mermaid, setup,
  configuración, diagnóstico), `PRIVACY.md`, `LICENSE` (MIT),
  `docs/logo.svg`.
- Entorno Python aislado (`requirements.txt`: numpy).
- **CI** (`.github/workflows/ci.yml`): commitlint, ShellCheck sobre los
  scripts de `bin/` y byte-compile del daemon en cada push / PR. Evita
  que un error de sintaxis llegue a `main` y deje el LaunchDaemon en
  bucle de reinicio.
- **CodeQL** (`.github/workflows/codeql.yml`): análisis de seguridad de
  Python y de los workflows.
- Dependabot (`pip` + `github-actions`), `commitlint.config.mjs`,
  `.python-version`, plantillas de issue / PR y `SECURITY.md`.

### Changed

- Mensajes al usuario reescritos en lenguaje llano (sin jerga de
  proceso: "frames", "ring buffer", "detección en curso", nombres de
  carpetas internas). Pensados para reutilizarse en una app propia.
- `ojota status`: salida reformateada al estilo de los scripts de
  mantenimiento (etiquetas alineadas en gris, valores en color, tiempos
  relativos "hoy 14:29", frases en vez de líneas de log crudas).
  Presencia por ping en vivo al celu.
- El aviso de la llegada (auto-pausa) pasa a prioridad mínima.
- Segunda pasada de tono: `Ojota` con mayúscula (nombre propio, se va la
  duda de género), `vigilando` / `en pausa` en vez de `armado` /
  `desarmado` en los textos, tono según contexto (alegre en la llegada,
  "Ojo" en movimiento, preocupación en las alertas serias). Los comandos
  (`salir` / `volver` / `armar` / `desarmar`) y los valores internos de
  `config/profile` no cambian.
- README: terminología al día (`vigilando` / `en pausa`, `Ojota`),
  emojis en los títulos de sección, URL de clone real. Corregida la
  descripción de `POSTCAPTURE_SECONDS` (es la espera para cerrar el
  evento; el clip termina 2 s después del último movimiento).

### Fixed

- Ventana de "volviste": el timestamp se escribía con decimales y la
  comparación entera del hook fallaba en silencio, así que los clips de
  tu llegada iban igual a la raíz y con aviso. Ahora se escribe entero.
- `_on_return`: el `rclone move` a `probablemente-vos/` fallaba siempre
  ("overlapping remotes"). Se pasó a reglas `--filter` excluyendo el
  subdirectorio destino.
- El aviso instantáneo ("Movimiento en curso") ahora se difiere
  `INSTANT_NOTIFY_DELAY_SECONDS` (45 s) y se cancela si en ese lapso la
  presencia te reconoce — cubre la latencia de reconexión del celu al
  WiFi al entrar, que hacía llegar 2 avisos de tu propia llegada.

[Unreleased]: https://github.com/nanotaboada/ojota/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/nanotaboada/ojota/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/nanotaboada/ojota/releases/tag/v0.1.0
