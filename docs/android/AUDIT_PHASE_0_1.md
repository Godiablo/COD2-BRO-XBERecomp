# Auditoría de las Fases 0 y 1 — Call of Duty 2: Big Red One → Android ARM64

- **Fecha:** 2026-12-01
- **Rama:** `claude/cod2-android-arm64-audit-b34o5d` (fork `Godiablo/COD2-BRO-XBERecomp`)
- **Alcance:** exclusivamente Fase 0 (preparación) y Fase 1 (auditoría de repositorios) del plan maestro, más el
  análisis de viabilidad de un desarrollo sin PC (Claude Code Cloud + GitHub Actions).
- **Estado:** informe entregado para revisión. **No se avanzó a la Fase 2.** No se instaló nada, no se compiló nada,
  no se usó ningún archivo del juego y no se generó ningún APK.

Convención de evidencias usada en este documento:

| Marca | Significado |
|---|---|
| **[VERIFICADO]** | Lo comprobé directamente en esta sesión (comando ejecutado o archivo leído; se cita la ruta). |
| **[FUENTE]** | Lo dice documentación o un tercero (enlace en §13); no lo comprobé ejecutándolo. |
| **[INFERIDO]** | Deducción razonada a partir de evidencias; debe confirmarse. |
| **[POR VERIFICAR]** | Dato necesario que no pude confirmar; se indica cómo confirmarlo. |

---

## 0. Resumen ejecutivo

**Veredicto de viabilidad.** Desarrollar y compilar el port **sin PC es técnicamente viable**, usando Claude Code Cloud
para el código, GitHub Actions para las compilaciones y tu teléfono Android para instalar y probar. Hay condiciones
que no son opcionales:

1. **Hace falta un repositorio privado nuevo** para todo lo que toque el juego (XBE, código recompilado, APK con
   código del juego). Tu fork es **público** y GitHub no permite hacer privado un fork de un repositorio público
   [VERIFICADO: API → `"private": false, "visibility": "public", "fork": true`; FUENTE: docs de GitHub].
2. **Necesitas tu copia del juego ya volcada** (el `default.xbe` de la edición "World", más sus carpetas de datos o
   una ISO). Volcar el disco original de Xbox no se puede hacer con un teléfono: requiere una Xbox modificada (FTP) o
   un lector compatible. Si ya tienes el volcado, este punto queda resuelto.
3. **Las pruebas reales sólo pueden hacerse en tu teléfono.** No hay emulador útil (el contenedor de Cloud no tiene
   `/dev/kvm` [VERIFICADO], y un emulador no sería representativo de Vulkan/rendimiento). El ciclo será:
   yo cambio código → CI compila → tú instalas y pruebas → me compartes logs.
4. **Los recursos de GitHub Actions en repos privados son limitados** (2 vCPU, máximo 6 h por job, minutos incluidos
   limitados) [FUENTE]. La primera compilación del código recompilado es pesada (30–90 min en un PC según el propio
   proyecto, `build.bat:75`); en 2 vCPU puede acercarse al límite. Se mitiga con caché y particionado (§9).

**El obstáculo principal no es la falta de PC, sino el volumen de ingeniería**: el SDK y el port de PC están hechos
para Windows x64 + Direct3D 12 + XAudio2. Hay que portar el runtime a Android/ARM64, escribir (o adaptar) un renderer
Vulkan válido para GPUs móviles, audio, entrada, ciclo de vida, fibras ARM64 y corregir diferencias de CPU
(redondeo, FMA, orden de memoria). Es un proyecto de meses, con éxito completo no garantizado.

**Hallazgos más importantes:**

| # | Hallazgo | Evidencia |
|---|---|---|
| H1 | El código que genera el recompilador es C++ portable: memoria como `base + dirección32`, x87 como `double`, atómicos con `__atomic_*`. Es buena base para ARM64. | `sdk/runtime/cpu/x86_ops.h:16-22`; `tools/recomp/codegen_int.cpp:61-72` [VERIFICADO] |
| H2 | El SDK fijado por el juego (fork `jbond2003/XboxXBERecomp` @ `12d6604`) **ya tiene ramas POSIX** (memoria con `mmap`/`memfd`, hilos, disco, fibras con `ucontext`) y un **harness headless para Linux**. | `runtime/kernel/memory.cpp:58-63`, `harness/build.sh` [VERIFICADO] |
| H3 | Ese mismo SDK fijado **no tiene renderer Vulkan** (sólo D3D12). Vulkan existe en el upstream TGP482 y en la rama `sdkupdate` del fork, pero exige Vulkan 1.3 + texturas BC + geometry shaders + push descriptors + DXC + superficie Win32: **no apto tal cual para la mayoría de GPUs Android**. | `TGP482 runtime/gpu/vulkan.cpp:923,929,984,994` [VERIFICADO] |
| H4 | **Black-Android** (MIT) ya resolvió el mismo problema para otro juego: XboxXBE-Recomp → arm64, Vulkan 1.1 con alternativas, descompresión BC por CPU, glslang en vez de DXC, SDL3, NDK 28.2, minSdk 29, páginas de 16 KB. Es la mejor referencia/base para el host Android. | `Black-Android CMakeLists.txt`, `native/vulkan.cpp:1145,1287,1387`, `app/build.gradle:21-32` [VERIFICADO] |
| H5 | CoD2 BRO pone el **redondeo SSE en truncamiento al arrancar**; el runtime lo traslada al MXCSR del host, pero en ARM64 esa función es un *no-op*. Hay que mapearlo al registro FPCR de ARM64 o habrá resultados de coma flotante distintos. | `sdk/runtime/cpu/x86_ops.h:205-226` [VERIFICADO] |
| H6 | Los scripts de nivel de CoD2 corren como **corrutinas sobre fibras del host**; en Linux usan `getcontext/makecontext/swapcontext`, que **Bionic (Android) no implementa**. Hay que escribir un cambio de contexto propio para ARM64. | `sdk/runtime/core/fiber.cpp:11,92,97,110`; `ISSUES.md` §1; Bionic `libc.map.txt` sin esos símbolos [VERIFICADO] |
| H7 | Los hilos del juego son hilos reales del host. En la Xbox (1 núcleo) ciertas carreras nunca ocurrían; en teléfonos multinúcleo con memoria de orden débil (ARM) sí. MostWanted-Android documenta *crashes* de este tipo corregidos con bloqueos. | `TGP482 runtime/kernel/threads.cpp:98`; `MostWanted-Android/README.md` (Status) [VERIFICADO lectura] |
| H8 | El recompilador y `xbe_symbols` son C++ portable (Zydis + toml++). MostWanted-Android los compila y ejecuta **en Linux**; por tanto **no se necesitan runners Windows** para Android. | `MostWanted-Android/build.sh`, `tools/CMakeLists.txt` [VERIFICADO lectura; compilación no probada aquí, ver §1] |
| H9 | Black-Android y MostWanted-Android **publican un `default.xbe` cifrado en repos públicos y distribuyen APKs con código del juego**. Es un modelo que **no debemos copiar** (lo prohíben tus reglas). El patrón técnico (AES + secreto) sí sirve, pero en un repo privado y sin publicar APKs. | `.github/workflows/build.yml:20-52`, `ci/default.xbe.enc` [VERIFICADO] |
| H10 | El Native Loader ejecuta el código x86 original **directamente en una CPU x86 de 32 bits**: incompatible con ARM64. Además incluye `src/levels/translated/*_xl.cpp` "generados desde default.xbe": **no reutilizables** por procedencia. | `docs/developers/how-it-works.md:3-5`, `CMakeLists.txt:44,138`, cabecera de `src/levels/translated/tunisia_xl.cpp` [VERIFICADO] |
| H11 | En este entorno Cloud **no se puede descargar el Android SDK/NDK** (`dl.google.com` bloqueado por la política de red) y la API de GitHub Actions está **parcialmente restringida** (no secretos, variables, caché ni runners). | §2.3 y §2.4 [VERIFICADO] |
| H12 | El port sólo soporta **una** edición: disco "World", Title ID `0x41560051`, versión 1, SHA-1 de `default.xbe` = `bb33fd9d2fd2d667df9e669dcb6b47a347bdccbb`, XDK 5849. Otras ediciones tienen el código en otras direcciones. | `build.bat:20-32`, `config/game.toml:3-11`, `README.md` [VERIFICADO] |

**Qué necesito de ti para continuar** (detalle en §12): confirmar si tienes el volcado del juego y su SHA-1,
autorizar la creación de un repositorio privado, autorizar (o no) ampliar la red de Cloud a los hosts de Android, y
darme los datos de tu teléfono (modelo, SoC, versión de Android, RAM).

---

## 1. Método y alcance

- Clones **de sólo lectura** (en `/home/user/<owner>/<repo>`, fuera del repositorio) de los cinco repositorios del
  plan y del fork del SDK que usa el submódulo. Commits auditados en §3.1.
- Lectura de código, CMake, Gradle, scripts y workflows. Búsquedas con `grep` y comparación de árboles.
- Consultas de sólo lectura a la API de GitHub sobre tu fork.
- Búsquedas web para datos externos (límites de GitHub Actions, Android, NDK). La herramienta de lectura de páginas
  no pudo resolver `docs.github.com`, `github.blog` ni `android.googlesource.com` (fuera de la red permitida); usé el
  buscador web, que devuelve extractos de esas páginas, y lo marco como **[FUENTE]**.
- Para Bionic, en lugar de la web, cloné de forma dispersa (sólo cabeceras y docs) el espejo
  `github.com/aosp-mirror/platform_bionic` @ `731631f` (2025-03-26) y lo comprobé en el código.

**Lo que intenté y no se permitió:** compilar en un directorio temporal sólo las herramientas del SDK
(`xbe_recomp`, `xbe_symbols`), sin XBE ni código del juego, para verificar que funcionan en Linux. La política de
permisos de la sesión lo denegó (descargaba y compilaba código de terceros). **No lo reintenté ni lo rodeé.** Queda
como verificación pendiente de tu autorización (o para hacerla en GitHub Actions). Ver B-10 en
`RISKS_AND_BLOCKERS.md`.

**Lo que no hice a propósito:** instalar paquetes, tocar la configuración del entorno, crear workflows activos, crear
repositorios, usar o pedir archivos del juego, generar APKs.

---

## 2. Fase 0 — Entorno de Claude Code Cloud

### 2.1 Sistema [VERIFICADO]

| Elemento | Valor |
|---|---|
| SO | Ubuntu 24.04.5 LTS, kernel 6.18.44, x86_64 |
| CPU | 4 vCPU, Intel Xeon @ 2.10 GHz (1 hilo por núcleo) |
| RAM | 15 GiB, sin swap |
| Disco | 61 GB disponibles (asignación fija por sesión) |
| Virtualización | **Sin `/dev/kvm`**, sin flags vmx/svm → no hay emulador Android acelerado |
| Docker | Cliente 29.9.3; **el daemon no está en ejecución** |
| Persistencia | Contenedor efímero: lo que no se suba a Git se pierde |

### 2.2 Herramientas [VERIFICADO]

| Herramienta | Estado / versión | Comentario |
|---|---|---|
| Git | 2.43.0 | git-lfs 3.4.1 |
| CMake | 3.28.3 | El proyecto pide ≥ 3.25 (OK); Black-Android fija 3.31.6 para Android |
| Ninja | 1.11.1 | |
| Clang / LLD | 18.1.3 (Ubuntu) | `clang-cl` no disponible (sólo relevante para Windows) |
| GCC | 13.3.0 | |
| Python | 3.13.18 | pip 24.0 |
| Java | OpenJDK 21.0.13.1 | AGP 8.x acepta Java 17–21 |
| Gradle | 8.14.3 (`/opt/gradle`) | |
| Node / Go / Rust | 22.23.5 / 1.24.7 / 1.97.0 | no necesarios |
| gh CLI | 2.89.0 | sólo REST (`gh api`) |
| Vulkan por CPU | lavapipe (`/opt/lavapipe`) y SwiftShader (`/opt/swiftshader-llvm-fast`) | útil para pruebas de renderer en Linux, no Android |
| **Android SDK / `sdkmanager` / `adb`** | **No instalado** | |
| **Android NDK** | **No instalado** | |
| SDL3 (paquete) | No instalado | se compilaría desde fuente (lo hace el SDK con FetchContent) |
| glslang / glslc / spirv-cross / dxc / vulkaninfo | No instalados | |
| qemu / wine / 7z / xxd | No instalados | no necesarios |

### 2.3 Red [VERIFICADO]

Política del entorno: **"Limited"**, gestores de paquetes permitidos, sin hosts extra.

| Destino | Resultado | Implicación |
|---|---|---|
| `dl.google.com` (Android SDK/NDK) | **bloqueado** | No se puede instalar el NDK aquí sin ampliar la red |
| `maven.google.com`, `services.gradle.org`, `repo1.maven.org` | 200 | Gradle/AGP podrían resolver dependencias |
| Clonado `git` de repos públicos de GitHub | funciona (proxy git) | SDL3, Zydis, toml++, glslang, etc. se pueden obtener como fuente |
| Web de GitHub de otros repos (`github.com/.../releases`, `api.github.com` de terceros) | 403 | Sin páginas de releases de terceros desde aquí |
| `sdk.lunarg.com` | bloqueado | Sin Vulkan SDK de LunarG |
| `docs.github.com`, `github.blog`, `android.googlesource.com` (lector de páginas) | no resuelve | Documentación consultada vía buscador |

Para usar Android SDK/NDK en Cloud habría que añadir al menos `dl.google.com` a los dominios permitidos del entorno
(lo cambias tú en la configuración del entorno; ver
[docs](https://code.claude.com/docs/en/cloud-environments#network-access)). **No lo he solicitado**: no es
imprescindible si las compilaciones Android se hacen en GitHub Actions.

### 2.4 Acceso a GitHub desde esta sesión [VERIFICADO]

| Endpoint (sobre tu fork) | Resultado |
|---|---|
| Metadatos del repo, ramas | OK |
| `GET actions/workflows`, `actions/runs`, `actions/artifacts` | OK (0 workflows, 0 runs, 0 artefactos) |
| `actions/permissions`, `actions/secrets`, `actions/variables`, `actions/caches`, `actions/runners` | **403 "not permitted through this proxy"** |
| `environments` | 403 |
| Disparar workflows (`POST .../dispatches`), leer logs de jobs, descargar artefactos | **[POR VERIFICAR]** en el primer run real |

Consecuencia: **los secretos de GitHub Actions los tendrás que crear tú** desde la web de GitHub (funciona desde el
navegador del teléfono). Yo puedo leer el estado de los runs y la lista de artefactos.

### 2.5 Estado del repositorio [VERIFICADO]

| Elemento | Valor |
|---|---|
| Fork | `Godiablo/COD2-BRO-XBERecomp`, **público**, fork de `jbond2003/COD2-BRO-XBERecomp`, creado 2026-12-01, licencia GPL-3.0, sin workflows |
| `main` del fork | `9064783` = `main` de upstream (árboles idénticos, `diff -rq` sin diferencias) |
| Rama de trabajo | `claude/cod2-android-arm64-audit-b34o5d` (partía de `9064783`) |
| Submódulo `sdk` | `https://github.com/jbond2003/XboxXBERecomp.git` @ `12d6604231efc71142fe643ba916d58d59c11a1b`, **no inicializado** en el checkout |
| Punto de restauración | commit `9064783` (equivale al tag `0.1.1` + un cambio de README) |
| Protección de datos | `.gitignore` ya excluía `/assets/*` y `/generated/`; en esta fase lo amplié (XBE/ISO/APK/.so/claves en cualquier ruta) |

### 2.6 Conclusión de la Fase 0

| Punto del plan | Estado |
|---|---|
| 0.1 SO, hardware, almacenamiento, Git | COMPLETADO Y VERIFICADO |
| 0.2 Android SDK, NDK, CMake, Ninja, Java, Gradle, Python, Clang, SDL3 | COMPLETADO Y VERIFICADO (faltan SDK, NDK y SDL3) |
| 0.3 No instalar sin autorización | Cumplido (nada instalado) |
| 0.4 Estructura de directorios | PROPUESTA en `ANDROID_PORT_PLAN.md` §8 (sólo se creó `docs/android/`) |
| 0.5 Git inicializado | Ya existía |
| 0.6 Snapshot inicial | Commit `9064783` registrado como punto de restauración |
| 0.7 Documentos | COMPLETADO (7 documentos + este informe) |
| 0.8 Registro de cambios/pruebas/errores/decisiones/dependencias | DEFINIDO en `ANDROID_PORT_PLAN.md` §9 |
| 0.9 Nada propietario en Git | Cumplido; `.gitignore` reforzado |
| 0.10 Informe y espera de confirmación | Este documento |

---

## 3. Fase 1 — Auditoría de repositorios

### 3.1 Resumen [VERIFICADO]

| Id | Repositorio | URL accesible | Commit auditado | Último commit | Licencia | Tipo |
|---|---|---|---|---|---|---|
| A | [jbond2003/COD2-BRO-XBERecomp](https://github.com/jbond2003/COD2-BRO-XBERecomp) | Sí | `main` `9064783`; rama `claude/project-thread-ol0897` `c1f966a` | 2026-12-01 (rama), 2026-11-17 (`main`) | GPL-3.0 | Recompilación estática (port PC Windows) |
| B | [TGP482/XboxXBERecomp](https://github.com/TGP482/XboxXBERecomp) (también resuelve como `XboxXBE-Recomp`, mismo HEAD) | Sí | `main` `4a07436` | 2026-11-30 | MIT | Recompilador + runtime (SDK) |
| B' | [jbond2003/XboxXBERecomp](https://github.com/jbond2003/XboxXBERecomp) (submódulo de A) | Sí | `main` `12d6604` (fijado por A); `sdkupdate` `b85a8c3` | 2026-12-01 | MIT | Fork del SDK con cambios para CoD2 |
| C | [RanggaCasper/Black-Android](https://github.com/RanggaCasper/Black-Android) | Sí | `main` `8e9c6fc` (tag más reciente `v1.8.1`) | 2026-11-01 | MIT | **Port Android** (XboxXBE-Recomp → arm64) |
| D | [RanggaCasper/MostWanted-Android](https://github.com/RanggaCasper/MostWanted-Android) | Sí | `main` `c252e16` (tag más reciente `v1.4.0`) | 2026-11-09 | GPL-3.0 (SDK vendorizado MIT) | **Port Android + Linux** |
| E | [SmokeDoggy044/CoD2-BRO-Native-Loader](https://github.com/SmokeDoggy044/CoD2-BRO-Native-Loader) | Sí | `main` `7a607dc` (tag más reciente `v1.0.11`) | 2026-11-24 | GPL-2.0-or-later (+ partes LGPL-2.1 y CC0) | **Loader x86** + motor reescrito |

No revisé *issues* ni *releases* vía API (el proxy no da acceso a la API de repos de terceros y las páginas web
devuelven 403). Los tags y el historial se obtuvieron con `git`.

### 3.2 A — COD2-BRO-XBERecomp (repositorio base)

- **Qué es:** port nativo **Windows x64** de la versión Xbox, por recompilación estática con XboxXBE-Recomp. Dibuja con
  Direct3D 12 (`README.md`). Historial: `64fa955` (2026-11-05) → `0.1` (`5ed4f9d`, 2026-11-12) → `0.1.1`
  (`cb36710`, 2026-11-13) → `9064783` (2026-11-17). Desarrollo muy activo en `claude/project-thread-ol0897`
  (216 commits, +8.078/−655 líneas, 112 archivos frente a `main`; fija el SDK en `084b51a`).
- **Estructura:** `src/common` (menús, ratón/teclado, cursor, info del juego), `src/game` (hooks del juego, ~9.300
  líneas en total con `common`), `config/game.toml`, `fonts/` (OFL), `assets/` (vacío, para el juego), `sdk/`
  (submódulo).
- **Compilación:** `CMakeLists.txt` incluye `sdk/cmake/XbeRecomp.cmake` y llama a
  `add_xbe_image(CoD2BRO default.xbe game.toml ${GAME_PARTITIONS} game)`. `CMakePresets.json` sólo funciona en Windows
  (`"condition": hostSystemName == Windows`) y fuerza `-march=x86-64-v2`. `build.bat` exige Visual Studio + Clang +
  CMake + Ninja, comprueba el SHA-1 del XBE (`build.bat:22`), ejecuta `xbe_symbols` si `game.toml` no tiene
  `[symbols]` (ya lo tiene) y compila ("30 to 90 minutes", `build.bat:75`). `release.bat` empaqueta el ejecutable
  **sin código del juego**: el jugador compila su propio código en el primer arranque (clang/lld incluidos).
- **Configuración del juego:** `config/game.toml`: `title = 0x41560051`, `xdk = 5849`, `partitions = 256`,
  `entry = 0x1E7BC3`, 22 secciones de código (incluidas las de nivel: `PROLOGUE`, `ORAN`, `TUNISIA`, `KASSPASS`,
  `KASSRINE`, `LIBEATOR`, `GELA`, `PIANLUPO`, `TROINA`, `OMAHEACH`, `MONS1`, `EILEDORF`, `BUCHHOLZ`, `DRAGEETH`),
  `library = "CoD2BRO.dll"`, 254 símbolos XDK, `[abi]` para funciones LTCG y 19 `[[hook]]` en direcciones fijas.
- **Dependencias de Windows en el código del juego:** `windows.h` en `game_info.cpp`, `menu.cpp`,
  `mouse_keyboard.cpp`, `software_cursor.cpp` (+WIC), `pad_picture.cpp` (+WIC), `sharp_text.cpp`; recursos `.rc`
  (cursor, fuentes); `menu_mouse.cpp` usa el backend gráfico. El resto usa la abstracción del SDK
  (`kernel::R/W/HostPtr/CallGuest`), lo cual es portable.
- **Vídeo:** las películas son `.xbv` y las decodifica el propio código del juego (recompilado), no un códec externo
  (`src/game/movies.cpp:1-12`). No hay Bink (`BinkDoFrame = 0`).
- **Contenido no redistribuible:** ninguno en el repo (el `.gitignore` excluye `/assets/*` y `/generated/`).
  Requiere el XBE del usuario para compilar.

### 3.3 B / B' — XboxXBE-Recomp (SDK) y su fork en jbond2003

**Upstream TGP482** (`4a07436`, MIT, `SDK_VERSION` 0.1.0, 181 commits desde 2026-09-27):

- `tools/recomp`: recompilador x86 → C++ (Zydis). Descubre funciones, tablas de salto, excepciones C++, x87/SSE/MMX,
  funciones sustituibles, `[[hook]]` por instrucción, compilación incremental.
- `tools/symbols`: `xbe_symbols`, firma las funciones del XDK (`xdk/4831`, `5659`, `5849`) y escribe `game.toml`.
- `runtime/`: kernel Xbox (hilos, esperas, archivos, memoria, crypto, EEPROM), XDK (D3D8, DirectSound, XAPI, XNet),
  CPU (`dispatch.cpp`, `x86_ops.h`), GPU (D3D12, D3D11, **Vulkan**), audio **XAudio2**, entrada **SDL3**, app Windows.
- `cmake/XbeRecomp.cmake`: Windows puro (`add_executable(... WIN32 ...)`, enlaza `d3d12 dxgi xaudio2 dbghelp ws2_32...`,
  `lld-link.exe /machine:x64`, DLL de carga diferida, DXC de Windows descargado).
- Dirección del upstream: el 2026-11-08 **eliminó el harness headless de Linux** (`70572da`) y desde 2026-10-18
  compila el código del juego en una DLL en el PC del jugador (`b47e2e9`, `4256397`). Es decir, se aleja de los
  ports no-Windows.
- Renderer Vulkan upstream: exige **Vulkan 1.3** (`vulkan.cpp:923`), superficie **Win32** (`:929`),
  **`VK_KHR_push_descriptor`** (`:984`), **`textureCompressionBC` + `geometryShader` + timeline semaphores + dynamic
  rendering + synchronization2** (`:994-995`); carga `vulkan-1.dll` (`vulkan_api.cpp:14`) y compila HLSL→SPIR-V con
  **DXC** `dxcompiler.dll` (`spirv.cpp:29`). Usa geometry shaders para puntos/sprites.

**Fork jbond2003** (submódulo de A, `main` = `12d6604`, 151 commits; autores: TGP482 116, jbond2003 21,
Joshhhuaaa 14):

- Se separó del upstream hacia el 2026-10-31. **Conserva el harness Linux** (`harness/`: `build.sh`, `compat/windows.h`
  de 36 líneas, audio y backend nulos, **renderer de referencia por CPU**, guiones de mando) y añade
  `core/fiber.*`, `core/profiler.*`, `gpu/texture_override.*`, `xdk/5455`.
- Tiene ramas `#ifdef _WIN32 … #else` (POSIX) en `kernel/memory.cpp`, `threads.cpp`, `boot.cpp`, `disc.cpp`,
  `files.cpp`, `cpu/dispatch.cpp`, `core/fiber.cpp`, `core/diag.h`, `core/profiler.cpp`, y la macro de funciones
  débiles para ELF (`x86_ops.h:36-41`).
- **No contiene** `gpu/vulkan.cpp` ni `gpu/d3d11.cpp` en `main`; sí en la rama `sdkupdate` (`eac1e6a`, 2026-11-30:
  "Merge the upstream toolkit: Direct3D 11 and Vulkan renderers, six channel sound").
- Añade el paso del **modo de redondeo/FTZ de MXCSR del invitado al host** para CoD2 (`x86_ops.h:205-226`); en
  arquitecturas no x86 la escritura es `(void)v` (no-op).

### 3.4 C — Black-Android

- **Qué es:** port Android nativo del *Black* de Xbox con XboxXBE-Recomp, arm64, Vulkan, SDL3, sin emulador
  (`README.md`). 79 commits, tags `v1.0.0`…`v1.8.1`, MIT.
- **Arquitectura:** todo se enlaza en `libmain.so` (convención de SDL): runtime del SDK **sin** sus partes Windows
  (excluye `app/`, `core/input.cpp`, `gpu/d3d12|render_thread`, `audio/xaudio2`, `xdk/dsound|d3d8`), D3D8 y
  DirectSound propios (`src/d3d`, `src/sound`), host Android (`native/`: `main.cpp`, `vulkan.cpp`, `vk_shader.cpp`
  con **glslang 16.0.0**, `audio.cpp`, `input.cpp`, `touch.cpp`, `gyro.cpp`, `game_files.cpp`, `ui.cpp` ImGui,
  `update.cpp`), Java (`BlackActivity`, `GameImporter`, `UpdateChecker`).
- **Vulkan:** mínimo 1.1, hasta 1.3; dynamic rendering y timeline semaphores opcionales; superficie con
  `SDL_Vulkan_CreateSurface`; **descompresión BC1/BC3 por CPU** si la GPU no tiene `textureCompressionBC`
  (`native/vulkan.cpp:346-359,1145,1287,1387`).
- **Toolchain:** AGP 8.5.2, Gradle 8.7, Java 17, `compileSdk 34`, `minSdk 29`, `targetSdk 34`,
  **NDK 28.2.13676358**, **CMake 3.31.6**, `abiFilters "arm64-v8a"`, `ANDROID_STL=c++_shared`,
  `-fsigned-char -fno-strict-aliasing`, `-Wl,-z,max-page-size=16384`, `memfd_create` por syscall para API 29
  (`native/compat/crt.h`). El SDK se fija en TGP482 `99078b1` (2026-10-18), anterior a la DLL en el primer arranque.
- **CI:** `runs-on: windows-2025`, `timeout-minutes: 300`; descifra `ci/default.xbe.enc` (AES-256-CBC, PBKDF2
  200.000 iteraciones) con el secreto `XBE_KEY`; compila con `build.bat` (Visual Studio para el recompilador);
  **publica el APK como release pública**.
- **Dependencias no redistribuibles / atención:** `ci/default.xbe.enc` (copia cifrada del ejecutable del juego en un
  repo público) y APKs publicados con código del juego. El skin `app/src/main/assets/skins/buttons.png` es arte de un
  tercero (bagasromadon) sin licencia propia declarada.
- **Construcción:** "Building requires a Windows PC" (por su `build.bat`), aunque nada del pipeline lo exige
  técnicamente (ver D).

### 3.5 D — MostWanted-Android

- **Qué es:** port Android de *NFS Most Wanted* (Black Edition) construido sobre el host de Black-Android; también
  compila **para Linux x86-64** con `build.sh`. GPL-3.0; el SDK vendorizado (`sdk/`, `UPSTREAM_COMMIT` =
  `99078b1`) mantiene MIT, con ~13 archivos modificados frente a ese commit (memoria de 128 MB, idioma, mods, etc.).
- **`build.sh` (Linux):** compila el recompilador con clang (`tools/CMakeLists.txt`), extrae `default.xbe` de la ISO
  con `tools/xdvdfs.py` si hace falta, ejecuta `xbe_symbols`/`xbe_recomp` y compila el juego. **Demuestra que la
  recompilación no necesita Windows** (según el propio proyecto; no lo ejecuté).
- **Lecciones documentadas relevantes para nosotros:** *crashes* en teléfonos multinúcleo por carreras entre hilos del
  juego que en la Xbox (1 núcleo) no ocurrían, corregidos con bloqueos (`README.md`, sección Status); en Adreno usa
  render passes en vez de dynamic rendering por rendimiento; copias de seguridad de partidas y logs de *crash*
  (`crash_<fecha>.txt`) legibles por el usuario.
- **CI:** igual que Black (Windows, XBE cifrado en repo público, verificación del SHA-1, release pública).

### 3.6 E — CoD2-BRO-Native-Loader

- **Qué es:** "Custom Engine" para Linux y Windows **x86**: un *loader* que mapea el `default.xbe` original y **lo
  ejecuta directamente en la CPU x86** (`docs/developers/how-it-works.md:3-5`: "the PC's CPU runs it directly"),
  con kernel/XDK reimplementados y partes del motor decompiladas a C++. El loader exige una compilación **x86 de
  32 bits** (`CMakeLists.txt:44,138`). 379 commits, tags hasta `v1.0.11`. GPL-2.0-or-later.
- **Procedencia:** contiene `src/levels/translated/*_xl.cpp` (hasta 5,3 MB cada uno) con la cabecera
  "Generated by tools/translator/lift.py from default.xbe - do not edit". Es código derivado del ejecutable del juego
  publicado en un repo público, pese a que el README dice no contener código del juego. **No se debe reutilizar.**
- **Utilidad para nosotros:** referencia de ingeniería inversa (ya usada por el port de PC: `THIRD_PARTY_NOTICES.md`,
  comentarios "the loader notes" en `game.toml`) y documentación del motor (`docs/`). Su arquitectura es
  **incompatible** con ARM64 sin emulación x86.

### 3.7 Comparación de arquitecturas

| Aspecto | A + B' (port PC CoD2) | B upstream | C Black-Android | D MostWanted-Android | E Native Loader |
|---|---|---|---|---|---|
| Técnica | Recompilación estática x86→C++ | (SDK) | Recompilación estática | Recompilación estática | Ejecución x86 nativa + reimplementación |
| CPU destino | x86-64 Windows | x86-64 Windows | **arm64 Android** | **arm64 Android**, x86-64 Linux | x86 (32 bits) Linux/Windows |
| Gráficos | D3D12 (Vulkan en rama `sdkupdate`) | D3D12/D3D11/Vulkan 1.3 | **Vulkan 1.1+** | Vulkan 1.1+ | Vulkan 1.3 / D3D9 |
| Shaders | HLSL + FXC/DXC | HLSL + DXC | HLSL + **glslang** | HLSL + glslang | GLSL/HLSL propios |
| Audio | XAudio2 | XAudio2 | **SDL3** | SDL3 | propio |
| Hilos del juego | hilos del host | hilos del host | hilos del host | hilos del host + bloqueos | hilos del host |
| Fibras | Windows fibers / ucontext | — | — | — | propias |
| Dónde se genera el código del juego | PC del jugador | PC del jugador | CI (Windows) | CI (Windows) / PC | no aplica |
| Distribución | ZIP sin código del juego | — | **APK público con código** | **APK público con código** | binarios + código traducido |
| Útil para el port Android de CoD2 | Base del juego (hooks, config, fixes) | Recompilador; Vulkan como referencia | **Host Android** | Host Android + Linux, lecciones | Sólo referencia documental |

### 3.8 Matriz de componentes (punto 1.10)

Clasificación: **REUTILIZABLE** (sirve casi tal cual), **ADAPTABLE** (sirve con cambios), **INCOMPATIBLE** (no sirve
o no debe usarse), **DESCONOCIDO** (falta información).

| # | Componente | Origen | Licencia | Clase | Motivo |
|---|---|---|---|---|---|
| 1 | Recompilador `xbe_recomp` | B' `tools/recomp` | MIT | REUTILIZABLE | C++ portable; se ejecuta en el host de build (Linux) |
| 2 | `xbe_symbols` + `xdk/5849` | B' | MIT | REUTILIZABLE | `game.toml` ya tiene `[symbols]`; sólo se re-ejecuta si cambia el SDK |
| 3 | `config/game.toml` y hooks `src/game/*` | A | GPL-3.0 | ADAPTABLE | Ligados a la edición World; portables salvo los que usan Win32/D3D12 |
| 4 | Código generado (`generated/game`, 256 particiones) | derivado del XBE | **no redistribuible** | ADAPTABLE (sólo uso privado) | Compila para ARM64 si se ajustan macros/flags (`-fsigned-char`, `-ffp-contract=off`, ELF weak) |
| 5 | `cpu/x86_ops.h`, `dispatch.cpp` | B' | MIT | ADAPTABLE | Falta MXCSR→FPCR; `x86intrin.h` en no-Windows |
| 6 | Kernel HLE (memoria, hilos, objetos, archivos, disco, boot, rtl, crypto) | B' | MIT | ADAPTABLE | Ramas POSIX existentes; ajustar Bionic (memfd API 30), páginas 16 KB |
| 7 | Fibras `core/fiber.*` | B' | MIT | ADAPTABLE (reescritura parcial) | `ucontext` no existe en Bionic; crítico para scripts |
| 8 | D3D8 HLE `xdk/d3d8.cpp` | B' | MIT | ADAPTABLE | Contiene arreglos específicos de CoD2 (push buffers, shaders de vértice) |
| 9 | DirectSound + DSP `xdk/dsound.cpp`, `dsp_image.cpp` | B' | MIT | ADAPTABLE | Mezcla por software portable; salida a cambiar |
| 10 | XAPI, XNet, CRT math | B' | MIT | ADAPTABLE | System Link fuera del alcance inicial |
| 11 | Renderer D3D12 | B' | MIT | INCOMPATIBLE (referencia) | Sólo Windows; referencia funcional para CoD2 |
| 12 | Renderer Vulkan upstream | B / B' `sdkupdate` | MIT | ADAPTABLE (alto esfuerzo) | Requiere 1.3+BC+geometry+push descriptors+DXC+Win32 |
| 13 | Traducción de shaders a HLSL (`gpu/shaders.cpp`) | B' | MIT | ADAPTABLE | Compilable con glslang (como Black) |
| 14 | App Windows (`runtime/app/*`, `game_code.cpp`, splash, handover) | B' | MIT | INCOMPATIBLE | Reemplazar por host Android |
| 15 | Audio XAudio2 | B' | MIT | INCOMPATIBLE | Reemplazar por SDL3 audio |
| 16 | Entrada SDL3 `core/input.cpp` | B' | MIT | ADAPTABLE | SDL3 funciona en Android |
| 17 | Harness headless Linux | B' `harness/` | MIT | REUTILIZABLE (pruebas) | Pruebas en CI x64/arm64; para ejecutar necesita los datos del juego |
| 18 | UI/entrada del juego `src/common/*` | A (+MOHRS, MIT) | GPL-3.0 / MIT | ADAPTABLE | 6 archivos con `windows.h`/WIC/recursos `.rc` |
| 19 | Host Android `native/*` | C | MIT | ADAPTABLE (base candidata) | Hecho para SDK `99078b1` y para Black |
| 20 | D3D8/DirectSound propios de Black `src/d3d`, `src/sound` | C | MIT | DESCONOCIDO | Hay que compararlos con los de B' (que tienen arreglos de CoD2) |
| 21 | Java (`BlackActivity`, `GameImporter`, `UpdateChecker`) | C | MIT | ADAPTABLE | Importador con "acceso a todos los archivos"; preferible SAF (plan 13.2) |
| 22 | Configuración Gradle/CMake Android | C | MIT | ADAPTABLE | Referencia de versiones probadas en dispositivos reales |
| 23 | Skin de botones táctiles | C (bagasromadon) | **sin licencia declarada** | INCOMPATIBLE | No reutilizar sin permiso |
| 24 | `ci/default.xbe.enc` | C, D | contenido protegido | INCOMPATIBLE | No copiar ni usar |
| 25 | Patrón de CI (AES + secreto) | C, D | MIT / GPL-3.0 | ADAPTABLE | Sólo en repo privado, Linux, sin releases públicas |
| 26 | `tools/xdvdfs.py` | C, D | MIT / GPL-3.0 | REUTILIZABLE | Extraer `default.xbe` de una ISO (Termux o CI); no probado |
| 27 | Host Linux, copias de partidas, logs de *crash*, vídeo | D | GPL-3.0 | ADAPTABLE | Útil para pruebas y para la Fase 13 |
| 28 | Motor reescrito del Native Loader (`src/engine`, `render`, `audio`) | E | GPL-2.0+ | DESCONOCIDO / referencia | Otro motor; no encaja con el código recompilado |
| 29 | `src/levels/translated/*_xl.cpp` | E | derivado del XBE | INCOMPATIBLE | Procedencia: generado desde el `default.xbe` |
| 30 | Loader x86 (route-B) | E | GPL-2.0+ | INCOMPATIBLE | Ejecuta x86 nativo; exige 32 bits x86 |
| 31 | Documentación de ingeniería inversa | E | GPL-2.0+ | REUTILIZABLE (referencia) | Ya usada por A |
| 32 | Fuentes `fonts/` | A | OFL-1.1 | REUTILIZABLE | |

---

## 4. Hallazgos técnicos críticos para ARM64

| Id | Tema | Detalle | Evidencia | Acción propuesta (fase) |
|---|---|---|---|---|
| T1 | Redondeo SSE | CoD2 fija truncamiento (RC=11) al arrancar; el runtime lo copia al MXCSR del host. En ARM64 `x86_host_csr(v)` no hace nada. | `x86_ops.h:205-226` [VERIFICADO] | Mapear RC→`FPCR.RMode` (bits 22-23) y FZ/DAZ→`FPCR.FZ` (bit 24); guardar/restaurar en cambios de fibra/hilo (F3/F6) |
| T2 | FMA | En AArch64 clang fusiona `a*b+c` por defecto (`-ffp-contract=on`); x86-64-v2 no tiene FMA, así que el PC no fusiona. Resultados distintos (física, vehículos). Black/MostWanted no lo desactivan. | `Black-Android/CMakeLists.txt:105` [VERIFICADO]; comportamiento de clang [INFERIDO] | Compilar el código generado con `-ffp-contract=off` y probar (F3) |
| T3 | `char` con signo | x86: `char` con signo; ARM64: sin signo. | `Black-Android/CMakeLists.txt:101` [VERIFICADO] | `-fsigned-char` en todo (F5) |
| T4 | Fibras | `getcontext/makecontext/swapcontext` no existen en Bionic. | `fiber.cpp:92,97,110`; Bionic `libc.map.txt` sin esos símbolos [VERIFICADO] | Cambio de contexto propio en ensamblador AArch64 (x19-x30, sp, d8-d15, FPCR), con tests (F9) |
| T5 | Orden de memoria | Hilos del juego = hilos del host (`CreateThread` con 64 MB de pila). x86 es TSO, ARM64 es débil; la Xbox tenía 1 núcleo. | `threads.cpp:98` (TGP482); README de MostWanted [VERIFICADO] | Evaluar: afinidad de todos los hilos del juego a 1 núcleo grande, barreras, o bloqueos puntuales; tests de estrés (F9) |
| T6 | Atómicos no alineados | `lock` → `__atomic_*` sobre direcciones del invitado; x86 permite atómicos no alineados, ARM64 da `SIGBUS`. | `codegen_int.cpp:61-72,120-123,317-344` [VERIFICADO] | Detectar en logs; ruta lenta con bloqueo global si hace falta (F3) |
| T7 | Memoria del invitado | Reserva de 4 GB + doble mapeo de la RAM física (0x80000000 y 0xF0000000) con `memfd_create`; Bionic lo trae desde API 30. | `memory.cpp:58-63` (B'); Bionic `sys/mman.h:196` `__INTRODUCED_IN(30)` [VERIFICADO] | Syscall para API 29 (como Black, `crt.h`); dirección base variable (F6) |
| T8 | Páginas de 16 KB | Android 15+ puede usar páginas de 16 KB; la Xbox usa 4 KB. | Black enlaza con `max-page-size=16384` [VERIFICADO] | Revisar granularidad de commit/protección en `memory.cpp` (F6) |
| T9 | GPU móvil | Sin BC ni geometry shaders garantizados; swapchain `B8G8R8A8` no siempre disponible; Vulkan 1.1 en Android 10. | `vulkan.cpp:51,994` (B); docs Android [FUENTE] | Partir del renderer de Black (1.1, BC por CPU, formatos dinámicos) y portar los arreglos D3D de CoD2 (F7) |
| T10 | Compilador de shaders | DXC sólo como DLL de Windows en el SDK. | `spirv.cpp:29` [VERIFICADO] | glslang (HLSL→SPIR-V) en el dispositivo, como Black; caché persistente (F7) |
| T11 | ABI de enlace | `__declspec`, `/alternatename`, DLL con carga diferida, `lld-link`, `_fltused`. | `x86_ops.h:26-42`, `XbeRecomp.cmake:101,115-126` (B') [VERIFICADO] | Usar la rama ELF (`weak`) existente y enlazar todo en `libmain.so` (como Black) (F5) |
| T12 | Edición única | Hooks y símbolos con direcciones fijas para el SHA-1 `bb33fd9d…`. | `build.bat:22`, `game.toml` [VERIFICADO] | Verificar SHA-1 antes de compilar; rechazar otras ediciones (F2) |

---

## 5. Qué se puede ejecutar en cada sitio

| Tarea | Claude Code Cloud | GitHub Actions (repo público) | GitHub Actions (repo privado) | Tu teléfono |
|---|---|---|---|---|
| Editar código, docs, CMake/Gradle | **Sí** [VERIFICADO] | — | — | — |
| Compilar y probar código portable en Linux x86-64 (tests unitarios, sin juego) | Sí (clang 18) | Sí | Sí | — |
| Probar en ARM64 nativo (Linux, sin Android) | No (x86-64) | **Sí** (`ubuntu-24.04-arm`, 4 vCPU) [FUENTE] | Sí (2 vCPU) [FUENTE] | — |
| Instalar Android SDK/NDK | **No** (red bloqueada; posible si permites `dl.google.com`) | Sí | Sí | — |
| APK de diagnóstico **sin** código del juego | No (sin NDK) | **Sí** (gratis) | Sí | instalar y probar |
| Recompilar el XBE → C++ | Sólo si el XBE llega a la sesión (no recomendado) | **No** (sería público) | **Sí** | — |
| Compilar el código del juego para arm64 y empaquetar APK | No (sin NDK) | **No** | **Sí** | — |
| Guardar el XBE cifrado y la clave | No | **No** | **Sí** (secreto) | crear/cifrar |
| Ejecutar el juego y jugar | No | No | No | **Sí (único sitio)** |
| Ver la pantalla, logs, *crashes* | Sólo lo que compartas | — | — | **Sí** |
| Configurar secretos de Actions | **No** (API bloqueada) | — | — | **Sí** (web de GitHub) |

---

## 6. ¿Runners Linux, Windows o combinación?

**Recomendación: sólo Linux** para todo el flujo Android.

- La compilación Android es cruzada (NDK) y funciona en Linux x86-64 [FUENTE: práctica estándar del NDK].
- El recompilador y `xbe_symbols` son C++ portable (Zydis, toml++), y MostWanted-Android los compila en Linux
  [VERIFICADO lectura de `build.sh`; **no ejecutado aquí**].
- Black/MostWanted usan `windows-2025` sólo porque su `build.bat` usa Visual Studio; no es un requisito técnico.
- Los minutos de Windows cuestan más que los de Linux en repos privados [FUENTE].
- **Linux arm64** (`ubuntu-24.04-arm`): útil para ejecutar tests del runtime **en ARM64 real** (fibras, FPCR,
  atómicos, orden de memoria) antes de llegar a Android. Gratis en el repo público.
- **Windows (opcional):** sólo si se quiere mantener la build de PC de referencia (plan 6.4). Necesita el XBE, así que
  sería en el repo privado y ocasional.

---

## 7. Cómo se ejecuta la recompilación estática

Flujo actual del proyecto (Windows), traducido a Linux:

1. **Verificar la entrada:** SHA-1 de `default.xbe` = `bb33fd9d2fd2d667df9e669dcb6b47a347bdccbb` (si no coincide, se
   detiene: otra edición tiene el código en otras direcciones).
2. **Herramientas:** compilar `xbe_recomp` y `xbe_symbols` (C++20, clang) con Zydis v4.1.1 y toml++ v3.4.0.
3. **Símbolos:** `xbe_symbols assets/default.xbe sdk/xdk --library <lib> --out config/game.toml`. *No hace falta*:
   `config/game.toml` ya trae `[symbols]`, `[data]`, `[abi]` y los hooks.
4. **Recompilación:** `xbe_recomp config/game.toml --xdk sdk/xdk` → `generated/game/`:
   `x86_recomp.0.cpp` … `x86_recomp.255.cpp`, `x86_func_mapping.cpp`, `x86_recomp_shared.h`, `image_symbols.h`,
   `hook_exports.h`, `exports.def`, `imports.def` (según `XbeRecomp.cmake`).
5. **Compilación para Android:** las 256 particiones con NDK clang (`--target=aarch64-linux-android29`, `-O2`,
   `-fno-strict-aliasing`, `-fsigned-char`, `-ffp-contract=off`), junto con el runtime adaptado y el host Android, en
   `libmain.so`.
6. **Empaquetado:** Gradle → APK `arm64-v8a`.

Notas: el código generado es **derivado del juego** y nunca debe subirse a un repo público ni a un artefacto público.
El tiempo del paso 5 **no está medido** (referencias: 30–90 min en PC, `build.bat:75`; 15–60 min en Linux según
MostWanted).

---

## 8. Cómo suministrar los archivos del juego sin publicarlos

Para **compilar** sólo hace falta `default.xbe` (unos MB; tamaño exacto [POR VERIFICAR]). Las carpetas de datos (varios
GB) sólo hacen falta **en el teléfono**, para jugar.

| Opción | Dónde vive el XBE | Ventajas | Inconvenientes | Valoración |
|---|---|---|---|---|
| **A** | Repo **privado**: `ci/default.xbe.enc` (AES-256 + PBKDF2) + secreto `XBE_KEY` | Simple, reproducible, sin terceros | Hay que crear el repo privado y cifrar el archivo (Termux en el teléfono, o en la sesión) | **Recomendada** |
| B | *Release asset* cifrado en el repo privado | No ensucia el historial | Subida desde el navegador del móvil | Alternativa |
| C | Almacenamiento externo propio (Drive/Dropbox) + credencial como secreto | XBE fuera de GitHub | Más secretos y superficie de ataque | Sólo si no se quiere en GitHub |
| D | Subir el XBE a una sesión de Claude Code Cloud y compilar allí | Sin minutos de Actions | Efímero; requiere ampliar la red; el XBE pasa por la sesión | Alternativa de respaldo |
| ✗ | Cualquier repo **público** (incluido tu fork), aunque esté cifrado | — | Distribuye una copia del juego | **Prohibido** |

En el teléfono, para obtener `default.xbe` de una ISO sin PC: Termux + Python + un extractor XDVDFS (p. ej.
`tools/xdvdfs.py` de Black-Android, MIT) [no probado]. Y comprobar el SHA-1 con `sha1sum`.

---

## 9. Arquitectura de compilación reproducible propuesta (resumen)

Detalle completo, con borrador de workflow, en `ANDROID_PORT_PLAN.md` §4.

- **Dos repositorios:**
  - **Público** (tu fork): código del port, documentación, tests y CI **sin nada del juego** (tests del runtime en
    Linux x64 y ARM64; APK de diagnóstico sin código del juego).
  - **Privado nuevo** (no fork): sólo el workflow de "build del juego", el XBE cifrado y los secretos. Hace checkout del
    repo público en un commit fijado, recompila, compila para arm64, empaqueta y sube el APK como **artefacto privado
    de vida corta**. Nunca publica *releases*.
- **Fijación de versiones:** commit del repo público, commit del SDK, NDK, CMake, AGP/Gradle, SDL3, glslang, Zydis,
  toml++ — todos explícitos y registrados.
- **Caché:** el código generado sólo cambia si cambia el recompilador o `game.toml`; la librería del juego compilada se
  cachea por hash de sus entradas para que las iteraciones normales no recompilen las 256 particiones.
- **Seguridad:** verificar SHA-1, no imprimir código generado en logs (`-w`), artefactos con retención corta, clave de
  firma propia como secreto.

---

## 10. ¿Se puede completar sin PC? Veredicto, limitaciones y alternativas

**Veredicto:** **sí para desarrollar y compilar; sí para probar, pero sólo con tu teléfono y tu ayuda; no para volcar
el disco.** Ningún paso del pipeline exige un PC propio, siempre que existan el repo privado y tu copia del juego.

| Limitación | Causa técnica | Alternativa |
|---|---|---|
| El fork no puede ser privado | Regla de GitHub para forks de repos públicos | Repo privado nuevo (puedo crearlo si me lo pides) |
| Volcar el disco | Los discos de Xbox no se leen en lectores normales ni en un teléfono | Xbox modificada + FTP al teléfono, o un volcado que ya tengas |
| Sin emulador Android útil | Sin KVM en Cloud; KVM en runners arm64 no confirmado; un emulador no refleja Vulkan/rendimiento | Tu teléfono; opcionalmente Firebase Test Lab (plan Spark: 5 pruebas/día en dispositivos físicos [FUENTE]) para humo |
| CI privada lenta y con cuota | 2 vCPU, 6 h por job, minutos incluidos limitados [FUENTE] | Caché, particionado en varios jobs, runners más grandes de pago, o compilar en Claude Cloud |
| Sin NDK en Cloud | `dl.google.com` bloqueado | Permitir ese host en el entorno, o compilar sólo en Actions |
| Secretos | La API de secretos está bloqueada desde Cloud | Los creas tú en la web de GitHub (funciona en móvil) |
| Depurar *crashes* sin `adb` | Sin PC no hay `adb` por USB | Logs y *tombstones* escritos por la app en una carpeta accesible y botón "compartir logs"; `adb` por depuración inalámbrica desde Termux en el mismo teléfono (Android 11+) |
| `Android/data` inaccesible | Restricción de Android 11+ | La app debe exportar logs/partidas con SAF o compartir |
| Descarga de artefactos desde Cloud | El enlace de descarga redirige a otro host | [POR VERIFICAR]; si falla, me compartes el archivo |

Otras alternativas, si hiciera falta potencia: GitHub Codespaces (entorno en la nube usable desde el navegador del
teléfono; cuotas [POR VERIFICAR]) o una VM en la nube de pago.

---

## 11. Bloqueos

Lista completa, con estado y mitigación, en `RISKS_AND_BLOCKERS.md`. Bloqueos que impiden empezar la Fase 2:

- **B-01** Sin archivos del juego del usuario (ni hash) → no se puede auditar la edición (Fase 2).
- **B-02** Fork público → falta el repo privado para builds con el juego.
- **B-03** Sin datos del dispositivo de pruebas.

---

## 12. Próximos pasos propuestos (requieren tu autorización)

1. **Tú:** confirmar si tienes el volcado; calcular el SHA-1 de `default.xbe` en el teléfono (Termux: `sha1sum`) y
   decirme el resultado (sólo el hash, no el archivo).
2. **Tú:** decidir si creo el repo privado (p. ej. `cod2bro-android-build`) o lo creas tú.
3. **Tú:** decirme modelo, SoC, versión de Android y RAM del teléfono (y si es posible la versión de Vulkan).
4. **Yo, con tu autorización:** primer workflow **de sondeo** en el repo público (sin juego): imprime CPU/RAM/disco,
   `/dev/kvm`, versiones de NDK/SDK preinstaladas en `ubuntu-24.04` y `ubuntu-24.04-arm`, y compila sólo las
   herramientas del SDK. Requiere que actives Actions en el fork (en los forks vienen desactivadas por defecto).
5. **Después:** Fase 2 (identificación de tu copia) y Fase 3 (auditoría de la recompilación), siguiendo el plan.

---

## 13. Referencias

Repositorios (commits auditados en §3.1):

- https://github.com/jbond2003/COD2-BRO-XBERecomp
- https://github.com/TGP482/XboxXBERecomp (= https://github.com/TGP482/XboxXBE-Recomp)
- https://github.com/jbond2003/XboxXBERecomp
- https://github.com/RanggaCasper/Black-Android
- https://github.com/RanggaCasper/MostWanted-Android
- https://github.com/SmokeDoggy044/CoD2-BRO-Native-Loader
- https://github.com/aosp-mirror/platform_bionic (espejo de Bionic, commit `731631f`)

Documentación externa consultada vía buscador **[FUENTE]**:

- GitHub — runners alojados: https://docs.github.com/en/actions/reference/runners/github-hosted-runners
- GitHub — runners arm64 en repos privados (2026-01-29): https://github.blog/changelog/2026-01-29-arm64-standard-runners-are-now-available-in-private-repositories
- GitHub — más potencia para repos públicos (4 vCPU): https://github.blog/2024-01-17-github-hosted-runners-double-the-power-for-open-source/
- GitHub — límites de Actions (6 h por job): https://docs.github.com/en/actions/reference/actions-limits
- GitHub — facturación de Actions: https://docs.github.com/en/billing/concepts/product-billing/github-actions
- GitHub — cambios de precios 2026: https://github.blog/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/
- GitHub — visibilidad de forks: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-permissions-and-visibility-of-forks
- GitHub — descargar artefactos: https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts
- Android — implementar Vulkan (1.1 en Android 10, 1.3 en Android 13+): https://source.android.com/docs/core/graphics/implement-vulkan
- Android — Android Vulkan Profiles: https://developer.android.com/ndk/guides/graphics/android-vulkan-profile
- Android — descargas del NDK: https://developer.android.com/ndk/downloads
- Firebase Test Lab — cuotas: https://firebase.google.com/docs/test-lab/usage-quotas-pricing
- Claude Code — red de los entornos cloud: https://code.claude.com/docs/en/cloud-environments#network-access
