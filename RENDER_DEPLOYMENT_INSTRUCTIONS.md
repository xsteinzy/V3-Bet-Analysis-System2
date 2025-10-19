# Render.com Deployment Instructions

## ✅ Your render.yaml File is Ready!

The file `/home/ubuntu/render.yaml` has been created with 100% correct Render.com syntax.

---

## 📋 What's Included

Your render.yaml file configures:

1. **PostgreSQL Database** (`betting-db`)
   - Free tier
   - Oregon region
   - Automatically linked to the backend API

2. **Backend API** (`betting-api`)
   - Python/Flask service
   - Uses Gunicorn as the production server
   - Automatically connects to the database via `DATABASE_URL`
   - Located in the `betting_backend/` directory

3. **Frontend Dashboard** (`betting-dashboard`)
   - Next.js web application
   - Connects to the backend API via `NEXT_PUBLIC_API_URL`
   - Located in the `betting_dashboard/` directory

---

## 🚀 Deployment Steps

### Option 1: Monorepo Deployment (Recommended for Beginners)

If you want to deploy both backend and frontend from a single repository:

#### Step 1: Create a New Git Repository
```bash
cd /home/ubuntu
git init
git add betting_backend/ betting_dashboard/ render.yaml
git commit -m "Initial commit: Betting analysis system"
```

#### Step 2: Push to GitHub (or GitLab/Bitbucket)
1. Create a new repository on GitHub
2. Follow GitHub's instructions to push your local repository:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git branch -M main
   git push -u origin main
   ```

#### Step 3: Deploy on Render.com
1. Go to https://render.com and sign in (or create a free account)
2. Click "New" → "Blueprint"
3. Connect your GitHub repository
4. Render will automatically detect the `render.yaml` file
5. Click "Apply" to deploy all services

✅ **That's it!** Render will:
- Create the PostgreSQL database
- Deploy the backend API
- Deploy the frontend dashboard
- Automatically link them together

---

### Option 2: Separate Repository Deployment

If you prefer to keep backend and frontend in separate repositories, you'll need separate render.yaml files.

**For Backend Repository:**
Create `render.yaml` in the `betting_backend/` directory:

```yaml
services:
  - type: web
    name: betting-api
    runtime: python
    plan: free
    region: oregon
    buildCommand: pip install -r api/requirements.txt
    startCommand: cd api && gunicorn --bind 0.0.0.0:$PORT server:app
    envVars:
      - key: DATABASE_URL
        fromDatabase:
          name: betting-db
          property: connectionString
      - key: FLASK_ENV
        value: production
      - key: CORS_ORIGINS
        value: https://betting-dashboard.onrender.com

databases:
  - name: betting-db
    plan: free
    region: oregon
    databaseName: betting_db
    user: betting_user
```

**For Frontend Repository:**
Create `render.yaml` in the `betting_dashboard/` directory:

```yaml
services:
  - type: web
    name: betting-dashboard
    runtime: node
    plan: free
    region: oregon
    buildCommand: npm install && npm run build
    startCommand: npm start
    envVars:
      - key: NEXT_PUBLIC_API_URL
        value: https://betting-api.onrender.com
      - key: NODE_ENV
        value: production
```

---

## 🔗 Important URLs (After Deployment)

Once deployed, your services will be available at:

- **Backend API**: `https://betting-api.onrender.com`
- **Frontend Dashboard**: `https://betting-dashboard.onrender.com`
- **Database**: Accessible only to the backend (via `DATABASE_URL`)

---

## ⚙️ Environment Variables Explained

### Backend Environment Variables:
- `DATABASE_URL` - Automatically set by Render, connects to your PostgreSQL database
- `FLASK_ENV` - Set to "production" for optimal performance
- `CORS_ORIGINS` - Allows the frontend dashboard to communicate with the API

### Frontend Environment Variables:
- `NEXT_PUBLIC_API_URL` - Points to your backend API
- `NODE_ENV` - Set to "production" for optimal build

---

## 🔧 If You Need to Modify

### Changing Service Names
If you want different service names (URLs), edit these lines:
```yaml
name: betting-api        # Change to your-api-name
name: betting-dashboard  # Change to your-dashboard-name
```

Then update the corresponding URLs in environment variables.

### Changing Region
To use a different region, change:
```yaml
region: oregon  # Options: oregon, ohio, virginia, frankfurt, singapore
```

### Changing Database Name
Edit these lines in the database section:
```yaml
databaseName: betting_db  # Your database name
user: betting_user       # Your database username
```

---

## 🆓 Free Tier Limits

Render.com free tier includes:
- ✅ 750 hours/month for web services (enough for 1 service running 24/7)
- ✅ Free PostgreSQL database with 90-day expiration (data preserved)
- ✅ Automatic HTTPS certificates
- ⚠️ Services may spin down after 15 minutes of inactivity (takes ~30 seconds to wake up)

---

## 📞 Need Help?

If you encounter issues:
1. Check the Render.com dashboard logs
2. Verify all environment variables are set correctly
3. Make sure your repository contains both `betting_backend/` and `betting_dashboard/` directories
4. Ensure the `render.yaml` file is at the root of your repository

---

## ✨ Next Steps After Deployment

1. Visit your dashboard URL: `https://betting-dashboard.onrender.com`
2. Test the backend API health: `https://betting-api.onrender.com/api/health`
3. Monitor logs in the Render.com dashboard
4. Set up any additional environment variables if needed

---

**File Location**: `/home/ubuntu/render.yaml`
**Created**: October 19, 2025
**Status**: ✅ Ready for deployment
