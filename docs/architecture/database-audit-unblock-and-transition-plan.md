# RestoCloud — Plan para desbloquear la auditoría y migrar a una nueva base Supabase

Fecha: 2026-12-17
Estado: PROPUESTA DE EJECUCIÓN — no autoriza cambios en la base actual ni el cambio de conexión de Lovable.

## 1. Decisión recomendada

Adoptar una nueva instancia de Supabase como base de desarrollo de RestoCloud y reconstruir allí el esquema desde cero, de acuerdo con las decisiones arquitectónicas aprobadas.

La base actual se conserva intacta, sin nuevas escrituras ni migraciones, como referencia histórica y posible fuente de configuración. No se utilizará como destino de la nueva arquitectura.

La auditoría de la base anterior se reduce a un objetivo de preservación y cierre: identificar el proyecto correcto, obtener un respaldo/exportación cuando sea posible, inventariar configuración y documentar las limitaciones. No es requisito desbloquear todas las consultas de la base anterior para comenzar el nuevo desarrollo, siempre que se preserve lo que se pueda y se mantenga explícita la incertidumbre.

## 2. Motivos

- Lovable informa que la base del proyecto está habilitada y utiliza Supabase, pero sus consultas SQL de solo lectura fallan con 503 database_unreachable.
- Hay una discrepancia de identificadores: la memoria de proyecto registra atlhxzclsmcahqlfwdrm, mientras que el archivo versionado supabase/config.toml declara tozxaevzkqlrzxpyzmul.
- El código actual sigue acoplado a profiles.restaurant_id, user_roles y consultas directas a Supabase desde React.
- Las decisiones arquitectónicas vigentes requieren un modelo distinto: Membership, alcance de sucursal, contexto activo por sesión, autorización backend + RLS y MFA.
- Intentar reparar la base antigua antes de empezar podría consumir tiempo sin acercarnos a una implementación coherente. Sin embargo, descartarla sin respaldo sería imprudente.

## 3. Principios y límites

1. La base antigua no se modifica durante esta transición.
2. No cambiar todavía las variables de entorno de Lovable ni el proyecto Supabase vinculado.
3. No ejecutar migraciones antiguas sobre la base nueva.
4. No copiar datos de negocio antiguos salvo decisión posterior explícita y análisis de compatibilidad.
5. No utilizar DROP SCHEMA public CASCADE, borrar manualmente el historial de migraciones ni eliminar objetos administrados por Supabase.
6. No incluir claves secretas, service-role keys, tokens OAuth, secretos de Mercado Pago ni credenciales en Git, prompts o documentos.
7. La base nueva debe poder reconstruirse de manera reproducible desde migraciones versionadas.
8. RLS y los permisos de PostgreSQL deben comenzar en mínimo privilegio y fail-closed.
9. No considerar una base lista por el mero hecho de que el proyecto Supabase haya sido creado.
10. El cambio de conexión de Lovable requiere una puerta de aprobación y un plan de reversión.

## 4. Fase A — Identificación de la base actual

### Objetivo
Determinar qué proyecto Supabase corresponde realmente al backend que Lovable utiliza hoy y cuál de los identificadores anteriores es histórico.

### Acciones
- Consultar la integración Supabase conectada en el workspace/proyecto Lovable.
- Revisar en Lovable la configuración de integración y el estado de base de datos.
- Contrastar el Project Ref con:
  - supabase/config.toml del repositorio.
  - configuración de entorno usada por la aplicación, sin revelar valores secretos.
  - dashboard de Supabase accesible por el propietario.
  - identificador atlhxzclsmcahqlfwdrm registrado en el historial del proyecto.
- No deducir el Project Ref a partir de una URL parcial ni de archivos antiguos.
- Registrar evidencia, fecha y origen de cada identificador.

### Criterio de salida
Existe una tabla de correspondencia inequívoca: proyecto Lovable → proyecto Supabase conectado → proyecto Supabase histórico. Si no puede probarse, registrar el vínculo como desconocido y no cambiar la conexión.

## 5. Fase B — Desbloqueo y cierre de auditoría de la base anterior

### Objetivo
Intentar obtener un inventario de solo lectura, sin convertir el desbloqueo en una dependencia del nuevo desarrollo.

### Secuencia
1. Reintentar get_database_status en Lovable.
2. Reintentar una consulta mínima de solo lectura, por ejemplo SELECT current_database(), current_user, now().
3. Si sigue devolviendo 503, detener los reintentos repetitivos y comprobar el estado del servicio/proyecto desde el dashboard oficial.
4. Si el dashboard permite SQL Editor, ejecutar consultas de catálogo de solo lectura con una cuenta autorizada.
5. Si SQL Editor tampoco funciona, solicitar soporte/diagnóstico al proveedor con Project Ref, hora, error y request/correlation ID si existe. No compartir secretos.
6. Si la base vuelve a estar accesible, ejecutar inventario por bloques:
   - esquemas y objetos;
   - tablas, columnas y tipos;
   - PK, FK, UNIQUE y CHECK;
   - índices;
   - RLS activado/FORCE RLS y policies;
   - grants y default privileges;
   - funciones, SECURITY DEFINER, search_path y EXECUTE;
   - triggers y publicaciones Realtime;
   - extensiones y objetos administrados;
   - Auth: usuarios, configuración relevante y proveedores;
   - Storage: buckets, políticas y objetos;
   - Edge Functions, secretos y webhooks mediante configuración segura;
   - migraciones registradas y comparación con archivos versionados.
7. Exportar respaldo mediante mecanismos oficiales de Supabase o backup disponible en el plan. Verificar fecha, integridad y posibilidad de restauración. No asumir que un dump de esquema incluye Auth, Storage, secretos, Edge Functions ni configuración del proyecto.

### Resultado mínimo aceptable
- Identidad de la base actual confirmada, si es posible.
- Estado de respaldo documentado.
- Inventario disponible con fecha y cobertura.
- Lista explícita de componentes no auditados por falta de acceso.
- Ningún cambio aplicado a la base antigua.

## 6. Fase C — Crear el nuevo proyecto Supabase de desarrollo

### Objetivo
Disponer de una base aislada para reconstrucción.

### Acciones
- Crear un proyecto Supabase independiente en la organización/cuenta del usuario.
- Elegir región considerando latencia de usuarios y disponibilidad del plan; para una operación inicial en Argentina, evaluar región sudamericana disponible y sus límites, sin asumir disponibilidad ni costos.
- Definir nombre inequívoco, por ejemplo restocloud-dev.
- Registrar Project Ref, región, plan, fecha y propietario.
- Mantener Auth, Storage, Realtime y Edge Functions aislados del proyecto anterior.
- Configurar redirect URLs, dominios locales/preview y proveedores Auth según los entornos.
- Guardar secrets en Supabase/Lovable mediante mecanismos seguros, nunca en archivos versionados.
- Configurar backups y límites de costos según el plan disponible.
- Mantener el proyecto nuevo sin datos reales y con usuarios de prueba.

### Criterio de salida
Se confirma que el nuevo proyecto es independiente del anterior y que se puede acceder a PostgreSQL, Auth y CLI/herramientas oficiales con permisos adecuados.

## 7. Fase D — Preparar migraciones desde cero

### Objetivo
Construir una fuente de verdad versionada y reproducible.

### Acciones
- Definir una línea de migraciones nueva y ordenada para el esquema objetivo.
- No copiar las migraciones históricas del modelo anterior como baseline.
- Mantener el repositorio y la rama rebuild/controlled-migration-2026-12-17.
- Revisar el mecanismo de migraciones soportado por Supabase y el flujo de Lovable antes de decidir si la ejecución se hará con Supabase CLI, integración de Lovable u otro flujo oficial.
- Corregir y documentar project_id únicamente cuando el destino nuevo esté confirmado; no modificarlo para apuntar de forma especulativa.
- Diseñar primero roles PostgreSQL, grants, default privileges y exposición de Data API.
- Crear tablas y constraints con restaurant_id como raíz de aislamiento, claves compuestas donde corresponda y referencias tenant-safe.
- Crear Membership, MembershipBranch, RBAC y ActiveContexts según DA-01 a DA-08.2.3.
- Incorporar MFA según DA-12/DA-12.1 en el diseño de identidad y sus flujos.
- Diseñar auditoría append-only y operaciones financieras transaccionales antes de implementar pagos.
- Mantener separado el esquema administrado por Supabase del esquema de aplicación.
- Aplicar migraciones a una base vacía y repetir el proceso para probar reproducibilidad.

### Criterio de salida
La base nueva puede crearse desde cero exclusivamente aplicando migraciones versionadas, sin intervención manual no documentada.

## 8. Fase E — Vertical slice de seguridad antes del resto del producto

### Alcance mínimo
- Alta/autenticación de usuario mediante Supabase Auth.
- Profile independiente de restaurantes.
- Membership multi-restaurante.
- Roles y permisos granulares.
- MembershipBranch y alcance ALL/SELECTED.
- Selección de restaurante/sucursal por backend.
- Un ActiveContext por sesión autenticada.
- Contexto persistido y revocable.
- Validación centralizada por operación.
- RLS como barrera final.
- Auditoría de cambios sensibles.

### Pruebas obligatorias
- Usuario sin Membership no accede a ningún restaurante.
- Usuario de restaurante A no consulta ni modifica datos de B.
- Sucursal no asignada queda denegada.
- Membership suspendida/revocada invalida el acceso.
- Contexto de otra persona o sesión es rechazado.
- Contexto vencido/revocado no autoriza operaciones.
- JWT aún válido no conserva permisos revocados.
- Cambio de contexto invalida versión y cachés anteriores.
- Solicitudes concurrentes no mezclan contextos.
- Fallo de auditoría bloquea operaciones que exigen registro.
- Cliente no puede elevar rol, cambiar restaurant_id ni seleccionar branch_id fuera de su alcance.
- SECURITY DEFINER no permite suplantación ni ejecución no autorizada.

### Criterio de salida
Todas las pruebas negativas y de aislamiento pasan en la base nueva antes de migrar módulos de negocio o conectar la aplicación Lovable.

## 9. Fase F — Conectar Lovable sin perder reversibilidad

### Acciones
- Confirmar que Lovable permite cambiar la integración Supabase o administrar entornos separados para el mismo proyecto.
- Si es viable, conectar primero una rama/preview al proyecto restocloud-dev.
- Si Lovable no permite separación segura por entorno, usar un flujo controlado desde GitHub y variables de entorno, verificando las limitaciones de preview/deploy.
- Actualizar URL y publishable/anon key del nuevo proyecto en el mecanismo seguro correspondiente.
- Nunca colocar service_role key en variables expuestas al navegador.
- Adaptar el cliente tipado y regenerar tipos desde la base nueva.
- Sustituir gradualmente profile.restaurant_id, user_roles y las consultas directas por el nuevo contexto y contratos backend.
- Mantener la configuración anterior recuperable para rollback.
- No publicar ni cambiar dominio productivo sin autorización.

### Criterio de salida
Una rama/preview de la aplicación utiliza exclusivamente la base nueva y pasa las pruebas de autenticación, contexto y aislamiento sin afectar el entorno anterior.

## 10. Fase G — Migración funcional progresiva

Orden recomendado:
1. Identidad, Membership, roles, permisos y contexto.
2. Restaurante, sucursales y configuración.
3. Catálogo y disponibilidad por sucursal.
4. Pedidos y estados.
5. Mesas, sesiones y cuentas.
6. Cocina/KDS.
7. Caja, pagos, idempotencia y devoluciones.
8. Tickets, reportes y notificaciones.
9. Integraciones y funciones externas.
10. Módulos de etapas posteriores del roadmap.

Cada dominio debe cerrar con pruebas funcionales, negativas, de permisos y de regresión antes de avanzar.

## 11. Fase H — Retiro del entorno anterior

No está incluido en el alcance inmediato.

Solo evaluar su retiro cuando:
- la nueva base esté verificada;
- la aplicación esté funcionando en el nuevo entorno;
- se haya cumplido un período de estabilidad acordado;
- los backups estén verificados;
- integraciones, Auth, Storage y webhooks estén reconciliados;
- exista autorización explícita para retirar el proyecto anterior.

## 12. Riesgos y controles

| Riesgo | Control |
|---|---|
| Crear el proyecto equivocado o en cuenta equivocada | Confirmar organización, Project Ref y propietario antes de configurar Lovable |
| Pérdida de configuración anterior | Inventario, backup y preservación de la instancia antigua |
| Costos inesperados | Revisar plan, región, límites y consumo antes de provisionar |
| Secretos expuestos | Secret manager/panel seguro; nunca Git o frontend |
| Repetir errores de RLS anteriores | Grants mínimos, revisión SQL y pruebas negativas |
| Dos modelos de autorización simultáneos | Migración por etapas y eliminación controlada de rutas antiguas solo después de pruebas |
| Lovable no soporta entornos separados | Verificar mecanismo antes de cambiar integración |
| Restauración imposible | Ensayo de restauración antes de declarar respaldo válido |

## 13. Estado y decisiones pendientes

- Rama de trabajo: rebuild/controlled-migration-2026-12-17.
- Plan general de reconstrucción: registrado en esa rama.
- Plan de desbloqueo y transición de base: este documento.
- Base actual: preservada; auditoría SQL bloqueada por 503.
- Proyecto Supabase nuevo: todavía no creado.
- Conexión Lovable: no modificada.
- Migraciones nuevas: no creadas.
- Decisiones arquitectónicas DA-01 a DA-08.2.3 y DA-12/DA-12.1: referencia de diseño; no equivalen a implementación.

## 14. Próxima acción ejecutable

1. Confirmar la cuenta/organización Supabase propietaria y la identidad del proyecto actual.
2. Intentar una última ruta de auditoría de solo lectura por dashboard/SQL Editor o soporte, mientras se prepara el respaldo.
3. Crear restocloud-dev como proyecto Supabase independiente, una vez confirmado el propietario, la región y el plan.
4. No cambiar Lovable hasta cerrar la Fase E y autorizar la conexión de preview.
