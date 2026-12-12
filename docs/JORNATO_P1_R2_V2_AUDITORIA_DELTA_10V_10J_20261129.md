# JORNATO — P1-R2-V2 · Auditoría adversarial delta: 10 verdugo y 10 juez

Fecha 29-11-2026. Evaluación documental del Director con perspectiva externa, no ejecución Windows ni certificación independiente de runtime. Objeto original: `CODEX_JORNATO_P1_R2_DESBLOQUEO_WORKSPACE_Y_PRODUCTO_20261129.md`, 25087 bytes, SHA256 `939ce0ad5f4f00752638ce494f8514724f2d46955bdd4759a18df54e68935528`, blob Git `3f3c0064a94e09ca238d3c65d52ed565375f4ccf`, PR2 HEAD `7df14891a94626d55d33b51572fed1cce5eae60b`. Se contrastó el Markdown completo, órdenes R1, A2-R3/R4-V2, auditoría P1-V2 existente y ZIP P1-R1 (SHA256 `3197615150CD9459146B67CA76826E23AE902575220BDA996451F74AC85BA195`, CRC y manifiesto 6/6 verificados como control de identidad, no nueva QA). R1 reporta escritura bloqueada, 232 fuentes y restore muestral 7/7; R4 bloqueó por credencial QA antes de Gradle; ZIP R4 no está disponible al Director. No se repiten las auditorías previas de UX, motor, Docker o AGP.

## Verdugo — 10 pasadas sobre el delta operativo

### V01 — Precedencia tras R1 cerrado
**Ataque:** R2 puede haberse iniciado mientras se audita.

**Decisión y justificación:** Añadir V2 condicional al mismo TASK, misma entrega R2; si activo, parcial o terminado, preservar y adjudicar. No hay ejecución R2 comprobada aquí.

### V02 — Permisos efectivos y entrega
**Ataque:** Abrir ROOT no garantiza escritura sobre candidato, entrega, temporales o A2.

**Decisión y justificación:** G0 comprueba candidato y entrega, separa tools; no pedir escritura de WIP ni acceso global. Si destino autorizado no existe, crearlo solo en raíz permitida.

### V03 — Lectura Git de WIP
**Ataque:** git status puede refrescar índice opcionalmente y producir una diferencia falsa.

**Decisión y justificación:** Usar GIT_OPTIONAL_LOCKS=0 solo en proceso de lectura. No restaurar ni congelar trabajo ajeno.

### V04 — Cachés de dependencia trasladadas
**Ataque:** Una copia de JAR suelto o referencias obsoletas de package_config no reconstruye metadata/variantes.

**Decisión y justificación:** Mapa efectivo y caché coherente exclusiva; variables de proceso, metadata Pub offline locked solo si inválida. No tocar origen ni copiar daemons/locks activos.

### V05 — SDK incluido y límites de escritura
**Ataque:** GRADLE_USER_HOME no contiene necesariamente outputs del included build Flutter ni bin/cache.

**Decisión y justificación:** Comprobar rutas de escritura de herramientas; usar recursos privados ya autorizados o bloquear solo ejecución afectada. No clonar SDK por rutina. Gradle documenta cachés propias de proyecto.

### V06 — Recuperación de firma QA
**Ataque:** R2 permite clave nueva, pero no define cómo producirla ni verificar alias/huella antes de build.

**Decisión y justificación:** Mecanismo estándar keytool del JDK ya instalado, JKS/RSA/alias debug y huella esperada; solo si dueño entrega orden y anterior no usable. Credenciales públicas debug, no secreto viejo. No sobrescribir.

### V07 — Signing efectivo y release
**Ataque:** Crear clave no garantiza que variant/flavor use esa clave; scripts pueden exigir credencial release durante configuración.

**Decisión y justificación:** Resolver asignación efectiva y cuatro campos, configuración existente primero, delta QA mínimo únicamente; release conserva fail-closed. Comparar apksigner y huella. Si no demostrable, bloquear Android, no A/B/C.

### V08 — Identidad del target normal y outputs
**Ataque:** Un -Ptarget heredado o metadata que apunta R4 puede construir un APK distinto; output antiguo puede confundirse con nuevo.

**Decisión y justificación:** Resolver scripts y plugin local, target absoluto cuando soportado, inventario focal previo, trazabilidad real posterior; no ejecutar Gradle de descubrimiento.

### V09 — Dependencia circular host/Android
**Ataque:** Exigir QA host exitoso aunque un DLL independiente bloquee host vuelve a detener Android.

**Decisión y justificación:** Gates independientes después de A/B/C; no build con defecto crítico conocido, sí si solo falla entorno host y Android está habilitado. Reportar cada alcance.

### V10 — Snapshot y evidencia de cierre
**Ataque:** Snapshot R1 vive en fallback; no se puede declarar restore reutilizado si no es accesible. Capturas/logs pueden incluir PIN o ruta privada.

**Decisión y justificación:** Leer ubicación de SOURCE_BUILD_IDENTITY.csv y verificar manifest hash, preservar R1, snapshot final con altas/bajas y delta. Sin acceso, registrar brecha; no atribuir recuperación de datos o firma; sanitizar evidencia.

## Juez — 10 alternativas contrastadas

### J01 — Reemplazar R2 ya iniciado
**Objeción:** No: duplicaría trabajo.

**Sentencia:** V2 solo antes del inicio; R2 existente prevalece.

### J02 — Conceder acceso completo o modificar ACL
**Objeción:** No: rompe separación de proyectos.

**Sentencia:** Workspace ROOT o candidato+destino con aprobación normal. El usuario controla la autorización; Codex la prueba.

### J03 — Mudar el candidato a visualizations
**Objeción:** No: multiplica fuentes y desorienta continuidad.

**Sentencia:** Mantener único candidato y snapshot R1 de lectura; un destino de entrega autorizado basta.

### J04 — Reusar caches globales o descargar todo
**Objeción:** No: riesgo de interferencia y repetición de 22 variantes.

**Sentencia:** Caché privada existente, o copia coherente autorizada solo si necesaria. Bloqueo de tools no equivale a fallo de producto.

### J05 — Copiar/actualizar SDK como primera acción
**Objeción:** No: sin evidencia de necesidad ni permiso.

**Sentencia:** Verificar rutas reales de included build y SDK; no cambiar versiones. Si no hay ruta autorizada, detener ejecución correspondiente.

### J06 — Exigir recuperar contraseña R4
**Objeción:** No: no disponible y es QA interna, no release.

**Sentencia:** Nueva firma privada debug con consentimiento al enviar orden; mantener anterior. No usar cert nuevo sobre instalación existente.

### J07 — Firmar cualquier APK o cambiar applicationId
**Objeción:** No: podría ocultar problema de configuración y romper continuidad.

**Sentencia:** Conectar la variante existente y contrastar certificado esperado con APK final. No liberar ni instalar en Mi A3.

### J08 — Ejecutar signingReport, tasks y builds exploratorios
**Objeción:** No: añade invocaciones y posibles fallos antes del objetivo.

**Sentencia:** Inspección estática focal, una sola compilación normal, evidencia de target/output; no probar flags en cascada.

### J09 — Repetir A/B/C, rediseñar motor o posponer UX
**Objeción:** No: las correcciones aprobadas quedaron sin aplicar, no fallaron.

**Sentencia:** Conservar literalmente sección 2 de R2, F01–F08 y plan integral; implementar sobre candidato actual. Gates host/Android separados.

### J10 — Declarar PASS con ZIP, capturas o snapshot
**Objeción:** No: no acredita funcionamiento, datos ni aceptación humana.

**Sentencia:** Preservar PASS_VISIBLE_SCOPED exigente; PARTIAL si no cumple; UAT pendiente, release NO_GO. Un ZIP verificable, sin datos sensibles.

## Validación y límites

- Comparación estática del original y nuevo archivo: sección 2 A/B/C idéntica; única sección 4 y una invocación Gradle final; mismo TASK, misma entrega R2, V2 condicional; no se reescribió motor ni se cambió versión. F01–08 y umbral runtime/6 capturas permanecen. Sin nueva ejecución, sin permiso Windows ni inspección de scripts Android reales. No afirmar que keytool, variante, SDK incluido, permiso o AGP funcionan hasta ejecución. El comando keytool es propuesta para nueva clave debug únicamente, no prueba ejecutada. R1 reporta ausencia de credencial, no evidencia directa de ZIP R4. No abrir P2/A3. Si R2 empezó, la orden V2 queda sin ejecutar.
- Referencias oficiales consultadas: https://developer.android.com/studio/publish/app-signing ; https://developer.android.com/build/build-variants ; https://docs.gradle.org/current/userguide/gradle_directories.html ; https://docs.gradle.org/current/userguide/directory_layout.html . Se mantienen referencias históricas AGP/Flutter del R4, no se reaudita esa hipótesis. 
- La estrategia conserva las funcionalidades reales, servidor y alcance integral. WIP protegido, Docker no tocado, sin GH Actions, sin servicios pagos ni teléfono. Próximo paso es ejecución con permisos efectivos, no otra revisión ritual. RELEASE=NO_GO.
