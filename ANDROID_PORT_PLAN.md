# Plan del port Android ARM64

Objetivo final: **Call of Duty 2: Big Red One — Xbox clásica → Android — ARM64 nativo — Vulkan — sin emulación de
Xbox.** El código x86 del juego se recompila estáticamente a C++ y se compila para arm64; el kernel y las bibliotecas
del XDK se implementan a nivel de API. Sin xemu, RetroArch, Winlator, Wine, Box64 ni emulación de CPU.

Este documento recoge el plan, la arquitectura de compilación propuesta y el registro de decisiones. La auditoría que
lo justifica está en [`docs/android/AUDIT_PHASE_0_1.md`](docs/android/AUDIT_PHASE_0_1.md).

> **Estado (2026-12-01):** Fases 0 y 1 completadas. Requisito final de instalación incorporado (sección siguiente).
> Todo lo demás es **propuesta pendiente de tu aprobación**. Nada de este documento está implementado, compilado ni
> probado, salvo que se diga lo contrario.

---

## Requisito final obligatorio: instalación como MostWanted-Android (añadido 2026-12-01)

Por decisión del usuario, el producto final se instala y se usa como MostWanted-Android:

| Paso del usuario | Qué hace la app |
|---|---|
| 1. Instalar la APK | La APK ya trae el código del juego **recompilado para arm64** (en `libmain.so`), el runtime, el renderer Vulkan, el audio, la entrada y la interfaz Android. **Ningún archivo original del juego va dentro.** |
| 2. Seleccionar la carpeta con los datos originales de Xbox | Selector del sistema (SAF, `ACTION_OPEN_DOCUMENT_TREE`); se guarda el permiso de lectura con `takePersistableUriPermission`. |
| 3. Esperar la validación de archivos | SHA-1 de `default.xbe` = `bb33fd9d2fd2d667df9e669dcb6b47a347bdccbb` y presencia/tamaño de los archivos necesarios (lista a obtener en la Fase 2), con progreso y errores claros. |
| 4. Iniciar el juego | Botón *Jugar*. En los siguientes arranques se entra directamente si la carpeta sigue siendo válida. |

Reglas que se derivan:

- La recompilación estática (`xbe_recomp`) y la compilación ARM64 ocurren **sólo en el pipeline de build** (repo
  privado, §4), **nunca en el teléfono**. La APK no lleva recompilador ni compilador.
- Los datos originales quedan **fuera de la APK**, en la carpeta del usuario, con acceso de **sólo lectura**. Partidas,
  ajustes, logs y caché de shaders van al almacenamiento propio de la app.
- La app **recuerda la carpeta** (URI del árbol + permiso persistente). Si el permiso se revoca o la carpeta
  desaparece o cambia, vuelve al paso 2 explicando el motivo.
- Diferencias deliberadas con MostWanted-Android: (a) **SAF** en lugar de "acceso a todos los archivos"
  (`MANAGE_EXTERNAL_STORAGE`) y carpeta fija; (b) como la APK contiene código derivado del ejecutable del juego, se
  compila en el repositorio privado para tu uso personal y **no se publica** (MostWanted sí publica las suyas).

### Acceso a archivos con SAF: qué necesita el motor

Comprobado en el código (2026-12-01):

- Archivos sueltos: el runtime del SDK fijado abre por **ruta del host** con `std::fopen`
  (`sdk/runtime/kernel/files.cpp:425-426,463-464`).
- Imágenes ISO: `sdk/runtime/kernel/disc.cpp` abre con `open()` y lee con `pread()` (líneas 74 y 84).
- Black-Android (y MostWanted, que usa su host) **no usa SAF**: pide `MANAGE_EXTERNAL_STORAGE`
  (`app/src/main/AndroidManifest.xml:19`) y busca una carpeta fija con `std::filesystem`
  (`native/game_files.cpp:41,94-99`).

Un árbol SAF entrega URIs `content://`, no rutas: **el motor necesita una adaptación**. Opciones:

| Opción | Cómo funciona | Ventajas | Inconvenientes |
|---|---|---|---|
| **A — Capa de archivos SAF (preferida)** | Al validar, se indexa el árbol una vez (ruta relativa → URI del documento, tamaño) y se guarda el índice. El runtime abre cada archivo con `ContentResolver.openFileDescriptor(uri, "r")` (vía JNI) y trabaja con el descriptor nativo (`fdopen`/`pread`). Una ISO dentro de la carpeta usa un único descriptor en `disc.cpp`. | No copia GB; los datos siguen fuera; encaja con "recordar la carpeta" | Hay que cambiar `files.cpp` para abrir mediante una interfaz en lugar de `fopen(ruta)`; coste de IPC al abrir cada archivo (a medir) |
| B — Importación al almacenamiento de la app | Copiar los datos una vez a `getExternalFilesDir()` | El motor sigue usando rutas POSIX | Duplica varios GB, primera copia lenta, se borra al desinstalar; contradice en parte "datos externos" |
| C — Acceso a todos los archivos (modelo Black/MostWanted) | `MANAGE_EXTERNAL_STORAGE` + rutas | Motor sin cambios | No es SAF (incumple el requisito); permiso amplio (el plan 13.13 pide evitarlo) |

**Recomendación preliminar: A, con B como reserva** si las mediciones en tu teléfono muestran que SAF es demasiado
lento. Se decide en la Fase 4 tras un prototipo SAF dentro del APK de diagnóstico, que **no necesita archivos del
juego** (se mide con cualquier carpeta). C sólo se usaría con tu aprobación explícita.

Fases afectadas: 2 (lista de archivos para validar), 4 (decisión A/B), 5 (prototipo SAF), 6 (interfaz de archivos del
runtime), 13 (selección, validación, persistencia, partidas), 14 (permiso revocado, carpeta movida), 16 (pruebas I-1 a
I-8 de `TEST_PLAN.md`).

---

## 1. Principios

1. Ningún archivo del juego (XBE, ISO, datos) ni nada derivado de él (código recompilado, APK con ese código) entra en
   un repositorio o artefacto **público**.
2. Los archivos del juego los aporta el usuario, de su copia legal, y sólo se usan en un repositorio **privado** o en
   su teléfono.
3. Nada se marca como hecho sin verificarlo; los estados son: COMPLETADO Y VERIFICADO, PARCIAL, BLOQUEADO,
   NO IMPLEMENTADO, NO PROBADO.
4. Cambios pequeños, con commit y registro; nada destructivo sin copia y explicación.
5. Versiones fijadas (commits y números exactos) para que cada build sea reproducible.

## 2. Estado por fase

| Fase | Tema | Estado |
|---|---|---|
| 0 | Preparación y seguridad | COMPLETADO Y VERIFICADO (ver auditoría §2) |
| 1 | Auditoría de repositorios | COMPLETADO (lectura de código; sin compilar nada — ver auditoría §1) |
| 2 | Identificación de la copia del juego | BLOQUEADO (B-01: faltan los archivos/hash del usuario) |
| 3 | Auditoría del XBE y de la recompilación | NO INICIADO |
| 4 | Arquitectura Android | NO INICIADO (dirección preliminar en §5) |
| 5 | Entorno de compilación | NO INICIADO (diseño propuesto en §4) |
| 6–15 | Runtime, Vulkan, audio, hilos/fibras/memoria, gameplay, vídeo, controles, archivos, UI, optimización | NO INICIADO |
| 16 | Pruebas integradas y campaña | NO INICIADO (matriz en `TEST_PLAN.md`) |
| 17–19 | APK, documentación final, criterios de éxito | NO INICIADO |

## 3. Base de código (provisional)

| Elemento | Elección provisional | Motivo | Se revisa en |
|---|---|---|---|
| Juego | Tu fork, `main` `9064783` (= upstream `main`, tag `0.1.1` + cambio de README) | Estable y etiquetado; la rama de desarrollo de upstream cambia a diario | Fase 3 |
| SDK | `jbond2003/XboxXBERecomp` `12d6604` (el fijado por el submódulo) | Tiene ramas POSIX, harness Linux, fibras y arreglos de CoD2 | Fase 3 (valorar `sdkupdate`, que trae Vulkan/D3D11) |
| Host Android | Referencia principal: Black-Android `8e9c6fc` (MIT) | Ya resuelve Vulkan 1.1, glslang, SDL3, NDK y Android 10+ con el mismo SDK | Fase 4 |

Para cambiar el SDK hará falta un fork propio del SDK (público, porque es código MIT sin nada del juego) y apuntar el
submódulo a él. Se decidirá en la Fase 4.

---

## 4. Arquitectura de compilación propuesta

### 4.1 Modelo de dos repositorios

```
 Repositorio PÚBLICO (tu fork Godiablo/COD2-BRO-XBERecomp)        Repositorio PRIVADO nuevo (no fork)
 ─────────────────────────────────────────────────────────        ─────────────────────────────────────
 código del port, docs, tests, CI SIN el juego                    sólo: workflow "build-game",
   • tests del runtime portable: Linux x64 y Linux arm64            ci/default.xbe.enc (cifrado),
   • APK de diagnóstico SIN código del juego (Fase 5)               secretos (XBE_KEY, clave de firma)
   • nunca: XBE, ISO, generated/, APK del juego                   │
                    │                                              │ checkout del repo público en un commit
                    └──────────── commit fijado ───────────────────┘ fijado → recompila → compila arm64 →
                                                                     APK → artefacto PRIVADO (3 días)
                                                                                     │
                                                                  tu teléfono: descargar, instalar, probar,
                                                                  compartir logs en el chat
```

- El repositorio público no necesita ningún secreto. El privado lee el público sin token (es público).
- **El privado nunca publica *releases*** y sus artefactos caducan pronto (`retention-days` bajo).
- Puedo crear el repositorio privado si me lo pides (desde esta sesión es posible crear repos privados en tu cuenta);
  los **secretos los tienes que crear tú** en la web de GitHub (la API de secretos está bloqueada desde Cloud).

### 4.2 Workflows del repositorio público (sin el juego)

| Workflow | Runner | Qué hace | Fase |
|---|---|---|---|
| `probe` (una vez) | `ubuntu-24.04`, `ubuntu-24.04-arm` | Imprime CPU/RAM/disco, `/dev/kvm`, NDK/SDK preinstalados; compila sólo `xbe_recomp`/`xbe_symbols` | 5 (primer paso, con tu autorización) |
| `host-tests` | `ubuntu-24.04` y `ubuntu-24.04-arm` | Tests unitarios del runtime portable: fibras, FPCR/MXCSR, memoria (memfd, 16 KB), atómicos, carreras | 5–9 |
| `android-diag` | `ubuntu-24.04` | APK de diagnóstico: SDL3 + Vulkan + audio + entrada, **sin código del juego** | 5, 7, 8, 12 |

Recordatorio: en los forks, GitHub Actions viene **desactivado** hasta que lo activas en la pestaña *Actions*.

### 4.3 Workflow del repositorio privado (con el juego)

Pasos:

1. Checkout del repo privado y del público en el commit pedido (con el submódulo del SDK).
2. Descifrar `ci/default.xbe.enc` con `XBE_KEY` y **verificar el SHA-1** `bb33fd9d2fd2d667df9e669dcb6b47a347bdccbb`
   (si no coincide, se detiene).
3. Compilar `xbe_recomp` (Linux, clang) y ejecutarlo → `generated/game` (256 particiones).
4. Compilar el código generado para `arm64-v8a` con el NDK → biblioteca estática del juego.
5. Gradle → APK firmado (clave de depuración o clave propia guardada como secreto).
6. Subir el APK como artefacto privado de vida corta, y aparte los símbolos sin *strip* (para analizar *crashes*).

Reglas de seguridad: sin `set -x`; compilar el código generado con `-w` para no volcarlo en los logs; nunca usar
disparadores `pull_request` en el repo privado; ningún paso imprime contenido del XBE ni del código generado.

Caché (para no agotar minutos):

| Qué | Clave de caché |
|---|---|
| Herramientas del SDK | commit del SDK + versión del compilador |
| `generated/game` | SHA-1 del XBE + hash de `tools/recomp` + hash de `config/game.toml` |
| Biblioteca del juego arm64 | hash de `generated/game` + flags + versión del NDK |
| Gradle / dependencias | archivos de Gradle |

Si la compilación del código generado no cabe en un job de 6 h con 2 vCPU, se reparten las 256 particiones en varios
jobs (matriz) y se enlaza al final.

### 4.4 Borrador de workflow privado

**BORRADOR — NO EJECUTADO, NO VÁLIDO TODAVÍA.** Las versiones y los pasos marcados `TODO` se fijan en la Fase 5.

```yaml
# .github/workflows/build-game.yml del repositorio PRIVADO
name: build-game
on:
  workflow_dispatch:
    inputs:
      port_ref:
        description: "Commit del repositorio público del port"
        required: true
permissions:
  contents: read
concurrency:
  group: build-game
jobs:
  build:
    runs-on: ubuntu-24.04
    timeout-minutes: 350
    env:
      XBE_SHA1: bb33fd9d2fd2d667df9e669dcb6b47a347bdccbb
    steps:
      - uses: actions/checkout@v5          # TODO: fijar por SHA
      - uses: actions/checkout@v5          # TODO: fijar por SHA
        with:
          repository: Godiablo/COD2-BRO-XBERecomp
          ref: ${{ inputs.port_ref }}
          path: port
          submodules: recursive
      - name: Descifrar y verificar default.xbe
        env:
          XBE_KEY: ${{ secrets.XBE_KEY }}
        run: |
          umask 077
          mkdir -p port/assets
          printf '%s' "$XBE_KEY" > "$RUNNER_TEMP/xbe.key"
          openssl enc -d -aes-256-cbc -md sha256 -pbkdf2 -iter 200000 \
            -in ci/default.xbe.enc -out port/assets/default.xbe -pass "file:$RUNNER_TEMP/xbe.key"
          rm -f "$RUNNER_TEMP/xbe.key"
          echo "$XBE_SHA1  port/assets/default.xbe" | sha1sum -c -
      - name: Recompilar
        run: echo "TODO Fase 5: compilar xbe_recomp y generar generated/game (con caché)"
      - name: Compilar para arm64 y empaquetar
        run: echo "TODO Fase 5: NDK + Gradle (con caché)"
      - uses: actions/upload-artifact@v5   # TODO: fijar por SHA
        with:
          name: cod2bro-android-${{ inputs.port_ref }}
          path: port/android/app/build/outputs/apk/**/*.apk
          retention-days: 3
          if-no-files-found: error
```

### 4.5 Versiones candidatas (a validar en la Fase 5, no fijadas)

| Herramienta | Candidata | Evidencia |
|---|---|---|
| Android NDK | `28.2.13676358` (probado por Black/MostWanted) o r29 `29.0.14206865` (estable más reciente según la web) | `Black-Android/app/build.gradle:22`; [FUENTE] página de descargas del NDK |
| CMake (Android) | 3.31.6 | `Black-Android/app/build.gradle:76` |
| AGP / Gradle / Java | AGP 8.5.2 + Gradle 8.7 + Java 17 (Black); en Cloud hay Gradle 8.14.3 y Java 21 | `Black-Android/build.gradle`, `gradle-wrapper.properties` |
| compileSdk / minSdk / targetSdk | 34 / 29 / 34 | Black-Android; el plan maestro propone Android 10+ |
| SDL3 | `release-3.4.16` | `sdk/THIRD_PARTY.txt`, `Black-Android/app/build.gradle` |
| glslang | 16.0.0 | `Black-Android/CMakeLists.txt:79` |
| Zydis / toml++ / ImGui | v4.1.1 / v3.4.0 / v1.91.0 | `sdk/cmake/XbeRecomp.cmake` |
| ABI | `arm64-v8a` únicamente | plan maestro 4.9 |

### 4.6 Recursos (no medidos)

| Recurso | Dato | Estado |
|---|---|---|
| Runner Linux x64, repo público | 4 vCPU, 16 GB | [FUENTE] |
| Runner Linux x64, repo privado | 2 vCPU (RAM ~7–8 GB, 14 GB SSD) | [FUENTE, parcialmente de terceros] |
| Runner Linux arm64 | 4 vCPU en públicos, 2 vCPU en privados | [FUENTE] changelog 2026-01-29 |
| Límite por job | 6 h | [FUENTE] |
| Minutos incluidos en privados | Depende del plan; la contabilidad cambió en 2026 | [POR VERIFICAR] en *Settings → Billing* |
| Tiempo de la primera compilación del juego | 30–90 min en PC (`build.bat:75`); en 2 vCPU, desconocido | [POR VERIFICAR] con el workflow `probe` y una primera build |

### 4.7 Flujo de trabajo diario sin PC

1. Me pides o apruebas una tarea en Claude Code (app del teléfono).
2. Edito el código en Cloud, ejecuto lo que se pueda probar en Linux, hago commit y push a una rama del repo público.
3. La CI pública ejecuta los tests (x64 y arm64) y, cuando exista, el APK de diagnóstico.
4. Para probar con el juego se lanza el workflow privado con el commit (lo lanzas tú desde la web/app de GitHub, o yo
   si la sesión tiene acceso al repo privado).
5. Descargas el APK (artefacto, con la sesión de GitHub iniciada en el navegador), lo descomprimes e instalas.
6. Pruebas; la app guarda logs en una carpeta accesible y permite compartirlos; me los pasas por el chat.
7. Analizo, corrijo y repetimos.

---

## 5. Dirección preliminar de la arquitectura Android (para la Fase 4, sin decidir)

```
 APK (arm64-v8a)
 └─ libmain.so (cargada por SDLActivity)
    ├─ código del juego recompilado ........ generated/game (sólo en builds privadas)
    ├─ runtime del SDK portado ............. cpu (FPCR, rdtsc), kernel (memoria, hilos, fibras ARM64, archivos), xdk (D3D8, DirectSound, XAPI)
    ├─ backend gráfico Vulkan .............. basado en Black-Android (1.1+, BC por CPU, glslang) + arreglos D3D de CoD2
    ├─ backend de audio .................... mezcla del SDK → SDL3 audio
    ├─ entrada ............................. SDL3 (mandos) + táctil
    ├─ plataforma Android .................. capa de archivos SAF (descriptores), ciclo de vida, logs/crash, ajustes
    └─ host del juego ...................... src/common + src/game (hooks, menús) sin Win32
 Java: lanzador (selector SAF, permiso persistente, validación, "Jugar") + SDLActivity
 Fuera de la APK: carpeta con los datos originales del usuario (sólo lectura)
 Almacenamiento de la app: partidas, ajustes, logs, caché de shaders, índice de la carpeta
```

## 6. Alternativas consideradas

| Alternativa | Valoración |
|---|---|
| Renderer Vulkan del upstream tal cual | Descartado como base Android: exige Vulkan 1.3 + BC + geometry shaders + push descriptors + DXC + Win32 |
| Native Loader como base | Incompatible: ejecuta x86 nativo de 32 bits |
| Emulación (xemu, Winlator, Box64, etc.) | Excluido por el objetivo |
| Compilar en un repo público con el XBE cifrado (modelo Black-Android) | Descartado: distribuye una copia del juego y los errores del compilador pueden filtrar código generado en logs públicos |
| Compilar el código del juego **en el teléfono** al primer arranque (como hace el port de PC) | **DESCARTADA** por el requisito final (2026-12-01): la recompilación y la compilación se hacen sólo al compilar la APK |
| "Acceso a todos los archivos" y carpeta fija (modelo Black/MostWanted) | No se usa: el requisito exige SAF con permiso persistente (ver la sección del requisito) |
| Importar los datos al almacenamiento de la app | Reserva, si la capa SAF resulta demasiado lenta (ver la sección del requisito) |
| Runners Windows | Innecesarios para Android |
| Compilar todo en Claude Code Cloud | Posible como respaldo si se permite `dl.google.com`; efímero y sin artefactos persistentes |

## 7. Registro de decisiones

| Id | Fecha | Decisión | Estado |
|---|---|---|---|
| D-001 | 2026-12-01 | Base provisional: fork `main` `9064783` + SDK `12d6604` | PROPUESTA (revisar en Fase 3) |
| D-002 | 2026-12-01 | Builds en Linux (x64 para generar y compilar, arm64 para tests nativos); sin Windows | PROPUESTA |
| D-003 | 2026-12-01 | Modelo de dos repositorios (público sin juego, privado con juego) | PROPUESTA (requiere tu OK) |
| D-004 | 2026-12-01 | Nunca publicar APK, artefactos ni *releases* con código del juego | ADOPTADA |
| D-005 | 2026-12-01 | Documentación en español; comentarios de código en inglés como upstream | ADOPTADA |
| D-006 | 2026-12-01 | Black-Android como referencia principal del host Android y del renderer | PROPUESTA (decidir en Fase 4) |
| D-007 | 2026-12-01 | Flags del código generado en ARM64: `-fsigned-char -fno-strict-aliasing -ffp-contract=off` | PROPUESTA (validar en Fase 3) |
| D-008 | 2026-12-01 | No reutilizar `src/levels/translated` del Native Loader ni XBE cifrados de terceros | ADOPTADA |
| D-009 | 2026-12-01 | Modelo de instalación tipo MostWanted-Android: APK con el código recompilado arm64, datos originales fuera, 4 pasos del usuario | ADOPTADA (requisito del usuario) |
| D-010 | 2026-12-01 | Recompilación y compilación sólo durante el build de la APK, nunca en el teléfono | ADOPTADA (requisito; sustituye la alternativa de compilar en el teléfono) |
| D-011 | 2026-12-01 | SAF con permiso persistente de lectura; la app recuerda la carpeta | ADOPTADA (requisito) |
| D-012 | 2026-12-01 | Capa de archivos SAF por descriptores (opción A), con importación (B) como reserva | PROPUESTA (decidir en Fase 4 con un prototipo) |
| D-013 | 2026-12-01 | La APK con código del juego se compila en el repo privado y no se publica | ADOPTADA (coherente con D-004) |

## 8. Estructura de directorios propuesta

```
/                         repositorio upstream (sin cambios, salvo .gitignore)
├─ README_PORT.md, ANDROID_PORT_PLAN.md, ANDROID_PORT_PROGRESS.md,
│  BUILDING.md, TEST_PLAN.md, THIRD_PARTY_LICENSES.md, RISKS_AND_BLOCKERS.md
├─ docs/android/          informes de auditoría y notas técnicas            (creado)
├─ android/               proyecto Gradle (app/, wrapper)                    (Fase 5)
├─ port/                  código nativo del port: host Android, backends     (Fase 5+)
├─ tests/                 tests unitarios del runtime portable              (Fase 5+)
├─ .github/workflows/     CI sin archivos del juego                          (sólo con tu aprobación)
└─ sdk/                   submódulo del SDK (más adelante, fork propio)
```

## 9. Cómo se registra todo (punto 0.8)

| Qué | Dónde | Formato |
|---|---|---|
| Cambios | Commits pequeños + `ANDROID_PORT_PROGRESS.md` | Entrada por sesión: fecha, rama, commits, archivos, pruebas, errores, siguiente paso |
| Pruebas | `TEST_PLAN.md` | Matriz con estados + registro de ejecuciones (fecha, commit, runner/dispositivo, resultado, evidencia) |
| Errores y bloqueos | `RISKS_AND_BLOCKERS.md` | B-xx (bloqueos) y R-xx (riesgos) con estado y mitigación |
| Decisiones | Este documento, §7 | D-xxx: fecha, decisión, estado |
| Dependencias y licencias | `THIRD_PARTY_LICENSES.md` | Componente, versión/commit, licencia, uso |
| Ramas | Git | Una rama por trabajo (`claude/...`); nada en `main` sin tu autorización |
