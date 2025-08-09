# AI Resume Builder Backend

A comprehensive Node.js/TypeScript backend for an AI-powered resume builder platform with advanced features like ATS optimization, AI content suggestions, and template management.

## 🚀 Features

### Core Features
- **User Management**: Registration, authentication, profile management
- **Resume Builder**: CRUD operations, versioning, export functionality
- **Template System**: Multiple categories, search, recommendations
- **AI Integration**: Content suggestions, ATS analysis, cover letter generation
- **ATS Optimization**: Real-time compatibility scoring and improvements

### Advanced Features
- **Version Control**: Resume versioning and restoration
- **Public Sharing**: Generate shareable resume links
- **Analytics**: User behavior tracking and insights
- **Rate Limiting**: API protection and abuse prevention
- **Caching**: Redis-based caching for performance
- **File Upload**: Image and document handling
- **Export Options**: PDF, DOCX, PNG, JPG formats

## 🛠️ Technology Stack

- **Runtime**: Node.js 18+
- **Language**: TypeScript
- **Framework**: Express.js
- **Database**: PostgreSQL with Prisma ORM
- **Caching**: Redis
- **Authentication**: JWT with Passport.js
- **AI/ML**: OpenAI GPT-4 API
- **File Storage**: AWS S3
- **Payment**: Stripe
- **Email**: SendGrid
- **Monitoring**: Winston logging

## 📋 Prerequisites

- Node.js 18+ 
- PostgreSQL 15+
- Redis 7+
- npm or yarn

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-resume-builder-backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp env.example .env
   ```
   Edit `.env` with your configuration values.

4. **Set up the database**
   ```bash
   # Generate Prisma client
   npm run db:generate
   
   # Run database migrations
   npm run db:migrate
   
   # Seed the database (optional)
   npm run db:seed
   ```

5. **Start the development server**
   ```bash
   npm run dev
   ```

## 🔧 Configuration

### Environment Variables

Create a `.env` file with the following variables:

```env
# Server Configuration
NODE_ENV=development
PORT=3000
API_VERSION=v1

# Database Configuration
DATABASE_URL="postgresql://username:password@localhost:5432/ai_resume_builder"

# Redis Configuration
REDIS_URL="redis://localhost:6379"

# JWT Configuration
JWT_SECRET="your-super-secret-jwt-key"
JWT_EXPIRES_IN="15m"
JWT_REFRESH_EXPIRES_IN="7d"

# OpenAI Configuration
OPENAI_API_KEY="your-openai-api-key"
OPENAI_MODEL="gpt-4"

# AWS Configuration
AWS_ACCESS_KEY_ID="your-aws-access-key"
AWS_SECRET_ACCESS_KEY="your-aws-secret-key"
AWS_REGION="us-east-1"
AWS_S3_BUCKET="ai-resume-builder-storage"

# Stripe Configuration
STRIPE_SECRET_KEY="sk_test_your-stripe-secret-key"

# Email Configuration
SENDGRID_API_KEY="your-sendgrid-api-key"
SENDGRID_FROM_EMAIL="noreply@airesumebuilder.com"
```

## 📚 API Documentation

### Authentication Endpoints

#### Register User
```http
POST /api/v1/auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePassword123",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "+1234567890",
  "location": "New York, NY"
}
```

#### Login User
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "SecurePassword123"
}
```

### Resume Endpoints

#### Create Resume
```http
POST /api/v1/resumes
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Software Engineer Resume",
  "templateId": "template-uuid",
  "content": {
    "personalInfo": {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com"
    },
    "summary": "Experienced software engineer...",
    "experience": [...],
    "education": [...],
    "skills": [...]
  }
}
```

#### Get User Resumes
```http
GET /api/v1/resumes?page=1&limit=10&sortBy=updatedAt&sortOrder=desc
Authorization: Bearer <token>
```

### AI Endpoints

#### Generate Content Suggestions
```http
POST /api/v1/ai/suggestions/content
Authorization: Bearer <token>
Content-Type: application/json

{
  "resumeContent": {...},
  "section": "summary",
  "jobTitle": "Software Engineer",
  "company": "Tech Corp",
  "jobDescription": "We are looking for..."
}
```

#### Analyze ATS Compatibility
```http
POST /api/v1/ai/ats/analyze
Authorization: Bearer <token>
Content-Type: application/json

{
  "resumeContent": {...},
  "jobDescription": "We are looking for a software engineer...",
  "jobTitle": "Software Engineer",
  "company": "Tech Corp"
}
```

### Template Endpoints

#### Get Templates
```http
GET /api/v1/templates?category=PROFESSIONAL&page=1&limit=20
```

#### Get Trending Templates
```http
GET /api/v1/templates/trending?limit=10
```

## 🏗️ Project Structure

```
src/
├── config/           # Configuration files
│   ├── database.ts   # Prisma client setup
│   └── redis.ts      # Redis client setup
├── controllers/      # Request handlers
│   ├── authController.ts
│   ├── resumeController.ts
│   ├── aiController.ts
│   └── templateController.ts
├── middleware/       # Custom middleware
│   ├── auth.ts       # Authentication middleware
│   └── validation.ts # Request validation
├── routes/          # API routes
│   ├── auth.ts
│   ├── resumes.ts
│   ├── ai.ts
│   └── templates.ts
├── services/        # Business logic
│   ├── userService.ts
│   ├── resumeService.ts
│   ├── aiService.ts
│   └── templateService.ts
├── types/           # TypeScript type definitions
│   └── index.ts
├── utils/           # Utility functions
│   └── logger.ts
└── index.ts         # Application entry point
```

## 🧪 Testing

```bash
# Run tests
npm test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

## 📦 Database Schema

The application uses Prisma with PostgreSQL. Key models include:

- **User**: User accounts and profiles
- **Resume**: Resume data and metadata
- **Template**: Resume templates and configurations
- **ResumeVersion**: Version control for resumes
- **UserAnalytics**: User behavior tracking
- **Payment**: Subscription and payment records

## 🔒 Security Features

- **JWT Authentication**: Secure token-based authentication
- **Rate Limiting**: API abuse prevention
- **Input Validation**: Comprehensive request validation
- **CORS Protection**: Cross-origin request handling
- **Helmet Security**: HTTP security headers
- **Password Hashing**: bcrypt for password security

## 🚀 Deployment

### Docker Deployment

```bash
# Build the Docker image
docker build -t ai-resume-builder-backend .

# Run the container
docker run -p 3000:3000 ai-resume-builder-backend
```

### Production Deployment

1. Set `NODE_ENV=production`
2. Configure production database
3. Set up Redis cluster
4. Configure load balancer
5. Set up monitoring and logging

## 📊 Monitoring

The application includes comprehensive logging with Winston:

- **Application Logs**: `logs/application-YYYY-MM-DD.log`
- **Error Logs**: `logs/error-YYYY-MM-DD.log`
- **Console Logs**: Development mode console output

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new features
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:

- Create an issue in the repository
- Check the API documentation
- Review the troubleshooting guide

## 🔄 Changelog

### Version 1.0.0
- Initial release
- Core resume builder functionality
- AI integration with OpenAI
- Template system
- User authentication and management
- ATS optimization features #   A I - R e s u m e - B u i l d e r  
 #   A I - R e s u m e - B u i l d e r  
 