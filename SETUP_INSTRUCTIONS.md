# Imperial Studio - Setup Instructions for Downloaded Project

Thank you for downloading the Imperial Studio professional photography agency website template!

## Quick Start Guide

### Step 1: Extract the Project
```bash
unzip imperial_studio.zip
cd imperial_studio
```

### Step 2: Install Dependencies
```bash
# Install pnpm if you don't have it
npm install -g pnpm

# Install project dependencies
pnpm install
```

### Step 3: Set Up Environment Variables
Create a `.env.local` file in the project root:

```env
# Database Configuration
DATABASE_URL=mysql://user:password@localhost:3306/imperial_studio

# Authentication
JWT_SECRET=your_secure_random_string_here

# OAuth Configuration
VITE_APP_ID=your_app_id_here
VITE_OAUTH_PORTAL_URL=https://api.manus.im

# App Configuration
VITE_APP_TITLE=Imperial Studio
VITE_APP_LOGO=https://placehold.co/128x128/E1E7EF/1F2937?text=App

# Optional: Stripe Configuration (after obtaining API keys)
STRIPE_SECRET_KEY=sk_test_your_key_here
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_key_here
```

### Step 4: Initialize Database
```bash
# Create database migrations
pnpm db:push
```

### Step 5: Start Development Server
```bash
pnpm dev
```

The application will be available at `http://localhost:3000`

## Project Structure

```
imperial_studio/
├── client/              # React frontend
│   ├── src/
│   │   ├── pages/      # Page components (Home, Dashboard, Booking, etc.)
│   │   ├── components/ # Reusable UI components
│   │   └── App.tsx     # Main routing
│   └── index.html
├── server/             # Express backend
│   ├── routers.ts      # tRPC API procedures
│   └── db.ts           # Database queries
├── drizzle/            # Database schema
│   └── schema.ts       # Table definitions
├── README.md           # Full documentation
├── DEPLOYMENT.md       # Deployment guide
└── todo.md             # Feature checklist
```

## Key Features Included

✅ **Professional Landing Page** - Hero section, services, portfolio preview, shop, blog
✅ **Booking System** - Multi-step booking form with date/time selection
✅ **E-Commerce Shop** - Product catalog with shopping cart
✅ **Portfolio Gallery** - Category filtering and responsive grid
✅ **Blog Platform** - Article management with search
✅ **Role-Based Dashboards** - Admin, employee, and client views
✅ **Authentication** - OAuth integration with role-based access
✅ **Payment Ready** - Stripe integration (requires API keys)
✅ **Responsive Design** - Mobile-first, fully responsive layout
✅ **Modern UI** - Tailwind CSS with custom color palette

## Customization Guide

### 1. Update Your Branding
- **Logo**: Replace in `client/public/` and update `client/src/const.ts`
- **Colors**: Edit color palette in `client/src/index.css`
- **Title**: Update `VITE_APP_TITLE` in `.env.local`

### 2. Add Your Content
- **Services**: Add via admin dashboard
- **Portfolio**: Upload images and descriptions
- **Blog Posts**: Create articles in blog management
- **Shop Products**: Add frames and photography art

### 3. Configure Payment Processing
1. Create Stripe account at https://stripe.com
2. Get API keys from Stripe Dashboard
3. Add keys to `.env.local`:
   ```
   STRIPE_SECRET_KEY=sk_test_...
   VITE_STRIPE_PUBLISHABLE_KEY=pk_test_...
   ```

## Available Scripts

```bash
# Development
pnpm dev              # Start dev server

# Database
pnpm db:push         # Run migrations
pnpm db:studio       # Open database UI

# Building
pnpm build           # Build for production
pnpm preview         # Preview production build

# Code Quality
pnpm lint            # Run linter
pnpm type-check      # Check TypeScript
```

## Deployment Options

### GitHub Pages (Frontend Only)
```bash
pnpm build
# Push to GitHub and configure Pages in repository settings
```

### Full-Stack Deployment
See `DEPLOYMENT.md` for detailed instructions for:
- Vercel
- Railway
- Render
- Docker
- Self-hosted servers

## Database Setup

### Local MySQL
```bash
# Create database
mysql -u root -p
CREATE DATABASE imperial_studio;
EXIT;

# Run migrations
pnpm db:push
```

### Cloud Databases
- **PlanetScale** - MySQL-compatible serverless
- **Supabase** - PostgreSQL with managed hosting
- **MongoDB Atlas** - NoSQL option
- **AWS RDS** - Managed database service

## Testing

### Test User Roles
The application supports three user roles:
- **Admin**: Full access to all features
- **Employee**: Project and task management
- **Client**: Bookings, orders, and profile management

### Test Payments (Stripe)
Use card number: `4242 4242 4242 4242`
- Any future expiry date
- Any 3-digit CVC

## Troubleshooting

### Port Already in Use
```bash
# Use a different port
PORT=3001 pnpm dev
```

### Database Connection Error
- Verify `DATABASE_URL` is correct
- Ensure MySQL is running
- Check database exists: `mysql -u user -p -e "SHOW DATABASES;"`

### Build Errors
```bash
# Clear cache and reinstall
rm -rf node_modules .pnpm-store
pnpm install
pnpm build
```

### OAuth Issues
- Verify `VITE_APP_ID` is correct
- Check `VITE_OAUTH_PORTAL_URL` matches your OAuth provider
- Clear browser cookies and try again

## Next Steps

1. **Customize Branding** - Update logo, colors, and content
2. **Set Up Database** - Configure your database connection
3. **Add Content** - Upload portfolio, services, and blog posts
4. **Configure Payments** - Add Stripe API keys
5. **Test Features** - Create bookings, orders, and test workflows
6. **Deploy** - Follow DEPLOYMENT.md for your chosen platform

## Documentation

- **README.md** - Complete feature documentation and API reference
- **DEPLOYMENT.md** - Detailed deployment guides for all platforms
- **todo.md** - Feature checklist and development roadmap

## Support Resources

- **React**: https://react.dev
- **Tailwind CSS**: https://tailwindcss.com
- **Stripe**: https://stripe.com/docs
- **Drizzle ORM**: https://orm.drizzle.team
- **tRPC**: https://trpc.io

## License

This template is provided for photography and media agencies. Customize and deploy as needed for your business.

---

**Version**: 1.0.0
**Last Updated**: November 2024

For questions or issues, refer to the comprehensive documentation in README.md and DEPLOYMENT.md.
