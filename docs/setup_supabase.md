# Guía de Configuración: Supabase

## 1. Crear Proyecto
1.  Ingresa a [Supabase Dashboard](https://supabase.com/dashboard).
2.  Click en **"New Project"**.
3.  Organización: Selecciona tu org.
4.  Nombre: `veterinary-automation-suite`.
5.  Database Password: Genera una fuerte y **guárdala** (la necesitarás para el `.env`).
6.  Región: Selecciona la más cercana a tus usuarios (ej: `São Paulo` para Latam).
7.  Click **"Create new project"**.

## 2. Obtener Credenciales
Una vez creado el proyecto, ve a **Project Settings (engranaje) > API**.
Copia estos valores:
-   **Project URL** (`SUPABASE_URL`)
-   **Project API keys - anon public** (`SUPABASE_ANON_KEY`)
-   **Project API keys - service_role** (Solo para scripts backend seguros, NO usar en frontend).

## 3. Estructura de Base de Datos (SQL Editor)
Ve a la sección **SQL Editor** en la barra lateral, crea una "New Query" y pega el siguiente script para inicializar todo el esquema:

```sql
-- 1. Tablas Base
create table public.organizations (
  id uuid default gen_random_uuid() primary key,
  name text not null,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

create table public.clients (
  id uuid default gen_random_uuid() primary key,
  organization_id uuid references public.organizations(id) not null,
  external_id text, -- ID del Excel
  full_name text,
  phone text,
  email text,
  status text default 'active',
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

create table public.products (
  id uuid default gen_random_uuid() primary key,
  organization_id uuid references public.organizations(id) not null,
  name text not null,
  sku text,
  expiration_date date,
  stock_quantity integer default 0,
  created_at timestamp with time zone default timezone('utc'::text, now()) not null
);

create table public.sales (
  id uuid default gen_random_uuid() primary key,
  organization_id uuid references public.organizations(id) not null,
  client_id uuid references public.clients(id),
  total_amount numeric,
  sale_date timestamp with time zone default timezone('utc'::text, now()),
  review_requested boolean default false
);

create table public.campaigns (
  id uuid default gen_random_uuid() primary key,
  organization_id uuid references public.organizations(id) not null,
  type text check (type in ('recompra', 'vencimiento', 'reputacion')),
  target_client_id uuid references public.clients(id),
  status text default 'pending', -- pending, sent, failed
  sent_at timestamp with time zone
);

-- 2. Habilitar RLS (Row Level Security)
alter table organizations enable row level security;
alter table clients enable row level security;
alter table products enable row level security;
alter table sales enable row level security;
alter table campaigns enable row level security;

-- 3. Crear Tabla Intermedia para Usuarios <> Organizaciones (Si usas Supabase Auth)
-- Esta tabla vincula el user_id de Auth con una organizacion
create table public.organization_members (
  user_id uuid references auth.users(id) not null,
  organization_id uuid references public.organizations(id) not null,
  primary key (user_id, organization_id)
);

alter table organization_members enable row level security;

-- Política simple: El usuario puede ver sus propias membresías
create policy "Users can view their own memberships"
  on organization_members for select
  using (auth.uid() = user_id);

-- 4. Políticas de Seguridad (Ejemplo para Clients)
-- Un usuario solo puede ver clientes de la organización a la que pertenece
create policy "Access limits to organization members"
  on clients
  for all
  using (
    exists (
      select 1 from organization_members
      where organization_members.user_id = auth.uid()
      and organization_members.organization_id = clients.organization_id
    )
  );
  
-- Repetir lógica similar para products, sales, campaigns...
```

## 4. Configurar Variables de Entorno Locales
Crea un archivo `.env.local` en la raíz (si usas Next.js) o `.env` (Python) con:

```ini
NEXT_PUBLIC_SUPABASE_URL=tu_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu_anon_key
SUPABASE_SERVICE_ROLE_KEY=tu_service_role_key
```

⚠️ **IMPORTANTE:** Nunca subas el archivo `.env` al repositorio (ya está en `.gitignore`).
