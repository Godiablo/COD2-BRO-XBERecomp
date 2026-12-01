# Licencias de terceros

Inventario de licencias de todo lo que este fork contiene o ha evaluado para el port Android, y su compatibilidad con la
licencia del proyecto. **En las Fases 0 y 1 no se ha incorporado código nuevo de terceros**: sólo documentación.

Licencia de este proyecto: **GNU GPL v3** (`LICENSE`, heredada de upstream).

Regla de compatibilidad usada: MIT, zlib, BSD, OFL (para fuentes) y Apache-2.0 son compatibles con GPL-3.0;
GPL-2.0-*or-later* puede usarse bajo GPL-3.0; GPL-2.0-*only* no lo sería (no se ha encontrado ninguno).

## 1. Ya presente en el repositorio (heredado de upstream)

| Componente | Ubicación | Licencia | Notas |
|---|---|---|---|
| Port de PC de CoD2 BRO (jbond2003) | todo el repo | GPL-3.0 | `LICENSE` |
| Partes de `src/common` y `cursor.png` (MOHRS-XBERecomp, neonoxd) | `src/common/*`, `cursor.png` | MIT | Aviso en `THIRD_PARTY_NOTICES.md` |
| Ratón, vista, FOV y `font_atlas.h` basados en CoD2-BRO-Native-Loader | `src/game/*` | GPL-2.0-or-later, usado bajo GPL-3.0 | `THIRD_PARTY_NOTICES.md` |
| Fuentes EB Garamond Bold, Jost Medium, Anton | `fonts/` | SIL OFL 1.1 | Textos en `fonts/licenses/` |
| Dibujo del mando "Modern" (jojo8479) | `modern_controller.png` | **No declarada** [POR VERIFICAR] | Acreditado en `README.md`; confirmar permiso antes de incluirlo en un APK |
| SDK XboxXBE-Recomp (submódulo `sdk`, fork jbond2003 @ `12d6604`) | `sdk/` (no inicializado) | MIT | `sdk/LICENSE` |

## 2. Dependencias del SDK (las descarga CMake; no están en el repo)

| Componente | Versión | Licencia | Uso en Android |
|---|---|---|---|
| Zydis | v4.1.1 | MIT | Sólo en el recompilador (host de build) |
| toml++ | v3.4.0 | MIT | Sí |
| Dear ImGui | v1.91.0 | MIT | Sí (panel de ajustes) |
| SDL3 | release-3.4.16 | zlib | Sí (ventana, entrada, audio) |
| Vulkan-Headers | v1.4.304 | Apache-2.0 OR MIT [POR VERIFICAR] | Sí (cabeceras) |
| DirectX Shader Compiler | v1.8.2505.1 | NCSA/MIT + **Microsoft Software License Terms** (`dxil.dll`) | **No** (sólo Windows) |
| LLVM clang/lld (redistribuidos en la release de PC) | — | Apache-2.0 WITH LLVM-exception (`sdk/tools/LLVM-LICENSE.txt`) | No (salvo compilación en el dispositivo, ver plan §6) |

## 3. Proyectos evaluados (nada incorporado todavía)

| Proyecto | Licencia | ¿Se puede reutilizar? | Condiciones / exclusiones |
|---|---|---|---|
| TGP482/XboxXBERecomp | MIT | Sí | Mantener el aviso de copyright |
| RanggaCasper/Black-Android | MIT | Sí (código) | Mantener aviso. **Excluido:** `ci/default.xbe.enc` (contenido protegido) y el skin `app/src/main/assets/skins/buttons.png` (arte de bagasromadon sin licencia declarada) |
| RanggaCasper/MostWanted-Android | GPL-3.0 (SDK vendorizado MIT) | Sí (código) | **Excluido:** `ci/default.xbe.enc`. Sus dependencias Java (Apache Commons Compress, XZ for Java, libarchive-android) no son necesarias |
| SmokeDoggy044/CoD2-BRO-Native-Loader | GPL-2.0-or-later (+ partes LGPL-2.1 y CC0) | Sólo como referencia documental | **Excluido:** `src/levels/translated/*_xl.cpp` (generado desde `default.xbe`, procedencia inaceptable) y el loader x86 |
| glslang (lo usa Black-Android) | Varias licencias permisivas en su `LICENSE.txt` [POR VERIFICAR antes de incorporarlo] | Previsiblemente sí | Revisar `LICENSE.txt` de la versión que se fije (16.0.0) |
| Bionic (espejo AOSP) | — | No se reutiliza | Sólo se consultó para verificar APIs |

## 4. Toolchain de Android (cuando se use)

| Componente | Licencia | Notas |
|---|---|---|
| Android SDK / NDK / build-tools | Android Software Development Kit License Agreement | Se usan para compilar; se aceptan al instalarlos en el runner |
| `libc++_shared.so` (del NDK, va dentro del APK) | Apache-2.0 WITH LLVM-exception | Redistribuible |
| Android Gradle Plugin / Gradle | Apache-2.0 | Sólo build |

## 5. Contenido protegido (no cubierto por ninguna licencia de las anteriores)

`default.xbe`, ISOs, datos del juego y **todo lo derivado** (código C++ generado por el recompilador, bibliotecas y APKs
que lo contengan) pertenecen a sus titulares. Sólo se usan con la copia legal del usuario, en un repositorio privado o
en su teléfono, y **nunca se distribuyen**.

## 6. Obligaciones si algún día se distribuye un APK sin contenido protegido

Incluir el texto de la GPL-3.0 y el código fuente correspondiente (u oferta de él), los avisos MIT/zlib/OFL/Apache de
cada componente incluido y los créditos. Mientras el APK contenga código del juego, **no se distribuye**.
