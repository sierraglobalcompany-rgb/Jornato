# JORNATO — Auditoría integral de producto y plan de recuperación

Corte: 28-11-2026 (Colombia). Director: evaluación de escritorio basada en especificaciones originales, GitHub y evidencias. No es una certificación de runtime ni una nueva orden Codex. No se modifica el alcance comercial ni se aprueba release.

## Dictamen ejecutivo

Jornato tiene un núcleo de asistencia y trabajo local recuperable, pero no un producto comercial integrado demostrable. El problema no es simplemente falta de código: es la pérdida de foco en el camino crítico, separación prolongada entre código avanzado privado y repositorio remoto, falta de una versión de evaluación humana y restricciones que han convertido bloqueos de herramientas en sucesivas campañas. Hay avances reales y controles de seguridad valiosos que deben conservarse. No rehacer desde cero, no confundir un piloto interno con primer lanzamiento comercial integral y no declarar un porcentaje de funcionalidades completas sin una matriz verificada por build.

## Fuentes, autoridad y límites

- BDM-Menor-Proyecto-Completo.md, transferencia 24-10-2026, consultado en Library: demo histórica con 72 escenarios y 196 tests, no producto Flutter homologado.
- JORNATO_SPEC_MAESTRA_V5_AUDITORIA_20_PASADAS_2026-10-25.md, 994 líneas consultadas; candidata documental JOR-SPEC-005.0, 15 módulos, 18 workflows, 25 familias UX, 110 casos QA planificados. No dar por aprobadas propuestas/decisiones abiertas. Decisiones expresas del propietario prevalecen. V5 §20 H0–H10 y B01–B22, §17 D01–D18.
- PRODUCTO.md de Library, historial B08–B12: informe de APK debug, AVD API24/API35 y SQLCipher/restore API24; B11 78 tests host; B12 CSV/PDF y SAF API24. Estos son resultados históricos documentados, no reproducción independiente en este corte ni certificación de la versión actual.
- GitHub leído 28-11: main 1ee6aae821f8cf177cc64149081ad8847f7fec2e; PR1 faf5fe283191f8b5a2724b397009512a2caec1b6 (13 archivos, 3 commits); PR2 cc0b6f8c882549085b21ba183c908d27b535227d (51 archivos, 238 commits; incluye herramientas, no fuente avanzada); PR3 104469b119752f395cf9881e732d582feab9db4e (20 archivos, 10 commits). Todos OPEN/DRAFT. PR3 lib/main.dart y README/QA-ESTADO leídos: pantalla personal demo en memoria, 119 tests escritos y 31 checks smoke NOT_RUN en ese PR. El repositorio no contiene el WIP Android/Laravel avanzado. No se modificó GitHub.
- 11 ZIP únicos JOR-* disponibles, tres ejemplares de A2-R3 deduplicados por SHA256; CRC y 85/85 filas de manifiestos SHA256/tamaño verificadas el 28-11. Los reportes de Codex acreditan lo registrado, no una ejecución en este entorno. Sin acceso al Windows vivo, código avanzado completo, APK actual, servidor operativo o capturas actuales; no puede afirmarse ausencia de código no entregado ni evaluarse calidad visual de la última interfaz en píxeles. La última evidencia nueva disponible es R3; R4-V2 es orden, no resultado.

## Evidencia por campaña (no sumar suites históricas)

| Campaña | Resultado observado/reportado | Límite |
|---|---|---|
| B08–B12 histórico | Motor Dart, SQLCipher, onboarding/kiosco, empleados, turnos, revisión O03; B12 exportación PDF/CSV real en AVD API24 según PRODUCTO.md | No valida última versión, hardware real ni UX aprobada |
| C2 V5 | APK QA de integración 112605171 bytes, paquete .b14qa, instalado y lanzado en Mi A3 API30; VM Service no apareció | No es APK de uso comercial; no se ejecutaron oráculos físicos |
| N1 | Dos mejoras: jornada nocturna hasta fin planificado y acumulado referencial; snapshot 216 archivos, restore muestra 5 | Host no ejecutado; respaldo mismo equipo |
| N2 | 86/86 host en 7 archivos, analyze proyecto PASS | SQLite host no SQLCipher/Keystore Android |
| N3 | 9/9 widgets kiosco y 4/4 vecinos; doble toque corregido; transacción local y recibo; cero HttpClient en camino focal | Sesión inyectada; autenticación visual completa y modo avión físico no probados |
| N4 | 232 archivos, 82 app + 150 servidor; 11 migraciones y 34 rutas API declaradas; 109 pares vendor/lock | Fuente reportada con paridad, no E2E; IPAM bloqueó Docker |
| N5 | Pub offline 79/79 versiones, analyze focal y 9/9 widgets candidato | No sumar los mismos 9 de N3 como cobertura nueva; PHP exec format error |
| N6–N7 | 2 imágenes PHP no ejecutan; errores copia de binarios; alternativa ELF plausible | No prueba corrupción física, arquitectura incorrecta o error Laravel; E01–E08 no ejecutados |
| A1 | 82/82 paridad, Pub offline PASS, 22 variantes Gradle faltantes | Sin APK |
| A2-R1 | 82/82 y cachés, detenida antes de Gradle por repo oficial Flutter omitido | Error de política del prompt, no de producto |
| A2-R3 | 22 variantes recuperadas, 39 JAR nuevos (38 GAV, 17 filas adicionales); un build rc1 tras 3m04 | Cast ApplicationExtensionImpl -> AbstractAppExtension AGP9.1.0 en plugin Flutter, antes de compilar app; TLS/inventario SHA no pinned |
| A2-R4-V2 | Orden condicionada existente para android.newDsl=false en copia QA; sin resultado recibido | No repetir auditoría ni lanzar ejecución duplicada |

## Diez pasadas del Director: hallazgos, objeción y decisión

### 1. Alcance y autoridad
Comparé transferencia, V5 §§00/04/05/17/20 y PRODUCTO.md remoto. V5 exige integral comercial y piloto interno; README remoto se quedó en F0. PRODUCTO.md remoto dice GPS máximo 100 m, V5 D03 fija 100 m predeterminado configurable/programable. No cambiar alcance para que encaje con código. Objeción: reducir a reloj simple permitiría publicar rápido; contradice decisión de propietario. Decisión: registrar brecha, validar D01–D18 y adendas sin rediseñar; preservar Local Gratis un dispositivo, Pro, gestión RRHH, roles y métodos homologados. P0 autoridad.

### 2. UX y apariencia
V5 H2/B04 prevé navegación, 25 familias UX, mockups y prueba sin guía. PR3 main.dart muestra ListView, cuatro botones, textos y demo en memoria; no prueba que esa sea la UI avanzada. N3 widget tests prueban acción y doble toque, no belleza ni comprensión; PRODUCTO.md histórico deja aceptación visual pendiente. Objeción: acabar primero backend evita cambios UI. Pero el mismo plan permitía H2 paralelo y el propietario no puede evaluar nada actual. Decisión: corte UX demostrable en código real, sin botones falsos, conservar azul/logotipo original, design tokens pequeños, tipografía/espaciado/contraste, layouts móvil/tablet/web, pantalla Hoy con próxima acción y evidencia visual. H2 pendiente de aceptación, no fingir revisión de capturas ausentes.

### 3. Android y Local Gratis
B10–B12 históricos muestran valor; C2 es APK de harness, no prueba de app diaria. A1/A2 bloquean nueva compilación por herramientas. Objeción: perseguir VM Service hasta obtener verde. No es requisito de UAT manual; mantener harness como QA automatizada independiente. Decisión: R4 existente una vez si no se ejecutó; si hay ZIP, adjudicar. Después build de entrada normal para dueño, con hash y variante QA segura; no etiquetar integration_test como producto. Probar cinco trabajadores ficticios, jornada/pause/resume/salida, cierre, reinicio, modo avión, backup, sin reinstalar ni borrar sin permiso. No autorizar usuarios reales todavía.

### 4. Dominio y tiempo
N1 corrige nocturno y acumulado; N2/N3 prueba ciclo, conflicto y doble toque. Conservar eventos inmutables, políticas versionadas, separación hecho/actor/sujeto/tiempo justificado/reconocido y cálculo de tiempo real. Objeción: reescribir motor simplificaría UI. Es trabajo verificado que se perdería; UX debe consumir contratos reales. Decisión: no reescribir; únicamente pruebas del delta y flujo integrado. Asegurar que ausencia de fichaje no se convierte en ausencia confirmada por falta de sincronización.

### 5. Datos, custodia y repositorio
N4/N5 232 fuentes en copia privada; último WIP 235 entradas, 224 untracked, 11 modificadas, 0 staged. GitHub solo F0 y documentación/herramientas. N1 snapshot 216 y restore muestra 5, mismo disco; OFF_DEVICE_BACKUP=NO. Objeción: push al público para respaldo. Riesgo de secretos y privacidad. Decisión: dueño autoriza destino privado/off-device seguro, snapshot recuperable de todas las fuentes necesarias, commit local en copia/branch de integración sin alterar WIP y verificación de recuperación. No usar GitHub público como fuente producto avanzada ni merge automático. Una fuente canónica por build.

### 6. Build e infraestructura
A1 bloqueo cache, A2-R1 whitelist omitida, A2-R3 compatibilidad AGP. N5–N7 Docker falló antes de PHP. Objeción: más rondas de diagnóstico antes de UX. Las rondas previas aportaron evidencia pero no producto visible. Decisión: límite por bloque: un intento causal del R4; si falla otra causa, registrar y decidir entorno compatible soportado por documentación, no encadenar flags ni cambiar varias versiones. Entorno reproducible del proyecto separado de los otros Codex; herramientas no son arquitectura de producto. No inspeccionar/alterar Docker global sin autorización. No repetir N5–N7. Permitir trabajo UX independiente con fixtures etiquetados, no vender demo.

### 7. Servidor y Pro
N4 fuente estática 150 archivos, Laravel 13.40/Sanctum 4.3.3, 11 migraciones, 34 declaraciones HTTP; autenticación/dispositivo/tenant/abilities declarados; onboarding solo testing; solicitudes personales gate cerrado; B19/B20 no API directa, deny-all. B21F-S3 158/2450 histórico reportado, no E2E actual. Objeción: contar rutas como servicio listo. Rechazar. Decisión: un monolito Laravel + MariaDB como implementación actual, reconciliar ADR V5 que propuso PostgreSQL, sin migrar por capricho. Obtener laboratorio aislado autorizado; PHP y DB solo Docker del proyecto; probar SQL, migraciones, E01–E08, login/roles/revocación, sync idempotente, dos dispositivos y portal dueño. Admin global separado de tenant; suscripciones, suspensión, baneo, backups, soporte auditado y no acceso silencioso a datos privados. Sin hosting/productivo autorizado ni propuesta nueva de proveedor impuesta.

### 8. Funciones avanzadas y reglas de negocio
Comparé MOD01–15 y W01–18. Permisos/vacaciones, remuneración, RRHH y ATS forman parte del objetivo integral, no extras descartables. B19/B20 cerrados por diseño de seguridad; OD02–04 pendientes; no hay verificación de pagos/ads ni RRHH de punta a punta. Objeción: entregar todas las pantallas aunque no haya servicio. Eso fabrica producto falso. Decisión: implementar por corte completo con permisos, datos, errores y resultado; no activar modalidad técnica/jurídicamente no homologada, obtener alternativa/decisión explícita. Remuneración informativa, no nómina fiscal/pagos; revisión jurídica/contador de país y fecha antes de cifras legales. No reutilizar datos reales de empleados para QA.

### 9. Calidad y aceptación
110 casos V5 son plan, 196 del demo histórico no son Jornato, 119+31 del PR3 escritos NO_RUN; 86 N2 y 9 N3/N5 son scoped. Objeción: sumar pruebas/contar archivos para porcentaje. Rechazar. Decisión: ledger de aceptación del mismo candidato con niveles E0 requisito/E1 código reportado/E2 host/E3 runtime integrado/E4 aceptación humana/seguridad; cada requisito se mide por evidencia, no por volumen. Capturas de versión actual, prueba de tareas sin instrucciones, resultados negativos, cero P0/P1 abiertos para release. APK firmada QA != distribución.

### 10. Dirección, eficiencia y entrega
PR2 238 commits y 51 archivos; PR1/PR3 no integran fuente avanzada. Numerosos prompts N/A, con revisiones repetidas y restricciones que causaron bloqueos evitables. No equivale a 238 auditorías ni prueba tiempo trabajado. Objeción: eliminar todas las auditorías y seguridad. Rechazar. Decisión: reducir controles a evidencia de salida, eliminar 10+10 ritual por microcambio, mantener auditoría independiente por hito significativo/delta. Una tarea, dueño, artefacto visible, criterio de salida y ZIP. El Director asume responsabilidad por omisiones de repos oficiales y secuencia que antepuso infraestructura a UX; Codex debe implementar y evidenciar, no rediseñar todo. No cambiar R4 en curso ni publicar nuevas órdenes sin adjudicar la existente.

## Matriz funcional MOD-01–15 (estado por evidencia disponible, no porcentaje)

| MOD | Requisito V5 | Situación comprobable | Próxima salida |
|---|---|---|---|
| 01 | Reloj asistencia | Núcleo y ciclo host scoped; historial de AVD | Jornada completa y reinicio en Android normal |
| 02 | App empleado | No flujo móvil actual demostrado | Hoy, horario, historial, solicitudes propias; login no ficha |
| 03 | GPS/QR/red/NFC/selfie | Geometría F0 y contratos; hardware/validación real no acreditada | Política 100 m configurable, métodos reales y fallo seguro |
| 04 | Kiosco | Widget/DB host; histórico AVD y B10–B12 | Cinco empleados, recibo/limpieza, offline físico |
| 05 | Launcher dedicado | No homologación actual demostrada | Modos Android normales/gestionados, recuperación; no promesa iOS universal |
| 06 | Admin/empleados | Alta/PIN/turnos históricos documentados | Wizard 3 decisiones + admin Hoy con incidencias |
| 07 | Horarios/calendario | Motor/turno nocturno y turnos históricos | Crear/publicar/cambiar turnos y ver calidad sin alterar hechos |
| 08 | Alertas/comunicación | Sin recorrido actual demostrado | Incidencia accionable y estados reales de entrega |
| 09 | Permisos/vacaciones | Contratos, rutas/gate QA; no E2E actual | Solicitud/decisión/ledger/rectificación |
| 10 | Remuneración | Acumulado referencial local; no cálculo legal homologado | Desglose tiempo real/justificado/reconocido, estimación y contador |
| 11 | Expedientes/contratos | B19 deny-all, sin API directa en N4 | Documentos privados, permisos, versiones y firma verificable |
| 12 | Reclutamiento/entrevistas | B20 deny-all, sin API directa en N4 | Vacante→candidato→entrevista→empleado, adjuntos seguros |
| 13 | Planes/ads/entitlements | Diseño, no cobro/ads/provisión real acreditados | Gratis sin bloquear fichaje, suscripción empresa y continuidad |
| 14 | Base local/backup/sync | SQLCipher/restore AVD histórico; outbox host; servidor bloqueado | Backup restaurable y sync multi-dispositivo sin duplicados |
| 15 | Seguridad/privacidad/calidad | Guardas y scopes estáticos, parte de pruebas negativas | Aislamiento tenants real, hardware, privacidad, UAT, release |

Ninguno se declara cerrado para el release comercial integral con la evidencia actual. No significa que los quince carezcan de código. El alcance de esta evaluación no permite determinar porcentaje de implementación completa.

## Plan recuperado: ejecutar por cortes verticales y entregas visibles

0. Conservar R4-V2 sin nuevas revisiones. Verificar si se ejecutó o hay ZIP posterior; si no comenzó, única ejecución ya autorizada. No tocar teléfono ni instalar APK nueva sin autorización concreta. Si R4 falla, entregar causa exacta; no repetir la misma hipótesis. Preparar fuente privada reproducible y respaldo autorizado en paralelo sin modificar mismo WIP.
1. H2/H5 — Primera entrega interna usable: Android entrada normal, no harness. Bienvenida: personal/empresa/acceso empleado según derechos; configuración esencial progresiva; crear empresa, empleado, turno, kiosco, entrada/pausa/continuar/salida, recibo, admin Hoy, informe y respaldo. Cinco personas ficticias; reinicio/mode avión; usuario prueba sin guía. UI azul de marca, iconos y texto claro, una acción dominante por momento; historial/detalle aparte, errores humanos. Capturas reales móvil y tablet, vídeo corto del recorrido si autorizado. Prototipo etiquetado si no hay runtime, no sustituto del piloto. Criterio: el dueño usa y entiende el recorrido, no solo compilación.
2. H6 — Servidor administrable en laboratorio Docker propio tras autorización de entorno. PHP/SQL, migraciones, contratos reales E01–E08, administración global y tenant separada, portal dueño y app empleado, local→Pro, revocación y sync. No depender del problema Docker para diseñar/validar la UX offline. Un único backend y fuente de verdad, ningún SaaS impuesto.
3. H7–H8 — Cerrar permisos/vacaciones, estimación, cierre exportable, contratos/expediente/ATS con flujo y seguridad completos; agrupar verticales con evidencia de usuario; validar métodos avanzados H3 y decisiones D/OD por impacto. No cambiar prestaciones prometidas sin aprobación.
4. H9–H10 — Piloto cerrado representativo, accesibilidad, seguridad, operación en varios dispositivos, restauración, legal/tiendas, precios y soporte; QA independiente por el mismo build, cierre P0/P1. Solo dueño autoriza distribución integral. iOS según matriz acordada (no dar por garantizado ni excluir unilateralmente).

### Medición de avance a partir de ahora

- Contar entregas aceptadas contra los 15 módulos, 18 workflows y 25 familias UX; no contar líneas, commits o prompts como funcionalidad. Matriz por versión, no falsa ponderación. Distinguir E0, E1, E2, E3, E4 con evidencia; para afirmar cierre comercial hace falta E4 y homologaciones aplicables.
- Próxima entrega visible: un Android evaluable con entrada normal, flujo local y capturas reales. Servidor: próxima entrega real es entorno aislado con login, aislamiento y sincronización, no otra matriz de rutas. Las tareas legales/comerciales y UX pueden progresar sin modificar simultáneamente el mismo motor.
- No comprometer fechas ni porcentaje sin conocer estado posterior a R4 y disponibilidad de equipo. Objetivo operativo: no iniciar otra revisión de un prompt idéntico, no ejecutar otro lote sin dueño y salida verificable.

## Decisión de autoridad y siguiente responsable

Auditoría 10 pasadas finalizada, no ejecución. R4-V2 es la única orden histórica vigente según GitHub; si existe ejecución/ZIP más reciente, se adjudica antes de cualquier otra orden. La propuesta de cambiar estrategia a entregas visibles no es una autorización de instalar, tocar Docker compartido, hacer push/merge, publicar fuentes avanzadas, contratar servicios ni lanzar. Mantener GitHub actual sin cambios de orden por este informe; cuando se autorice el nuevo macrobloque, actualizar continuidad y referenciar esta auditoría. RELEASE=NO_GO. NEXT=CHATGPT_DIRECTOR para reconciliar resultado R4 y dirigir el siguiente corte visible, o CODEX para ejecutar R4 ya vigente si nunca comenzó. Evitar repetir la auditoría del producto sin nueva evidencia.
