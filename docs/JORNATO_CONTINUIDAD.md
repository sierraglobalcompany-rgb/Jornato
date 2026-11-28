# JORNATO — CONTINUIDAD CANÓNICA · P1 PRODUCTO VISIBLE · 28-NOV-2026

**Orden única vigente:** [CODEX_LOTE_ACTUAL.md](CODEX_LOTE_ACTUAL.md), TASK=JOR-P1-PRODUCTO-VISIBLE-LOCAL-20261128. El propietario pidió continuar después de la auditoría integral. [Auditoría integral de diez pasadas](JORNATO_AUDITORIA_INTEGRAL_PRODUCTO_10_PASADAS_Y_PLAN_RECUPERACION_20261128.md). P1 no es A3 ni revisión repetida de R4. El último resultado adjunto sigue siendo R3; no hay ZIP R4 nuevo en el chat. Si R4/P1 está activo, STOP sin interferir; si R4 finalizó, recuperar su evidencia; si nunca empezó, ejecutar la orden R4-V2 exacta archivada en el commit cc0b6f8c882549085b21ba183c908d27b535227d, una sola vez. Si R4 bloqueado, no repetir la hipótesis; avanzar UX independiente si hay fuente válida. Mantener toda evidencia histórica.

## Prioridades vigentes
- Una app Android normal, no harness; UX humana con logo existente, navegación por rol, una acción dominante, administración Hoy, equipo/turnos, kiosco/recibo y cierre/respaldo reales. No botones falsos, mocks como producción, ni nueva arquitectura. Solo delta focal, capturas reales o widgets etiquetados. Entrega APK privada si existe, sin instalar en teléfono; UAT propietario posterior.
- Fuente avanzada privada, recuperar candidato verificable y snapshot reproducible sin pisar WIP. Respaldo off-device pendiente de destino autorizado. GitHub público no contiene fuente avanzada. NO push de código privado.
- Servidor sigue dentro del alcance integral pero pausado por Docker; H6: laboratorio aislado, SQL/migraciones/E01-E08, administración global separada de tenant, usuarios/dispositivos/planes, portal y sync. No inspeccionar ni alterar Docker en P1.
- Conservar MOD01–15, W01–18, UX01–25 de SPEC V5 candidata y decisiones expresas del propietario. H2/H5 P1 interno; no es reducción del primer lanzamiento comercial integral. D/OD abiertas no decididas por IA. NO_GO hasta H9/H10 y autorización.
- Medir recorridos demostrados por versión: E0 requisito, E1 código, E2 host, E3 runtime, E4 aceptación. No porcentaje ficticio. Un macrobloque, un ZIP sanitario de retorno P1, referencias a ZIP históricos sin duplicarlos, cero pruebas históricas sin delta. P1 ordena el trabajo; no acredita ejecución.

## Referencia histórica conservada — estado anterior al 28-nov (no ejecutar como orden actual)

# JORNATO — CONTINUIDAD CANÓNICA · A2-R3 CERRADO / A2-R4-V2 CONDICIONAL · 22-NOV-2026

**Orden única vigente para Codex (solo si R4 no empezó):** [CODEX_LOTE_ACTUAL.md](CODEX_LOTE_ACTUAL.md) `TASK=JOR-A2-GRADLE-DEPS-APK-QA-20261122`, `PROMPT_REVISION=A2-R4-V2-20261122`. **Si el R4 original ya está ejecutándose o produjo ZIP: NO ejecutar V2, adjudicar ZIP R4 existente.** No lanzar A2-R4 y V2 en paralelo; no hay A3. Leer auditoría delta [10 verdugo + 10 juez](JORNATO_A2_R4_V2_AUDITORIA_10_VERDUGO_10_JUEZ_20261122.md), [Handoff](JORNATO_RECOVERY_HANDOFF_ACTUAL.md), [dictamen R3](JORNATO_A2_R3_DICTAMEN_DECISION_A2_R4_20261122.md).

## Hechos certificados por ZIP, no por GitHub público

- **ZIP A2-R3 original** `JOR-A2-GRADLE-DEPS-APK-QA-20261122-R3-UNICO.zip`: SHA-256 `5C3E7B1758380CE8D7895C1EF1981F2FD131A4A90F79C8A300BAF57153214D11`, 9.188 bytes, 7 miembros CRC PASS, manifiesto 6/6 SHA+bytes. `SOURCE=PASS_82_OF_82_REUSED`. A2-R1 ZIP `C891EC71F5D30511065E0F902B1D97A19F5AA22F2D913FA48770E8D6328B6B24`, intacto según Codex.
- A2-R3 tuvo un único `:app:assembleB14qaDebug` exit1 al aplicar plugin Flutter por `ApplicationExtensionImpl`→`AbstractAppExtension` (AGP9.1.0 / Flutter3.47.8 / Gradle9.3.1 / Kotlin2.4.0 / JDK21.0.12). Antes de compilar fuente, sin APK, sin manifiesto fusionado ni firma APK. Las 22 variantes previamente faltantes de A1 están cacheadas; 39 JAR nuevos inventariados (38 GAV). No hay provenance individual fijada; red solo política, NO sandbox de egreso.
- Hipótesis causal respaldada por Android/Flutter: propiedad temporal `android.newDsl=false` en **copia QA** de `android/gradle.properties`, nunca en el WIP. El script original de R4 podía normalizar finales de línea/BOM/blank lines. V2 usa editor de bytes probado en 10 fixtures sintéticos (no prueba Gradle). Cero otros cambios autorizados. Si `false` ya estaba en fuente, STOP sin build; si R4 original empezó, se respeta.
- WIP: `D:\codex\Jornato` rama `codex/jor-b08-h4-domain-20261025`, HEAD `faf5fe283191f8b5a2724b397009512a2caec1b6`, índice `25CC609803D7E68D5F3ECF428198B2432CF1EA37030546735DD3F03299D905E1`, 235 status (224 untracked / 11 modified), 0 staged según PRE/POST R3. No alterar ni restaurar por rutina. Fuente avanzada **no está en GitHub público**; vive en candidato privado A2 y N5/A1.
- N5 Flutter kiosk 9/9+analyze PASS y Pub locked/offline; N2/N3 históricos PASS scoped; N6/N7 Docker PHP bloqueado, diagnóstico global sin autorización. **No reejecutar** N5/A1/A2 R1-R3 ni Docker. PHP/MariaDB solo contenedores Jornato aislados, en pausa.
- Android físico Xiaomi C2 antiguo no certificado, `SQLCipher/Keystore`, reinicio offline/corrupción, backup/restauración, OD02/03/04, E01–E08 servidor y staging abiertos. `OFF_DEVICE_BACKUP=NO`, `RELEASE=NO_GO`. Fuente debug b14qa contiene `usesCleartextTraffic=true`; verificar solo APK QA generado, no afirmar release. `requestId` != legado `requetId`; `SERVER_STORED != RECOGNIZED`, B19/B20 deny-all.

## Gobierno y avance

Reglas PingPongLaw L1–L6, KISS, ChatGPT Director/ Codex Luna ejecutor, solo `D:\codex`, sin conflictos de proyectos simultáneos, sin cachés globales ni Docker, único ZIP de evidencia sanitizada, cero commit/merge/deploy. **Punto siguiente:** Codex corre R4-V2 solo si R4 no comenzó; Director verifica ZIP R4 y decide siguiente causa o QA Android física. Publicación documental solo en PR2 DRAFT. `main`, PR1 y PR3 sin cambio desde el último snapshot verificado.
