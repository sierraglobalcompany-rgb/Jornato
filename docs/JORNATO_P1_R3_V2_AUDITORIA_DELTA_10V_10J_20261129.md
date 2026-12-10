# JORNATO — P1-R3-V2: auditoría delta 10 verdugo + 10 juez

29-11-2026. Objeto: P1-R3 original, Git blob 979b5a101aeb662eb49c88289dc32bc882e99f06, PR2 HEAD 03d76cfc86af640a2586fb9a9941a09a4174ef80. No repetir R2-V2 10V+10J ni auditoría integral. N5 contiene 232 filas; siete pares de hashes de la tabla original coinciden con N5 y R1, 7/7. R1 reporta snapshot 232 y restore 7/7 fuente, no datos; no se inspeccionó el disco Windows ni el snapshot vivo. R2 reportó bloqueo previo a escritura, sin ejecución. No hay resultado R3 recibido; V2 solo si R3 no inició cambios/QA/build. Evaluación documental, no certificación runtime ni revisión externa independiente realizada por otro agente.

## Verdugo: ataques al cambio nuevo

| ID | Ataque y evidencia | Corrección V2 |
|---|---|---|
| V01 | R3 permite reanudar un checkpoint propio, pero sustituir instrucciones mientras está activo arriesga doble escritura/build. | Precedencia condicional, conservar ejecución iniciada. |
| V02 | R3 comprueba raíz, pero un hijo enlazado, colisión de caso o git-common-dir externo puede alcanzar otro proyecto. | G0 comprueba rutas afectadas, metadata Git real y exclusividad. |
| V03 | Siete deltas no constituyen cobertura del producto: N5 tiene 232 rutas, incluyendo wrapper JAR, Lato y locks. | G1 inventario unión y clasificación por función, no extensión. |
| V04 | Los hashes no contienen los bytes B; un merge de tres vías sin B es conjetura. | G4 requiere bytes B verificados y contexto, si no conflicto. |
| V05 | Una ruta ausente puede ser renombre/baja intencional; igualdad de ausencias no acredita fuente completa. | ABSENT explícito; no restaurar sin prueba de omisión; no borrar por P ausente. |
| V06 | Un backup dentro de DEV puede quedar trackeado o contener enlaces/datos y ser recorrido por herramientas. | G2 destino excluido verificado, archivo cerrado, análisis solo producto; sin claves/datos. |
| V07 | Git add/commit/switch pueden invocar filtros, hooks o LFS; la rama actual puede tener upstream. | G3 inspección focal, rama sin upstream, omitir Git inseguro sin saltar controles. |
| V08 | Staging amplio o normalización CRLF puede perder fidelidad de recuperación. | Pathspec literal, revisión staged, backup exacto de bytes, no reset automático. |
| V09 | Entre plan y escritura puede cambiar D; interrupción parcial puede duplicar o perder operaciones. | Revalidación previa, escritura local segura, registro de fases y hash posterior. |
| V10 | Un checkpoint final no cubre por sí solo archivos omitidos o bytes transformados. | Delta verificable con altas/bajas, cobertura explícita y brechas dependientes. |

## Juez: contrastes y sentencias

| ID | Alternativa adversaria | Sentencia justificada |
|---|---|---|
| J01 | Mantener candidatos separados indefinidamente. | Rechazar: R2 no pudo escribir; DEV único reduce fricción, previa custodia y permiso. |
| J02 | Copiar P1 entero sobre DEV. | Rechazar: elimina cambios legítimos desconocidos; integrar por ruta. |
| J03 | Recuperar solo siete archivos y omitir inventario de 232. | Rechazar: siete deltas no garantizan imports/servidor completos; unión una vez. |
| J04 | Imponer que DEV coincida exactamente con N5. | Rechazar: N5 es base histórica, no autoridad sobre cambios posteriores. |
| J05 | Resolver divergencias por fecha o tamaño. | Rechazar: no demuestra causalidad; B verificado y contexto o conflicto. |
| J06 | Forzar Git ignorando hooks, firma o upstream. | Rechazar: puede publicar o alterar recursos; backup + delta si Git no es seguro. |
| J07 | Crear worktree o repo nuevo por cada bloqueo. | Rechazar: reproduce dispersión; mismo DEV, ninguna copia ejecutable nueva. |
| J08 | Detener todo desarrollo por conflicto de ruta no crítica o Git. | Rechazar: proteger dependientes, continuar tareas seguras con fuente respaldada. |
| J09 | Reabrir firma/AGP, UX o Docker para volver a diseñar. | Rechazar: A/B/C, F01–08 y controles Android permanecen; solo validar delta ejecutado. |
| J10 | Declarar terminada consolidación o release por commit/ZIP. | Rechazar: cobertura, readback, APK/runtime y UAT son evidencias distintas; RELEASE=NO_GO. |

## Decisión

P1-R3-V2 conserva A/B/C, F01–08, una compilación normal y ZIP R3 único. Cambia exclusivamente custodia, consolidación, Git, continuidad y alcance de análisis. No toca Docker, teléfono, WIP vivo desde Director, ni publica fuentes. Permisos reales, hooks, contenido y consistencia de DEV aún pendientes de Codex. No prometer PASS. Si R3 inició, conservar esa ejecución; si no, usar V2. No reiniciar Codex salvo problema de sesión. Próximo CODEX_LUNA y luego Director con ZIP. No otra auditoría del mismo delta sin nueva evidencia.
