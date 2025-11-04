# 🚀 Modular SaaS Boilerplate

A comprehensive, production-ready boilerplate for building multi-tenant SaaS applications with enterprise-grade features. This boilerplate provides a solid foundation for any SaaS startup, with built-in support for tenant isolation, subscription management, flexible API endpoints, and essential background processing capabilities.

## ✨ Features

### 🏢 Multi-Tenant Architecture
- **Schema-based multi-tenancy** using Prisma ORM
- Complete tenant isolation at the database level
- Automatic tenant context resolution
- Secure data segregation between tenants

### 💳 Subscription Management
- **Stripe integration** for payment processing
- Subscription lifecycle management (create, update, cancel)
- Multiple pricing tiers and plans
- Usage-based and seat-based billing support
- Subscription webhooks handling

### 🔌 Dual API Support
- **REST API** endpoints for traditional HTTP requests
- **GraphQL API** for flexible data querying
- Unified authentication and authorization
- API versioning support
- Comprehensive API documentation

### 📧 Email Queue System
- Asynchronous email processing
- Queue-based email delivery
- Support for multiple email providers
- Email templates and personalization
- Retry mechanism for failed deliveries

### ⏰ Cron Jobs & Scheduled Tasks
- Background job processing
- Scheduled task management
- Recurring job support
- Job monitoring and logging
- Error handling and retry logic

### 🔗 Webhooks Handler
- Secure webhook endpoint management
- Signature verification
- Event-driven architecture
- Support for multiple webhook providers
- Webhook retry and error handling

## 🛠️ Tech Stack

- **Backend Framework**: Node.js with TypeScript
- **Database**: PostgreSQL with Prisma ORM
- **Payment Processing**: Stripe
- **API**: REST + GraphQL (Apollo Server)
- **Queue System**: Bull/BullMQ or similar
- **Email**: Nodemailer with queue support
- **Authentication**: JWT-based auth
- **Validation**: Zod schema validation

## 📋 Prerequisites

- Node.js 18+ and npm/yarn/pnpm
- PostgreSQL 14+
- Redis (for queue management)
- Stripe account (for payment processing)

## 🚦 Getting Started

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/modular-saas-boilerplate.git

# Navigate to project directory
cd modular-saas-boilerplate

# Install dependencies
npm install
```

### Environment Setup

Create a `.env` file in the root directory:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/saas_db"

# Redis
REDIS_URL="redis://localhost:6379"

# JWT
JWT_SECRET="your-super-secret-jwt-key"
JWT_EXPIRES_IN="7d"

# Stripe
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_PUBLISHABLE_KEY="pk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."

# Email
SMTP_HOST="smtp.example.com"
SMTP_PORT=587
SMTP_USER="your-email@example.com"
SMTP_PASS="your-password"
EMAIL_FROM="noreply@yourdomain.com"

# Application
NODE_ENV="development"
PORT=3000
API_URL="http://localhost:3000"
FRONTEND_URL="http://localhost:3001"
```

### Database Setup

```bash
# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate dev

# Seed database (optional)
npm run seed
```

### Running the Application

```bash
# Development mode
npm run dev

# Production mode
npm run build
npm start

# Run with watch mode
npm run dev:watch
```

## 📁 Project Structure

```
modular-saas-boilerplate/
├── src/
│   ├── api/
│   │   ├── rest/
│   │   │   ├── routes/
│   │   │   └── controllers/
│   │   └── graphql/
│   │       ├── schema/
│   │       ├── resolvers/
│   │       └── types/
│   ├── services/
│   │   ├── tenant/
│   │   ├── subscription/
│   │   ├── email/
│   │   └── webhook/
│   ├── jobs/
│   │   ├── email/
│   │   └── cron/
│   ├── middleware/
│   │   ├── auth.ts
│   │   ├── tenant.ts
│   │   └── error.ts
│   ├── utils/
│   ├── config/
│   └── types/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── tests/
├── .env.example
├── package.json
└── README.md
```

## 🏗️ Architecture Overview

### Multi-Tenancy Implementation

The boilerplate uses **schema-based multi-tenancy** with Prisma, where each tenant has its own database schema. This approach provides:

- Complete data isolation
- Better performance (no tenant_id filtering needed)
- Easier data migration per tenant
- Simplified backup and restore operations

### Subscription Flow

1. User signs up and selects a plan
2. Stripe checkout session is created
3. Webhook confirms subscription activation
4. Tenant is upgraded to the selected plan
5. Features are enabled based on subscription tier

### API Architecture

- **REST API**: Standard HTTP endpoints for CRUD operations
- **GraphQL API**: Flexible querying with Apollo Server
- Both APIs share the same authentication and authorization middleware
- Unified error handling and response formatting

## 🔐 Security Features

- JWT-based authentication
- Role-based access control (RBAC)
- Tenant isolation enforcement
- API rate limiting
- Input validation and sanitization
- SQL injection prevention (Prisma)
- XSS protection
- CORS configuration

## 📝 API Documentation

### REST API

- Base URL: `http://localhost:3000/api/v1`
- Authentication: Bearer token in Authorization header
- Documentation available at `/api/docs`

### GraphQL API

- Endpoint: `http://localhost:3000/graphql`
- Playground available at `/graphql` (development only)
- Schema introspection enabled

## 🧪 Testing

```bash
# Run all tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage

# Run E2E tests
npm run test:e2e
```

## 🚀 Deployment

### Docker Deployment

```bash
# Build Docker image
docker build -t saas-boilerplate .

# Run with Docker Compose
docker-compose up -d
```

### Environment Variables

Ensure all required environment variables are set in your production environment. Use secure secret management tools like AWS Secrets Manager, HashiCorp Vault, or similar.

## 📊 Monitoring & Logging

- Structured logging with Winston/Pino
- Error tracking with Sentry (optional)
- Performance monitoring
- Queue job monitoring
- Database query logging

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built with ❤️ for the SaaS community
- Inspired by best practices from industry-leading SaaS platforms
- Special thanks to all contributors

## 📞 Support

For support, email support@yourdomain.com or open an issue in the GitHub repository.

## 🔮 Roadmap

- [ ] Add support for more payment providers (PayPal, etc.)
- [ ] Implement advanced analytics dashboard
- [ ] Add support for white-labeling
- [ ] Multi-language support
- [ ] Advanced reporting features
- [ ] Mobile app API support
- [ ] Real-time features with WebSocket

---

**Built for startups who want to focus on their product, not infrastructure. 🚀**

