# 🚀 Deployment Guide - Mini E-Commerce

## Prerequisites
- GitHub account
- Vercel account (free tier available at vercel.com)
- Git installed locally

## Step-by-Step Deployment

### 1. Prepare Your Code

First, make sure all changes are committed:

```bash
cd "c:\Users\ilhan\mini e-commerce\frontend"
git status
git add .
git commit -m "Complete mini e-commerce with all features"
```

### 2. Create GitHub Repository

#### Option A: Via GitHub Website
1. Go to https://github.com/new
2. Repository name: `mini-ecommerce-furniture`
3. Description: "Modern furniture e-commerce built with Next.js 14"
4. Choose Public or Private
5. Click "Create repository"

#### Option B: Via GitHub CLI (if installed)
```bash
gh repo create mini-ecommerce-furniture --public --source=. --remote=origin
```

### 3. Push to GitHub

```bash
# If you created via GitHub website
git remote add origin https://github.com/YOUR_USERNAME/mini-ecommerce-furniture.git
git branch -M main
git push -u origin main

# If you used GitHub CLI, just push
git push -u origin main
```

### 4. Deploy to Vercel

#### Option A: Via Vercel Dashboard (Recommended)

1. **Go to Vercel**
   - Visit https://vercel.com
   - Click "Sign Up" or "Login" (use GitHub account)

2. **Import Project**
   - Click "Add New..." → "Project"
   - Click "Import Git Repository"
   - Select your `mini-ecommerce-furniture` repository
   - Click "Import"

3. **Configure Project**
   - Framework Preset: Next.js (auto-detected)
   - Root Directory: `frontend` ⚠️ **IMPORTANT**
   - Build Command: `npm run build`
   - Output Directory: `.next`
   - Install Command: `npm install`

4. **Deploy**
   - Click "Deploy"
   - Wait 2-3 minutes
   - Your site will be live at `https://your-project.vercel.app`

#### Option B: Via Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login
vercel login

# Navigate to frontend folder
cd frontend

# Deploy
vercel

# Follow prompts:
# - Set up and deploy? Yes
# - Which scope? Your account
# - Link to existing project? No
# - Project name? mini-ecommerce-furniture
# - Directory? ./
# - Override settings? No

# Deploy to production
vercel --prod
```

### 5. Post-Deployment

After successful deployment:

1. **Custom Domain (Optional)**
   - Go to Project Settings → Domains
   - Add your custom domain
   - Update DNS settings as instructed

2. **Environment Variables (If needed in future)**
   - Go to Project Settings → Environment Variables
   - Add any API keys or secrets

3. **Analytics (Optional)**
   - Enable Vercel Analytics in Project Settings
   - Monitor visitor data

### 6. Automatic Deployments

Once connected, Vercel automatically:
- ✅ Deploys every `git push` to main branch
- ✅ Creates preview deployments for pull requests
- ✅ Runs builds and checks
- ✅ Provides deployment logs

### 7. Updating Your Site

```bash
# Make changes to your code
# Commit and push
git add .
git commit -m "Update: Added new feature"
git push origin main

# Vercel will automatically deploy the update
```

## Project Configuration

Your `frontend` folder structure for deployment:
```
frontend/
├── .next/              (auto-generated)
├── node_modules/       (auto-generated)
├── app/
├── lib/
├── public/
├── package.json
├── next.config.ts
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

## Troubleshooting

### Build Fails
- Check build logs in Vercel dashboard
- Ensure `npm run build` works locally
- Verify all dependencies in `package.json`

### 404 Errors
- Verify Root Directory is set to `frontend`
- Check dynamic routes in app/products/[id]

### Styling Issues
- Clear .next cache: `rm -rf .next`
- Rebuild: `npm run build`
- Verify Tailwind config paths

### Slow Load Times
- Enable Image Optimization in Vercel
- Convert `<img>` to Next.js `<Image>` component
- Enable caching headers

## Vercel Dashboard Features

- **Deployments**: View all deployment history
- **Analytics**: Track visitors and performance
- **Logs**: Debug runtime issues
- **Settings**: Configure domains, environment variables
- **Speed Insights**: Monitor Core Web Vitals

## Success Checklist

✅ All features working locally  
✅ Build succeeds without errors  
✅ Code pushed to GitHub  
✅ Connected to Vercel  
✅ Root directory set to `frontend`  
✅ Deployment successful  
✅ Live URL accessible  
✅ All pages load correctly  
✅ Cart functionality works  
✅ Product detail pages work  

## Your Live URLs

After deployment, you'll have:
- Production: `https://your-project.vercel.app`
- Preview: `https://your-project-git-branch.vercel.app` (for PR previews)

## Support

- Vercel Docs: https://vercel.com/docs
- Next.js Docs: https://nextjs.org/docs
- GitHub Issues: Your repository issues

---

**Congratulations! Your Mini E-Commerce is now live! 🎉**
