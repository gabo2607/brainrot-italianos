# Brainrot Italianos — Multiplayer MVP

Demo listo para desplegar en Vercel. Usa Supabase Realtime (anon) para salas y sincronización.

## Pasos rápidos (resumen)
1. Clona este repo o sube los archivos a `brainrot-italianos`.
2. Crea un proyecto en https://supabase.com (plan gratuito).
3. En SQL Editor ejecuta estas tablas (ejemplo):
   ```sql
   create table rooms (
     id bigserial primary key,
     code text unique,
     current int default 0,
     state text
   );
   create table players (
     id bigserial primary key,
     room text,
     name text,
     score int default 0
   );
   ```
4. En Project Settings > API copia `URL` y `anon key`.
5. Crea un archivo `.env` en la raiz con:
   ```
   VITE_SUPABASE_URL=https://xyz.supabase.co
   VITE_SUPABASE_ANON_KEY=ey...
   ```
6. Instala y corre:
   ```
   npm install
   npm run dev
   ```
7. Para deploy en Vercel: conecta tu cuenta GitHub y selecciona este repo.

## Notas legales
- Música y GIFs incluidos son placeholders libres de derechos. Antes de producción, reemplaza con pistas con licencia.
- Este repositorio es un MVP educativo — revisa seguridad y reglas antes de monetizar.

## Soporte
Si quieres, te hago el deploy en Vercel y te guío en la creación del proyecto Supabase.
