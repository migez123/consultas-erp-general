# Consultas · ERP General (módulo de Proyectos)

Página de **solo consulta** sobre la base de datos ERP General, publicada en GitHub Pages.

- **Base de datos:** PostgreSQL en Supabase (44 tablas, 9 esquemas). Es la traducción de la versión SQL Server del proyecto.
- **Datos de ejemplo:** informe PRY-2026-014 "Adecuación y puesta a punto de sede operativa".
- **Seguridad:** la página solo puede llamar a la función `public.consulta_ro`, que:
  - acepta únicamente consultas `SELECT` (o `WITH … SELECT`), una sola por vez;
  - corre con los permisos de un usuario de solo lectura (`consultas_ro`);
  - se ejecuta dentro de una transacción de solo lectura con un tiempo máximo de 5 segundos.

La llave que aparece en `index.html` es la llave **publicable** de Supabase, que es pública por diseño.
