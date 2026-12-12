# Plan de implementación por incrementos

Cada incremento debe dejar una aplicación ejecutable o una prueba reproducible. Usar los contratos exactos de la especificación y los 14 diagramas. Los checkpoints locales son distintos de la aceptación cloud. No crear todos los servicios como stubs vacíos.

| Incremento | Trabajo y salida mínima | AC relacionados |
|---|---|---|
| 0 | Inventario, decisiones pendientes, scaffolding ejecutable, contratos, Git CI sin secretos, herramientas fijadas, pruebas base y README | preparación AC24 |
| 1 | Bootstrap IaC, login Entra/mock, autorización, fixtures NX-001 y smoke AWS/GCP; preparar OTel desde aquí | AC20,24 |
| 2 | I01 vertical: oferta CQRS, elegibilidad, reserva atómica, orden, webhook, SAGA y Core/Azure mocks persistentes; probar fallo después de pago, recuperación, rechazo y timeout ambiguo | AC01–07,25 |
| 3 | Outbox transaccional, Streams relay, EventBridge, SQS/DLQ, LMS, WIF y Pub/Sub push autenticado; probar duplicados, versiones, redrive y entrega cruzada | AC08,09,18,19 |
| 4 | I02: Job ingesta, identidad/calidad, Firestore, perfil, Scheduler/riesgo e intervención | AC10–12 |
| 5 | I03: Job recolección, GCS temporal, Claim Check, custodia y catálogo; consulta, SHA256 y permisos | AC13–17 |
| 6 | Dashboard real, OTel distribuido, FinOps, límites, pipeline completo, e2e y validación de segundo plan | AC21–24 |
| 7 | Ensayo cronometrado, evidencias sanitizadas y procedimiento de limpieza | AC26 |

## Gate por incremento
- Contratos y diagramas asociados; pruebas positivas, negativas y de idempotencia según AC.
- `terraform fmt -check`, `validate` con providers instalados; no exigir cloud real para unit tests.
- Build frontend/backend reproducible; dependencias fijadas y revisión de secretos.
- Registrar diferencias en `docs/adr/` y estado real en `docs/STATUS.md`. No cambiar requisitos para hacer pasar tests.

## Prioridad de la demo
Preautenticar usuarios de prueba y preparar fixtures. Usar el guion de §15. Mantener una sola SPA con panel de ejecución al lado; mostrar un flujo completo por iniciativa y tener pruebas negativas listas para defensa. Si un job se ejecutó previamente, mostrar su ejecución real y su fecha, no simular un disparo. Evitar esperas artificiales largas; tiempos de recuperación configurables y bounded.
