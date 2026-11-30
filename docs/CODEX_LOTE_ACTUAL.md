# CODEX LUNA — JORNATO P1-R4 · CERRAR AUTENTICACIÓN, DEPENDENCIAS Y APK NORMAL

TASK=JOR-P1-PRODUCTO-VISIBLE-LOCAL-20261128
PROMPT_REVISION=P1-R4-20261130
OWNER=CODEX_LUNA; NEXT_OWNER=CHATGPT_DIRECTOR; RELEASE=NO_GO

## Aclaración operativa del Director — 20261130-A (misma P1-R4)

Prevalece para interpretar el orden de ejecución, sin ampliar permisos ni cambiar el TASK o PROMPT_REVISION. Solo para R4 pendiente y aún no iniciada. Si ya está activa, no sustituir instrucciones en vuelo, no reiniciar ni duplicar; si terminó, recuperar su ZIP y no ejecutar otra vez. GitHub no demuestra actividad Windows. La descripción antigua C2 del PR no era autoridad.

1. **Entrada y custodia:** confirmar DEV exclusivo y permiso normal, lock y siete hashes; reconocer cambios legítimos posteriores sin revertirlos. Proteger bytes originales de cada archivo a editar antes de modificarlo y preservar los dos respaldos R3. Si falta custodia material para una edición, bloquear esa edición, no los carriles de solo lectura. No regenerar backup completo ni intentar refs bloqueadas.
2. **Secuencia obligatoria:** preflight → Pub locked una vez → diagnóstico/corrección causal de auth y producto (§3) → decisión namespace y preparación Android (§2, puede leerse antes) → formato y QA host del delta → congelar fuentes/configuración/lock → único build normal → runtime/capturas si autorizado → ZIP. Las secciones numeradas no imponen ejecutar el build antes de §3. No empezar por Gradle. Mantener PUB_CACHE y entorno de proceso verificados en todas las invocaciones; impedir resolución explícita adicional y comprobar que las herramientas no alteren el lock ni reutilicen metadata antigua (usar --no-pub donde la herramienta lo admita). No editar SDK ni invocar otro build para inspección.
3. **Auth:** antes de editar, separar transacción reentrante/ejecutor incorrecto de fake async/KDF y del reloj añadido tras R3. Una prueba diagnóstica focal si necesaria; probar el cambio causal y los negativos directamente afectados (credencial incorrecta, lockout según contrato existente, cancelación/rol no autorizado y readback). No correr los 13 históricos por rutina. Si el reloj/harness era la causa, corregir el harness, no inventar un cambio de producto. Sin mock de seguridad ni timeout cosmético. No cambiar política de bloqueo.
4. **Carriles independientes:** si Pub falla, no ejecutar QA/build con metadata antigua; continuar análisis y correcciones estáticas demostrables. Si auth falla, F02 y dependientes quedan bloqueados, pero recorrer F01/F04/F05 u otros estados realmente alcanzables con datos sintéticos y repositorios reales cuando no dependen del admin; no inyectar privilegios para simular F02. Si Android falla, conservar QA host válido, no frenar todo producto. F08 sigue pendiente, no CTA falso. F06/F07 sin servicio real quedan GAP/NOT_VERIFIED, no reemplazar por mock o backup de fuente.
5. **Build identificable:** antes de la única tarea Gradle autorizada verificar target normal, firma privada, distribución/cache, variante y namespace condicionado. Registrar huella reproducible de inputs efectivos (manifest de hashes de fuente/configuración/lock y recursos de build pertinentes, no otro backup completo), y comprobar identidad antes/después. No contar APK preexistente ni éxito de configuración como compilación. Si el build falla, conservar primer error y etapa; si runtime descubre defecto, no modificar a escondidas para certificarlo con APK anterior. Delta posterior necesario queda identificado aparte, sin segundo build.
6. **Evidencia:** matriz F01–08 con resultado separado host/runtime, actor, caso positivo/negativo pertinente, readback, identidad y motivo del bloqueo; no sumar PASS previos. AVD solo propio, previamente autorizado, desechable; si no, ANDROID_RUNTIME=NOT_RUN aunque APK válida. Seis estados APK legibles son criterio de PASS_VISIBLE_SCOPED, no obligación de fabricar capturas. Human UAT pendiente, no tocar teléfono. Si falta puerta, PARTIAL_WITH_GAPS o bloqueo concreto; release NO_GO.
7. **Salida única:** ZIP sanitizado existente en §4, manifiesto cubre todos los miembros excepto sí mismo, verificar CRC/bytes/SHA. Si una prueba no ejecuta, registrar NOT_RUN/BLOCKED y por qué. Informe breve: qué cambió, qué funcionó, qué falta, primera causa, siguiente acción concreta por dependencia. No incluir secretos, datos, código privado ni APK en ZIP; artefactos privados referenciados. Sin nuevos informes dispersos, auditorías ni prompts por iniciativa de Codex.

No modifica el alcance integral, H6 servidor/Pro, F08, RRHH/ATS ni gates de lanzamiento. No autoriza Docker, teléfono, cambio de versiones, permisos globales, GitHub Actions, publicación de fuentes ni despliegue. La revisión 10V+10J del Director fue estática del prompt, no QA de software. Después del ZIP sigue Director.

## 0. Continuar, no reconstruir

DEV=D:\codex\Jornato es la única fuente activa. P1-R3-V2 terminó PARTIAL_WITH_GAPS y consolidó P1. No repetir G1–G5 de consolidación, R1/R2/R3 ni A2-R4 (distinto de este P1-R4), no crear candidata ni cambiar carpeta. Si P1-R4 ya activo o terminado, recuperar su estado, no duplicar. Leer AGENTS aplicables. Permiso normal efectivo en DEV, temporales y entrega propia; no acceso global ni escalamiento repetido. Si no hay escritura en fuente, STOP breve. Si solo Git, host o Android están bloqueados, continuar los demás carriles seguros.

Base de evidencia: ZIP R3 10293 bytes, SHA256 54AC29F138D2BD2E798E19AB4696AE082FB1742A1A64FF60E9B9DC4518197322, CRC 8/8, manifiesto 7/7 verificados por Director. Backup original 238 fuentes (232 N5+6 altas), restore 6/6, SHA256 86C0688B107729272260E812D46A5AAD91664B13389B99F864E9E3A8FC029A27 y delta 7 rutas SHA256 0EAE21EBA2E2C6B5DDD472CA51188DB50456319296DAF818642B5AB2426A4D0D reportados, no ZIP privados adjuntos. Recuperar rutas exactas de R3 local, preservar ambos, no regenerar backup completo. HEAD faf5fe283191f8b5a2724b397009512a2caec1b6 e índice sin cambios, pero FUENTES DEV sí cambiaron. No decir WIP intacto byte a byte. Git refs bloqueadas: no reintentar ni forzar; continuar con delta privado. No push.

Identidad de siete fuentes finales según CONSOLIDATION.csv R3, SHA256:
- lib/main.dart 5BF59E1D43971BF00183A8504BE64D9AE9398A9F938975DC14F30D9033F8A570
- lib/src/ui/jornato_home_screen.dart B1D370CE805F453816F328C5A3D3CAC5418FCF42ECFBA17219C508315A0A4360
- pubspec.yaml 4454514ECDA231AAF0A79BDD3885F101196F389B901EA5927E6E7A6984215A00
- test/kiosk_screen_actions_test.dart 9CD6B9E6275E056B7C4E2A870D346CEF9A57312EE4B6DA75CCF895C6FB668439
- test/widget_test.dart A7623B7C6A17B409BF657A4760A5B07537A9E05D358DC716C448380822C84E84
- lib/src/persistence/kiosk_repository.dart F5C6156E966F50CC343AC13397BA5B47B042E0A1FBE50BE9DA9F27141CE791F1
- lib/src/ui/kiosk_screen.dart F763988C7814453E3AB495B0658F2E08D4CBC30B53E150AB2DAEF284EEE399C3

Comprobar esas rutas y el lock antes de editar; discrepancia legítima posterior no se revierte, identificar delta y exclusividad. Guardar bytes originales de los archivos que se vayan a editar en respaldo privado incremental. No incluir datos, claves ni caches en respaldo fuente. Registrar alcance real, no perseguir conteo.

## 1. Recuperar una sola resolución Pub reproducible (causa nueva)

R3: 79/87 paquetes en cache histórico; get offline exit 69 por sqflite_common_ffi ausente; lock y package_config no cambiaron. Flutter 3.47.8, Dart 3.13.7, JDK 17.0.20.1, AGP 9.1.0, Gradle 9.3.1, Kotlin 2.4.0. No cambiar versiones, pubspec.lock, SDK ni añadir dependencias.

Elegir un PUB_CACHE estable, privado de Jornato, escribible y exclusivo, preferir el privado R3 si su estado permite verificar procedencia; si no, un directorio limpio estable de herramientas dentro de DEV autorizado y excluido de Git. No copiar la cache histórica con origen dudoso ni editar .dart_tool. Registrar hash lock antes; inspeccionar fuentes hosted del lock (solo origen oficial https://pub.dev y archivos oficiales correspondientes, HTTPS); si hay origen distinto no autorizado, detener este carril. La ejecución de esta orden autoriza UNA resolución con red de los paquetes fijados en el lock, no upgrades, mirrors ni scripts remotos. Ejecutar desde DEV flutter pub get --enforce-lockfile con PUB_CACHE efectivo y temporales privados de proceso. No repetir offline fallido; si se acredita cache íntegra previamente, puede usar --offline en esa única resolución. Sin --refresh, pub upgrade, pub cache repair ni borrar caches ajenas. Si cuota/red/permisos fallan, preservar evidencia y seguir código independiente. No ejecutar build usando metadata antigua si get falla.

PASS solo exit 0, lock byte a byte igual, package_config y .flutter-plugins-dependencies regenerados coherentes: verificar TODOS los paquetes hosted y rutas de plugins Android contra lock/cache privado, versiones exactas y archivos requeridos; paquetes SDK/locales esperados permitidos en sus rutas verificadas. Registrar identidad, no afirmar que hashes de archivos extraídos equivalen al hash del archivo publicado. Si lock cambia, no aprobar ni continuar build, conservar diff y recuperar únicamente cambio propio si seguro.

## 2. Android: resolver namespace sin cambiar seguridad ni SDK

R3 única tarea :app:assembleB14qaDebug falló al configurar flutter_secure_storage 10.3.4, no app compile. El upstream oficial v10.3.4 declara namespace "com.it_nomads.fluttersecurestorage" dentro de if (project.android.hasProperty("namespace")). No se ha demostrado que el guard sea la causa local. Tras §1, leer build.gradle REAL del plugin resuelto, settings/root gradle de DEV, rutas efectivas y primer error R3 si accesible. Confirmar versión, módulo, namespace upstream y diferencia/guard. Si package genuino declara namespace incondicional y ruta es coherente, no añadir ajuste especulativo: probar corrección de procedencia en el único build final. Si guard condicional coincide con upstream y fallo R3 exacto, se autoriza una configuración explícita, pequeña y reproducible en el build raíz Android de Jornato exclusivamente para :flutter_secure_storage, usando API pública de AGP. No editar cache, vendor, SDK, otros plugins ni archivos globales.

Patrón para root build.gradle.kts SOLO si la clase está en classpath de AGP existente, y registrar antes de evaluación del módulo (antes de evaluationDependsOn u otra evaluación adelantada):
    subprojects {
        if (path == ":flutter_secure_storage") {
            pluginManager.withPlugin("com.android.library") {
                extensions.getByType(com.android.build.api.variant.LibraryAndroidComponentsExtension::class.java)
                    .finalizeDsl { dsl ->
                        if (dsl.namespace.isNullOrBlank()) {
                            dsl.namespace = "com.it_nomads.fluttersecurestorage"
                        }
                        check(dsl.namespace == "com.it_nomads.fluttersecurestorage")
                    }
            }
        }
    }
Adaptar únicamente al DSL real y firma pública existente (si Kotlin SAM ambigua, usar lambda explícita tipada). No duplicar plugins ni versión AGP; no afterEvaluate general, reflection, namespace inferido de group, workaround para todos los subprojects ni flags extra. Si API/classpath/orden no verificables, BLOCKED_NAMESPACE_CONFIGURATION y no improvisar. Registrar motivo, alcance y condición de retirar el ajuste cuando upstream lo declare sin guard y una prueba lo confirme. No afirmar éxito sin build. No cambiar storageNamespace, alias, Keystore, SQLCipher ni API de almacenamiento. No migrar a 11.x.

Conservar android.newDsl=false efectivo si ya presente y no conflictivo, no reejecutar A2-R4. Reutilizar firma QA privada R3 con alias androiddebugkey y huella esperada 1E3D89E466A759D94115AA510C4B13745FFAA79D900E7BF03D71EDBCEDB7DAA3; verificar disponibilidad y asignación real, no imprimir credenciales, no recrear si existe. Si no disponible, bloquear firma, no generar otra por rutina. Mantener identidad .b14qa y target normal lib/main.dart. Cache Gradle privada estable y rutas reales, permisos como R3; sin SDK download, sin repos nuevos, respetar allowlist histórica Gradle/Flutter. Una sola invocación NUEVA causal tras §1 y decisión namespace: desde DEV/android usar distribución R3 verificada, :app:assembleB14qaDebug --no-daemon --console=plain --max-workers=2 con target normal efectivo; no build exploratorio. Si preflight falla, no invocar. Registrar primer error o exit, namespace efectivo cuando observable y etapa. Si otro plugin falla, no hacer cadena de correcciones a ciegas.

APK solo si generada por esta corrida y atribuible al target: SHA/bytes, apksigner y huella esperada, package/version, minSDK/ABI, launcher/manifiesto, permisos y cleartext QA. No instalar teléfono ni desinstalar nada. AVD solo si propio, autorizado previamente, desechable y sin datos que sustituir; de lo contrario NOT_RUN. No bloquear host por Android.

## 3. Autenticación y flujo administrativo: resolver causa, no aumentar timeout

R3 13 tests previos PASS, lote incompleto. ADMIN_ROUTE_RETEST timeout 60s y aviso transacción SQLite bloqueada. Reloj controlado añadido DESPUÉS, solo analyze. No repetir esos 13 ni el test fallido tal cual. Leer código actual de _authenticateAdministrator, _refreshAdminData, KioskRepository.authenticate y callbacks/helpers de transacción y fixture. Trazar etapas sin credenciales: canal monotonic, nowUtc, inicio/fin KDF, DB transaction enter/exit, readback, admin refresh. Si dentro de db.transaction se usa Database externo en vez de Transaction/DatabaseExecutor de esa transacción, pasar executor correcto por helpers y mantener atomicidad/tenant/PIN lockout; nunca mover validaciones críticas fuera de transacción para desbloquear. Distinguir deadlock real de runner fake async: en widget test ejecutar IO/KDF real bajo tester.runAsync con bombeos acotados fuera, DB sintética desechable, reloj coherente, fixture y teardown que cierren recursos. No anidar runAsync ni pump dentro, no mockear auth, no quitar KDF, ni reducir sus parámetros, ni aumentar timeout para declarar éxito. Si falta causa clara, un test diagnóstico focal con trazas de etapas, luego una ejecución del caso corregido SOLO si se hizo un cambio causal. Si el caso falla, detener esa rama y documentar primer punto de espera. No tocar esquema/motor por conjetura. Si depende de §1 bloqueada, código estático seguro permitido, QA NOT_RUN.

Conservar A/B/C aplicadas y probarlas, no reescribirlas: navegación kiosco no desmontada por diálogos/timeout, salida admin autorizada, empleado no puede escapar; autenticación real y acceso Hoy/Equipo/Turnos/Cierre; estado de carga distinto de sesión vencida. Corregir solo defectos demostrados. Con auth real exitosa, completar un recorrido integrado sintético: F01 empresa/sede/encargado y primer empleado; F02 Hoy/admin; F03 PIN temporal, horario futuro, preview/publish/readback; F04 identificación/error/cancelación; F05 entrada/pausa/continuación/salida con persistencia y recibo/limpieza, deduplicación; F06 corrección auditada y PDF/CSV por servicio real (gateway test etiquetado); F07 reapertura DB/restore de usuario solo si servicio existente, distinguir fuente y datos; F08 GAP confirmado, no falso CTA ni confundir Pro remoto con personal offline. No exigir que F08 bloquee resto ni declarar terminado. Usar API/repositories actuales. Formatear solo delta, analizar una vez fuente final con metadata corregida. Test nuevo/focal después de cambio causal, no batería histórica.

## 4. Entrega visible e integridad

Capturas legibles de estados reales alcanzados: bienvenida/asistente, admin Hoy, equipo/turnos, kiosco, jornada/recibo, cierre. Usar tema producto, fuente/iconos reales, sin debug banner, sin edición de imágenes ni duplicados; probar una captura antes del lote. Identificar host widget vs runtime APK y auth real vs fixture, viewport, hashes y fuente final. Si falla auth, capturar solo otros estados alcanzables reales y reportar faltantes; no presentar mock. Meta seis estados distintos, no requisito para guardar progreso. HUMAN_UAT=PENDING_OWNER; ANDROID_PHYSICAL=NOT_RUN.

Conservar backup R3 y delta; añadir únicamente delta R4 nuevo con manifest de bytes/SHA y restore muestral de archivos cambiados. Si Git sigue bloqueado, GIT_CHECKPOINT=BLOCKED_REUSED, no escribir refs/índice ni forzar. HEAD viejo no identifica código actual. OFF_DEVICE_BACKUP=NO. Un ZIP único JOR-P1-PRODUCTO-VISIBLE-LOCAL-20261128-R4-UNICO.zip en destino autorizado propio de Jornato (fallback permitido); FINAL_REPORT.md, QA_DELTA.csv, FLOW_ACCEPTANCE.csv F01–08, SOURCE_BUILD_IDENTITY.csv, VISUAL_INDEX.csv y PNG legibles sanitizados si existen, BLOCKERS.md, MANIFEST_SHA256.csv. Verificar CRC y manifiesto; reportar ruta/SHA/bytes. No incluir APK, fuentes privadas, claves, PIN, DB, logs crudos ni rutas personales innecesarias. APK y backup delta privados separados, referenciados, no otros ZIP de informes.

Reportar TASK, PROMPT_REVISION, RESULT, SOURCE_CANONICAL=DEV, PUB_RESOLUTION, LOCK_UNCHANGED, ADMIN_AUTH_CAUSE/RESULT, QA_DELTA, F01..F08, NAMESPACE_DECISION, BUILD_NORMAL, APK_PATH/SHA, VISUAL_EVIDENCE, ANDROID_RUNTIME, GIT_CHECKPOINT, DELTA_BACKUP, OFF_DEVICE_BACKUP=NO, DOCKER=NOT_TOUCHED, RELEASE=NO_GO, ZIP_PATH/SHA, NEXT_OWNER=CHATGPT_DIRECTOR. PASS_VISIBLE_SCOPED solo APK normal válida, F01–07 runtime, seis estados APK legibles y fuente recuperable; si no PARTIAL_WITH_GAPS o bloqueo concreto. No porcentaje inventado.

## 5. Restricciones y referencias

PingPongLaw L1–L6, KISS, una fuente, sin auditorías repetidas, sin cambios globales, sin GitHub Actions/servicios pagos, sin tocar otros proyectos, Docker, teléfono, producción ni publicar código. Servidor Laravel/MariaDB y administración H6 siguen en alcance; próximo corte aislado, E01–E08, sin PHP/DB nativos. Mantener MOD01–15, W01–18, UX01–25, Pro, RRHH/ATS, remuneración informativa, B19/B20 deny-all, OD02–04 abiertos, SERVER_STORED != RECOGNIZED, requestId != requetId, lanzamiento integral. No reabrir R3 ni P1-R3-V2 auditoría 10V+10J: histórico inmutable a8c859630ef6b6a065abd4a4153d448ca6e54322.

Referencias oficiales consultadas por Director:
- https://raw.githubusercontent.com/juliansteenbakker/flutter_secure_storage/v10.3.4/flutter_secure_storage/android/build.gradle
- https://dart.dev/tools/pub/cmd/pub-get
- https://developer.android.com/build/releases/agp-8-0-0-release-notes
- https://developer.android.com/reference/tools/gradle-api/8.11/com/android/build/api/variant/LibraryAndroidComponentsExtension
- https://docs.gradle.org/current/javadoc/org/gradle/api/plugins/PluginManager.html
- https://pub.dev/packages/sqflite

El patrón de Gradle y el diagnóstico SQLite son hipótesis causales, no certificados de ejecución. No hacer más documentación antes del trabajo. Entregar resultados reales.
