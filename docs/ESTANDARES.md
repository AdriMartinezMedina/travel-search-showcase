# Estándares de código

Reglas comunes a todos mis proyectos (Lumbre, Legato, Nuxt Calendar, CoachHub, Travel Search, Tramuntana y el
portfolio). Las secciones 1 a 6 son **idénticas en todos los repositorios**: si cambian, se cambian en todos. Lo
específico de cada proyecto va en la sección 7 (si la hay), en `AGENTS.md` y en el resto de `docs/`.

## 1. Diseño: orientado a objetos donde aporta

- **Dominio y servicios en clases.** La lógica de negocio (reglas, cálculos, validaciones entre campos, acceso a
  datos, integraciones externas) vive en clases con una responsabilidad clara: `XxxService`, `XxxRepository`,
  `XxxClient`, entidades y *value objects*. Dependencias por constructor, para poder sustituirlas en los tests.
- **Interfaz de usuario según el framework.** Componentes de Vue/React, *composables* y *hooks* son funciones: es la
  forma idiomática y no se convierten en clases. Lo que hacen es **delegar** en el dominio, no contener reglas.
- **Handlers finos.** Una ruta de API (Nitro, Next.js, Spring) valida la entrada, comprueba permisos, llama a un
  servicio y da forma a la respuesta. Nada más.
- **Composición antes que herencia.** Herencia solo para jerarquías reales (p. ej. errores de dominio).
- **Una sola forma de hacer cada cosa.** Antes de crear algo, se reutiliza o se extiende lo que ya existe.
- **Tipos estrictos.** TypeScript `strict` sin `any` injustificado; en Java, *records* para datos inmutables.

## 2. Comentarios

- Cada archivo de lógica empieza con un comentario breve de **para qué existe**.
- Cada clase y cada función pública exportada lleva JSDoc/Javadoc de una o dos líneas: qué hace y, si no es obvio,
  qué devuelve o cuándo falla.
- Dentro del código se comenta el **porqué**: reglas de negocio, decisiones no evidentes, límites de servicios
  externos, *workarounds* (con el enlace al problema si existe).
- **No** se comenta lo obvio (`// incrementa el contador`), ni se deja código comentado: para eso está Git.
- Idioma: español, como el resto de la documentación.

## 3. Tests: unitarios y e2e, siempre los dos

- **Toda funcionalidad nueva o modificada lleva tests unitarios y e2e.** Sin ambos no está terminada.
- **Unitarios** (Vitest, `node:test` o JUnit): servicios y dominio, utilidades, validaciones y permisos. Cubren casos
  límite y de error, no solo el camino feliz.
- **E2E** (Playwright o, en APIs, pruebas de integración HTTP de la aplicación completa): cada flujo de usuario,
  incluidos errores y al menos un viewport móvil y uno de escritorio.
- Un bug corregido añade primero el test que lo reproduce.
- Los tests no dependen de internet ni de servicios de pago: se simulan (servidores HTTP falsos, BD en memoria).
- Cada archivo de test usa sus propios recursos (puerto, BD) para poder ejecutarse en paralelo.

## 4. Calidad

- Toda entrada externa se valida (Zod, Bean Validation); la autorización se comprueba en cada ruta de servidor.
- Errores explícitos: mensajes claros al usuario, códigos HTTP correctos, sin filtrar detalles internos.
- Estados de UI completos: carga, vacío, error y éxito.
- Accesibilidad WCAG AA y diseño *mobile-first* (de 320 px a escritorio, sin scroll horizontal).
- Sin secretos en el repositorio: variables de entorno documentadas en `.env.example` y en `docs/TECNOLOGIAS.md`.
- Textos de la interfaz vía i18n cuando el proyecto es multiidioma.

## 5. Coste cero por encima del plan

- Producción en **Vercel** (equipo `amm-devs`, plan Pro) bajo `adrianmartinezmedina.dev`; solo despliega `master`.
- Nada de crons frecuentes, *polling* ni procesos que mantengan instancias despiertas sin tráfico.
- Servicios externos solo en su plan gratuito; si un cambio puede superarlo, se documenta antes de hacerlo.

## 6. Definición de "hecho"

1. Implementado según las secciones 1 a 5.
2. Tests unitarios y e2e añadidos y en verde.
3. Lint, typecheck (o compilación) y build en verde.
4. Probado en móvil y escritorio si tiene interfaz.
5. Documentación actualizada: `AGENTS.md`, `docs/` y `docs/ROADMAP.md` (marcar lo terminado).
