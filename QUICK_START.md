# Quick Start Guide

## What's Been Built

A complete React + Supabase boutique showcase website with:

✅ **Pages**: Home, Gallery, Contact, Admin  
✅ **Features**: Design grid, filters, modal, selections, WhatsApp integration  
✅ **Backend**: Supabase (PostgreSQL, Authentication)  
✅ **State**: React Context for selections  
✅ **Responsive**: Mobile-first design  
✅ **Image Hosting**: URLs from any image hosting service  

## Current Status

- ✅ All components built and linked
- ✅ Routing configured with protected admin route
- ✅ Supabase client configured
- ✅ Authentication system ready
- ✅ Database utility functions ready
- ✅ Project builds without errors
- ✅ Ready for Supabase setup

## What You Need To Do Now

### 1. Supabase Setup (Required)

Follow the detailed guide in `SUPABASE_SETUP.md`:

1. **Create Supabase account** (free) - 2-3 minutes
2. **Copy credentials to `.env.local`** - 1 minute
3. **Create designs table** using SQL provided - 5 minutes
4. **Create admin user** for testing - 2 minutes
5. **Test connection** by starting dev server - 2 minutes

**Total Time**: ~15 minutes

### 2. Update Social Links

Edit `src/pages/Contact.jsx` to update your social media handles:

```javascript
// WhatsApp (line ~52)
href="https://wa.me/234XXXXXXXXXX"  // Replace with your number

// Instagram (line ~58)
href="https://instagram.com/yourusername"

// TikTok (line ~63)
href="https://tiktok.com/@yourusername"
```

### 3. Update Image Hosting

When adding designs in the admin panel:

1. Designs use **image URLs** (no file upload)
2. Get URLs from:
   - **Unsplash** - unsplash.com (free, no credit card)
   - **imgbb** - imgbb.com (free, auto-generated links)
   - **Pinterest, Google Images** - right-click → Copy Image Address
   - **Your own server** - if you have file hosting

3. **Alt text** is required for accessibility:
   - Example: "Native Yoruba dress with indigo patterns"
   - Describes the design clearly

## Running the Project

### Development

```bash
npm run dev
```

Then open:
- **Gallery**: http://localhost:5173/gallery
- **Admin**: http://localhost:5173/admin

### Production Build

```bash
npm run build
npm run preview
```

## File Structure

Key files you might need to edit:

```
src/
├── pages/
│   ├── Home.jsx          # Landing page text
│   ├── Contact.jsx       # Social media links
│   └── Admin.jsx         # Login happens here
├── config/
│   └── supabase.js       # Supabase client (auto-uses .env.local)
└── utils/
    └── firebaseUtils.js  # Database operations
```

## Troubleshooting

### ".env.local file not found"
Create file `.env.local` in project root with:
```
VITE_SUPABASE_URL=your_url
VITE_SUPABASE_ANON_KEY=your_key
```

### "Designs table does not exist"
Run the SQL in SUPABASE_SETUP.md Step 5 to create the table.

### "Authentication failed"
1. Confirm admin user exists in Supabase Dashboard
2. Check `.env.local` has correct credentials
3. Verify email confirmation (check spam folder)

### "Images not loading"
- Check image URLs are correct and publicly accessible
- Verify alt text is not too long
- Check browser console for errors

## Next Steps

1. ✅ Follow SUPABASE_SETUP.md (15 minutes)
2. ✅ Run `npm run dev` (1 minute)
3. ✅ Log in to admin panel (1 minute)
4. ✅ Add your first design (2 minutes)
5. ✅ View on gallery and share (1 minute)

**Total**: ~20 minutes to a working website!

## Documentation

- [README.md](./README.md) - Full feature overview
- [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) - Backend setup guide
- [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) - Code organization

## Support

For questions or issues:
1. Check the documentation files
2. Review browser console errors (F12)
3. Check Supabase Dashboard for data/auth issues
4. Contact development team

---

**Ready?** Start with SUPABASE_SETUP.md! 🚀
