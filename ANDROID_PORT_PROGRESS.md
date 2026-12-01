# Progreso del port Android ARM64

Registro de cada sesión: fecha, rama, commits, archivos, pruebas, errores y siguiente paso. Las tareas usan los
estados del plan: COMPLETADO Y VERIFICADO, PARCIAL, BLOQUEADO, NO IMPLEMENTADO, NO PROBADO (y PENDIENTE para lo no
empezado).

**Punto de restauración:** commit `9064783` (= `main` de upstream; tag `0.1.1` + cambio de README).

## Lista de tareas

| Id | Tarea | Estado | Depende de |
|---|---|---|---|
| P0-1 | Inventario del entorno Cloud (SO, hardware, herramientas, red, acceso a GitHub) | COMPLETADO Y VERIFICADO | — |
| P0-2 | Documentos del port (7) + `.gitignore` reforzado | COMPLETADO | — |
| P1-1 | Auditar repo base y fork | COMPLETADO | — |
| P1-2 | Auditar SDK (TGP482 y fork jbond2003) | COMPLETADO | — |
| P1-3 | Auditar Black-Android y MostWanted-Android | COMPLETADO | — |
| P1-4 | Auditar CoD2-BRO-Native-Loader | COMPLETADO | — |
| P1-5 | Límites de GitHub Actions y viabilidad sin PC | COMPLETADO (algunos datos [POR VERIFICAR]) | — |
| P1-6 | Compilar las herramientas del SDK en Linux (verificación) | BLOQUEADO (denegado por la política de permisos de la sesión; B-10) | tu autorización |
| N-1 | Confirmar volcado del juego y SHA-1 de `default.xbe` | PENDIENTE (tú) | — |
| N-2 | Crear el repositorio privado de builds | PENDIENTE (tu decisión) | — |
| N-3 | Datos del teléfono de pruebas | PENDIENTE (tú) | — |
| N-4 | Activar Actions en el fork y ejecutar el workflow `probe` (sin juego) | PENDIENTE (tu autorización) | — |
| N-5 | Fase 2: identificación de la copia del juego | BLOQUEADO | N-1 |
| N-6 | Fase 3: auditoría de la recompilación con el XBE correcto | BLOQUEADO | N-1, N-2 |

## Registro

### 2026-12-01 — Fases 0 y 1 (auditoría)

- **Rama:** `claude/cod2-android-arm64-audit-b34o5d` (desde `9064783`).
- **Hecho:**
  - Inventario del entorno Cloud: Ubuntu 24.04.5, 4 vCPU, 15 GiB, 61 GB libres, clang 18.1.3, CMake 3.28.3, Ninja,
    Java 21, Gradle 8.14.3; sin Android SDK/NDK, sin `/dev/kvm`, daemon de Docker parado; `dl.google.com` bloqueado.
  - Acceso a GitHub: el fork es **público**; desde Cloud se leen runs/artefactos/workflows, pero no secretos,
    variables, caché ni runners.
  - Clonados de sólo lectura y auditoría de los 5 repositorios del plan + el fork del SDK del submódulo; comprobación de
    Bionic en su espejo de GitHub.
  - Documentos creados: `README_PORT.md`, `ANDROID_PORT_PLAN.md`, `ANDROID_PORT_PROGRESS.md`, `BUILDING.md`,
    `TEST_PLAN.md`, `THIRD_PARTY_LICENSES.md`, `RISKS_AND_BLOCKERS.md`, `docs/android/AUDIT_PHASE_0_1.md`.
  - `.gitignore`: añadidos XBE/ISO (en cualquier ruta), copias cifradas, APK/AAB/`.so`, claves de firma y salidas de
    Gradle.
- **Pruebas ejecutadas:** sólo comprobaciones del entorno (versiones, red, API). Ninguna compilación, ningún test del
  juego, ningún APK.
- **Errores / incidencias:**
  - La compilación de prueba de `xbe_recomp`/`xbe_symbols` (sin XBE) fue **denegada** por la política de permisos; no
    se reintentó (B-10).
  - La lectura directa de `docs.github.com`, `github.blog` y `android.googlesource.com` falla por DNS (fuera de la red
    permitida); se usó el buscador web y se marcó como [FUENTE].
- **Siguiente paso:** que revises el informe y decidas N-1 a N-4. No se avanzará a la Fase 2 sin tu indicación.
