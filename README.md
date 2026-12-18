# front-clientes-web

Portal web de los clientes de Gustagua: servicios contratados, estado de piscinas y reportes

**Estado: migrado desde el monorepo `gustagua`** — repo creado según la nomenclatura de [ADR-001](https://github.com/Gustagua/docs-organizacion/blob/main/docs/decisiones/ADR-001-multi-repo-capa-usuario-plataforma.md); el código y su historial vienen del monorepo original.

## Contexto

Parte del sistema [Gustagua](https://github.com/Gustagua). La arquitectura, los flujos y las decisiones viven en la [documentación de la organización](https://github.com/Gustagua/docs-organizacion).

- Antes: `apps/clientes/web` (Portal Clientes). Doc de la app: [`docs/app.md`](./docs/app.md).
- Hoy es un esqueleto (solo `lib/`).
- Stack: Flutter Web (Cloudflare Pages), Supabase vía [`lib-core`](https://github.com/Gustagua/lib-core) y [`lib-ui`](https://github.com/Gustagua/lib-ui).

## Un cliente solo ve lo suyo

Esta app habla **directo con Supabase** a través de [`lib-core`](https://github.com/Gustagua/lib-core) mientras no exista su BFF ([ADR-002](https://github.com/Gustagua/docs-organizacion/blob/main/docs/decisiones/ADR-002-bff-por-aplicacion-diferido.md)). La autoridad de permisos es la **RLS del backend**, nunca la app: ocultar un botón no es una regla de acceso. En el cliente solo van la URL y la clave `anon`/publishable, inyectadas con `--dart-define`; **nunca una `service_role`** ni ningún secreto. Un cliente final **solo puede ver sus propios datos**, y eso lo garantiza la RLS del backend; la app nunca filtra "del lado del cliente" lo que ya se descargó.

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
