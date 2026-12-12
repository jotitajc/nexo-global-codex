# Universidad Nexo Global — Inicio de desarrollo con Codex

Paquete de arranque para el Grupo 4, Hito 4. Contiene la especificación V2.1 original, V3, fuentes, 14 secuencias individuales, instrucciones AGENTS.md y plan de trabajo. No es el MVP construido ni un repositorio remoto creado.

## Inicio rápido
1. Descomprimir el ZIP. Abrir la carpeta `nexo-global-codex` como raíz del proyecto.
2. Crear un repositorio privado vacío en GitHub (sin README inicial). En terminal dentro de la carpeta:

```bash
git init -b main
git add .
git commit -m "docs: baseline MVP Nexo Global para Codex"
git remote add origin <URL-DEL-REPOSITORIO-PRIVADO>
git push -u origin main
```

Sustituir la URL por la real; autenticar Git mediante método autorizado. Si Git pide nombre/email, configurar la identidad habitual. Alternativamente abrir la carpeta local en Codex. No subir archivos académicos a un repo público; confirmar autorización de compartirlos con el equipo.

3. En Codex, seleccionar el repo o carpeta y copiar el contenido de `START_CODEX.md` como primera tarea. `AGENTS.md` debe permanecer en la raíz.
4. Revisar cambios y pruebas de cada incremento. No conceder acceso cloud hasta revisar bootstrap y plan; los despliegues y costos requieren autorización.

## Archivos clave
- `SPECIFICATION.md`: contrato funcional/técnico; fuente de verdad.
- `architecture/`: Draw.io empresarial V3, intacto.
- `docs/sources/`: enunciado y casos originales.
- `docs/sequences/`: 14 Mermaid extraídos de la especificación.
- `docs/IMPLEMENTATION_PLAN.md`: siete incrementos más preparación.
- `docs/DEPLOYMENT.md`: contrato GitHub Actions/Terraform; workflows aún pendientes.
- `evidence/ACCEPTANCE.md`: 26 criterios, inicialmente pendientes.
- `docs/STATUS.md`: seguimiento y bloqueos.

El código se implementará en las rutas de §12 de SPECIFICATION.md. Usar datos ficticios y repositorio privado. No confundir un test local exitoso con evidencia de ejecución en nube.
