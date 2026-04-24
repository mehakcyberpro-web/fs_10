# details
Mehakpreetkaur
24bcy70046
# Social Media App

A full-stack social media app with React, Express, JWT authentication, PostgreSQL, and Docker-based deployment.

## Features

- Register and log in securely
- Create, edit, and delete posts with optional image URLs
- View a live feed of posts from all users
- Like posts and add comments
- Run locally with Docker or as a single AWS deployable container

## Tech Stack

- Frontend: React + Vite + TypeScript
- Backend: Node.js + Express + Prisma
- Auth: JWT in httpOnly cookies
- Database: PostgreSQL
- Deployment: Docker, AWS ECS/Elastic Beanstalk friendly

## Local Development

1. Install dependencies:

   ```bash
   npm install
   ```

2. Start PostgreSQL:

   ```bash
   docker compose up db -d
   ```

3. Configure environment variables in `.env` using `.env.example` as a guide.

4. Push the Prisma schema:

   ```bash
   npm run db:push
   ```

5. Start both apps:

   ```bash
   npm run dev
   ```

The frontend runs on Vite during development and proxies API calls to the Express server.

## Production Build

```bash
npm run build
npm run start
```

Or build and run the container:

```bash
docker compose up --build
```

## AWS Deployment

The app is designed to be deployed as a single Docker container:

- Push the image to ECR
- Run it on ECS Fargate or Elastic Beanstalk Docker platform
- Attach an Application Load Balancer
- Point a Route 53 domain at the ALB
- Use ACM for HTTPS
- Use Amazon RDS PostgreSQL for the database

See `deploy/aws/README.md` for the deployment checklist.
