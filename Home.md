Sure, here is the step-by-step guide adapted for using Prisma ORM with your Supabase ads website project:

---

## Home

**Welcome to the Supabase Ads Website Project!**

This project is designed to create a simple ads website where users can register with social accounts, post ads, view ads, and have different roles like user, public, and administrator.

### Features
- User authentication with social accounts
- Role-based access control
- CRUD operations for ads
- Real-time updates
- Admin interface

### Technologies
- **Frontend:** (React/Vue/Angular)
- **Backend:** Supabase (PostgreSQL, Auth, Storage)
- **ORM:** Prisma
- **Hosting:** (Vercel/Netlify/Other)

## Getting Started

### Prerequisites
- Node.js and npm installed
- Supabase account
- Prisma CLI installed
- Git installed

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/your-username/your-repo.git
   cd your-repo
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Set up environment variables:**

   Create a `.env` file in the root directory and add your Supabase project URL, API key, and database connection string:

   ```bash
   DATABASE_URL=postgresql://user:password@host:port/database
   SUPABASE_URL=your-supabase-url
   SUPABASE_ANON_KEY=your-supabase-anon-key
   ```

### Running the Project

```bash
npm start
```

This will start the development server. Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

## Project Structure

```
/prisma
  /migrations    # Database migration files
  schema.prisma  # Prisma schema file
/src
  /components    # React components
  /pages         # Page components
  /services      # Supabase client and API calls
  /styles        # CSS/SCSS files
  /utils         # Utility functions
.env             # Environment variables
package.json     # Project dependencies and scripts
README.md        # Project documentation
```

## Database Schema

### Prisma Schema

Edit the `schema.prisma` file to define your database schema:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Profile {
  id        String   @id @default(uuid())
  username  String   @unique
  createdAt DateTime @default(now())
  ads       Ad[]
}

model Ad {
  id          String   @id @default(uuid())
  userId      String
  title       String
  description String
  createdAt   DateTime @default(now())

  user Profile @relation(fields: [userId], references: [id])
}
```

### Migrate Database

Run the following commands to generate and apply the database migration:

```bash
npx prisma migrate dev --name init
```

## Authentication

### Social Providers

To enable social providers:
1. Navigate to the "Authentication" tab in your Supabase dashboard.
2. Enable desired social providers (e.g., Google, Facebook).

### Email/Password Authentication

To enable email/password authentication:
1. Navigate to the "Authentication" tab in your Supabase dashboard.
2. Enable email/password sign-in.

## Role-Based Access Control

### Policies

1. **Public can view their own profile:**

   ```sql
   create policy "Public can view their own profile."
   on profiles for select
   using (auth.uid() = id);
   ```

2. **Public can view all ads:**

   ```sql
   create policy "Public can view all ads."
   on ads for select
   using (true);
   ```

3. **Users can insert their own ads:**

   ```sql
   create policy "Users can insert their own ads."
   on ads for insert
   using (auth.role() = 'user');
   ```

4. **Admins can do anything:**

   ```sql
   create policy "Admins can do anything."
   on profiles, ads for all
   using (auth.role() = 'admin');
   ```

## CRUD Operations

### Prisma Client

Generate Prisma client by running:

```bash
npx prisma generate
```

### Fetch Ads

```javascript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

const ads = await prisma.ad.findMany()
```

### Create Ad

```javascript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

const ad = await prisma.ad.create({
  data: {
    userId: 'user-id',
    title: 'Ad Title',
    description: 'Ad Description',
  },
})
```

### Update Ad

```javascript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

const updatedAd = await prisma.ad.update({
  where: { id: 'ad-id' },
  data: { title: 'Updated Title' },
})
```

### Delete Ad

```javascript
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

const deletedAd = await prisma.ad.delete({
  where: { id: 'ad-id' },
})
```

## Deployment

1. **Build the project:**

   ```bash
   npm run build
   ```

2. **Deploy to Vercel/Netlify:**

   Follow the platform-specific instructions to deploy your build folder.

## Administration

### Admin Interface

- Create an admin interface for managing users and ads.
- Restrict access using role-based access control.

---

This updated guide incorporates Prisma ORM into the project setup and development process. Adjust the instructions according to your specific requirements and preferences.