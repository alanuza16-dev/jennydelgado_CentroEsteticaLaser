# Jenny Delgado Centro Estética Laser

Sitio estético independiente para Jenny Delgado. Mantiene su propia marca y catálogo en Vercel. Las citas se coordinan por WhatsApp.

## Flujo productivo

- `index.html`: landing usable con tratamientos, tecnología Fotona, videos y precios.
- `agenda.html`: formulario que prepara un mensaje al WhatsApp `+506 8884 0452` con servicio, precio aproximado y fecha/hora preferidas; no confirma la reserva.
- `login.html`, `admin.html`, `citas.html`: handoffs seguros sin usuarios locales ni agenda en navegador.
- `worker.js`: implementación heredada de Cloudflare; no forma parte del despliegue de Vercel. La web pública ya no usa sus endpoints.
- `migrations/0001_create_appointments.sql`: tablas D1 de solicitudes históricas y bloqueos, conservadas sin nuevos registros desde el formulario.

## D1 histórico

Base creada:

- Database name: `jenny-centro-estetica-laser`
- Binding: `DB`

La configuración heredada vive en `wrangler.toml`. No se elimina la base ni sus datos históricos durante esta migración; tampoco es una dependencia de la web nueva.

## Secretos heredados

La API administrativa histórica de Cloudflare no se publica en Vercel. No agregar `ADMIN_TOKEN` al proyecto nuevo.

## Desarrollo y validación

```bash
node scripts/build-vercel.mjs
node --check app.js
```

## Deploy en Vercel

`vercel.json` genera `dist/` con los archivos públicos. El proyecto se conecta a `alanuza16-dev/jennydelgado_CentroEsteticaLaser`, con `main` como rama productiva, y se asigna a `jennydelgadoestetica.com`. La confirmación de citas sigue por WhatsApp y no requiere un backend de reservas.
