# Supabase Setup Guide

This guide walks you through setting up Supabase for the PDSS Boutique Showcase website.

## Step 1: Create a Supabase Account

1. Go to [supabase.com](https://supabase.com)
2. Click **Sign Up**
3. Create an account with email and password (or sign in with GitHub)
4. Verify your email

## Step 2: Create a New Project

1. In Supabase Dashboard, click **New Project**
2. Choose organization (create if needed)
3. Enter **Project Name**: `pdss-showcase`
4. Set **Database Password**: Create a strong password and save it
5. Choose **Region**: Select closest to your target users
   - South Africa: `af-south-1` (Cape Town)
   - Europe: `eur3` (Frankfurt)
   - Default: `us-east-1` (N. Virginia)
6. Click **Create new project** and wait 2-3 minutes

## Step 3: Get Your Credentials

1. In your Supabase project, go to **Settings** (⚙️ icon)
2. Click **API** in left sidebar
3. Under "Project API keys", you'll see:
   - **Project URL** - Copy this https://jfmcnltewapwbpvrhvbz.supabase.co 
   - **anon (public)** - Copy this key eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImpmbWNubHRld2Fwd2JwdnJodmJ6Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjY5OTA1MTgsImV4cCI6MjA4MjU2NjUxOH0.s4bF41sPuorGNLQRSk934Pzbh6FINg6Zys3CqGBmatI
4. Save these values - you'll need them next

## Step 4: Add Credentials to Your Project

1. Open `.env.local` in your project root
2. Replace the placeholder values:

```
VITE_SUPABASE_URL=your_project_url_here
VITE_SUPABASE_ANON_KEY=your_anon_key_here
```

**Example:**
```
VITE_SUPABASE_URL=https://abc123xyz.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

3. Save the file

## Step 5: Create the Designs Table

1. In Supabase Dashboard, go to **SQL Editor** (or **Tables**)
2. Click **New Query**
3. Copy and paste this SQL:

```sql
-- Create designs table
create table designs (
  id bigint primary key generated always as identity,
  name text not null,
  category text not null,
  gender text not null,
  imageUrl text not null,
  altText text,
  created_at timestamp default now()
);

-- Enable RLS
alter table designs enable row level security;

-- Create policies for public read access
create policy "Allow public read access"
on designs for select
to public
using (true);

-- Create policies for authenticated user write access
create policy "Allow authenticated create"
on designs for insert
to authenticated
with check (auth.role() = 'authenticated'::text);

create policy "Allow authenticated update"
on designs for update
to authenticated
using (auth.role() = 'authenticated'::text);

create policy "Allow authenticated delete"
on designs for delete
to authenticated
using (auth.role() = 'authenticated'::text);
```

4. Click **Run** (or ▶️ button)
5. You should see "Success" message

## Step 6: Create Admin User

1. In Supabase Dashboard, go to **Authentication** (👤 icon)
2. Click **Users** tab
3. Click **Add user** → **Create new user**
4. Enter:
   - **Email**: Your admin email (e.g., admin@example.com)
   - **Password**: Strong password for admin login
5. Check **Auto confirm user** (optional, helps for testing)
6. Click **Create user**

Now you can log in to the admin panel with these credentials.

## Step 7: Optional - Enable Email Authentication

For production, you may want email confirmations:

1. Go to **Authentication** → **Providers**
2. Click **Email** to expand
3. Configure email templates if needed
4. Make sure "Enable email confirmations" is enabled

## Step 8: Test the Connection

1. In your project folder, run:
```bash
npm run dev
```

2. Navigate to **http://localhost:5173/admin**
3. Try signing up with test email: `test@example.com` / `password123`
4. If signup succeeds, check your Supabase Auth users to confirm

## Troubleshooting

### "Invalid API Key"
- Check `.env.local` file exists and has correct values
- Verify you copied the full keys without extra spaces
- Make sure you're using the `anon` key, not the `service_role` key

### "403 Forbidden" when uploading designs
- Make sure the designs table exists (Step 5)
- Verify RLS policies are created
- Check authentication - you must be logged in as admin

### "CORS Error" in browser
- Go to Supabase Settings → API → CORS Configuration
- Add your domain (localhost for development, your domain for production)

### User can't sign up
- Check **Authentication** → **Providers** → **Email** is enabled
- If using email confirmation, check spam folder
- In development, you can toggle "Enable email confirmations" off for testing

## Production Checklist

Before deploying to production:

1. ✅ Change database password in project settings
2. ✅ Update `.env.local` values in your hosting environment (Vercel, Netlify, etc.)
3. ✅ Adjust RLS policies if needed for security
4. ✅ Configure custom domain in Supabase settings
5. ✅ Set up SMTP for email confirmations
6. ✅ Test admin login on production domain
7. ✅ Verify designs load correctly from database

## Security Notes

- **Public anon key** in `.env.local` is safe - it can only read/write within RLS policies
- **Service role key** should NEVER be exposed - keep it only on your server
- RLS policies prevent unauthenticated users from modifying designs
- Only authenticated admins can create, edit, delete designs

## Next Steps

1. You're all set! Start the dev server:
```bash
npm run dev
```

2. Visit admin page and start adding designs:
```
http://localhost:5173/admin
```

3. View your designs on the gallery:
```
http://localhost:5173/gallery
```

## Resources

- [Supabase Documentation](https://supabase.com/docs)
- [Supabase Auth Guide](https://supabase.com/docs/guides/auth)
- [Supabase SQL Editor](https://supabase.com/docs/guides/database/sql-editor)
- [Row Level Security (RLS)](https://supabase.com/docs/guides/auth/row-level-security)
