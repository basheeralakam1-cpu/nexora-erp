# NEXORA ERP

Enterprise ERP System for Accounting, Money Transfer, Currency Exchange, Inventory Management, and more

## 🌟 Features

- 📊 **Accounting Module** - Chart of Accounts, Journal Entries, GL Management
- 📄 **Invoicing** - Sales & Purchase Invoices with auto-posting to GL
- 📦 **Inventory Management** - Products, Stock Movements, Reorder Levels
- 💰 **Payments & Money Transfers** - Multiple payment methods, multi-currency support
- 📈 **Reports** - Trial Balance, Income Statement, Balance Sheet, Cash Flow
- 👥 **Multi-branch Support** - Centralized management with branch-level access
- 🔐 **Security** - JWT Auth, Role-based Access Control (RBAC), Audit Logging
- 🌍 **Multi-currency** - Real-time exchange rates, automatic conversions
- 📱 **Responsive Design** - Works on desktop, tablet, and mobile
- ⚡ **Real-time Updates** - Socket.IO for live data synchronization

## 🏗️ Tech Stack

### Frontend
- **Next.js 15** - React framework
- **React 18** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Zustand** - State management
- **Socket.IO** - Real-time updates

### Backend
- **NestJS** - Node.js framework
- **PostgreSQL** - Primary database
- **Prisma** - ORM
- **Redis** - Caching & sessions
- **JWT** - Authentication
- **Socket.IO** - Real-time communication

### DevOps & Tools
- **Docker** - Containerization
- **Docker Compose** - Local development
- **TurboRepo** - Monorepo management
- **GitHub Actions** - CI/CD pipeline
- **ESLint & Prettier** - Code quality

## 📋 Prerequisites

- Node.js 20+
- npm 10+
- Docker & Docker Compose (optional, for local development)
- PostgreSQL 15+ (if not using Docker)
- Redis 7+ (if not using Docker)

## 🚀 Quick Start

### Option 1: Using Docker Compose (Recommended)

```bash
# Clone the repository
git clone https://github.com/basheeralakam1-cpu/nexora-erp.git
cd nexora-erp

# Copy environment file
cp .env.example .env.local

# Start all services
docker-compose up -d

# Run database migrations
docker exec nexora-api npm run db:migrate

# Seed the database
docker exec nexora-api npm run db:seed

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:3001
# API Docs: http://localhost:3001/api/docs
```

### Option 2: Local Development

```bash
# Clone the repository
git clone https://github.com/basheeralakam1-cpu/nexora-erp.git
cd nexora-erp

# Install dependencies
npm install

# Copy environment file
cp .env.example .env.local

# Update .env.local with your database connection
# Then run migrations
npm run db:migrate
npm run db:seed

# Start development servers
npm run dev

# In separate terminals:
# Terminal 1 - Backend
npm run dev --filter=api

# Terminal 2 - Frontend
npm run dev --filter=web
```

## 📁 Project Structure

```
nexora-erp/
├── apps/
│   ├── api/                 # NestJS Backend
│   │   ├── src/
│   │   │   ├── main.ts
│   │   │   ├── app.module.ts
│   │   │   ├── modules/
│   │   │   │   ├── auth/
│   │   │   │   ├── accounting/
│   │   │   │   ├── invoicing/
│   │   │   │   ├── inventory/
│   │   │   │   ├── payments/
│   │   │   │   └── reports/
│   │   │   └── prisma/
│   │   └── package.json
│   │
│   └── web/                 # Next.js Frontend
│       ├── src/
│       │   ├── pages/
│       │   ├── components/
│       │   ├── styles/
│       │   └── utils/
│       └── package.json
│
├── packages/
│   ├── shared/              # Shared types & utilities
│   ├── database/            # Prisma configuration
│   └── ui/                  # Reusable UI components
│
├── infrastructure/
│   ├── docker/
│   │   ├── Dockerfile.api
│   │   ├── Dockerfile.web
│   │   └── docker-compose.yml
│   └── nginx/
│       └── nginx.conf
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   └── API_DOCS.md
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml
│
├── .env.example
├── package.json
├── turbo.json
├── tsconfig.json
└── README.md
```

## 🔑 Environment Variables

See `.env.example` for all available configuration options.

Key variables:
- `DATABASE_URL` - PostgreSQL connection string
- `REDIS_URL` - Redis connection string
- `JWT_SECRET` - JWT signing secret
- `JWT_EXPIRE` - Token expiration time
- `API_PORT` - Backend API port (default: 3001)
- `WEB_PORT` - Frontend port (default: 3000)
- `CORS_ORIGIN` - Allowed CORS origins

## 📚 Documentation

- [Architecture Guide](./docs/ARCHITECTURE.md) - System design and patterns
- [Database Schema](./docs/DATABASE_SCHEMA.md) - Database structure
- [API Documentation](./docs/API_DOCS.md) - REST API endpoints
- [Contributing Guide](./CONTRIBUTING.md) - How to contribute

## 🔐 Default Credentials (Development Only)

After seeding the database:

```
Email: admin@nexora-erp.com
Password: AdminPassword123!
```

⚠️ **WARNING**: Change these credentials in production!

## 🧪 Testing

```bash
# Run unit tests
npm run test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage

# Run integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e
```

## 📊 API Endpoints

### Authentication
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/refresh` - Refresh token
- `POST /api/v1/auth/logout` - User logout

### Accounting
- `GET /api/v1/accounting/chart-of-accounts` - List chart of accounts
- `POST /api/v1/accounting/chart-of-accounts` - Create account
- `GET /api/v1/accounting/chart-of-accounts/:id` - Get account details

### Invoicing
- `GET /api/v1/invoices` - List invoices
- `POST /api/v1/invoices` - Create invoice
- `GET /api/v1/invoices/:id` - Get invoice details

### Inventory
- `GET /api/v1/products` - List products
- `POST /api/v1/products` - Create product
- `GET /api/v1/products/:id` - Get product details

For complete API documentation, see [API_DOCS.md](./docs/API_DOCS.md)

## 🚢 Deployment

### Docker Deployment

```bash
# Build Docker images
docker-compose build

# Push to Docker registry
docker tag nexora-erp-api docker.io/basheeralakam1/nexora-api:latest
docker push docker.io/basheeralakam1/nexora-api:latest
```

### Production Environment

For production deployment guide, see [Deployment Guide](./docs/DEPLOYMENT.md)

## 🤝 Contributing

We welcome contributions! Please see [Contributing Guide](./CONTRIBUTING.md) for details.

### Development Workflow

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Make your changes and commit: `git commit -am 'Add new feature'`
3. Push to the branch: `git push origin feature/your-feature`
4. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see [LICENSE](./LICENSE) file for details.

## 👨‍💻 Author

**Basheer Al-Akam**
- GitHub: [@basheeralakam1-cpu](https://github.com/basheeralakam1-cpu)
- Email: contact@basheeralakam.dev

## 🙏 Acknowledgments

- [NestJS](https://nestjs.com/) - Backend framework
- [Next.js](https://nextjs.org/) - Frontend framework
- [Prisma](https://www.prisma.io/) - ORM
- [PostgreSQL](https://www.postgresql.org/) - Database
- [Redis](https://redis.io/) - Cache
- [Socket.IO](https://socket.io/) - Real-time communication

## 📞 Support

If you have any questions or issues, please:

1. Check the [documentation](./docs)
2. Search existing [GitHub Issues](https://github.com/basheeralakam1-cpu/nexora-erp/issues)
3. Create a new [GitHub Issue](https://github.com/basheeralakam1-cpu/nexora-erp/issues/new)
4. Contact the author

## 🗺️ Roadmap

- [ ] Phase 1: Core accounting system ✅
- [ ] Phase 2: Invoicing and payments
- [ ] Phase 3: Inventory management
- [ ] Phase 4: Reports and analytics
- [ ] Phase 5: Mobile app (React Native)
- [ ] Phase 6: Advanced features (Budgeting, Forecasting)
- [ ] Phase 7: API marketplace integration
- [ ] Phase 8: AI assistant integration

---

**Made with ❤️ by Basheer Al-Akam**
