# Riesgos y bloqueos

Estados: ABIERTO, MITIGADO, CERRADO, PERMANENTE (no tiene solución en este entorno; se trabaja alrededor).
Las referencias T-x apuntan a `docs/android/AUDIT_PHASE_0_1.md` §4.

## Bloqueos

| Id | Bloqueo | Causa | Impacto | Quién lo resuelve | Estado |
|---|---|---|---|---|---|
| B-01 | No hay archivos del juego del usuario ni su SHA-1 | Aún no aportados | Fase 2 y siguientes que usan el juego | Tú (confirmar volcado y hash) | ABIERTO |
| B-02 | El fork es público y no existe repo privado de builds | GitHub no permite forks privados de repos públicos | No se puede compilar nada con el juego | Tú decides; yo puedo crearlo si me lo pides | ABIERTO |
| B-03 | No hay datos del dispositivo de pruebas | Aún no aportados | No se pueden fijar objetivos de GPU/Android | Tú | ABIERTO |
| B-04 | Android SDK/NDK no instalables en Cloud | `dl.google.com` bloqueado por la red del entorno | Builds Android sólo en GitHub Actions | Tú (ampliar red) o usar Actions | ABIERTO (no crítico) |
| B-05 | Sin emulador Android acelerado | Sin `/dev/kvm` en Cloud | Pruebas sólo en tu teléfono | — | PERMANENTE |
| B-06 | API de Actions parcialmente bloqueada desde Cloud | El proxy no permite secrets, variables, caches ni runners | Los secretos los crea el usuario | Tú (web de GitHub) | PERMANENTE (con alternativa) |
| B-07 | Actions desactivado por defecto en forks | Política de GitHub | La CI pública no corre hasta activarla | Tú (pestaña *Actions*) | ABIERTO |
| B-08 | Volcar el disco requiere hardware Xbox | Formato del disco de Xbox | Sin volcado no hay port | Tú (si no tienes ya el volcado) | ABIERTO |
| B-09 | El SDK fijado no tiene Vulkan y el Vulkan de upstream no sirve tal cual en Android | Vulkan 1.3 + BC + geometry shaders + DXC + Win32 | Hay que portar/escribir el renderer | Ingeniería (Fases 4 y 7) | ABIERTO |
| B-10 | La compilación de prueba de `xbe_recomp`/`xbe_symbols` fue denegada en esta sesión | Política de permisos de la sesión | Herramientas en Linux sin verificar aquí | Tú (autorizar) o CI | ABIERTO |
| B-11 | Datos de cuotas/límites de GitHub sin confirmar en fuente primaria | `docs.github.com` no accesible desde la sesión | Estimaciones de minutos/tiempo inciertas | Primer workflow `probe` y *Settings → Billing* | ABIERTO |

## Riesgos

| Id | Riesgo | Prob. | Impacto | Mitigación | Fase |
|---|---|---|---|---|---|
| R-01 | Carreras y orden de memoria en multinúcleo ARM (T5) | Alta | Alto (cuelgues, corrupción) | Tests de estrés en arm64; evaluar afinidad a un núcleo, barreras o bloqueos puntuales (como MostWanted) | 9 |
| R-02 | Redondeo SSE de CoD2 ignorado en ARM64 (T1) | Cierta si no se corrige | Medio-alto (física, animación) | Mapear MXCSR→FPCR y guardarlo en cambios de fibra/hilo; tests | 3, 6 |
| R-03 | Fusión FMA en ARM64 (T2) | Media | Medio | `-ffp-contract=off` en el código generado; comparar resultados | 3 |
| R-04 | Fibras sin `ucontext` en Bionic (T4) | Cierta | Alto (los scripts de nivel no funcionan) | Cambio de contexto AArch64 propio + tests | 9 |
| R-05 | Atómicos no alineados → `SIGBUS` (T6) | Baja | Alto (crash) | Detectar en logs; ruta con bloqueo global | 3 |
| R-06 | Páginas de 16 KB (T8) | Media | Medio | Granularidad de memoria configurable; enlazar con 16 KB | 6 |
| R-07 | GPU móvil: sin BC, sin geometry shaders, formatos de swapchain, Vulkan 1.1 (T9, T10) | Cierta | Alto | Renderer basado en Black-Android; BC por CPU; puntos sin geometry shaders; glslang | 7 |
| R-08 | Rendimiento y temperatura | Desconocida | Alto | Medir antes de optimizar; 30 FPS como primer objetivo | 15 |
| R-09 | CI privada lenta o sin minutos suficientes | Media | Medio | Caché por hash, particionado, compilar en Cloud como respaldo | 5 |
| R-10 | Upstream cambia a diario; TGP482 quitó el harness Linux | Alta | Medio | Fijar commits; fork propio del SDK; integrar cambios sólo a propósito | 3–4 |
| R-11 | Distribución accidental de código derivado (APK, logs, artefactos) | Baja con controles | Muy alto | Repo privado, artefactos de vida corta, `-w`, `.gitignore`, revisión de cada workflow | Todas |
| R-12 | La copia del usuario es otra edición (SHA-1 distinto) | Media | Alto (no soportada) | Verificar SHA-1 antes de nada | 2 |
| R-13 | Ciclo de pruebas lento (sólo tu teléfono, sin `adb`) | Cierta | Medio | Logs y *crash reports* exportables desde la app; `adb` inalámbrico vía Termux opcional | 5, 14 |
| R-14 | Alcance total del proyecto (meses de trabajo) | Alta | Alto | Hitos pequeños verificables; el diagnóstico antes que el juego | Todas |
| R-15 | Coste de CPU del audio (DSP, HRTF, I3DL2) | Media | Medio | Perfilar; calidad configurable | 8, 15 |
| R-16 | Arte de terceros sin licencia clara (skin de Black, dibujo del mando) | Media | Bajo | No reutilizar sin permiso; arte propio | 12 |
| R-17 | Lectura por SAF demasiado lenta (IPC al abrir archivos, indexado de muchos archivos) | Media | Medio | Prototipo y medición (I-8); índice guardado; reserva: importar los datos (opción B) | 4, 5, 13 |
| R-18 | Pérdida del permiso persistente (revocado, carpeta movida, tarjeta SD retirada, datos de la app borrados) | Media | Bajo-medio | Comprobar al arrancar y volver al selector con mensaje (I-7) | 13, 14 |
| R-19 | Firma de la APK distinta entre builds: una actualización obligaría a desinstalar y se perderían carpeta y partidas | Media | Alto | Clave de firma propia y fija desde la primera build privada (N-11), con copia de seguridad | 5 |
| R-20 | Lista de archivos a validar desconocida hasta inventariar tu copia | Cierta hoy | Medio | Inventario de nombres y tamaños en la Fase 2 (N-7) | 2, 13 |
