# Imperial Studio - Professional Photography & Media Agency Website

A full-stack web application for photography and media services agencies, featuring bookings, e-commerce, client management, employee management, project tracking, portfolio gallery, and blog.

## Features

### Core Functionality
- **Photography Bookings System** - Multi-step booking form with date/time selection and service customization
- **E-Commerce Shop** - Product catalog with frames, prints, and photography art with shopping cart
- **Portfolio Gallery** - Showcase work with category filtering and responsive grid layout
- **Blog Platform** - Content management with search, categories, and comments
- **Client Dashboard** - Personalized dashboard for clients to manage bookings and orders
- **Employee Dashboard** - Task management and project tracking for team members
- **Admin Dashboard** - Comprehensive management interface for all operations
- **Payment Processing** - Stripe integration for secure payments (requires API keys)
- **Authentication** - OAuth-based user authentication with role-based access control

### Technical Stack
- **Frontend**: React 19, Tailwind CSS 4, TypeScript
- **Backend**: Express.js, tRPC 11, Node.js
- **Database**: MySQL/TiDB with Drizzle ORM
- **Authentication**: Manus OAuth
- **Styling**: Tailwind CSS with custom OKLCH color palette
- **UI Components**: shadcn/ui

## Project Structure

```
imperial_studio/
├── client/                 # React frontend application
│   ├── public/            # Static assets
│   ├── src/
│   │   ├── pages/         # Page components
│   │   ├── components/    # Reusable UI components
│   │   ├── lib/           # Utilities and helpers
│   │   ├── contexts/      # React contexts
│   │   ├── App.tsx        # Main app routing
│   │   └── index.css      # Global styles
│   └── index.html         # HTML entry point
├── server/                # Express backend
│   ├── routers.ts         # tRPC procedure definitions
│   ├── db.ts              # Database query helpers
│   └── _core/             # Core infrastructure
├── drizzle/               # Database schema and migrations
│   └── schema.ts          # Table definitions
├── shared/                # Shared types and constants
└── storage/               # S3 file storage helpers
```

## Getting Started

### Prerequisites
- Node.js 18+ and pnpm
- MySQL/TiDB database
- Manus OAuth credentials (provided by platform)

### Installation

1. **Clone and install dependencies**
   ```bash
   cd imperial_studio
   pnpm install
   ```

2. **Set up environment variables**
   - The platform automatically injects required environment variables
   - For local development, create a `.env.local` file with:
     ```
     DATABASE_URL=mysql://user:password@localhost/imperial_studio
     JWT_SECRET=your_secret_key
     VITE_APP_ID=your_app_id
     VITE_OAUTH_PORTAL_URL=https://oauth.manus.im
     ```

3. **Initialize the database**
   ```bash
   pnpm db:push
   ```

4. **Start the development server**
   ```bash
   pnpm dev
   ```

   The app will be available at `http://localhost:3000`

## Database Schema

The application includes 18 comprehensive tables:

| Table | Purpose |
|-------|---------|
| `users` | User accounts with authentication |
| `employees` | Employee profiles and specializations |
| `clients` | Client company information |
| `services` | Photography and media services |
| `bookings` | Service bookings and scheduling |
| `projects` | Client projects and tracking |
| `projectTasks` | Tasks within projects |
| `portfolioItems` | Portfolio gallery items |
| `blogPosts` | Blog articles and content |
| `blogComments` | Blog post comments |
| `shopProducts` | E-commerce product catalog |
| `cartItems` | Shopping cart items |
| `orders` | Customer orders |
| `orderItems` | Items within orders |
| `invoices` | Invoice records |
| `payments` | Payment transactions |
| `messages` | User-to-user messaging |
| `notifications` | User notifications |

## Key Pages

### Public Pages
- **Home** (`/`) - Landing page with services, portfolio preview, shop, and blog
- **Portfolio** (`/portfolio`) - Full gallery with category filtering
- **Shop** (`/shop`) - E-commerce product listing
- **Blog** (`/blog`) - Blog articles with search and filtering
- **Booking** (`/booking`) - Multi-step booking form

### Authenticated Pages
- **Dashboard** (`/dashboard`) - Role-based dashboard for admin, employee, and client
  - Admin: Manage bookings, projects, team, analytics
  - Employee: View assignments, manage tasks
  - Client: View bookings, orders, invoices

## API Endpoints

All API endpoints are defined as tRPC procedures under `/api/trpc`. Key routers:

- `auth.*` - Authentication (login, logout, profile)
- `employee.*` - Employee management
- `clientProfile.*` - Client profile management
- `service.*` - Service management
- `booking.*` - Booking operations
- `project.*` - Project management
- `portfolio.*` - Portfolio management
- `blog.*` - Blog management
- `shop.*` - Shop product management
- `cart.*` - Shopping cart operations
- `order.*` - Order management
- `invoice.*` - Invoice management
- `payment.*` - Payment processing
- `message.*` - Messaging
- `notification.*` - Notifications

## Styling & Design

### Color Palette
- **Primary**: Deep Purple/Indigo (`oklch(0.35 0.15 280)`)
- **Secondary**: Medium Purple (`oklch(0.6 0.15 280)`)
- **Accent**: Warm Orange (`oklch(0.7 0.18 25)`)
- **Background**: Clean White (light mode) / Dark Navy (dark mode)

### Theme
The application uses a light theme by default. To enable dark mode switching, uncomment the `switchable` prop in `App.tsx`:

```tsx
<ThemeProvider defaultTheme="light" switchable>
```

## Payment Integration (Stripe)

### Setup
1. Create a Stripe account at https://stripe.com
2. Obtain your API keys from the Stripe Dashboard
3. Navigate to **Settings → Payment** in the management UI
4. Enter your **Stripe Secret Key** and **Stripe Publishable Key**

### Testing
- Use card number: `4242 4242 4242 4242`
- Any future expiry date
- Any 3-digit CVC

### Implementation
The Stripe integration includes:
- Checkout session creation
- Webhook event handling
- Payment status tracking
- Invoice generation

## Deployment

### GitHub Pages Deployment

The website is ready to be deployed to GitHub Pages. Follow these steps:

1. **Create a GitHub repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/imperial-studio.git
   git push -u origin main
   ```

2. **Configure GitHub Pages**
   - Go to your repository settings
   - Navigate to Pages
   - Select "Deploy from a branch"
   - Choose `main` branch and `/root` folder

3. **Build for production**
   ```bash
   pnpm build
   ```

4. **Deploy**
   - Push to GitHub and GitHub Actions will automatically build and deploy

### Environment Variables for Production
Update the following in your deployment platform settings:
- `VITE_APP_TITLE` - Your agency name
- `VITE_APP_LOGO` - Logo URL
- `DATABASE_URL` - Production database URL
- `STRIPE_SECRET_KEY` - Production Stripe key
- `VITE_STRIPE_PUBLISHABLE_KEY` - Production Stripe publishable key

## Customization

### Updating the Logo
1. Replace the logo asset in `client/public/`
2. Update the `APP_LOGO` constant in `client/src/const.ts`:
   ```tsx
   export const APP_LOGO = "/your-logo.svg";
   ```
3. Update the favicon in the Management Dashboard (Settings → General)

### Updating Services
Add or modify services in the admin dashboard. Services are stored in the `services` table and displayed on the home page and booking form.

### Adding Portfolio Items
1. Navigate to the admin dashboard
2. Go to Portfolio management
3. Add new items with images, category, and description

### Creating Blog Posts
1. Go to Blog management in the admin dashboard
2. Create new posts with title, content, featured image, and categories
3. Publish posts to make them visible on the public blog

## Development Workflow

### Adding a New Feature

1. **Update the database schema** in `drizzle/schema.ts`
2. **Run migrations**
   ```bash
   pnpm db:push
   ```
3. **Add query helpers** in `server/db.ts`
4. **Create tRPC procedures** in `server/routers.ts`
5. **Build the UI** in `client/src/pages/` or `client/src/components/`
6. **Connect to the API** using `trpc.*.useQuery()` or `trpc.*.useMutation()`

### Running Tests
```bash
pnpm test
```

### Building for Production
```bash
pnpm build
```

## Troubleshooting

### Database Connection Issues
- Verify `DATABASE_URL` is correctly set
- Check that your database is running and accessible
- Review database logs for connection errors

### Authentication Issues
- Ensure OAuth credentials are correctly configured
- Check that the callback URL matches your deployment domain
- Clear browser cookies and try logging in again

### Payment Processing Issues
- Verify Stripe API keys are correctly entered in Settings → Payment
- Check Stripe Dashboard → Developers → Webhooks for event delivery
- Ensure webhook endpoint is publicly accessible

### Build Errors
- Clear node_modules and reinstall: `pnpm install`
- Clear Vite cache: `rm -rf .vite`
- Rebuild database migrations: `pnpm db:push`

## Performance Optimization

- **Image Optimization**: Use optimized image formats and sizes for portfolio items
- **Caching**: Leverage browser caching for static assets
- **Database Indexing**: Ensure proper indexes on frequently queried columns
- **Code Splitting**: Routes are automatically code-split by Vite

## Security

- **Authentication**: OAuth-based authentication with secure session cookies
- **Authorization**: Role-based access control (admin, employee, client, user)
- **Data Protection**: All sensitive data is encrypted in transit (HTTPS)
- **SQL Injection Prevention**: Drizzle ORM prevents SQL injection
- **CSRF Protection**: Built-in CSRF protection via secure cookies

## Support & Resources

- **Manus Documentation**: https://docs.manus.im
- **React Documentation**: https://react.dev
- **Tailwind CSS**: https://tailwindcss.com
- **Stripe Documentation**: https://stripe.com/docs
- **Drizzle ORM**: https://orm.drizzle.team

## License

This project is provided as a template for photography and media agencies. Customize and deploy as needed.

## Contact

For support or questions about this template, please contact the development team.

---

**Last Updated**: June 2024
**Version**: 1.0.0
