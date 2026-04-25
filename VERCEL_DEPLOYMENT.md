# 🚀 Deploy Bamboo Paradise Frontend to Vercel

## 📋 Overview

This frontend is built with **Next.js 14** and connects to the Bamboo Paradise backend API.

---

## 🔧 Local Development Setup

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables

Copy `.env.local.example` to `.env.local` (if exists), or create `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

### 3. Start Development Server
```bash
npm run dev
```

Frontend will run on: `http://localhost:3000`

---

## 🌐 Production Deployment (Vercel)

### Step 1: Create Vercel Account
1. Go to https://vercel.com
2. Click "Sign Up"
3. Sign up with GitHub
4. Authorize Vercel

### Step 2: Import Project
1. From Vercel Dashboard, click "Add New..." → "Project"
2. Import repository: `ashe0123/Bamboo-Paradise-Frontend`
3. Vercel will auto-detect Next.js

### Step 3: Configure Project

**Framework Preset:**
```
Next.js (auto-detected)
```

**Root Directory:**
```
(leave empty - already in frontend repo)
```

**Build Settings:**
```
Build Command: npm run build (auto-detected)
Output Directory: .next (auto-detected)
Install Command: npm install (auto-detected)
```

### Step 4: Add Environment Variable

Click "Environment Variables" and add:

```
Key: NEXT_PUBLIC_API_URL
Value: https://bamboo-paradise-backend.onrender.com/api
```

**IMPORTANT:**
- Replace with YOUR actual Render backend URL
- Must end with `/api`
- Must start with `https://`

### Step 5: Deploy
1. Click "Deploy"
2. Wait 2-3 minutes for build
3. Vercel will show deployment progress

### Step 6: Get Your Frontend URL

Your frontend will be available at:
```
https://bamboo-paradise.vercel.app
```

Or custom domain:
```
https://your-custom-domain.vercel.app
```

---

## 🔄 Connect to Backend

### Update Backend CORS

After deploying frontend, update backend environment variables on Render:

```env
FRONTEND_URL=https://bamboo-paradise.vercel.app
```

Replace with your actual Vercel URL.

This allows the backend to accept requests from your frontend.

---

## ✅ Test Deployment

### 1. Visit Homepage
```
https://bamboo-paradise.vercel.app
```

### 2. Test Login
1. Go to: `/login`
2. Login with:
   - Email: `admin@bambooparadise.com`
   - Password: `admin123`
3. Should redirect to admin dashboard

### 3. Test Features
- [ ] Browse rooms
- [ ] View room details
- [ ] Create reservation (as guest)
- [ ] View dashboard (as logged-in user)
- [ ] Admin panel (as admin)
- [ ] Staff panel (as staff)

---

## 🎨 Features

### Public Pages
- **Home** (`/`) - Hero section, featured rooms
- **Rooms** (`/rooms`) - Browse all rooms
- **Room Details** (`/rooms/[id]`) - View room details, book
- **Services** (`/services`) - View hotel services
- **Gallery** (`/gallery`) - Photo gallery
- **About** (`/about`) - About the hotel
- **FAQ** (`/faq`) - Frequently asked questions
- **Contact** (`/contact`) - Contact form

### Guest Dashboard
- **Profile** (`/dashboard/profile`) - View/edit profile
- **My Reservations** (`/dashboard/reservations`) - View bookings
- **My Reviews** (`/dashboard/reviews`) - Write reviews

### Staff Dashboard
- **Reservations** (`/admin/reservations`) - Manage bookings
- **Messages** (`/admin/messages`) - View contact messages
- **Services** (`/admin/services`) - Manage service requests

### Admin Dashboard
- **Overview** (`/admin`) - Statistics and metrics
- **Rooms** (`/admin/rooms`) - Manage rooms
- **Reservations** (`/admin/reservations`) - Manage all bookings
- **Services** (`/admin/services`) - Manage services
- **Reviews** (`/admin/reviews`) - Moderate reviews
- **Messages** (`/admin/messages`) - View messages

---

## 🔒 Authentication

### Login Credentials

**Admin:**
- Email: `admin@bambooparadise.com`
- Password: `admin123`

**Staff:**
- Email: `staff@bambooparadise.com`
- Password: `staff123`

⚠️ **Change these passwords after first login!**

### Protected Routes

The app uses JWT authentication stored in localStorage:
- Guest routes: `/dashboard/*`
- Staff routes: `/admin/reservations`, `/admin/messages`
- Admin routes: `/admin/*` (all admin pages)

---

## 🔄 Auto-Deploy

Vercel automatically deploys when you push to `main` branch:

```bash
git add .
git commit -m "Update frontend"
git push origin main
```

Vercel will rebuild and redeploy automatically (1-2 minutes).

---

## 🌐 Custom Domain (Optional)

### Add Custom Domain

1. Go to project → Settings → Domains
2. Add your domain (e.g., `bambooparadise.com`)
3. Follow DNS configuration instructions:

**For root domain:**
```
Type: A
Name: @
Value: 76.76.21.21
```

**For www subdomain:**
```
Type: CNAME
Name: www
Value: cname.vercel-dns.com
```

4. Vercel provides free SSL automatically

### Update Backend

After adding custom domain, update backend CORS:

```env
FRONTEND_URL=https://bambooparadise.com
```

---

## 📊 Vercel Features

### Analytics
- Go to project → Analytics
- View page views, performance metrics
- See top pages and user behavior

### Deployments
- View all deployment history
- Rollback to previous versions
- Preview deployments for branches

### Logs
- Real-time function logs
- Build logs
- Error tracking

---

## 🐛 Troubleshooting

### Build Fails
**Error:** "Module not found"
- Check all imports are correct
- Verify all dependencies in `package.json`
- Try building locally: `npm run build`

### API Connection Error
**Error:** "Network Error" or "Failed to fetch"
- Verify `NEXT_PUBLIC_API_URL` is set correctly
- Check backend is running and accessible
- Verify backend CORS allows your Vercel URL
- Check browser console for detailed errors

### Login Doesn't Work
- Verify backend API URL is correct
- Check backend is running (visit health endpoint)
- Verify credentials are correct
- Check browser console for errors

### Images Not Loading
- Verify image paths are correct
- Check `next.config.js` image domains
- Ensure images are in `public` folder

### Styles Not Applied
- Check Tailwind CSS is configured
- Verify `globals.css` is imported
- Clear browser cache

---

## 💰 Cost

### Vercel Pricing

**Hobby (Free):**
- ✅ Unlimited deployments
- ✅ 100 GB bandwidth/month
- ✅ 6,000 build minutes/month
- ✅ Automatic HTTPS
- ✅ Custom domains
- ✅ Analytics (basic)

**Pro ($20/month):**
- Everything in Hobby
- 1 TB bandwidth/month
- 24,000 build minutes/month
- Advanced analytics
- Team collaboration
- Password protection

**Perfect for starting:** Free tier is more than enough!

---

## 🔧 Environment Variables

### Development (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

### Production (Vercel Dashboard)
```env
NEXT_PUBLIC_API_URL=https://bamboo-paradise-backend.onrender.com/api
```

**Note:** All variables starting with `NEXT_PUBLIC_` are exposed to the browser.

---

## 📱 Responsive Design

The frontend is fully responsive:
- ✅ Mobile (320px+)
- ✅ Tablet (768px+)
- ✅ Desktop (1024px+)
- ✅ Large screens (1440px+)

Built with Tailwind CSS for optimal responsiveness.

---

## ⚡ Performance

### Optimizations
- Next.js Image optimization
- Static page generation
- Code splitting
- Lazy loading
- Font optimization

### Lighthouse Scores (Target)
- Performance: 90+
- Accessibility: 95+
- Best Practices: 95+
- SEO: 100

---

## 🔄 Update Deployment

### Update Code
```bash
git add .
git commit -m "Update feature"
git push origin main
```

### Update Environment Variables
1. Go to Vercel project
2. Settings → Environment Variables
3. Edit or add variables
4. Redeploy (automatic or manual)

---

## ✅ Deployment Checklist

- [ ] Vercel account created
- [ ] Repository imported
- [ ] Environment variable set (`NEXT_PUBLIC_API_URL`)
- [ ] Build successful
- [ ] Frontend deployed
- [ ] Backend CORS updated
- [ ] Login tested
- [ ] All pages accessible
- [ ] Booking flow works
- [ ] Admin dashboard accessible
- [ ] Custom domain added (optional)

---

## 🆘 Support

- **Vercel Docs:** https://vercel.com/docs
- **Next.js Docs:** https://nextjs.org/docs
- **GitHub Issues:** https://github.com/ashe0123/Bamboo-Paradise-Frontend/issues

---

## 🎉 Success!

Your Bamboo Paradise Hotel frontend is now live on Vercel!

**Next Steps:**
1. Test all features
2. Change default passwords
3. Add custom domain (optional)
4. Share with users!

---

**Happy Deploying! 🚀**
