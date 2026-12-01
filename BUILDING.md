# Compilación

> **Estado (2026-12-01):** el build Android **NO ESTÁ IMPLEMENTADO**. Hoy no hay forma de producir un APK desde este
> repositorio. Este documento describe lo que existe (build de PC de upstream), el entorno verificado y lo previsto.

## 1. Build de PC de upstream (referencia, sin cambios)

Es el build original de jbond2003, sólo para **Windows x64** (`README.md`, `build.bat`). **No lo hemos ejecutado.**

1. `git clone --recursive` (el SDK es el submódulo `sdk`).
2. Copiar el juego en `assets/`: `default.xbe` y sus carpetas (`media`, `sp`, …).
3. Visual Studio 2022+ con *Desktop development with C++*, *C++ Clang tools for Windows* y *C++ CMake tools*.
4. `build.bat`: comprueba el SHA-1 del XBE, compila el recompilador, recompila el XBE y compila el juego
   ("30 to 90 minutes" la primera vez, `build.bat:75`).

`CMakePresets.json` sólo se activa en Windows (`hostSystemName == Windows`) y usa `-march=x86-64-v2`: **no sirve para
Android** tal cual.

## 2. Entorno verificado en Claude Code Cloud (2026-12-01)

| Herramienta | Versión | Para Android |
|---|---|---|
| Ubuntu | 24.04.5 LTS x86_64 (4 vCPU, 15 GiB, 61 GB libres) | host de build válido |
| clang / lld | 18.1.3 | compila código portable para Linux; para Android hace falta el clang del NDK |
| CMake / Ninja | 3.28.3 / 1.11.1 | válidos para pruebas; Android usaría CMake 3.31.6 del SDK de Android |
| Java / Gradle | 21.0.13.1 / 8.14.3 | válidos para AGP 8.x |
| Python | 3.13.18 | scripts auxiliares |
| Android SDK, NDK, adb | **no instalados**; `dl.google.com` bloqueado | ver B-04 en `RISKS_AND_BLOCKERS.md` |

Detalle completo en `docs/android/AUDIT_PHASE_0_1.md` §2.

## 3. Build Android previsto (propuesta, no implementada)

Resumen (detalle y borrador de workflow en `ANDROID_PORT_PLAN.md` §4):

1. **Repositorio público (este):** tests del runtime portable en Linux x64 y arm64, y un APK de diagnóstico **sin**
   código del juego.
2. **Repositorio privado:** descifra `default.xbe`, verifica su SHA-1, ejecuta `xbe_recomp` en Linux, compila el
   código generado para `arm64-v8a` con el NDK, empaqueta con Gradle y deja el APK como artefacto privado de vida
   corta.

Versiones candidatas (a validar en la Fase 5): NDK `28.2.13676358` o r29, CMake 3.31.6, AGP 8.x, Java 17–21,
`compileSdk 34`, `minSdk 29`, `targetSdk 34`, SDL `release-3.4.16`, glslang 16.0.0, ABI `arm64-v8a`.

## 4. Cómo aportarás los archivos del juego (propuesta)

- **Para compilar** sólo hace falta `default.xbe`. Propuesta: cifrarlo en tu teléfono y subirlo **sólo** al repositorio
  privado. Ejemplo con Termux (comandos orientativos, **no probados**; el paquete que da `openssl` en Termux debe
  confirmarse):

  ```sh
  sha1sum default.xbe        # debe ser bb33fd9d2fd2d667df9e669dcb6b47a347bdccbb
  openssl enc -aes-256-cbc -md sha256 -pbkdf2 -iter 200000 -salt \
      -in default.xbe -out default.xbe.enc
  ```

  La contraseña se guarda como secreto `XBE_KEY` del repositorio privado (Settings → Secrets and variables →
  Actions). El límite de tamaño para subir archivos desde el navegador de GitHub está [POR VERIFICAR].
- **Para jugar** hacen falta todos los datos del juego en una carpeta del teléfono. La app la pide con el selector de
  Android (SAF), guarda el permiso, valida los archivos y la recuerda en los siguientes arranques (requisito final,
  `ANDROID_PORT_PLAN.md`). Los datos nunca van dentro de la APK ni se descargan de servidores externos.
- La APK resultante **sí contiene el código del juego recompilado** (requisito final); por eso se compila sólo en el
  repositorio privado y no se publica.

## 5. Lo que nunca se debe hacer

- Subir `default.xbe`, ISOs, carpetas del juego, `generated/` o un APK con código del juego a este repositorio público
  (ni cifrados).
- Publicar *releases* o artefactos públicos con código del juego.
- Usar el `ci/default.xbe.enc` de otros proyectos.
