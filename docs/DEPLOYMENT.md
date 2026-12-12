# Contrato de despliegue — Git + Terraform

Este archivo es una guía para que Codex genere la infraestructura y workflows; no son pipelines ya implementados.

## Prerrequisitos externos a confirmar
- Repositorio GitHub privado y permisos de Actions/environments; acceso AWS y GCP autorizado, billing habilitado, cuotas, regiones propuestas us-east-1/us-central1. Confirmar acceso a presupuestos y configuración de federación. Tenant Entra opcional, con App Registration/roles autorizados; si no, AUTH_MODE=mock.
- Definir correo de alertas, naming único, estado remoto y límite de gasto con el equipo. No solicitar contraseñas o claves en chat ni escribirlas en el repo.
- Bootstrap desde sesión administrativa temporal autorizada: backend de estado protegido y separado, registries, roles de despliegue, federación GitHub OIDC AWS/GCP. Documentar la dependencia inicial y el procedimiento IaC. Restringir subject OIDC a repo y environment/rama; separar permisos de plan/apply cuando sea viable. WIF de runtime AWS→GCP es independiente de CI.

## Workflows que Codex debe implementar
| Archivo | Disparador | Comportamiento |
|---|---|---|
| ci.yml | pull_request/push | lint, unit/contract, build SPA/servicios, fmt, validate, escaneo de secretos; sin credenciales cloud en PR no confiable |
| terraform-plan.yml | workflow_dispatch autorizado o PR interno controlado | autenticación OIDC, init remoto, plan; resumen sanitizado, artefactos sensibles restringidos |
| deploy.yml | workflow_dispatch | build inmutable, bootstrap ya verificado, plan revisado y apply del mismo plan/commit en environment demo con aprobación; seed, smoke, outputs seguros |
| destroy.yml | workflow_dispatch con confirmación explícita | destroy plan, revisión, exportar evidencia, destruir recursos demo autorizados; conservar backend y respetar retención |

Permisos mínimos de workflow (contents: read; id-token: write solo en jobs federados), acciones fijadas a versiones inmutables verificadas, concurrency por ambiente, sin apply automático al hacer push. Si se separan plan/apply en jobs, proteger artefacto y comprobar commit/estado/configuración; no publicar tfplan ni state. No usar pull_request_target para ejecutar código no confiable con secretos.

## Secuencia de implementación del despliegue
1. Terraform bootstrap con instrucciones explícitas para credenciales temporales; migrar state a backend protegido si corresponde.
2. Build ZIP Lambda, SPA y contenedores GCP con versiones fijadas; publicar digest; resolver dependencias registries/servicios sin ciclos.
3. Terraform init/validate/plan/apply revisado para infraestructura completa; despliegue SPA reproducible, OAC y rutas, permisos, scheduler, DLQ y budgets codificados.
4. Seed autenticado, reset por runId y smoke real. Segundo plan sin drift inesperado. Capturar evidencia de ambos proveedores, trazas y costos estimados con fecha/consumo/región.
5. Ensayo ≤300 s y limpieza aprobada; verificar inventario residual y costos. No forzar eliminación de evidencia retenida ni destruir estado bootstrap accidentalmente.

## Variables de referencia
Ver `infra/environments/demo/config.example.md`. Codex debe materializar archivos tfvars.example, variables CI y validación de parámetros coherentes con Terraform real. Ningún valor de ejemplo es una credencial ni una cuenta confirmada.
