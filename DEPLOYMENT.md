# Imperial Studio - Deployment Guide

This guide covers deploying the Imperial Studio website to various hosting platforms.

## Pre-Deployment Checklist

- [ ] All environment variables configured
- [ ] Database migrations completed (`pnpm db:push`)
- [ ] Build tested locally (`pnpm build`)
- [ ] Stripe API keys configured (if using payments)
- [ ] Logo and branding updated
- [ ] Content added (services, portfolio, blog posts)
- [ ] All tests passing

## GitHub Pages Deployment

### Option 1: Static Export (Frontend Only)

If you only need to deploy the frontend without backend functionality:

1. **Build the frontend**
   ```bash
   pnpm build
   ```

2. **Create a GitHub repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/imperial-studio.git
   git push -u origin main
   ```

3. **Configure GitHub Pages**
   - Go to repository Settings
   - Navigate to Pages
   - Select "Deploy from a branch"
   - Choose `main` branch and `/dist` folder
   - Click Save

4. **Enable GitHub Actions**
   - Create `.github/workflows/deploy.yml`:
     ```yaml
     name: Deploy to GitHub Pages
     
     on:
       push:
         branches: [main]
     
     jobs:
       build:
         runs-on: ubuntu-latest
         steps:
           - uses: actions/checkout@v3
           - uses: pnpm/action-setup@v2
           - uses: actions/setup-node@v3
             with:
               node-version: '18'
               cache: 'pnpm'
           - run: pnpm install
           - run: pnpm build
           - uses: actions/upload-pages-artifact@v2
             with:
               path: './dist'
       
       deploy:
         needs: build
         runs-on: ubuntu-latest
         permissions:
           pages: write
           id-token: write
         environment:
           name: github-pages
           url: ${{ steps.deployment.outputs.page_url }}
         steps:
           - uses: actions/deploy-pages@v2
             id: deployment
     ```

5. **Push to GitHub**
   ```bash
   git push origin main
   ```

Your site will be available at `https://yourusername.github.io/imperial-studio/`

### Option 2: Full-Stack Deployment (With Backend)

For full functionality including bookings, payments, and admin features, you'll need a backend server:

#### Recommended Platforms:
- **Vercel** - Easy Node.js deployment with automatic scaling
- **Railway** - Full-stack hosting with database
- **Render** - Simple deployment with free tier
- **Heroku** - Traditional Node.js hosting
- **DigitalOcean** - VPS with full control

#### Deployment Steps (Example: Vercel):

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```

3. **Configure Environment Variables**
   - Go to Vercel Dashboard
   - Select your project
   - Settings → Environment Variables
   - Add all required variables:
     - `DATABASE_URL`
     - `JWT_SECRET`
     - `VITE_APP_ID`
     - `VITE_OAUTH_PORTAL_URL`
     - `STRIPE_SECRET_KEY` (if using payments)
     - `VITE_STRIPE_PUBLISHABLE_KEY` (if using payments)

4. **Deploy**
   ```bash
   vercel --prod
   ```

## Docker Deployment

### Create a Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package.json pnpm-lock.yaml ./

# Install dependencies
RUN npm install -g pnpm && pnpm install --frozen-lockfile

# Copy source code
COPY . .

# Build
RUN pnpm build

# Expose port
EXPOSE 3000

# Start server
CMD ["pnpm", "start"]
```

### Build and Run

```bash
docker build -t imperial-studio .
docker run -p 3000:3000 \
  -e DATABASE_URL=mysql://... \
  -e JWT_SECRET=... \
  imperial-studio
```

## Environment Variables

### Required for All Deployments
```
VITE_APP_TITLE=Imperial Studio
VITE_APP_LOGO=https://your-domain.com/logo.svg
DATABASE_URL=mysql://user:password@host:3306/imperial_studio
JWT_SECRET=your_secure_random_string
VITE_APP_ID=your_oauth_app_id
VITE_OAUTH_PORTAL_URL=https://api.manus.im
```

### Optional - Stripe Integration
```
STRIPE_SECRET_KEY=sk_test_...
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

### Optional - Analytics
```
VITE_ANALYTICS_ENDPOINT=https://your-analytics.com
VITE_ANALYTICS_WEBSITE_ID=your_website_id
```

## Database Setup

### MySQL/TiDB

1. **Create database**
   ```sql
   CREATE DATABASE imperial_studio;
   ```

2. **Run migrations**
   ```bash
   pnpm db:push
   ```

3. **Verify tables**
   ```sql
   SHOW TABLES;
   ```

### Cloud Database Options
- **PlanetScale** - MySQL-compatible serverless database
- **Supabase** - PostgreSQL with managed hosting
- **MongoDB Atlas** - NoSQL option (requires schema adaptation)
- **AWS RDS** - Managed MySQL/PostgreSQL

## SSL/HTTPS

Most modern hosting platforms automatically provide SSL certificates. If self-hosting:

### Using Let's Encrypt with Nginx
```bash
sudo apt-get install certbot python3-certbot-nginx
sudo certbot certonly --nginx -d yourdomain.com
```

### Configure Nginx
```nginx
server {
    listen 443 ssl http2;
    server_name yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## Domain Configuration

### Point Domain to Your Hosting

1. **GitHub Pages**
   - Add `CNAME` file to repository root with your domain
   - Update DNS records to point to GitHub Pages servers

2. **Other Platforms**
   - Update DNS A records to point to your server IP
   - Or use CNAME to point to platform's domain

### DNS Records Example
```
Type    Name    Value
A       @       your.server.ip
CNAME   www     yourdomain.com
```

## Monitoring & Maintenance

### Health Checks
```bash
# Check API health
curl https://yourdomain.com/api/health

# Check database connection
curl https://yourdomain.com/api/db-check
```

### Logs
- **Vercel**: Dashboard → Logs
- **Railway**: Dashboard → Logs
- **Self-hosted**: Check application logs in `/var/log/`

### Backups
- **Database**: Set up automated backups with your database provider
- **Files**: Use S3 or similar for file storage backups
- **Code**: GitHub automatically backs up your repository

## Performance Optimization

### Frontend
- Enable gzip compression
- Minify CSS and JavaScript
- Optimize images
- Use CDN for static assets

### Backend
- Enable database query caching
- Use connection pooling
- Implement rate limiting
- Monitor slow queries

### Nginx Configuration
```nginx
gzip on;
gzip_types text/plain text/css application/json application/javascript;
gzip_min_length 1000;

# Cache static assets
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

## Troubleshooting

### Build Failures
```bash
# Clear cache and rebuild
rm -rf node_modules .pnpm-store dist
pnpm install
pnpm build
```

### Database Connection Errors
- Verify DATABASE_URL format
- Check database is running and accessible
- Ensure firewall allows connections
- Test connection: `mysql -u user -p -h host database_name`

### OAuth Issues
- Verify callback URL matches deployment domain
- Check VITE_APP_ID and VITE_OAUTH_PORTAL_URL
- Clear browser cookies and try again

### Payment Processing Issues
- Verify Stripe keys are correct
- Check webhook endpoint is publicly accessible
- Review Stripe Dashboard for failed events

## Rollback Procedure

### If Deployment Fails

1. **GitHub Pages**
   ```bash
   git revert HEAD
   git push origin main
   ```

2. **Vercel**
   - Go to Deployments
   - Click "Promote to Production" on previous version

3. **Manual Rollback**
   ```bash
   git checkout previous-commit-hash
   pnpm build
   # Redeploy
   ```

## Post-Deployment

1. **Test all features**
   - Create a test booking
   - Test payment processing
   - Verify email notifications
   - Check admin dashboard

2. **Monitor performance**
   - Check page load times
   - Monitor server resources
   - Review error logs

3. **Set up alerts**
   - Configure uptime monitoring
   - Set up error tracking
   - Monitor payment failures

4. **Schedule maintenance**
   - Regular database backups
   - Security updates
   - Performance optimization

## Support

For deployment issues:
1. Check platform-specific documentation
2. Review application logs
3. Verify environment variables
4. Test locally before deploying changes

---

**Last Updated**: June 2024
