# JORNATO — Auditoría adversarial P1-V2 (10 verdugo + 10 juez)

Corte 28-11-2026. Objeto exacto: CODEX_JORNATO_P1_RECUPERACION_PRODUCTO_VISIBLE_20261128.md, SHA256 1d7ca5bda5a4ca00967a2c8201ba0a5030b8cbf7f0d1807a00db0714918ec0e3, blob Git 6a4c84881b0c66a81761fa88d31aad0daf7095a0. PR2 HEAD anterior 822528863cdbea3c01d0572d50eb2e3780433ba8. PR1/PR3 siguen OPEN/DRAFT, main base 1ee6aae821f8cf177cc64149081ad8847f7fec2e. Fuentes contrastadas: P1 exacto local y GitHub, orden R4-V2 exacta (commit cc0b6f8c882549085b21ba183c908d27b535227d), auditoría integral producto del 28-11 y continuidad/handoff publicados. No hay resultado R4/P1 posterior en esta conversación; no se presume que el host esté libre. No repetir 10+10 R4 ni diez pasadas integrales. Evaluación estática de una orden, no ejecución Flutter/Windows ni aceptación UX.

## Verdugo — diez pasadas nuevas, focales sobre P1

### V01 — Precedencia y terminal R4
P1 §1 ejecutaba R4 y continuaba, pero R4 ordena STOP terminal. P1 tampoco distinguía una revisión nueva de su propia ejecución previa. Ataque: Codex reejecuta P1 o termina tras R4 y no desarrolla producto. Corrección: P1-V2 solo antes de iniciar V1; R4 tiene subcierre histórico con ZIP propio, P1 continúa una vez sin alterar R4. Activo o P1 previo no se duplica.

### V02 — Checkpoint incompleto como bloqueo total
P1 §1 decía BLOCKED_CHECKPOINT sin separar P1 y R4. Ataque: un R4 incompleto sin proceso activo deja todo UX paralizado. Corrección: congelar recursos R4 incompletos, continuar con fuente/caché independiente acreditada; no confundir ausencia de evidencia con autorización de reanudar. Si P1 previo, preservar y remitir, no crear otro.

### V03 — Autoridad de fuente y regresiones
P1 priorizaba R4/R3/N5, pero WIP pudo cambiar durante seis días. Ataque: restaurar candidato antiguo pierde mejoras o se mezcla configuración QA con código. Corrección: contrastar delta productivo relevante WIP/candidato, conservar cambios inequívocos con procedencia y congelar divergencias no resueltas. No F0 remoto ni mezcla ciega.

### V04 — Snapshot y custodia
P1 prometía copia reproducible pero no separaba cobertura del servidor, restore de muestra y respaldo externo. Ataque: snapshot incompleto se anuncia backup. Corrección: baseline/final, inventario SHA de todos los archivos preservados, receta/exclusiones, restauración muestral etiquetada, cobertura app/servidor separada, OFF_DEVICE_BACKUP=NO. No publicar ni alterar WIP.

### V05 — Prioridad de desarrollo
P1 enumeraba pantallas sin oráculos finitos. Ataque: Codex produce inventario, retoca tema y deja alta/turno/recibo desconectados. Corrección: F01–F08 con resultado observable, F01–F06 primero, F07 continuidad obligatoria, F08 personal explícito; cada subfunción parcial tiene causa y evidencia. No mock, no reescritura del dominio.

### V06 — Calidad humana medible
P1 hablaba de diseño bonito pero no medía texto ampliado, controles alcanzables, contraste o estado de error. Ataque: captura atractiva con overflow/acciones inaccesibles. Corrección: tema único, objetivos táctiles/contraste, viewport estrecho y tablet, texto ampliado, lenguaje humano, estados/CTA; evaluación del propietario pendiente. No fingir aprobación visual.

### V07 — Toolchain y reutilización insegura
P1 autorizaba Pub/Gradle privados sin distinguir package_config de copia anterior, SDK compartido o caché R4 incompleta. Ataque: rutas rotas/escritura ajena o build que repite bloqueo. Corrección: regeneración offline solo necesaria, SDK/cachés propios y seguridad de escritura, red y autoprovisionamiento de R4 preservados; sin build si causa no resuelta. No añadir otro ajuste AGP.

### V08 — Identidad de APK normal
P1 decía task/target real, sin cierre si no se identifica entrada. Ataque: entregar integration_test u APK antiguo como uso normal. Corrección: verificar configuración local, target normal/launcher, comando exacto soportado, identidad de fuente y APK; bloquear target ambiguo, no inventar flavor/flag; un build final tras delta, además de R4 solo si necesario.

### V09 — QA y visualización con aislamiento
P1 no concretaba serial AVD ni correlación captura/build. Ataque: ADB apunta al Mi A3 o captura de fixture se vende como APK. Corrección: AVD propio preexistente, serial explícito, no borrar/reemplazar datos; índice de capturas por ID/método/viewport/hash; host fixtures E2, runtime E3, UAT E4 pendiente. Una corrección causal focal por test fallido; nada de suites históricas ni retry Android.

### V10 — Criterio final y entrega
P1 permitía FLOW_PASS_COUNT sin denominador y PASS_VISIBLE_SCOPED ambiguo. Ataque: PASS por compilación/capturas sin restauración o flujo real. Corrección: F01–F08 enumerados, PASS scoped exige APK normal, F01–F07 runtime, export/restore esenciales y seis estados reales, checkpoint recuperable; si falta algo PARTIAL; BLOCKED solo si nada seguro. Un ZIP P1, R4 separado histórico, sin fuentes/clave/APK. Release NO_GO.

## Juez — diez decisiones contrastadas

### J01 — Nueva tarea o revisión condicional
Contra: crear P2/A3 para salir del atasco. Sentencia: rechazar; mismo TASK P1, V2 solo antes de V1. Si ya comenzó, evidencia existente. Mantiene esfuerzo invertido y evita duplicidad.

### J02 — R4 como prerequisito universal
Contra: parar todo hasta APK verde; alternativa opuesta, saltarse R4 y recompilar. Ambas pierden evidencia. Sentencia: R4 exacto una vez solo si nunca empezó; recuperar si existe; bloqueo de Android no cancela UI independiente. No reauditar editor ni flags.

### J03 — Fuente única desde GitHub o desde WIP sin filtro
Contra: clonar PR3 o copiar todo el WIP. PR3 es F0 y WIP privado tiene contenido no clasificado. Sentencia: copia privada de conjunto coherente con autoridad por delta, no merge ni publicación. Congelar ambigüedad, no eliminar avances.

### J04 — Respaldo por push público
Contra: usar remoto público para resolver riesgo de recuperación. Exposición de código/secretos y ausencia de permiso. Sentencia: snapshot privado verificable y restauración muestral honesta; respaldo externo con destino autorizado sigue abierto.

### J05 — Implementar todos los 15 módulos en P1
Contra: megaorden integral para acelerar. Mezcla dependencias externas y volvería a bloquear Local Gratis. Sentencia: F01–F08 vertical y demostrable, mantener completo el alcance comercial en continuidad. No declarar P1 lanzamiento ni eliminar Pro/RRHH.

### J06 — Rediseño de arquitectura o prototipo separado
Contra: nuevo framework, HTML o mocks para obtener pantallas rápidas. Duplicaría lógica y escondería brecha. Sentencia: tema/navegación pequeños en Flutter existente, servicios reales, objetivos de UX verificables, propuesta de marca no aprobada por IA. Sin schema/dependencias nuevas.

### J07 — Forzar offline o instalar toolchain nueva
Contra: offline estricto para app offline, o actualizar todo para resolver AGP. A1/R3 evidencian causas separadas; app offline no implica build offline. Sentencia: política R4 acotada, no descargas repetidas ni actualizaciones; si causa sin resolver, no ejecutar Android otra vez y avanzar host.

### J08 — Dos builds o un artefacto mal identificado
Contra: compilar varias variantes para encontrar una que arranque, o exigir solo un build total aunque R4 fuese indispensable. Sentencia: un R4 histórico como máximo si procede, luego un build P1 normal final solo con delta/identidad nueva. APK normal reutilizable si misma fuente/config/entrada; si target ambiguo, bloqueo explícito.

### J09 — Prueba física o captura simulada
Contra: instalar automáticamente en Mi A3 para demostrar uso, o generar mockups sin runtime. No hay autorización física ni aprobación UX. Sentencia: AVD propio seguro o widgets reales etiquetados; capturas con trazabilidad, prueba del delta y UAT humana posterior. No usar screenshots falsos ni depender de VM Service.

### J10 — Declarar PASS por trabajo parcial o exigir perfección absoluta
Contra: contar pruebas/archivos como producto; extremo opuesto, no entregar nada sin todos los módulos. Sentencia: PASS scoped con puertas explícitas, PARTIAL útil si host/UI o APK sin recorrido, BLOCKED solo sin trabajo seguro, release NO_GO. Un ZIP de evidencias, siguiente hito según función real, no otra auditoría ritual.

## Dictamen

Aprobar P1-V2 como orden condicional única, no como ejecución certificada. Los cambios son de dirección, custodia, prioridades y aceptación; no se cambia arquitectura, versiones, contratos de seguridad ni alcance comercial. La evidencia local de Windows, estado R4/P1, APK, AVD y visual real aún falta. No autorizar teléfono, Docker, producción, remoto de código, compras ni servicios pagos. Revisión de documento concluida; no realizar otra 10+10 del mismo archivo sin delta material. NEXT=CODEX_LUNA si P1 no comenzó, en otro caso conservar ejecución/ZIP existente y NEXT=CHATGPT_DIRECTOR para adjudicar.
