# 🎬 Anime Plex - Production Deployment Guide

A modern, full-featured anime streaming platform built with React, Node.js, TypeScript, and PostgreSQL. Features premium subscriptions, watchlists, offline downloads, and comprehensive content management.

## 🚀 Quick Start

### Prerequisites
- **Docker & Docker Compose** (latest versions)
- **Node.js 18+** (for local development)
- **Git** (for version control)
- **Stripe Account** (for payment processing)

### One-Command Production Deployment

```bash
# Clone the repository
git clone <your-repo-url>
cd anime-plex

# Copy environment configuration
cp .env.example .env

# Edit .env with your production values
nano .env

# Deploy to production
./deploy.sh prod
```

## 📋 Production Checklist

### ✅ Pre-Deployment Setup
- [ ] **Domain & SSL**: Configure domain DNS and SSL certificates
- [ ] **Stripe Setup**: Create Stripe account and get API keys
- [ ] **Database**: Set up PostgreSQL database (recommended for production)
- [ ] **Environment**: Configure all environment variables in `.env`
- [ ] **Secrets**: Generate secure JWT secrets and database passwords

### ✅ Post-Deployment Verification
- [ ] **Health Checks**: Verify all services are running
- [ ] **Database**: Confirm migrations and seeding completed
- [ ] **Payments**: Test Stripe integration with test cards
- [ ] **Admin Access**: Verify admin account functionality
- [ ] **Premium Features**: Test subscription and premium content access

## 🏗️ Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React SPA     │────│   Express API   │────│   PostgreSQL    │
│   (Frontend)    │    │   (Backend)     │    │   (Database)    │
│   Port: 3000    │    │   Port: 5000    │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │   Redis Cache   │
                    │   Port: 6379    │
                    └─────────────────┘
```

## 🔧 Environment Configuration

### Required Environment Variables

```bash
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/animeplex_prod"

# Redis
REDIS_URL="redis://localhost:6379"

# JWT
JWT_SECRET="your-super-secure-jwt-secret"
JWT_EXPIRES_IN="7d"

# Server
PORT=5000
NODE_ENV="production"
FRONTEND_URL="https://yourdomain.com"

# Stripe (Required for payments)
STRIPE_SECRET_KEY="sk_live_your_stripe_secret_key"
STRIPE_PUBLISHABLE_KEY="pk_live_your_stripe_publishable_key"
STRIPE_WEBHOOK_SECRET="whsec_your_webhook_secret"

# Optional: File Storage (AWS S3)
AWS_ACCESS_KEY_ID=""
AWS_SECRET_ACCESS_KEY=""
AWS_REGION="us-east-1"
S3_BUCKET_NAME=""
```

### Database Setup

#### Option 1: PostgreSQL (Recommended for Production)
```sql
-- Create database and user
CREATE DATABASE animeplex_prod;
CREATE USER animeplex_user WITH ENCRYPTED PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE animeplex_prod TO animeplex_user;
```

#### Option 2: SQLite (Development/Testing Only)
```bash
# SQLite is used by default in development
DATABASE_URL="file:./dev.db"
```

## 🚀 Deployment Methods

### Method 1: Automated Deployment (Recommended)

```bash
# Make deployment script executable
chmod +x deploy.sh

# Deploy to production
./deploy.sh prod

# Check deployment status
./deploy.sh status

# View logs
./deploy.sh logs
```

### Method 2: Manual Docker Deployment

```bash
# Build and start services
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Run database migrations
docker-compose exec backend npm run migrate:prod
docker-compose exec backend npm run generate
docker-compose exec backend npm run seed

# Check health
curl http://localhost:5000/health
curl http://localhost:3000/
```

### Method 3: Traditional Server Deployment

```bash
# Backend deployment
cd backend
npm install --production
npm run build
npm run start:prod &

# Frontend deployment
cd ../frontend
npm install
npm run build

# Serve with nginx
sudo cp -r dist/* /var/www/html/
sudo systemctl restart nginx
```

## 🔒 Security Configuration

### SSL/TLS Setup
```nginx
# nginx.conf for SSL
server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /etc/ssl/certs/yourdomain.crt;
    ssl_certificate_key /etc/ssl/private/yourdomain.key;

    # SSL Security Headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api/ {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Firewall Configuration
```bash
# UFW Firewall Rules
sudo ufw allow ssh
sudo ufw allow 80
sudo ufw allow 443
sudo ufw allow 3000  # Frontend
sudo ufw allow 5000  # Backend API
sudo ufw --force enable
```

## 💳 Stripe Payment Setup

### 1. Create Stripe Account
1. Visit [stripe.com](https://stripe.com) and create an account
2. Complete account verification for production

### 2. Get API Keys
```bash
# From Stripe Dashboard → Developers → API Keys
STRIPE_PUBLISHABLE_KEY="pk_live_..."
STRIPE_SECRET_KEY="sk_live_..."
```

### 3. Configure Webhooks
```bash
# Set up webhook endpoint for production
# URL: https://yourdomain.com/api/payments/webhook
# Events to listen for:
# - checkout.session.completed
# - customer.subscription.updated
# - customer.subscription.deleted
# - invoice.payment_succeeded
# - invoice.payment_failed
```

### 4. Test Payments
```bash
# Use Stripe test cards for testing
# Success: 4242 4242 4242 4242
# Decline: 4000 0000 0000 0002
```

## 📊 Monitoring & Maintenance

### Health Checks
```bash
# Backend health
curl http://localhost:5000/health

# Frontend health
curl http://localhost:3000/

# Database health
docker-compose exec postgres pg_isready -U animeplex_user -d animeplex_prod

# Redis health
docker-compose exec redis redis-cli ping
```

### Backup Strategy
```bash
# Database backup script
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
docker-compose exec postgres pg_dump -U animeplex_user animeplex_prod > backup/db_backup_$DATE.sql

# File system backup
tar -czf backup/files_backup_$DATE.tar.gz /path/to/uploads/
```

### Log Management
```bash
# View application logs
docker-compose logs -f backend
docker-compose logs -f frontend

# Log rotation (add to cron)
# 0 2 * * * /path/to/logrotate.sh
```

## 🔄 Updates & Rollbacks

### Zero-Downtime Updates
```bash
# Deploy new version
./deploy.sh prod

# Rollback if needed
docker-compose -f docker-compose.yml -f docker-compose.prod.yml down
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d --scale backend=0
# Wait for old containers to stop
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### Database Migrations
```bash
# Apply new migrations
docker-compose exec backend npx prisma migrate deploy

# Rollback migration (if needed)
docker-compose exec backend npx prisma migrate reset --force
```

## 🚨 Troubleshooting

### Common Issues

#### Database Connection Failed
```bash
# Check database logs
docker-compose logs postgres

# Verify connection string
docker-compose exec backend env | grep DATABASE_URL

# Test database connection
docker-compose exec postgres psql -U animeplex_user -d animeplex_prod -c "SELECT 1;"
```

#### Stripe Webhooks Not Working
```bash
# Check webhook logs
docker-compose logs backend | grep webhook

# Test webhook endpoint
curl -X POST http://localhost:5000/api/payments/webhook \
  -H "Content-Type: application/json" \
  -d '{"type":"test"}'
```

#### Frontend Build Issues
```bash
# Clear build cache
docker-compose exec frontend rm -rf node_modules/.vite
docker-compose restart frontend

# Check build logs
docker-compose logs frontend
```

## 📈 Performance Optimization

### Database Optimization
```sql
-- Create indexes for better performance
CREATE INDEX CONCURRENTLY idx_anime_title ON anime(title);
CREATE INDEX CONCURRENTLY idx_anime_genres ON anime USING gin(genres);
CREATE INDEX CONCURRENTLY idx_episodes_anime_id ON episodes(anime_id);
CREATE INDEX CONCURRENTLY idx_watchlist_user_id ON watchlist(user_id);
```

### Redis Caching Strategy
```javascript
// Cache frequently accessed data
const CACHE_TTL = 3600; // 1 hour

// Cache anime listings
await redis.setex('anime:list:popular', CACHE_TTL, JSON.stringify(animeData));

// Cache user subscriptions
await redis.setex(`user:${userId}:subscription`, CACHE_TTL, JSON.stringify(subscription));
```

### CDN Setup (Optional)
```nginx
# nginx.conf with CDN headers
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    add_header X-Cache-Status $upstream_cache_status;
}
```

## 👥 User Management

### Admin Account
- **Email**: `admin@animeplex.com`
- **Password**: `admin123`
- **Role**: `admin` (automatic premium access)

### Creating Additional Admins
```sql
-- In database
UPDATE users SET role = 'admin' WHERE email = 'user@example.com';
```

## 📚 API Documentation

### Core Endpoints
- `GET /api/anime` - List anime with pagination
- `GET /api/anime/:id` - Get anime details
- `POST /api/auth/login` - User authentication
- `POST /api/premium/upgrade` - Premium subscription
- `GET /api/premium/watchlist` - User's watchlist

### Health Endpoints
- `GET /health` - Application health check
- `GET /api/health` - API health check

## 🎯 Production Best Practices

### Security
- [ ] Use HTTPS everywhere
- [ ] Implement rate limiting
- [ ] Regular security updates
- [ ] Monitor for vulnerabilities
- [ ] Use environment variables for secrets

### Performance
- [ ] Enable gzip compression
- [ ] Implement caching layers
- [ ] Optimize database queries
- [ ] Use CDN for static assets
- [ ] Monitor response times

### Reliability
- [ ] Set up automated backups
- [ ] Implement monitoring alerts
- [ ] Configure log aggregation
- [ ] Plan disaster recovery
- [ ] Regular maintenance windows

## 🆘 Support & Resources

### Useful Commands
```bash
# Check service status
docker-compose ps

# Restart specific service
docker-compose restart backend

# Scale services
docker-compose up -d --scale backend=3

# Clean up
docker system prune -a --volumes
```

### Monitoring Tools
- **Prometheus**: Metrics collection
- **Grafana**: Dashboard visualization
- **ELK Stack**: Log aggregation
- **Uptime Kuma**: Service monitoring

---

## 🎉 Deployment Complete!

Your Anime Plex streaming platform is now ready for production! Users can enjoy premium anime content with seamless streaming, downloads, and personalized watchlists.

**Need help?** Check the troubleshooting section or reach out to the development team.

**Happy streaming! 🎬✨**
# anime-plex
