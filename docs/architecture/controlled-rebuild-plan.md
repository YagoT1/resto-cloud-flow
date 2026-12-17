# RestoCloud — Plan de reconstrucción controlada

Fecha: 2026-12-17
Estado: PLAN DE TRABAJO — no autoriza cambios destructivos ni despliegues.

## 1. Decisión arquitectónica

Conservar el proyecto Lovable existente y su frontend aprovechable. Reconstruir el backend y el esquema de datos en un entorno Supabase de desarrollo independiente. No superponer indefinidamente el modelo nuevo al modelo anterior. No eliminar ni reemplazar el entorno actual hasta que el nuevo esté verificado.

## 2. Estado comprobado del proyecto existente

- Proyecto Lovable: `RestoCloud: Your Restaurant's Cloud`.
- Project ID: `23da28fa-e168-43c5-8424-2ab23fdad1c9`.
- Proyecto no publicado.
- Base de datos habilitada, stack informado como Supabase.
- Repositorio: `YagoT1/resto-cloud-flow`.
- Rama principal: `main`.
- Rama de trabajo creada para esta reconstrucción: `rebuild/controlled-migration-2026-12-17`.
- El proyecto contiene frontend React/Vite, integración directa a Supabase, Edge Functions de Mercado Pago, migraciones SQL históricas y Drizzle configurado, pero `drizzle/schema.ts` está vacío.
- Los documentos ADR existentes no reflejan íntegramente las decisiones posteriores aprobadas en el proceso de diseño de RestoCloud.

## 3. Desalineaciones verificadas en código/documentación

- `profiles.restaurant_id` todavía aparece en el modelo generado y el flujo de autenticación.
- `user_roles` es el mecanismo actual de roles ligado directamente a restaurante.
- `useAuth.tsx` carga el perfil y roles utilizando ese modelo anterior.
- Páginas operativas realizan consultas directas a Supabase y varias utilizan `profile.restaurant_id`.
- Hay lógica de autorización antigua basada en funciones como `current_restaurant_id()`, `belongs_to_restaurant()` y `is_owner_or_manager()`.
- Las migraciones históricas incluyen grants y policies públicas/anon en varias tablas. No se debe asumir que el estado aplicado coincide con el repositorio sin inspección en la base real.
- El ADR-001 y ADR-002 conservan decisiones anteriores incompatibles con decisiones posteriores (por ejemplo, propietario con alcance operativo global y perfiles vinculados a restaurante).
- El ADR-003 documenta una estrategia RLS previa que debe reconciliarse con DA-01 a DA-08.2.3.

## 4. Limitación de auditoría de base de datos

La consulta de solo lectura a PostgreSQL devolvió `503 database_unreachable` con el mensaje de que la base estaba iniciándose. Por eso, al redactar este plan, no se considera verificado el estado real de tablas, políticas, funciones, grants, restricciones, índices, triggers ni historial aplicado. Reintentar la auditoría antes de cualquier migración o cambio de base.

## 5. Arquitectura objetivo aprobada que debe respetarse

- Restaurant como agregado raíz y tenant.
- Integridad multi-tenant mediante claves/constraints compuestas.
- Membership como relación usuario-restaurante; perfil separado de membresía.
- Alcance de sucursales explícito ALL/SELECTED y MembershipBranch.
- RBAC con permisos granulares, alcance de sucursal y backend como autoridad.
- Contexto activo único por sesión autenticada; todas las pestañas comparten el contexto de esa sesión.
- El contexto se crea solo tras selección y validación backend, persiste en PostgreSQL, su vigencia depende de la sesión y se revoca al perder vigencia de sesión/membresía/alcance/grant.
- DA-08.2.3: backend valida contexto y autorización de cada operación; PostgreSQL/RLS aplica aislamiento y autorización efectiva. No confiar en IDs de contexto/restaurante/sucursal enviados por cliente ni en JWT como prueba suficiente de vigencia de autorización.
- Accesos temporales excepcionales de Owner según DA-08.1, con MFA, reautenticación, aprobaciones, expiración, allowlist y auditoría.
- MFA según DA-12/DA-12.1.
- Funciones SECURITY DEFINER con search_path fijo, EXECUTE restringido, validación de auth.uid(), sin confiar en IDs de usuario suministrados por cliente y sin SQL dinámico inseguro.
- Auditoría inmutable y operaciones financieras transaccionales según decisiones aprobadas.

## 6. Fases y puertas de aprobación

### Fase 0 — Preservación y auditoría
- Confirmar backup/commit de Git y rama de trabajo.
- Exportar o respaldar el estado actual de Supabase mediante mecanismo oficial.
- Reintentar inventario read-only de tablas, columnas, constraints, FKs, índices, RLS policies, grants/default privileges, funciones, triggers, extensiones, Auth, Storage, Realtime y migraciones aplicadas.
- No ejecutar DDL/DML destructivo.
- Entregable: informe de estado real y diferencias entre repositorio y base.

Gate: no avanzar a reconstrucción de DB hasta tener respaldo verificable y auditoría completa.

### Fase 1 — Entorno de desarrollo aislado
- Crear un proyecto Supabase separado para desarrollo mediante el panel/proceso oficial de Supabase.
- No reutilizar credenciales ni apuntar el frontend actual al nuevo entorno todavía.
- Configurar Auth, URLs, redirect URLs, secrets y entornos sin exponer credenciales en Git.
- Mantener el proyecto Supabase actual intacto.
- Entregable: entorno aislado y credenciales configuradas de forma segura.

Gate: verificar que el entorno nuevo es independiente y que no comparte base/Auth/storage con producción/entorno actual.

### Fase 2 — Modelo de datos y migraciones
- Consolidar el modelo conceptual y físico según decisiones aprobadas.
- Revisar integridad compuesta y restricciones de tenant/sucursal.
- Definir migraciones nuevas desde una base vacía.
- Configurar privilegios mínimos/default privileges antes de crear objetos de aplicación.
- No copiar el historial viejo de migraciones como si fuera baseline válido.
- No borrar objetos internos de Supabase ni usar DROP SCHEMA public CASCADE.
- Entregable: migraciones revisadas y reproducibles en entorno vacío.

Gate: revisión técnica de SQL y prueba de aplicación desde cero.

### Fase 3 — Identidad, autorización, contexto y RLS
- Profiles vinculados a auth.users, sin restaurant_id único.
- Membership, MembershipBranch, roles, permisos y alcance.
- ActiveContexts con unicidad por sesión y control de versiones.
- Contrato backend para seleccionar/cambiar contexto.
- Propagación segura a PostgreSQL y validación en cada operación.
- RLS como barrera final; fail closed ante ausencia/fallo de contexto.
- Revisión de SECURITY DEFINER y permisos EXECUTE.
- Tests negativos cross-tenant/cross-branch, contexto manipulado, JWT válido con grant revocado, sesión revocada, expiración, concurrencia, auditoría caída.
- Entregable: vertical slice de identidad y contexto probado.

Gate: todas las pruebas de aislamiento y revocación pasan antes de adaptar operaciones comerciales.

### Fase 4 — Adaptación backend por dominios
- Migrar operaciones de catálogo, pedidos, mesas, cocina, caja/pagos y demás módulos a contratos backend autorizados.
- No mantener escritura directa del frontend a tablas sensibles.
- Idempotencia y transacciones para operaciones financieras.
- Mantener QR público exclusivamente mediante RPC/endpoint controlado y datos mínimos.
- Realtime debe respetar autorización vigente y alcance de sucursal.
- Entregable: APIs/use-cases y pruebas por dominio.

### Fase 5 — Adaptación frontend
- Conservar componentes visuales y flujos aprovechables.
- Reemplazar el uso de profile.restaurant_id por selección/contexto de sesión.
- Eliminar consultas directas a tablas sensibles desde páginas.
- Sincronizar cambio de contexto entre pestañas solo como señal de UI; backend sigue siendo autoridad.
- Invalidar cachés por cambio de contexto.
- Entregable: frontend conectado al nuevo backend.

### Fase 6 — Verificación integral
- Build, lint, tests automatizados y pruebas E2E.
- Pruebas de permisos, RLS, sesiones, multi-restaurante, sucursales y operaciones concurrentes.
- Auditoría de secretos y configuración de entornos.
- Ensayo de restauración/rollback.
- Entregable: informe de verificación.

### Fase 7 — Transición
- Definir ventana de cambio.
- Reconfigurar el proyecto/app para el backend nuevo solo con autorización explícita y pruebas aprobadas.
- Mantener el entorno anterior disponible para rollback durante el período acordado.
- No borrar el entorno anterior hasta confirmar estabilidad y decidir expresamente su retiro.

## 7. Riesgos y mitigaciones

- Riesgo: que el frontend y backend mantengan modelos de autorización diferentes. Mitigación: migración vertical por dominio y prohibición de rutas de escritura paralelas.
- Riesgo: estado real de DB distinto de migraciones del repo. Mitigación: auditoría read-only y backup antes de DDL.
- Riesgo: perder configuración de Auth, Edge Functions, secretos o Storage. Mitigación: inventario y migración documentada; secretos se recrean mediante panel seguro, nunca se copian a Git.
- Riesgo: policies permisivas heredadas. Mitigación: grants mínimos y pruebas negativas en DB nueva.
- Riesgo: cambiar frontend antes de tener backend verificable. Mitigación: no conectar UI hasta cerrar vertical slice.
- Riesgo: costes/limitaciones del plan Supabase. Mitigación: confirmar plan y límites antes de provisionar el proyecto nuevo.

## 8. Prohibiciones durante la reconstrucción

- No ejecutar DROP SCHEMA public CASCADE.
- No borrar ni modificar manualmente el historial de migraciones aplicado.
- No ejecutar migraciones antiguas sin revisión.
- No alterar Auth, Storage, Realtime, Vault, extensiones o event triggers de plataforma como parte de una limpieza general.
- No usar service_role en frontend ni como bypass general de autorización.
- No hacer cambios sobre el proyecto actual de Supabase hasta completar Fase 0 y obtener autorización explícita.
- No desplegar ni publicar automáticamente.
- No afirmar "implementado" hasta tener cambios y pruebas verificables.

## 9. Estado al 2026-12-17

- Plan de reconstrucción: documentado en esta rama.
- Rama de trabajo: creada.
- Auditoría de código: parcial, suficiente para identificar drift.
- Auditoría de base real: pendiente por error 503.
- Backup de Supabase: pendiente.
- Nuevo proyecto Supabase: no creado.
- Migraciones nuevas: no creadas.
- Cambios de frontend/backend: no realizados.
- DA-08.2.3: diseño aprobado; implementación todavía no lista.

## 10. Próximo paso inmediato

Reintentar la auditoría de solo lectura del proyecto Supabase actual y confirmar el método de backup/exportación. Luego, crear el proyecto Supabase de desarrollo separado desde el panel oficial, sin tocar el actual.