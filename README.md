# RSDS Fashion — Storefront + Admin Panel

A fresh React/Vite storefront and database-backed admin starter using Supabase.

## Brand palette
- `#0E1A2B` midnight navy
- `#162C45` deep navy
- `#274B6D` blue
- `#4B6F91` slate blue
- `#A8B6C9` silver blue

## Included
- Responsive fashion storefront
- Your six uploaded product photographs included as local demo catalogue images
- Product catalogue connected to Supabase
- Admin sign-in
- Admin overview with live product/order counts
- Product management: create, edit, hide/show, delete
- Orders list with status updates (pending, confirmed, packed, shipped, delivered, cancelled)
- Product photo upload to Supabase Storage
- SQL schema with Row Level Security policies

## Setup

1. Create a Supabase project at https://supabase.com.
2. In Supabase > SQL Editor, run `supabase/schema.sql`.
3. In Supabase > Authentication > Users, create an admin user with an email and password.
4. Copy that user's UUID. In SQL Editor run:
   ```sql
   insert into public.profiles (id, role)
   values ('YOUR-ADMIN-USER-UUID', 'admin')
   on conflict (id) do update set role = 'admin';
   ```
5. Copy `.env.example` to `.env` and fill in the Supabase Project URL and publishable anon key from Project Settings > API.
   - The anon/publishable key is intended for browser use with RLS enabled.
   - NEVER put the Supabase `service_role` key in this frontend project or share it in chat.
6. Install dependencies and run:
   ```bash
   npm install
   npm run dev
   ```
7. Deploy the project to Vercel. Add the same two Vite environment variables in Vercel Project Settings > Environment Variables, then redeploy.

## Routes
- `/` storefront
- `/admin` admin login
- `/admin/dashboard` admin overview
- `/admin/products` product manager

## Important scope notes
This is a functional starter, not a complete commerce platform yet:
- Product management and image uploads work once Supabase is configured.
- The orders screen reads order rows and lets admins update fulfilment status. Customer checkout/order creation is not implemented yet, so orders must currently be inserted by a future checkout integration or entered through a trusted backend.
- No payment gateway is connected.
- Replace the example contact email and brand copy with verified business details before launch.
- Add any further order/customer policies only after deciding the store's checkout and privacy requirements.

## Security
The app uses Supabase Auth and database Row Level Security. Only users whose `profiles.role` is `admin` can manage products and access admin data. Do not disable RLS or expose a service-role key.
