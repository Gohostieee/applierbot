# ApplierBot Project Context

## Project Overview
ApplierBot is an AI-powered chatbot application built with Next.js 15 and the AI SDK, designed to help streamline job applications and career development processes.

## Technology Stack
- **Framework**: Next.js 15 with App Router
- **AI Integration**: AI SDK with support for multiple providers (xAI, OpenAI, Anthropic, etc.)
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Auth.js (NextAuth) with GitHub OAuth
- **File Storage**: Vercel Blob
- **Session Storage**: Redis
- **UI Components**: shadcn/ui with Tailwind CSS
- **Deployment**: Vercel

## Project Structure
- `/app` - Next.js App Router pages and API routes
- `/components` - React components and UI elements
- `/lib` - Utility functions, database schema, and AI tools
- `/hooks` - Custom React hooks
- `/artifacts` - Artifact rendering components
- `/tests` - E2E and unit tests

## Key Features
- AI-powered chat interface with streaming responses
- File upload and processing capabilities
- User authentication and session management
- Chat history persistence
- Artifact generation (code, documents, images)
- Multi-modal input support
- Responsive design with dark/light themes

## Environment Configuration
Required environment variables are defined in `.env.example`. Key variables include:
- Database connection string
- Authentication secrets and OAuth credentials
- AI Gateway API key
- Vercel Blob storage token
- Redis connection URL

## Development Setup
1. Install dependencies: `pnpm install`
2. Set up environment variables from `.env.example`
3. Run database migrations: `pnpm db:migrate`
4. Start development server: `pnpm dev`

## Deployment
The project is configured for deployment on Vercel with automatic environment variable management and database migrations.

## Recent Changes
- Forked from original AI Chatbot template
- Updated project name and branding to ApplierBot
- Customized for job application assistance use case
