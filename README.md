# Next Airbnb

> **Archived.** Built in 2023 to learn the Next.js 13 app router. Kept for reference and no longer maintained. My current work is on [my profile](https://github.com/QasimJaffry).

The start of an Airbnb clone: navbar, sign-in and sign-up modals, and user registration through NextAuth and Prisma. I stopped before listings and reservations.

**Stack:** Next.js 13 (app router), TypeScript, Tailwind CSS, Prisma, MongoDB, NextAuth

## Run it

```bash
cp .env.example .env   # add your MongoDB URL and a NextAuth secret
npm install
npx prisma db push
npm run dev
```

Secrets come from environment variables. Nothing secret is committed.
