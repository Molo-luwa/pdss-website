# Detailed Setup Guide

Complete step-by-step setup for PDSS Boutique Showcase.

## Part 1: Environment Setup

### 1.1 Prerequisites

Check you have:
- **Node.js** version 20.19+ or 22.12+
- **npm** (comes with Node.js)
- **Git** (optional, for version control)

To verify:
```bash
node --version   # Should be v20.19 or v22.12+
npm --version    # Should be 10.0+
```

### 1.2 Install Dependencies

From the project directory:

```bash
npm install
```

This installs all required packages:
- React 19.2.0
- React Router DOM 7.11.0
- Supabase client
- Vite build tool
- ESLint for code quality

**Time**: 2-3 minutes

## Part 2: Supabase Configuration

### 2.1 Create Supabase Project

1. Go to [supabase.com](https://supabase.com)
2. Sign up (email, GitHub, or Google)
3. Create organization (or use default)
4. Click **New Project**
5. Fill in:
   - **Project Name**: `pdss-showcase`
   - **Database Password**: Strong password (save it!)
   - **Region**: Choose closest to users
6. Click **Create new project**
7. Wait 2-3 minutes for project to initialize

### 2.2 Get API Credentials

1. In Supabase Dashboard, go to **Settings** (⚙️ icon)
2. Click **API** in left sidebar
3. Find "Project API keys"
4. **Copy** the following:
   - **Project URL** (under "API URL")
   - **anon (public)** key (under "API keys")

Keep these safe - you need them next!

### 2.3 Add Credentials to Project

1. In project root, create file `.env.local`
2. Add:

```
VITE_SUPABASE_URL=https://abc123xyz.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

Replace with your actual values from Step 2.2.

3. Save the file

**Important**: `.env.local` is git-ignored (won't be committed). Each environment needs its own copy.

### 2.4 Create Database Tables

1. In Supabase Dashboard, go to **SQL Editor**
2. Click **New Query**
3. **Delete** the default code
4. **Paste** this SQL:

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

-- Enable Row Level Security
alter table designs enable row level security;

-- Policy: Public read access
create policy "Allow public read"
on designs for select
to public
using (true);

-- Policy: Authenticated create
create policy "Allow authenticated create"
on designs for insert
to authenticated
with check (auth.role() = 'authenticated'::text);

-- Policy: Authenticated update
create policy "Allow authenticated update"
on designs for update
to authenticated
using (auth.role() = 'authenticated'::text);

-- Policy: Authenticated delete
create policy "Allow authenticated delete"
on designs for delete
to authenticated
using (auth.role() = 'authenticated'::text);
```

5. Click **Run** (▶️ button)
6. Should see "Success" message

### 2.5 Create Admin User

1. In Supabase Dashboard, go to **Authentication** (👤 icon)
2. Click **Users** tab
3. Click **Add user** → **Create new user**
4. Enter:
   - **Email**: Your admin email (e.g., `admin@example.com`)
   - **Password**: Strong password
5. Check **Auto confirm user** (for testing)
6. Click **Create user**

This user can now log in to the admin panel!

## Part 3: Running the Project

### 3.1 Development Server

```bash
npm run dev
```

Output should show:
```
  VITE v7.3.0 ready in 500 ms

  ➜  Local:   http://localhost:5173/
  ➜  press h to show help
```

### 3.2 Test Each Page

Visit in browser:

1. **Home** → http://localhost:5173
   - Should show brand intro and features

2. **Gallery** → http://localhost:5173/gallery
   - Should show empty message (no designs yet)
   - Filters should work

3. **Admin** → http://localhost:5173/admin
   - Should show login form
   - Log in with credentials from 2.5

4. **Add Design**:
   - Name: "Test Design"
   - Category: "Native"
   - Gender: "Unisex"
   - Image URL: `https://images.unsplash.com/photo-1594938298603-c8148c4dae35?w=500`
   - Alt Text: "African print fabric design"
   - Click "Add Design"

5. **View Gallery** → http://localhost:5173/gallery
   - Should show your design!

6. **Contact** → http://localhost:5173/contact
   - Add design to selection
   - Test WhatsApp button

### 3.3 Build for Production

```bash
npm run build
```

Should show:
```
✓ 77 modules transformed, 0 errors
```

This creates `dist/` folder with production files.

## Part 4: Customization

### 4.1 Update Social Links

Edit `src/pages/Contact.jsx`:

```javascript
// Around line 52
href="https://wa.me/234XXXXXXXXXX"   // Replace phone number
href="https://instagram.com/@yourname"
href="https://tiktok.com/@yourname"
```

### 4.2 Update Brand Info

Edit `src/pages/Home.jsx`:

```javascript
// Update brand description
<h2>Your Brand Description Here</h2>

// Update hero text
<p>Your custom message here</p>
```

### 4.3 Customize Colors

Edit `src/App.css`:

```css
:root {
  --primary-color: #your-color;
  --secondary-color: #your-color;
  /* ... */
}
```

Or edit individual component CSS files in `src/components/` and `src/pages/`.

## Part 5: Deployment

### 5.1 GitHub Setup (Recommended)

1. Create GitHub repository
2. Push code:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourusername/pdss-showcase.git
git push -u origin main
```

### 5.2 Deploy to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click **Import Project**
4. Select your repository
5. Click **Deploy**
6. Add environment variables:
   - **Name**: `VITE_SUPABASE_URL`
   - **Value**: Your Supabase URL
   - (Add both VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY)
7. Click **Deploy**

Your site is now live!

### 5.3 Other Platforms

**Netlify**:
1. Connect GitHub
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Add environment variables

**GitHub Pages**:
1. Update `vite.config.js` for your domain
2. Run `npm run build`
3. Push `dist` folder

## Part 6: Troubleshooting

### Issue: "Cannot find module 'supabase'"

**Solution**: Run `npm install @supabase/supabase-js`

### Issue: Build fails with "Node.js version" error

**Solution**: Upgrade Node.js to 20.19+ or 22.12+

### Issue: "VITE_SUPABASE_URL is undefined"

**Solution**:
1. Create `.env.local` file (if missing)
2. Add correct credentials
3. Restart dev server

### Issue: Designs not showing in gallery

**Solution**:
1. Check `.env.local` has correct URL and key
2. Verify designs table was created
3. Verify at least one design was added
4. Check browser console (F12) for errors

### Issue: Can't log in to admin

**Solution**:
1. Verify user exists in Supabase Auth
2. Check credentials are correct
3. Make sure ".env.local" is loaded (restart dev server)
4. Check for typos in email

### Issue: Admin panel shows "Protected" redirect

**Solution**:
1. Log in again with correct credentials
2. Check Supabase auth token is valid
3. Verify RLS policies allow authenticated users

## Part 7: Next Steps

After setup is working:

1. ✅ Add real designs with images
2. ✅ Update social media links
3. ✅ Customize colors and fonts
4. ✅ Deploy to production
5. ✅ Share with customers

## Files Summary

Key files created/modified:

```
.env.local                    # ← Create this with your credentials
src/
├── config/supabase.js        # Supabase client (auto-loads .env.local)
├── utils/firebaseUtils.js    # Database operations
├── pages/Contact.jsx         # Update social links here
└── pages/Home.jsx            # Update brand info here
```

## Time Estimates

- Part 1 (Environment): 5 minutes
- Part 2 (Supabase): 15 minutes
- Part 3 (Running): 10 minutes
- Part 4 (Customization): 10-30 minutes
- Part 5 (Deployment): 10 minutes

**Total**: 50-70 minutes for full setup

---

**Need Help?** 
- Check [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) for Supabase-specific issues
- Check [README.md](./README.md) for feature overview
- Check browser console (F12) for error messages
