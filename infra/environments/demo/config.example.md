# Parámetros a materializar por Codex (no configuración ejecutable)

| Parámetro propuesto | Valor/estado |
|---|---|
| project / environment | nexo-global / demo |
| aws_region / gcp_region | us-east-1 / us-central1 (validar) |
| gcp_project_id / billing_account_id / aws_account_id | completar con IDs autorizados fuera de archivos públicos |
| auth_mode | mock o entra; seleccionar al desplegar |
| entra_tenant_id / app_client_id / api_audience | solo si autorizado |
| github_repository / deploy_role_arn / gcp_wif_provider / deploy_service_account | outputs del bootstrap o configuración autorizada |
| budget_email | correo autorizado |
| aws_budget_usd / gcp_budget_usd | 20 / 20, propuesta del §13, no hard cap |
| tags/labels | project=nexo-global, environment=demo, initiative=i01/i02/i03/shared, cost_center=utech, managed_by=terraform, owner=architecture-team |

Secretos mock, firma webhook y clave privada JWT: generar/almacenar en gestor de secretos protegido; no introducir valores reales en tfvars, frontend ni outputs. Si Terraform genera secretos, proteger state y accesos; documentar rotación. No publicar identificadores sensibles en evidencias.
