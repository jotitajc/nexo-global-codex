# AGENTS.md — Universidad Nexo Global

## Mandato
Implementa el MVP académico de Grupo 4, Hito 4, Alternativa A, con una demo de máximo 300 segundos. No es un sistema productivo. Prioriza una ejecución real, repetible y económica de las tres iniciativas. Actúa como desarrollador responsable: escribe código, ejecuta pruebas, corrige errores y entrega cambios en Git. No te limites a describir una solución.

## Fuentes y precedencia
1. `SPECIFICATION.md` V2.1: contrato funcional/técnico, F01–F11, DS-F01–11/DS-T01–03 y AC01–26.
2. `architecture/Universidad_Nexo_Global_Arquitectura_Fisica_TO_BE_v3.drawio`: TO BE de referencia, no modificar. Lee XML y ambas pestañas; si hay discrepancia con una simplificación documentada, registra la diferencia, no rediseñes.
3. `docs/sources/`: caso 4a, 4b y enunciado originales. Hito 4 exige dos nubes reales, tres patrones mínimo, IaC completo, costos mensuales por nube; permite mocks de integraciones.
4. `docs/IMPLEMENTATION_PLAN.md`, `docs/DEPLOYMENT.md`: estrategia propuesta para ejecución. En conflicto prevalece especificación; registra y solicita resolución solo de decisiones materiales.

## Restricciones no negociables
- AWS y GCP reales en demo final. Entra ID real si hay tenant/permisos; alternativa mock JWT RS256/JWKS de demo, un solo issuer por ambiente, credenciales de prueba no públicas, roles y permisos backend reales. WIF AWS→GCP real, sin claves SA permanentes.
- Core Académico, Financiero, Azure Pagos y SaaS son mocks HTTP con persistencia, claramente etiquetados. No sustituir SAGA/Step Functions, CQRS/DynamoDB, Outbox transaccional, EventBridge/SQS, Pub/Sub, Cloud Run, Firestore ni GCS con simulaciones de frontend.
- Pago único, registro idempotente, consulta de estado ante timeout ambiguo antes de compensar. Nunca reversa a ciegas ni segundo cobro. Outbox atómico con estado; entrega al menos una vez y consumidores idempotentes.
- Perfil canónico NX-001 con procedencia, identidad ambigua en cuarentena, riesgo determinista explicable (no ML), intervención autorizada.
- Evidencias por Claim Check; hash de bytes reales, catálogo, retención, original intacto ante prueba de alteración, acceso auditado.
- Dashboard basado en hitos/spans reales correlacionados; no animación ficticia. Diferenciar ejecución, estado funcional, mock, retraso y desconocido. Trazas AWS X-Ray/GCP Cloud Trace, logs y métricas, sin tokens ni PII.
- Terraform para recursos MVP, incluido bootstrap cuando sea viable, GitHub Actions para CI/plan/apply/smoke/destroy. Nunca crear infraestructura oculta por consola. Tags/labels y presupuesto de cada nube; no afirmar que presupuesto limita gasto.
- Una SPA, sin móvil nativo, VPN real, Kubernetes, NAT, multirregión, BigQuery nuevo ni otros extras fuera de especificación. Conservar responsabilidades de componentes incluso si comparten paquete o imagen.
- Solo datos sintéticos. No subir secretos, tfstate, planes, claves, tokens, logs sensibles. No ejecutar apply/destroy ni activar facturación sin autorización explícita del propietario y revisión del plan. No asumir permisos cloud.

## Stack propuesto para demo (ratificar compatibilidad, no ampliar alcance)
React + TypeScript + Vite; React Flow para topología; Python 3.12 como candidato común Lambda/Cloud Run; FastAPI en Cloud Run/mocks cuando aporte valor; boto3 y clientes oficiales Google; pytest y Playwright; OpenTelemetry; Terraform providers fijados/lockfiles y GitHub Actions. Verifica runtimes y versiones soportadas en documentación oficial; registra pinning y decisiones. Se admite alternativa equivalente con ADR justificado y aprobación si cambia el alcance.

## Forma de trabajo
- Antes de editar: inspecciona archivos, lee especificación completa, identifica contradicciones, revisa git status. No borres cambios ajenos.
- Implementa incrementos verticales de `docs/IMPLEMENTATION_PLAN.md`; cada incremento incluye código, IaC, pruebas, trazabilidad y actualización de documentación. No pares tras un plan si puedes implementar localmente sin permisos externos. Si un bloqueo impide un paso, documenta y continúa con trabajo independiente.
- Usa estructura de repositorio de §12; contratos OpenAPI/JSON Schema con tests. Conserva nombres y semántica del contrato; cambios materiales requieren ADR y aprobación.
- Ejecuta pruebas disponibles, registra comando, resultado y commit. Tests unitarios/locales no son prueba cloud. Actualiza `evidence/ACCEPTANCE.md` solo con evidencia, usa PENDIENTE/BLOQUEADO si falta acceso. No inventar PASS ni capturas.
- Mantén README operativo y `docs/STATUS.md` con entregado, siguiente paso y bloqueos. Commits pequeños por incremento; no push, PR, cambios de permisos ni despliegue remoto sin autorización. No editar SPECIFICATION.md ni V3 sin aprobación.

## Fin de trabajo
F01–F11 y transversales completos, AC01–26 con evidencia o brecha explícita, pipelines y scripts reproducibles, costo mensual por nube y demo ≤5 min. Ver §17. No declarar listo para desplegar si build/validate no han pasado ni declarar desplegado si no hubo apply/smoke reales. Entrega resumen de cambios, comandos ejecutados, fallos, archivos y próximos pasos concretos.
