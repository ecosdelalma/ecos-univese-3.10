# Ecos Universe — Clean (Node 22 + Next 14 + Supabase SSR)

## Variables (Vercel)
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

## Rutas
- `/` (video + "ecos")
- `/login`, `/signup` (doble contraseña, "omitir" DOB, constelación)
- `/dashboard` (protegida por middleware)
- `/profile`
- `/constelacion`

## Supabase
1. Ejecuta `supabase/profiles.sql` en el SQL Editor.
2. (Opcional) Auth → Providers → Google (Client ID/Secret):
   - Local: `http://localhost:3000/auth/v1/callback`
   - Prod:  `https://TU-DOMINIO/auth/v1/callback`
