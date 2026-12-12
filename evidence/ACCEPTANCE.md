# Registro de aceptación

Todos los criterios están pendientes; actualizar únicamente con ejecución verificable. Ver sección 14 de SPECIFICATION.md.

| ID | Prueba | Resultado esperado | Estado | Evidencia (commit/runId/enlace) |
|---|---|---|---|---|
| AC01 | Core mock indisponible; consultar oferta 10 veces | HTTP 200, vista con asOf; contador de llamadas Core no aumenta | PENDIENTE | — |
| AC02 | Alumno elegible y cupo disponible; iniciar y pagar | 202, reserva atómica, orden única, registro oficial, ENROLLED; 1 cargo | PENDIENTE | — |
| AC03 | Repetir pago y webhook, misma clave; luego payload distinto | 1 captura efectiva, 1 registro; duplicado sin efectos; 409 para clave reutilizada con payload distinto | PENDIENTE | — |
| AC04 | Core falla dos veces después del pago, luego responde | PAID/PENDING_REGISTRATION visible, al menos 2 intentos fallidos registrados, recuperación automática ENROLLED, 1 cargo | PENDIENTE | — |
| AC05 | Core registra pero pierde respuesta; luego fallo incierto persistente en otra ejecución | consulta por registerId evita segundo registro; caso incierto termina MANUAL_REVIEW y DLQ cuando corresponde, sin reversa ciega | PENDIENTE | — |
| AC06 | Core rechaza definitivamente y confirma no registrado | SAGA compensa; reversa confirmada única, reserva liberada, REFUNDED | PENDIENTE | — |
| AC07 | Administrador consulta operación y estudiante consulta su solicitud | timeline y estados consistentes; otro alumno no accede | PENDIENTE | — |
| AC08 | Confirmar matrícula | EventBridge entrega a CQRS y LMS; cupo absoluto actualizado por versión; sección en LMS mock; duplicado sin doble decremento | PENDIENTE | — |
| AC09 | Publicar evento AWS a GCP mediante WIF | entrega Pub/Sub y escritura Firestore reales; mismo eventId/correlationId; reentrega sin duplicidad; no claves SA permanentes | PENDIENTE | — |
| AC10 | Ingestar señales con IDs distintos y un evento obsoleto/ambiguo | perfil NX-001 reúne fuentes correctas; evento viejo no sobreescribe; ambiguo en cuarentena | PENDIENTE | — |
| AC11 | Ingestar 9 días sin LMS, deuda vencida y retiro abierto | nivel ALTO 100 y factores explicados; datos faltantes generan INCOMPLETE | PENDIENTE | — |
| AC12 | Tutor autorizado registra intervención; otro no asignado intenta | intervención persistida y auditada; 403 al no autorizado | PENDIENTE | — |
| AC13 | Ejecutar Job de evidencias | objeto temporal real, referencia Pub/Sub, custodia y catálogo con fuentes, hash/generación; expediente completo o faltantes explícitos | PENDIENTE | — |
| AC14 | Reentregar EvidenceCollected; simular fallo después de guardar objeto | no duplicar documento/catálogo; recuperación idempotente; ACK después de persistir | PENDIENTE | — |
| AC15 | Auditor verifica bytes custodiados | VERIFIED y registro de auditoría; hash esperado vs calculado | PENDIENTE | — |
| AC16 | Verificar copia de prueba alterada | MISMATCH auditado, descarga bloqueada; original preservado | PENDIENTE | — |
| AC17 | Usuario sin permiso consulta evidencia; revisar política de retención | 403/404 sin exposición; bucket privado, retención visible; links de descarga con expiración | PENDIENTE | — |
| AC18 | Fallo inyectado de relay tras commit de estado/outbox | estado y evento durable; reenvío recupera publicación; consumidores toleran duplicación | PENDIENTE | — |
| AC19 | Encolar lote mayor que límite de consumidor; mensaje venenoso | concurrencia limitada y backlog observable; redrive a DLQ/DLT y procedimiento de recuperación documentado | PENDIENTE | — |
| AC20 | JWT inválido, expirado, audiencia incorrecta y rol no permitido; token válido | 401/403 correctos, backend valida; modo Entra o mock explícito; WIF no depende del login | PENDIENTE | — |
| AC21 | Ejecutar I-01→I-02 y verificar evidencia | spans reales AWS y GCP, correlationId enlazable, logs y métricas de ambos; error y retry visibles | PENDIENTE | — |
| AC22 | Seleccionar operación real en dashboard | nodos/estado/aristas sustentados por eventos/spans; actualización de hitos objetivo ≤5 s; sin animación ficticia; muestra timestamps y enlaces a trazas | PENDIENTE | — |
| AC23 | Desplegar con Terraform | inventario recursos, tags/labels compatibles, excepciones, presupuesto AWS/GCP y estimaciones por nube; estado real de permisos/alertas | PENDIENTE | — |
| AC24 | Desde ambiente limpio ejecutar pipeline | plan/apply reproducible, AWS y GCP reales, smoke tests, segundo plan sin drift no explicado; destroy probado o impedimento de retención documentado | PENDIENTE | — |
| AC25 | Dos solicitudes compiten por último cupo y otra presenta deuda bloqueante | solo una reserva, cupo nunca negativo, deuda impide reserva/pago; no depender de vista CQRS | PENDIENTE | — |
| AC26 | Repetir demo completa con fixtures nuevos | duración ≤300 s, resultados reales, sin datos personales ni secretos | PENDIENTE | — |
