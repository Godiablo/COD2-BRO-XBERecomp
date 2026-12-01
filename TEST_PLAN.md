# Plan de pruebas

Tipos de prueba: **AUTOMÁTICA** (CI o sesión Cloud), **MANUAL** (en tu teléfono), **PARCIAL** (sólo una parte) y
**NO EJECUTADA**. Ninguna prueba se marca como aprobada si no se ejecutó; cada ejecución se registra en §7 con su
evidencia.

> **Estado (2026-12-01):** no existe todavía nada que probar en Android. Sólo se ejecutaron comprobaciones del entorno.

## 1. Pruebas ejecutadas hasta ahora

| Fecha | Prueba | Tipo | Resultado | Evidencia |
|---|---|---|---|---|
| 2026-12-01 | Versiones de herramientas del entorno Cloud | AUTOMÁTICA | OK (sin Android SDK/NDK) | Auditoría §2.2 |
| 2026-12-01 | Acceso de red a hosts de Android/SDL | AUTOMÁTICA | `dl.google.com` bloqueado; Maven/Gradle OK | Auditoría §2.3 |
| 2026-12-01 | Endpoints de la API de Actions sobre el fork | AUTOMÁTICA | runs/artifacts/workflows OK; secrets/variables/caches/runners 403 | Auditoría §2.4 |
| 2026-12-01 | Compilación de `xbe_recomp`/`xbe_symbols` en Linux | NO EJECUTADA | Denegada por la política de permisos (B-10) | Auditoría §1 |

## 2. Infraestructura de pruebas prevista

| Nivel | Qué | Dónde | Necesita el juego | Fase |
|---|---|---|---|---|
| 1 | Tests unitarios del runtime: fibras ARM64, FPCR/MXCSR, memoria (memfd, doble mapeo, 16 KB), atómicos, estrés de hilos | CI pública, Linux x64 y **arm64** | No | 5–9 |
| 2 | APK de diagnóstico: arranque SDL3, Vulkan (dispositivo, formatos, extensiones, triángulo), tono de audio, escena de entrada, ciclo de vida | CI pública + tu teléfono | No | 5, 7, 8, 12, 14 |
| 3 | Harness headless del SDK (Linux) con renderer de referencia por CPU | Entorno privado | Sí (XBE; datos para ir más allá del arranque) | 3, 6 |
| 4 | APK del juego | CI privada + tu teléfono | Sí | 6+ |

## 3. Dispositivos

| Dispositivo | SoC / GPU | Android | RAM | Vulkan | Estado |
|---|---|---|---|---|---|
| Tu teléfono | [POR VERIFICAR] | [POR VERIFICAR] | [POR VERIFICAR] | [POR VERIFICAR] | Pendiente de tus datos |

No se declarará compatibilidad con ningún dispositivo ni mando que no se haya probado.

## 4. Matriz de hitos (Fase 16)

| Hito | Prueba | Tipo previsto | Estado |
|---|---|---|---|
| A — Build | Proyecto configura | AUTOMÁTICA | NO PROBADO |
| A | La recompilación genera código | AUTOMÁTICA (privada) | NO PROBADO |
| A | El código compila para ARM64 | AUTOMÁTICA (privada) | NO PROBADO |
| A | El APK se empaqueta | AUTOMÁTICA | NO PROBADO |
| B — Android | Instala | MANUAL | NO PROBADO |
| B | Carga `libmain.so` | MANUAL | NO PROBADO |
| B | SDL3 inicializa | MANUAL | NO PROBADO |
| B | Vulkan inicializa | MANUAL | NO PROBADO |
| B | Logs disponibles para el usuario | MANUAL | NO PROBADO |
| C — Inicio | Splash, intro, menú, audio, perfil y configuración | MANUAL | NO PROBADO |
| D — Gameplay inicial | Carga de escenario, modelos, texturas, animaciones, movimiento, cámara, armas, audio, IA, scripts, objetivos | MANUAL | NO PROBADO |
| E — Campaña | Cada misión de principio a fin, vehículos, cinemáticas, checkpoints, transiciones | MANUAL | NO PROBADO |
| F — Guardados | Guardar, cargar, reiniciar, recuperar, actualizar APK, conservar configuración | MANUAL | NO PROBADO |
| G — Estabilidad | Sesiones largas, pausa/reanudación, cambio de app, memoria baja, desconexión de mando, resoluciones, recuperación | MANUAL | NO PROBADO |

## 5. Inventario inicial para la lista de misiones

`config/game.toml` declara 14 secciones de código de nivel: `PROLOGUE`, `ORAN`, `TUNISIA`, `KASSPASS`, `KASSRINE`,
`LIBEATOR`, `GELA`, `PIANLUPO`, `TROINA`, `OMAHEACH`, `MONS1`, `EILEDORF`, `BUCHHOLZ`, `DRAGEETH`. Su correspondencia
exacta con las misiones de la campaña está [POR VERIFICAR] (Fases 2 y 10); la lista de misiones con estados
(no probado / parcial / probado / bloqueado) se creará entonces.

## 6. Pruebas del modelo de instalación (requisito D-009 a D-011)

| Id | Prueba | Tipo previsto | Estado |
|---|---|---|---|
| I-1 | La APK contiene `libmain.so` arm64 con el código del juego y **ningún** archivo original del juego | AUTOMÁTICA (inspección del APK en la CI privada) | NO PROBADO |
| I-2 | Primer arranque: pide la carpeta con el selector del sistema (SAF) | MANUAL | NO PROBADO |
| I-3 | Validación correcta con la copia World (SHA-1 de `default.xbe` y archivos necesarios), con progreso | MANUAL | NO PROBADO |
| I-4 | Carpeta incompleta u otra edición: rechazo con mensaje claro | MANUAL | NO PROBADO |
| I-5 | Reiniciar la app: entra al juego sin volver a pedir la carpeta | MANUAL | NO PROBADO |
| I-6 | Actualizar la APK (misma firma): se conservan carpeta, ajustes y partidas | MANUAL | NO PROBADO |
| I-7 | Permiso revocado o carpeta movida/borrada: vuelve al selector explicando el motivo | MANUAL | NO PROBADO |
| I-8 | Rendimiento de lectura por SAF (indexado y apertura), con el APK de diagnóstico y una carpeta cualquiera | MANUAL | NO PROBADO |

## 7. Registro de ejecuciones

| Fecha | Commit | Runner / dispositivo | Prueba | Resultado | Evidencia |
|---|---|---|---|---|---|
| — | — | — | (sin ejecuciones del port todavía) | — | — |
