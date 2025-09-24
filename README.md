# Modern Whistleblower Platform

A secure, modern whistleblower reporting system built with Next.js, TypeScript, and PostgreSQL.

## Features

### 🔒 Security First
- End-to-end encryption for sensitive data
- Anonymous reporting capabilities
- Secure file uploads with encryption
- Comprehensive audit logging
- Role-based access control

### 🎯 Core Functionality
- **Anonymous Case Submission**: Secure forms for whistleblower reports
- **Case Management**: Complete workflow for managing investigations
- **Multi-tenant Architecture**: Support for multiple organizations
- **User Management**: Role-based permissions (Super Admin, Org Admin, Case Manager, Viewer)
- **Dashboard & Analytics**: Real-time case statistics and reporting
- **File Management**: Secure upload and storage of evidence files

### 🛠 Technology Stack
- **Frontend**: Next.js 14, React 18, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, Prisma ORM
- **Database**: PostgreSQL
- **Authentication**: NextAuth.js
- **Security**: CryptoJS for encryption, Zod for validation
- **Logging**: Winston for comprehensive audit trails

## Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 13+
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd whistleblower-modern
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` with your configuration:
   - Database connection string
   - NextAuth secret
   - Encryption keys
   - SMTP settings

4. **Set up the database**
   ```bash
   npm run db:generate
   npm run db:push
   ```

5. **Start development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   Navigate to `http://localhost:3000`

## Project Structure

```
src/
├── app/                 # Next.js 13+ app directory
│   ├── api/            # API routes
│   ├── auth/           # Authentication pages
│   ├── dashboard/      # Admin dashboard
│   └── report/         # Anonymous reporting
├── components/         # React components
│   ├── ui/             # Reusable UI components
│   └── forms/          # Form components
├── lib/                # Utility libraries
│   ├── prisma.ts       # Database client
│   ├── encryption.ts   # Encryption utilities
│   ├── validation.ts   # Zod schemas
│   └── logger.ts       # Audit logging
├── types/              # TypeScript type definitions
└── styles/             # Global styles
```

## Key Features

### Anonymous Reporting
- Secure form submission without requiring user accounts
- Optional contact information (encrypted)
- File upload support with automatic encryption
- Multi-language support

### Case Management
- Complete case lifecycle management
- Assignment and tracking
- Internal notes and updates
- Priority and status management
- Evidence management

### Security Features
- All sensitive data encrypted at rest
- Comprehensive audit logging
- Rate limiting and spam protection
- Secure file storage
- Role-based access control

### Admin Dashboard
- Real-time case statistics
- User management
- Organization management
- System configuration
- Audit log viewing

## API Endpoints

### Public Endpoints
- `POST /api/cases` - Submit anonymous report
- `POST /api/auth/signin` - User authentication

### Protected Endpoints
- `GET /api/cases` - List cases (paginated)
- `GET /api/cases/[id]` - Get case details
- `PUT /api/cases/[id]` - Update case
- `POST /api/cases/[id]/updates` - Add case update
- `GET /api/users` - List users
- `POST /api/users` - Create user
- `GET /api/organizations` - List organizations

## Database Schema

The application uses PostgreSQL with the following main entities:

- **Users**: System users with roles and permissions
- **Organizations**: Multi-tenant support
- **Cases**: Whistleblower reports and investigations
- **Case Updates**: Notes and progress updates
- **Case Files**: Uploaded evidence files
- **Audit Logs**: Complete activity tracking

## Security Considerations

1. **Data Encryption**: All sensitive data is encrypted using AES encryption
2. **Anonymous Reporting**: Reports can be submitted without user accounts
3. **Audit Logging**: All actions are logged for compliance
4. **File Security**: Uploaded files are encrypted and stored securely
5. **Rate Limiting**: API endpoints are rate-limited to prevent abuse
6. **Input Validation**: All inputs are validated using Zod schemas

## Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run type-check` - Run TypeScript checks
- `npm run db:generate` - Generate Prisma client
- `npm run db:push` - Push schema to database
- `npm run db:studio` - Open Prisma Studio

### Testing

```bash
npm run test          # Run tests
npm run test:watch    # Run tests in watch mode
```

## Deployment

The application can be deployed to any platform that supports Node.js:

- **Vercel** (recommended for Next.js)
- **Railway**
- **Heroku**
- **Docker** (included Dockerfile)

### Environment Variables for Production

Ensure these are set in production:

```env
NODE_ENV=production
NEXTAUTH_URL=https://your-domain.com
NEXTAUTH_SECRET=your-super-secret-key
DATABASE_URL=postgresql://...
ENCRYPTION_KEY=your-32-character-encryption-key
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is proprietary software. All rights reserved.

## Support

For support and questions, please contact the development team.