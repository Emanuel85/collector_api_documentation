# Documentación interna de la API de KiVo

Portal Mintlify dirigido a los equipos internos de KiVo. Incluye guías de integración y contratos HTTP contrastados con el backend y las referencias locales disponibles. No contiene implementación SQL ni constituye una publicación pública.

## Organización

- index.mdx y quickstart.mdx: orientación y primera consulta.
- guides/: autenticación, errores, recorridos y fuentes pendientes.
- api-reference/: parámetros, respuestas, permisos y referencias breves por operación.
- docs.json: navegación y configuración visual.

## Verificación local

Con la CLI Mintlify disponible:

```bash
mint validate
mint broken-links
mint dev --no-open
```

Estas instrucciones no ejecutan solicitudes de negocio. No publicar ni realizar push como parte de una actualización documental sin autorización del responsable.

## Criterios para mantener contratos

Revisar controller, DTO, service y resultados de las rutinas relacionadas. Solo indicar de las rutinas nombre, parámetros y resultado; no publicar SQL ni explicar mecanismos internos de BD. Usar datos ficticios y credenciales de ejemplo. Los entornos y valores secretos se obtienen fuera de este repositorio.

Fecha de contraste: 4 de diciembre de 2026. El inventario contempla 97 operaciones con implementación funcional y señala por separado las rutas de ejemplo. La existencia de código local no acredita el estado desplegado.

El acceso privado de la documentación se configura en su alojamiento; clasificar este repositorio como interno no instala un control de acceso. El playground interactivo está deshabilitado en esta entrega.
