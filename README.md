# Learning Management System

A course platform where teachers build and sell video courses and students buy them, watch chapters and track their progress. It has a Next.js frontend and an Express API that runs on AWS Lambda.

**Live demo:** https://learning-management-nine.vercel.app

## Features

**Students**
- Search and preview courses, then pay with Stripe (Payment Intents and Stripe Elements)
- Watch chapters in a video player, with a sidebar of sections and chapters
- Progress is saved for each chapter and course
- Billing history, profile and notification settings

**Teachers**
- Create courses and edit their details, price, category and cover image
- Arrange sections and chapters with **drag and drop**
- Upload videos straight to **S3 using pre-signed URLs**, served through CloudFront
- Billing page showing course sales

**Platform**
- Clerk auth with student and teacher roles. Next.js middleware guards the teacher routes, and the API allows only a course's owner to edit or delete it
- Responsive UI with Framer Motion animations

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 15, TypeScript, Redux Toolkit + RTK Query, Tailwind CSS, shadcn/ui, React Hook Form + Zod, @hello-pangea/dnd, React Player |
| Backend | Express 5, TypeScript, Dynamoose (DynamoDB), Clerk Express, Stripe, Helmet |
| Infra | AWS Lambda (serverless-http, Docker image), DynamoDB, S3, CloudFront, Vercel |

## Architecture

```
Next.js (Vercel) ──RTK Query──▶ API Gateway ──▶ Lambda (Express via serverless-http)
       │                                             │
       │ Clerk session                               ├── DynamoDB: courses, transactions, progress
       │                                             ├── Stripe: payment intents
       └──── direct upload (pre-signed URL) ──▶ S3 ──▶ CloudFront (video delivery)
```

### API

| Method | Route | Auth |
|---|---|---|
| GET | `/courses` | public |
| GET | `/courses/:courseId` | public |
| POST / PUT / DELETE | `/courses/...` | signed in (owner for edits) |
| POST | `/courses/:courseId/sections/:sectionId/chapters/:chapterId/get-upload-url` | signed in |
| GET / POST | `/transactions` | signed in |
| POST | `/transactions/stripe/payment-intent` | signed in |
| GET / PUT | `/users/course-progress/:userId/...` | signed in |

## Run locally

Backend (uses DynamoDB Local when not in production):

```bash
cd backend
npm install
npm run seed     # load sample courses, transactions and progress
npm run dev      # http://localhost:5000
```

Frontend:

```bash
cd frontend
npm install
npm run dev      # http://localhost:3000
```

Environment variables:

```
# backend/.env
PORT=5000
NODE_ENV=development
AWS_REGION=
S3_BUCKET_NAME=
CLOUDFRONT_DOMAIN=
CLERK_SECRET_KEY=
STRIPE_SECRET_KEY=

# frontend/.env.local
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000
NEXT_PUBLIC_LOCAL_URL=http://localhost:3000
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLIC_KEY=
```
