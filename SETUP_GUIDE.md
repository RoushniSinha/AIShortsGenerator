# AI SaaS Generator - Complete Setup Guide

This is a comprehensive AI-powered video generation SaaS platform built with Next.js, featuring queue-based background processing, Redis, AWS services, and Stripe payments.

## 🏗️ Project Architecture

- **Frontend**: Next.js 15 with React 19
- **Authentication**: Clerk
- **Database**: PostgreSQL with Prisma ORM
- **Queue System**: BullMQ with Redis (Upstash)
- **Background Worker**: Node.js worker process
- **Video Rendering**: Remotion Lambda
- **AI Services**: OpenAI, ElevenLabs, AssemblyAI, Replicate
- **Storage**: AWS S3
- **Payments**: Stripe
- **UI**: Tailwind CSS with HeroUI components

## 📋 Prerequisites

- Node.js 18+ 
- PostgreSQL database
- Redis instance (Upstash recommended)
- AWS account with S3 access
- Various API accounts (see External APIs section)

## 🚀 Quick Start

### 1. Clone and Install Dependencies

```bash
git clone <your-repo-url>
cd shorts6969
npm install
```

### 2. Environment Variables Setup

Create a `.env.local` file in the root directory with the following variables:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/database_name"
DIRECT_URL="postgresql://username:password@localhost:5432/database_name"

# Authentication (Clerk)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="pk_test_..."
CLERK_SECRET_KEY="sk_test_..."

# Redis (Upstash)
REDIS_URL="rediss://default:password@host:6379"

# AWS Configuration
AWS_REGION="eu-north-1"
AWS_ACCESS_KEY_ID="AKIA..."
AWS_SECRET_ACCESS_KEY="..."
S3_BUCKET_NAME="your-bucket-name"

# Stripe
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_..."

# AI Services
OPENAI_API_KEY="sk-..."
ELEVENLABS_API_KEY="..."
ASSEMBLY_API_KEY="..."
REPLICATE_API_TOKEN="r8_..."

# Remotion Lambda
REMOTION_AWS_ACCESS_KEY_ID="AKIA..."
REMOTION_AWS_SECRET_ACCESS_KEY="..."
REMOTION_AWS_REGION="eu-north-1"
```

### 3. Database Setup

```bash
# Generate Prisma client
npx prisma generate

# Run database migrations
npx prisma db push

# (Optional) Seed database
npx prisma db seed
```

### 4. Start Development Servers

```bash
# Terminal 1: Next.js app
npm run dev

# Terminal 2: Background worker
npm run worker:dev
```

## 🔧 External API Integrations Required

### 1. Clerk Authentication
- **Purpose**: User authentication and management
- **Setup**: 
  - Sign up at [clerk.com](https://clerk.com)
  - Create a new application
  - Get publishable key and secret key
  - Configure redirect URLs for your domain

### 2. OpenAI
- **Purpose**: Script generation using GPT-4
- **Setup**:
  - Sign up at [platform.openai.com](https://platform.openai.com)
  - Create API key
  - Ensure you have GPT-4 access (paid plan required)

### 3. ElevenLabs
- **Purpose**: Text-to-speech audio generation
- **Setup**:
  - Sign up at [elevenlabs.io](https://elevenlabs.io)
  - Get API key
  - Note: Uses voice ID "JBFqnCBsd6RMkjVDRZzb" (you may want to change this)

### 4. AssemblyAI
- **Purpose**: Audio transcription for captions
- **Setup**:
  - Sign up at [assemblyai.com](https://assemblyai.com)
  - Get API key
  - Free tier available with limitations

### 5. Replicate
- **Purpose**: AI image generation using Ideogram
- **Setup**:
  - Sign up at [replicate.com](https://replicate.com)
  - Get API token
  - Uses model: "ideogram-ai/ideogram-v3-turbo"

### 6. AWS Services
- **Purpose**: S3 storage and Remotion Lambda rendering
- **Setup**:
  - Create AWS account
  - Create S3 bucket for media storage
  - Set up IAM user with S3 permissions
  - Configure Remotion Lambda function (see Remotion setup)

### 7. Stripe
- **Purpose**: Payment processing
- **Setup**:
  - Sign up at [stripe.com](https://stripe.com)
  - Get API keys (test/live)
  - Create products and pricing plans
  - Set up webhook endpoint
  - Update price IDs in webhook handler

### 8. Upstash Redis
- **Purpose**: Queue management for background jobs
- **Setup**:
  - Sign up at [upstash.com](https://upstash.com)
  - Create Redis database
  - Get connection URL
  - Update connection string in worker and queue files

### 9. Remotion Lambda
- **Purpose**: Video rendering in the cloud
- **Setup**:
  - Install Remotion CLI: `npm i -g @remotion/cli`
  - Deploy Lambda function: `npx remotion lambda functions deploy`
  - Update function name and region in render.ts
  - Deploy site: `npx remotion lambda sites create`

## 🎯 Key Configuration Updates Needed

### 1. Update Redis Connection
Replace the hardcoded Redis URL in:
- `worker/worker.ts` (line 7)
- `app/lib/queue.ts` (line 4)

### 2. Update Stripe URLs
In `app/api/stripe/checkout/route.ts`:
- Update success_url and cancel_url to your domain
- Update price IDs in webhook handler

### 3. Update AWS Configuration
- Change AWS region if needed
- Update S3 bucket name
- Configure CORS for S3 bucket

### 4. Update Remotion Configuration
In `app/actions/render.ts`:
- Update function name and region
- Update serveUrl to your deployed Remotion site
- Adjust framesPerLambda based on your needs

### 5. Update ElevenLabs Voice
In `app/actions/audio.ts`:
- Replace voice ID "JBFqnCBsd6RMkjVDRZzb" with your preferred voice

## 📁 Project Structure Overview

```
shorts6969/
├── app/                    # Next.js app directory
│   ├── (auth)/            # Auth pages (sign-in, sign-up)
│   ├── actions/           # Server actions for AI processing
│   ├── api/               # API routes (Stripe, downloads)
│   ├── components/        # React components
│   ├── dashboard/         # User dashboard
│   ├── lib/               # Utility functions
│   ├── remotion/          # Video composition components
│   └── videos/            # Video viewing pages
├── components/            # Shared UI components
├── prisma/               # Database schema
├── worker/               # Background worker process
└── public/               # Static assets
```

## 🔄 Background Processing Flow

1. User creates video project
2. Job added to Redis queue
3. Worker processes job:
   - Generate script (OpenAI)
   - Generate images (Replicate)
   - Generate audio (ElevenLabs)
   - Generate captions (AssemblyAI)
   - Render video (Remotion Lambda)
4. Update database with results
5. User can download completed video

## 💳 Payment Integration

The platform uses Stripe for:
- Credit purchases (2, 50, 100 credits)
- Webhook handling for payment confirmation
- User credit management

## 🚀 Deployment Considerations

### Production Environment Variables
- Use production API keys
- Set up production databases
- Configure production Redis instance
- Set up production AWS resources
- Configure production Stripe account

### Scaling Considerations
- Increase worker concurrency if needed
- Use multiple worker instances
- Consider Redis clustering for high volume
- Monitor AWS Lambda limits
- Set up proper error handling and retries

## 🛠️ Development Commands

```bash
# Development
npm run dev              # Start Next.js dev server
npm run worker:dev       # Start worker in watch mode

# Production
npm run build           # Build Next.js app
npm run start           # Start production server
npm run worker          # Start production worker

# Database
npx prisma generate     # Generate Prisma client
npx prisma db push      # Push schema changes
npx prisma studio       # Open Prisma Studio
```

## 🔍 Monitoring and Debugging

- Check Redis connection status in worker logs
- Monitor AWS CloudWatch for Lambda functions
- Use Stripe dashboard for payment monitoring
- Check Prisma Studio for database state
- Monitor worker job completion/failure rates

## 📝 Additional Notes

- The project uses hardcoded URLs that need to be updated for production
- Some API keys have typos in the code (e.g., ELEVENLABS_API_KE)
- Consider implementing proper error handling and retry logic
- Add rate limiting for API endpoints
- Implement proper logging and monitoring
- Consider adding user analytics and usage tracking

This setup guide should help you get the AI SaaS Generator running with all external integrations properly configured.