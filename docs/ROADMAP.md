# Roadmap de Travel Search

Roadmap vivo: qué falta, en qué orden y con qué criterio de cierre.

> Última revisión: 2026-12-16 · Versión publicada: **1.5.3** · Consola <https://travel.adrianmartinezmedina.dev> ·
> API <https://travel-api.adrianmartinezmedina.dev>

Estados: ✅ hecho · 🟡 parcial · ⬜ pendiente. Esfuerzo: **S** ≤ 1 día · **M** 2–4 días · **L** 1–2 semanas.

## Dónde estamos

- ✅ API de vuelos, hoteles y reservas con reglas de disponibilidad, control de concurrencia, errores RFC 9457,
  Swagger, Flyway, PostgreSQL compartido en Vercel y reinicio diario de la demo.
- ✅ Consola web Angular 22 (búsqueda, reserva, explorador del API, actividad, móvil, tablet y tema oscuro).
- ✅ CI con `./mvnw verify` e imagen Docker; Git Flow; dominio propio.

## Fase 0 — Homogeneización con el resto de proyectos (prioritaria)

Alinear el código con los [estándares comunes](./ESTANDARES.md). Auditoría del 2026-12-15: el diseño ya es orientado a
objetos (controladores, servicios, repositorios y *records* por funcionalidad), pero solo hay un **4 % de líneas
comentadas**, la consola web no tiene e2e y los tests de la consola no corren en CI.

| Id | Tarea | Esfuerzo | Estado |
| --- | --- | --- | --- |
| F0.1 | **Javadoc** en servicios, controladores y excepciones (qué hace, qué lanza); comentario del porqué en las reglas de disponibilidad y bloqueo | M | ⬜ |
| F0.2 | **Comentarios** de propósito en `frontend/src/app/core` y en cada *feature* | S | ⬜ |
| F0.3 | **e2e de la consola** con Playwright: buscar → reservar → consultar → cancelar vuelo y hotel, escenarios de error del explorador, móvil y escritorio, contra el API arrancado en CI | M | ⬜ |
| F0.4 | **CI de la consola**: `npm run test:ci`, build y e2e en GitHub Actions junto a `./mvnw verify` | S | ⬜ |
| F0.5 | **Cobertura** con JaCoCo y umbral mínimo en `verify` (servicios ≥ 85 %) | S | ⬜ |
| F0.6 | Documentación para IA y escaparate: `AGENTS.md`, `docs/ESTANDARES.md` común, `scripts/sync-showcase.mjs` | S | ✅ |

## Fase 1 — API de nivel profesional

| Id | Tarea | Esfuerzo | Estado |
| --- | --- | --- | --- |
| A1 | **Idempotency-Key** en `POST /api/bookings/*`: repetir la petición devuelve la misma reserva | M | ⬜ |
| A2 | **Autenticación** con API keys (cabecera) y propiedad de las reservas: solo quien reserva consulta o cancela | M | ⬜ |
| A3 | **Paginación** uniforme en las búsquedas (`page`, `size`, enlaces) y límites de tamaño | S | ⬜ |
| A4 | **Rate limiting** por cliente (Bucket4j) con `429` y `Retry-After` | S | ⬜ |
| A5 | **Versionado** `/api/v1` y política de compatibilidad documentada en el OpenAPI | S | ⬜ |
| A6 | **Caché** de búsquedas con `ETag` y `Cache-Control` | S | ⬜ |

## Fase 2 — Dominio turístico más realista

| Id | Tarea | Esfuerzo | Estado |
| --- | --- | --- | --- |
| D1 | Vuelos de **ida y vuelta** y con escala; nombres por pasajero | L | ⬜ |
| D2 | **Clases de tarifa** (económica, flexible) con reglas de cambio y cancelación | M | ⬜ |
| D3 | Hoteles con **tipos de habitación y planes de tarifa** (solo alojamiento, desayuno, cancelación gratuita) | L | ⬜ |
| D4 | **Políticas de cancelación** con penalización y reembolso calculado | M | ⬜ |
| D5 | **Desglose de precio** con tasas y moneda (EUR por defecto, conversión fija) | M | ⬜ |
| D6 | **Paquetes** vuelo + hotel con un solo localizador | L | ⬜ |

## Fase 3 — Integraciones y operación

| Id | Tarea | Esfuerzo | Estado |
| --- | --- | --- | --- |
| I1 | **Arquitectura hexagonal** en los proveedores: puertos `FlightSupplier` / `HotelSupplier` con el inventario propio como adaptador y un proveedor simulado externo | L | ⬜ |
| I2 | **Eventos de dominio** (reserva confirmada/cancelada) con patrón *outbox* | M | ⬜ |
| I3 | **Email de confirmación** (Resend en plan gratuito), enviado desde el *outbox* sin crons | M | ⬜ |
| I4 | **Testcontainers** con PostgreSQL en CI además de H2 | S | ⬜ |
| I5 | **Métricas** con Micrometer y logs estructurados con `traceId` | S | ⬜ |
| I6 | **Pruebas de carga** de concurrencia (k6 o Gatling) que demuestren cero overbooking | M | ⬜ |
| I7 | **Seguridad de dependencias**: OWASP dependency-check o Dependabot en CI | S | ⬜ |

## Fase 4 — Consola web

| Id | Tarea | Esfuerzo | Estado |
| --- | --- | --- | --- |
| W1 | **Inglés** además de español (i18n de Angular) | M | ⬜ |
| W2 | **Accesibilidad** auditada con axe en los e2e (0 violaciones serias) | S | ⬜ |
| W3 | Pantallas para lo nuevo de las fases 1–2 (ida y vuelta, tarifas, paquetes) | L | ⬜ |

## Orden recomendado

```
Fase 0 ─► A1, A2, A3 ─► D1, D3, D4 ─► I1, I2, I3 ─► resto de A, D, I ─► W
```

Criterio de cierre de cada tarea: unitarios **y** e2e/integración de lo nuevo, `./mvnw verify`, tests y build de la
consola en verde, documentación actualizada y escaparate sincronizado (`node scripts/sync-showcase.mjs`). Ningún
cambio puede mantener el contenedor despierto sin tráfico (crons, *polling*): el gasto de Vercel tiene que caber en
el crédito del plan.
