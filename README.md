# Retiro Cristiano de Mujeres

Plataforma de registro para asistentes con pagos vía Mercado Pago Checkout Pro, persistencia en Neon/PostgreSQL con Drizzle ORM y panel privado de administración.

## Stack

- Next.js 16 App Router
- Neon + Drizzle ORM
- Mercado Pago SDK
- Tailwind CSS + componentes estilo Shadcn/UI
- Resend para correos de confirmación

## Estructura

- `app/` páginas, API routes y server actions
- `components/` UI reutilizable y formularios
- `db/` esquema de Drizzle
- `lib/` conexión a datos, Mercado Pago, correo y utilidades
- `proxy.ts` protección del panel admin

## Variables de entorno

Copia `.env.example` a `.env.local` y completa:

- `DATABASE_URL` (recomendado)
- `NEON_DATABASE_URL` (opcional, alias legacy)
- `MP_ACCESS_TOKEN`
- `MP_WEBHOOK_SECRET`
- `MP_CURRENCY_ID` (opcional, ej. `MXN`, `CLP`)
- `MP_ONLY_BANK_TRANSFER` (opcional: `true`/`false`)
- `MP_BANK_TRANSFER_METHOD_ID` (opcional, ej. `spei` en algunas cuentas MX)
- `MP_INSTALLMENT_AMOUNT`
- `NEXT_PUBLIC_APP_URL`
- `ALLOWED_DEV_ORIGINS` (opcional, para ngrok/local remoto)
- `RESEND_API_KEY`
- `EMAIL_FROM`
- `ADMIN_PASSWORD`
- `ADMIN_COOKIE_NAME`

## Desarrollo

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

## Mercado Pago: transferencia bancaria

Si quieres mostrar solo transferencia bancaria en Checkout Pro:

```dotenv
MP_ONLY_BANK_TRANSFER=true
MP_BANK_TRANSFER_METHOD_ID=spei
```

Si no conoces el `method_id` exacto de tu cuenta/país, deja `MP_BANK_TRANSFER_METHOD_ID` vacío y activa solo `MP_ONLY_BANK_TRANSFER=true`.

### Diagnóstico de métodos disponibles

Puedes consultar los métodos habilitados para tu cuenta y detectar el `method_id` correcto para transferencia:

```bash
curl -s \
	-H "x-admin-password: TU_ADMIN_PASSWORD" \
	"http://localhost:3000/api/diagnostics/mercadopago/payment-methods?site_id=MLM"
```

- Revisa `transferCandidates` en la respuesta JSON.
- Toma el `id` del método de transferencia (por ejemplo `spei`) y colócalo en:

```dotenv
MP_BANK_TRANSFER_METHOD_ID=spei
```

## Flujo principal

1. La usuaria completa `/register`.
2. El server action valida con Zod, guarda en Neon y crea la preferencia de Mercado Pago.
3. El cliente redirige a Checkout Pro.
4. Mercado Pago llama `POST /api/webhooks/mercadopago`.
5. Se valida `x-signature`, se consulta el pago y, si está aprobado, se actualiza el estado y se envía correo.
6. El panel `/admin` muestra registros y permite exportar CSV/PDF.

## Admin

- Ruta protegida: `/admin`
- Login: `/admin/login`
- Export CSV: `/api/admin/export/csv`
- Export PDF: `/api/admin/export/pdf`

## Notas de seguridad

- Las llaves viven sólo en variables de entorno del servidor.
- Nunca publiques credenciales reales en `README`, commits o frontend.
- El webhook valida la firma `x-signature` con `MP_WEBHOOK_SECRET`.
- El panel usa una cookie httpOnly protegida por `ADMIN_PASSWORD`.
# style-hub-next-js
