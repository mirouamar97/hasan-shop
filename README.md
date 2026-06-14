# Hasan Shop - Modern E-Commerce Platform

A production-ready, fully-featured e-commerce platform designed for the Algerian market. Built with modern technologies, comprehensive security features, and a responsive mobile-first design.

## 🚀 Features

### Frontend
- ✅ Modern responsive design (Mobile-first)
- ✅ Home page with hero and featured products
- ✅ Product catalog with advanced filtering
- ✅ Product search functionality
- ✅ Product categories and subcategories
- ✅ Detailed product pages
- ✅ Shopping cart management
- ✅ Secure checkout process
- ✅ FAQ section
- ✅ About Us page
- ✅ Contact page
- ✅ Dark/Light theme toggle
- ✅ Social media integration (WhatsApp, Instagram, Facebook, TikTok)

### Products
- ✅ Multiple images per product with gallery slider
- ✅ Product variations (size, color, etc.)
- ✅ Real-time discount system
- ✅ Synchronized countdown timers
- ✅ Related products recommendations
- ✅ Best sellers section
- ✅ Customer reviews and ratings
- ✅ Product comparison

### Authentication & User Management
- ✅ Secure user registration
- ✅ JWT-based authentication
- ✅ Password reset via email
- ✅ User profile management
- ✅ Order history tracking

### Admin Dashboard
- ✅ Sales analytics with charts
- ✅ Order management system
- ✅ Customer management
- ✅ Product management with bulk upload
- ✅ Coupon/Discount management
- ✅ Comprehensive audit logs
- ✅ Backup system
- ✅ Real-time statistics

### Security
- ✅ HTTPS/SSL support
- ✅ Helmet security headers
- ✅ CSRF protection
- ✅ XSS prevention
- ✅ Input validation and sanitization
- ✅ Secure file upload with validation
- ✅ Rate limiting
- ✅ SQL injection prevention
- ✅ Password hashing (bcrypt)
- ✅ JWT token management

## 📋 Tech Stack

### Frontend
- **Framework**: React 18.x with TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit
- **HTTP Client**: Axios
- **UI Components**: Radix UI + Headless UI
- **Charts**: Chart.js & React-Chartjs-2
- **Image Gallery**: Swiper.js
- **Form Handling**: React Hook Form + Zod
- **Icons**: Heroicons & React Icons
- **Notifications**: React Toastify

### Backend
- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Database**: PostgreSQL 14+
- **ORM**: Sequelize
- **Authentication**: JWT (jsonwebtoken)
- **Password Hashing**: bcrypt
- **Email Service**: Nodemailer
- **File Upload**: Multer with validation
- **Validation**: Joi
- **Security**: Helmet, cors, express-rate-limit
- **Logging**: Winston
- **Testing**: Jest & Supertest

### DevOps & Deployment
- **Containerization**: Docker & Docker Compose
- **Package Manager**: npm
- **Version Control**: Git
- **CI/CD**: GitHub Actions ready
- **Deployment Platforms**: Render, Railway, VPS

## 📁 Project Structure

```
hasan-shop/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   ├── hooks/
│   │   ├── utils/
│   │   ├── styles/
│   │   └── App.tsx
│   ├── package.json
│   └── tsconfig.json
├── backend/
│   ├── src/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── config/
│   │   ├── scripts/
│   │   └── app.ts
│   ├── migrations/
│   ├── seeders/
│   ├── tests/
│   ├── package.json
│   └── tsconfig.json
├── docker-compose.yml
├── Dockerfile.backend
├── Dockerfile.frontend
└── .env.example
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- npm or yarn
- Docker (optional)

### Installation

#### Option 1: Docker (Recommended)

```bash
# Clone the repository
git clone https://github.com/mirouamar97/hasan-shop.git
cd hasan-shop

# Create .env file
cp .env.example .env

# Update .env with your configuration
# Run with Docker
docker-compose up -d

# Access the application
# Frontend: http://localhost:3000
# Backend: http://localhost:5000
# Admin: http://localhost:3000/admin
```

#### Option 2: Manual Installation

```bash
# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Set up environment variables
cp ../.env.example ../.env

# Create PostgreSQL database
createdb hasan_shop

# Run migrations
cd ../backend
npm run migrate

# Seed database (optional)
npm run seed

# Start backend (development)
npm run dev

# Start frontend (development)
cd ../frontend
npm start
```

## 🔧 Environment Variables

Create a `.env` file in the root directory:

```env
# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=hasan_shop
DB_USER=postgres
DB_PASSWORD=your_password

# JWT
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=7d

# Email
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password

# AWS S3 (for image uploads)
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_REGION=us-east-1
AWS_S3_BUCKET=hasan-shop

# Application
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
BACKEND_URL=http://localhost:5000

# WhatsApp Business API (optional)
WHATSAPP_BUSINESS_ACCOUNT_ID=your_account_id
WHATSAPP_PHONE_NUMBER_ID=your_phone_number_id
WHATSAPP_API_TOKEN=your_api_token
```

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh-token` - Refresh JWT token
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password` - Reset password

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product details
- `GET /api/products/search?q=query` - Search products
- `GET /api/categories` - Get all categories
- `POST /api/products/:id/reviews` - Add product review

### Cart
- `GET /api/cart` - Get user cart
- `POST /api/cart/items` - Add item to cart
- `PUT /api/cart/items/:itemId` - Update cart item
- `DELETE /api/cart/items/:itemId` - Remove from cart
- `DELETE /api/cart` - Clear cart

### Orders
- `POST /api/orders` - Create order
- `GET /api/orders` - Get user orders
- `GET /api/orders/:id` - Get order details
- `PUT /api/orders/:id` - Update order status

### Admin
- `GET /api/admin/dashboard` - Dashboard statistics
- `GET /api/admin/analytics` - Sales analytics
- `GET /api/admin/products` - Product management
- `GET /api/admin/orders` - Order management
- `GET /api/admin/customers` - Customer management
- `GET /api/admin/audit-logs` - Audit logs

## 🔒 Security Features

- **HTTPS/SSL**: All connections encrypted
- **Helmet**: Security headers protection
- **CSRF**: Cross-site request forgery prevention
- **XSS**: Cross-site scripting prevention
- **SQL Injection**: Parameterized queries
- **Rate Limiting**: API endpoint rate limiting
- **Password Security**: Bcrypt hashing with salt
- **JWT Tokens**: Secure authentication
- **File Upload Validation**: MIME type and size validation
- **Input Sanitization**: All user inputs sanitized

## 📊 Database Schema

The database includes the following main tables:
- **users** - Customer accounts
- **products** - Product catalog
- **product_images** - Multiple images per product
- **categories** - Product categories
- **variations** - Product variations (size, color, etc.)
- **cart_items** - Shopping cart
- **orders** - Customer orders
- **order_items** - Order line items
- **reviews** - Product reviews
- **coupons** - Discount codes
- **audit_logs** - System audit trail
- **backups** - Database backups

## 🧪 Testing

```bash
# Run backend tests
cd backend
npm test

# Run with coverage
npm run test:coverage

# Run frontend tests
cd frontend
npm test
```

## 📱 Mobile Responsive

The platform is fully responsive and optimized for:
- ✅ iOS devices
- ✅ Android devices
- ✅ Tablets
- ✅ Desktop browsers
- ✅ Accessibility (WCAG 2.1 AA)

## 🌙 Dark Mode

Full dark/light theme support with:
- Automatic detection of system preference
- Manual toggle in settings
- Persistent user preference

## 📧 Email Integration

- Welcome emails
- Order confirmations
- Password reset links
- Order status updates
- Marketing newsletters

## 🛠️ Development

```bash
# Start development servers
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linting
npm run lint

# Format code
npm run format

# Type checking (frontend)
npm run type-check
```

## 🚢 Deployment

### Render
See `deployment/render.md`

### Railway
See `deployment/railway.md`

### VPS
See `deployment/vps.md`

## 📝 License

MIT License - see LICENSE file for details

## 🤝 Contributing

Contributions are welcome! Please follow the contributing guidelines.

## 📞 Support

For support, email: support@hasanshop.dz

## 🔄 Changelog

See CHANGELOG.md for version history and updates

---

**Built with ❤️ for the Algerian market**

Last Updated: 2024
