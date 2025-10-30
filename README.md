# Prrk - Production-Ready Parking Reservation System

A full-stack Next.js application for managing online car parking reservations with role-based access control, real-time availability tracking, and rotating QR codes for secure entry/exit.

## Features

- **Secure Authentication**: JWT-based auth with bcrypt password hashing and role-code validation
- **Role-Based Access Control**: Separate dashboards for Users, Admins, and Employees
- **Real-Time Availability**: Live parking spot availability checking to prevent double-bookings
- **Rotating QR Codes**: HMAC-SHA256 tokens that rotate every minute with ±1 minute verification tolerance
- **Booking Management**: Complete booking lifecycle with cancellation penalties and cost calculations
- **Admin Dashboard**: System-wide metrics, revenue tracking, and occupancy monitoring
- **Employee Dashboard**: Parking lot status and activity monitoring
- **MongoDB Integration**: Mongoose models for users, parking lots, and bookings

## Tech Stack

- **Frontend**: Next.js 16, React 19, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, Node.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens) with HTTP-only cookies
- **Security**: bcrypt for password hashing, HMAC-SHA256 for QR tokens
- **Deployment**: Vercel

## Project Structure

\`\`\`
prrk-parking-system/
├── app/
│   ├── (user)/                 # User role routes
│   │   ├── dashboard/
│   │   └── layout.tsx
│   ├── (admin)/                # Admin role routes
│   │   ├── dashboard/
│   │   └── layout.tsx
│   ├── (employee)/             # Employee role routes
│   │   ├── dashboard/
│   │   └── layout.tsx
│   ├── api/
│   │   ├── auth/               # Authentication endpoints
│   │   │   ├── register/
│   │   │   ├── login/
│   │   │   ├── logout/
│   │   │   └── me/
│   │   ├── bookings/           # Booking endpoints
│   │   │   ├── create/
│   │   │   ├── [id]/qr/
│   │   │   ├── user/
│   │   │   └── [id]/cancel/
│   │   └── admin/              # Admin endpoints
│   │       └── stats/
│   ├── login/
│   ├── register/
│   ├── layout.tsx
│   ├── globals.css
│   └── page.tsx
├── lib/
│   ├── mongodb.ts              # MongoDB connection
│   ├── auth.ts                 # Auth utilities
│   ├── qr-token.ts             # QR token generation
│   ├── middleware-utils.ts     # Middleware helpers
│   ├── models/
│   │   ├── user.ts
│   │   ├── parking-lot.ts
│   │   └── booking.ts
│   └── types.ts
├── contexts/
│   ├── auth-context.tsx
│   └── booking-context.tsx
├── components/
│   ├── navigation.tsx
│   ├── booking-card.tsx
│   └── ui/                     # shadcn/ui components
├── middleware.ts               # Route protection middleware
├── package.json
├── tsconfig.json
├── next.config.mjs
└── README.md
\`\`\`

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- MongoDB Atlas account (free tier available)
- Vercel account (for deployment)

### Local Setup

1. **Clone the repository**
   \`\`\`bash
   git clone <your-repo-url>
   cd prrk-parking-system
   \`\`\`

2. **Install dependencies**
   \`\`\`bash
   npm install
   \`\`\`

3. **Create `.env.local` file**
   \`\`\`bash
   cp .env.example .env.local
   \`\`\`

4. **Configure environment variables**
   Edit `.env.local` with your values:
   \`\`\`env
   # MongoDB Connection
   MONGODB_URI="mongodb+srv://<username>:<password>@cluster.mongodb.net/prrk?retryWrites=true&w=majority"

   # JWT Configuration
   JWT_SECRET="your_super_secret_jwt_key_min_32_chars"
   JWT_EXPIRY="7d"

   # QR Token Configuration
   QR_SECRET="your_super_secret_qr_key_min_32_chars"

   # Role Codes (for registration validation)
   ADMIN_ROLE_CODE="1000"
   EMPLOYEE_ROLE_CODE="2000"
   USER_ROLE_CODE="0"

   # Application URL
   NEXT_PUBLIC_APP_URL="http://localhost:3000"
   \`\`\`

5. **Run the development server**
   \`\`\`bash
   npm run dev
   \`\`\`

6. **Open in browser**
   Navigate to `http://localhost:3000`

## Environment Variables Reference

| Variable | Description | Example |
|----------|-------------|---------|
| `MONGODB_URI` | MongoDB connection string | `mongodb+srv://user:pass@cluster.mongodb.net/prrk` |
| `JWT_SECRET` | Secret key for JWT signing (min 32 chars) | `your_secret_key_here` |
| `JWT_EXPIRY` | JWT token expiration time | `7d` |
| `QR_SECRET` | Secret key for QR token generation (min 32 chars) | `your_qr_secret_here` |
| `ADMIN_ROLE_CODE` | Code for admin registration | `1000` |
| `EMPLOYEE_ROLE_CODE` | Code for employee registration | `2000` |
| `USER_ROLE_CODE` | Code for user registration | `0` |
| `NEXT_PUBLIC_APP_URL` | Application URL (public) | `http://localhost:3000` |

## MongoDB Setup

1. **Create MongoDB Atlas Account**
   - Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
   - Sign up for a free account
   - Create a new project

2. **Create a Cluster**
   - Click "Create a Deployment"
   - Choose "M0 Free" tier
   - Select your region
   - Create cluster

3. **Get Connection String**
   - Click "Connect" on your cluster
   - Choose "Drivers"
   - Copy the connection string
   - Replace `<username>`, `<password>`, and `<dbname>` with your credentials

4. **Initialize Database**
   - The Mongoose models will automatically create collections on first use
   - No manual schema setup required

## Default Role Codes & Test Credentials

### Registration Role Codes
- **Admin**: `1000` - Full system access, analytics, user management
- **Employee**: `2000` - Parking lot monitoring, activity tracking
- **User**: `0` - Booking creation, QR code access

### Sample Test Users

After running the app, you can register with these role codes:

\`\`\`
Admin Account:
- Email: admin@prrk.com
- Password: Admin@123
- Role Code: 1000

Employee Account:
- Email: employee@prrk.com
- Password: Employee@123
- Role Code: 2000

User Account:
- Email: user@prrk.com
- Password: User@123
- Role Code: 0
\`\`\`

## Deployment to Vercel

### Step 1: Push to GitHub

\`\`\`bash
git add .
git commit -m "Initial commit: Prrk parking system"
git push origin main
\`\`\`

### Step 2: Connect to Vercel

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click "Add New..." → "Project"
3. Import your GitHub repository
4. Select the project and click "Import"

### Step 3: Add Environment Variables

1. In Vercel project settings, go to "Settings" → "Environment Variables"
2. Add all variables from `.env.local`:
   - `MONGODB_URI`
   - `JWT_SECRET`
   - `JWT_EXPIRY`
   - `QR_SECRET`
   - `ADMIN_ROLE_CODE`
   - `EMPLOYEE_ROLE_CODE`
   - `USER_ROLE_CODE`
   - `NEXT_PUBLIC_APP_URL` (set to your Vercel domain)

3. Click "Save"

### Step 4: Deploy

1. Click "Deploy"
2. Wait for build to complete (2-5 minutes)
3. Your app is live at `https://your-project.vercel.app`

### Step 5: Verify Deployment

- Visit your Vercel URL
- Test login with sample credentials
- Create a test booking
- Verify QR code generation

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register new user with role code
- `POST /api/auth/login` - Login and receive JWT token
- `POST /api/auth/logout` - Logout and clear token
- `GET /api/auth/me` - Get current user info

### Bookings

- `POST /api/bookings/create` - Create new booking
- `GET /api/bookings/user` - Get user's bookings
- `GET /api/bookings/[id]/qr` - Get rotating QR code for booking
- `POST /api/bookings/[id]/cancel` - Cancel booking with penalty

### Admin

- `GET /api/admin/stats` - Get system statistics

## QR Code System

### How It Works

1. **Token Generation**: HMAC-SHA256 algorithm generates a unique token based on:
   - Booking ID
   - Current minute (time window)
   - QR_SECRET key

2. **Rotation**: Token automatically rotates every minute
   - Current minute token is valid
   - Previous minute token is valid (±1 min tolerance)
   - Older tokens are rejected

3. **Verification**: Gate systems verify tokens by:
   - Extracting booking ID from token
   - Checking if token matches current or previous minute
   - Allowing entry/exit if valid

### Example QR Code Flow

\`\`\`
Minute 1: Token A generated
Minute 2: Token B generated (Token A still valid for 1 more minute)
Minute 3: Token C generated (Token B still valid for 1 more minute)
\`\`\`

## Troubleshooting

### MongoDB Connection Error

**Error**: `MongooseError: Cannot connect to MongoDB`

**Solution**:
1. Verify `MONGODB_URI` is correct
2. Check MongoDB Atlas IP whitelist includes your IP
3. Ensure username/password are URL-encoded
4. Test connection string in MongoDB Compass

### JWT Token Expired

**Error**: `Unauthorized: Token expired`

**Solution**:
1. Clear browser cookies
2. Log out and log back in
3. Check `JWT_EXPIRY` setting (default: 7 days)

### QR Code Not Generating

**Error**: `Failed to generate QR code`

**Solution**:
1. Verify `QR_SECRET` is set and at least 32 characters
2. Check booking exists in database
3. Ensure user is authenticated
4. Check browser console for detailed error

### Role Code Invalid

**Error**: `Invalid role code`

**Solution**:
1. Verify role code matches environment variable
2. Check for typos in role code
3. Ensure role code is numeric
4. Verify user role is active in database

### Vercel Deployment Fails

**Error**: `Build failed` or `Function timeout`

**Solution**:
1. Check all environment variables are set
2. Verify MongoDB connection works
3. Check build logs in Vercel dashboard
4. Ensure Node.js version is 18+
5. Try redeploying with "Redeploy" button

## Performance Optimization

### Database Indexing

Mongoose automatically creates indexes for:
- User email (unique)
- Booking user_id and date range
- Parking spot availability

### Caching Strategy

- QR tokens cached in memory (1 minute TTL)
- User sessions cached in JWT (7 days)
- Availability data refreshed on each booking request

### API Rate Limiting

Consider adding rate limiting for production:
- Login attempts: 5 per minute
- Booking creation: 10 per hour
- QR generation: 60 per minute

## Security Best Practices

1. **Environment Variables**: Never commit `.env.local` to git
2. **JWT Secret**: Use strong, random 32+ character strings
3. **HTTPS**: Always use HTTPS in production (Vercel handles this)
4. **CORS**: Configure CORS for your domain only
5. **Input Validation**: All inputs validated server-side
6. **Password Hashing**: bcrypt with 10 salt rounds
7. **SQL Injection**: Protected by Mongoose ODM
8. **XSS Protection**: React automatically escapes content

## Next Steps & Enhancements

### Phase 2: Payments Integration
- Add Stripe integration for paid bookings
- Implement subscription plans
- Add invoice generation

### Phase 3: Notifications
- Email reminders before booking time
- SMS alerts for overstayed vehicles
- Push notifications for status updates

### Phase 4: Advanced Features
- Real-time parking updates with Socket.io
- Google Maps integration for location display
- Automated penalty enforcement
- Vehicle recognition with license plates

### Phase 5: Testing & Monitoring
- Unit tests with Jest
- Integration tests with Supertest
- E2E tests with Playwright
- Error tracking with Sentry
- Performance monitoring with Vercel Analytics

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing issues for solutions
- Review troubleshooting section above

## Deployment Checklist

Before going to production:

- [ ] All environment variables configured
- [ ] MongoDB Atlas cluster created and accessible
- [ ] JWT_SECRET and QR_SECRET are strong (32+ chars)
- [ ] Role codes configured correctly
- [ ] Test all three user roles (Admin, Employee, User)
- [ ] Test booking creation and QR generation
- [ ] Test cancellation with penalty calculation
- [ ] Verify email notifications (if implemented)
- [ ] Set up error monitoring (Sentry)
- [ ] Configure backup strategy for MongoDB
- [ ] Set up monitoring and alerts
- [ ] Document any custom configurations

---

**Built with ❤️ using Next.js, MongoDB, and Vercel**

Last updated: October 2025
