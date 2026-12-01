# Call of Duty 2: Big Red One — port Android ARM64 (en investigación)

Este fork (`Godiablo/COD2-BRO-XBERecomp`) investiga un port **nativo para Android ARM64** de la versión de Xbox
clásica, a partir del port de PC por recompilación estática de
[jbond2003/COD2-BRO-XBERecomp](https://github.com/jbond2003/COD2-BRO-XBERecomp) y del SDK
[XboxXBE-Recomp](https://github.com/TGP482/XboxXBERecomp). Objetivo: código del juego recompilado a ARM64, Vulkan,
SDL3, **sin emulación de Xbox**.

> [!IMPORTANT]
> **Estado (2026-12-01): sólo auditoría (Fases 0 y 1).** No existe todavía ningún build Android, ni APK, ni código del
> port. Nada se ha compilado ni probado en Android.

## Modelo final (requisito obligatorio)

Instalación como MostWanted-Android: **instalar la APK → elegir la carpeta con los datos originales de Xbox →
esperar la validación → jugar**. La APK incluye el código del juego recompilado para arm64 (compilado durante el build,
nunca en el teléfono); los datos originales quedan fuera de la APK y se leen con Android SAF, con permiso persistente,
y la app recuerda la carpeta. Detalle en `ANDROID_PORT_PLAN.md`.

## Reglas del proyecto

- Este repositorio es **público**: nunca contendrá archivos del juego (XBE, ISO, datos), código recompilado ni APKs con
  código del juego. El `.gitignore` lo refuerza.
- Las builds que usen tu copia del juego se harán en un **repositorio privado** aparte (propuesto, aún no creado).
- Necesitas tu propia copia legal del juego: disco "World", Title ID `0x41560051`, versión 1, `default.xbe` con SHA-1
  `bb33fd9d2fd2d667df9e669dcb6b47a347bdccbb`. Otras ediciones no están soportadas.
- Estados usados: COMPLETADO Y VERIFICADO, PARCIAL, BLOQUEADO, NO IMPLEMENTADO, NO PROBADO.

## Documentos

| Documento | Contenido |
|---|---|
| [docs/android/AUDIT_PHASE_0_1.md](docs/android/AUDIT_PHASE_0_1.md) | **Informe de auditoría de las Fases 0 y 1**, viabilidad sin PC, matriz de componentes |
| [ANDROID_PORT_PLAN.md](ANDROID_PORT_PLAN.md) | Plan, arquitectura de compilación propuesta, decisiones |
| [ANDROID_PORT_PROGRESS.md](ANDROID_PORT_PROGRESS.md) | Lista de tareas y registro de cada sesión |
| [BUILDING.md](BUILDING.md) | Cómo se compila hoy y qué falta para Android |
| [TEST_PLAN.md](TEST_PLAN.md) | Matriz de pruebas (hitos A–G) |
| [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) | Licencias de todo lo auditado y su compatibilidad |
| [RISKS_AND_BLOCKERS.md](RISKS_AND_BLOCKERS.md) | Bloqueos y riesgos con su mitigación |

## Punto de restauración

Commit `9064783` (igual que `main` de upstream: tag `0.1.1` más un cambio de README). Todo el trabajo del port se hace
en ramas aparte.

## Créditos

El port de PC es obra de jbond2003; el SDK, de TGP482 (con aportaciones del fork de jbond2003); las referencias
Android, de RanggaCasper; la investigación del motor, de SmokeDoggy044. Ver `README.md` y `THIRD_PARTY_LICENSES.md`.
