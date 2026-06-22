# Rise 

A modern real estate listing platform built with **Next.js 16**, **TypeScript**, and **Tailwind CSS**. Designed for property agencies to manage, showcase, and generate leads from residential and commercial listings.

---

## Features

- **Property Listings** — Browse buy and rent listings with advanced filtering by location, type, and price
- **Interactive Map Search** — Polygon-based area search powered by Leaflet & React Leaflet
- **Admin Dashboard** — Secure admin panel for full CRUD management of properties, locations, and featured areas
- **CRM Integration** — Automatic lead submission to Zoho CRM on contact form submission
- **Image Storage** — Property images stored and served via AWS S3
- **SEO Optimized** — Structured data (JSON-LD), dynamic sitemap, Open Graph metadata, and robots.txt
- **Server Actions** — Form handling via Next.js Server Actions (no API boilerplate)

---

## Screenshots

### Homepage
![Homepage](homepage.png)

### Property Listings
![Listings](listings.png)


> Live demo: [rise-github.vercel.app](https://rise-github.vercel.app)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 4 |
| Database | Neon (Serverless PostgreSQL) |
| Storage | AWS S3 |
| Maps | Leaflet + React Leaflet |
| CRM | Zoho CRM (OAuth2) |
| Animation | Motion (Framer Motion) |
| Analytics | Vercel Analytics |
| Deployment | Vercel |

---

## Project Structure

```
rise-property/
├── app/
│   ├── (public)/
│   │   ├── buy/                  # Buy listings page
│   │   ├── rent/                 # Rent listings page
│   │   ├── search/               # Search + map view
│   │   └── properties/[slug]/    # Property detail page
│   ├── admin/                    # Protected admin panel
│   │   ├── listings/             # Listing CRUD
│   │   └── locations/            # Location management
│   ├── api/
│   │   ├── zoho/                 # Zoho CRM OAuth + lead submission
│   │   ├── admin/upload-image/   # S3 image upload
│   │   └── storage/              # File retrieval
│   └── actions.ts                # Server Actions
├── components/
│   ├── admin/                    # Admin UI components
│   ├── home/                     # Landing page components
│   └── ...
├── lib/
│   ├── properties-store.ts       # Property DB queries
│   ├── featured-areas-store.ts   # Featured area config
│   ├── admin-auth.ts             # Session-based auth
│   ├── seo.ts                    # Metadata helpers
│   └── storage.ts                # S3 helpers
└── types/
    └── property.ts               # Shared TypeScript types
```

---

## Getting Started

### Prerequisites

- Node.js 20+
- A [Neon](https://neon.tech) PostgreSQL database
- An AWS S3 bucket (for image storage)
- A [Zoho CRM](https://www.zoho.com/crm/) account (for lead management)

### Installation

```bash
git clone https://github.com/your-username/rise-property.git
cd rise-property
npm install
```

### Environment Variables

Create a `.env.local` file at the root:

```env
# Database
DATABASE_URL=postgresql://...

# Admin Auth
ADMIN_USERNAME=your_admin_username
ADMIN_PASSWORD=your_admin_password
SESSION_SECRET=your_session_secret

# AWS S3
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
S3_BUCKET_NAME=

# Zoho CRM
ZOHO_CLIENT_ID=
ZOHO_CLIENT_SECRET=
ZOHO_REFRESH_TOKEN=
ZOHO_REDIRECT_URI=

# App
NEXT_PUBLIC_SITE_URL=https://yourdomain.com
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build

```bash
npm run build
npm run start
```

---

## Admin Panel

The admin panel is accessible at `/admin/login`. It uses session-based authentication — no external auth provider required.

Once logged in, admins can:
- Create, update, and delete property listings
- Upload and manage property images
- Configure featured areas and property types
- View and manage locations

---

## Zoho CRM Integration

Lead capture is handled via a custom Zoho CRM integration using OAuth2. To set it up:

1. Create a Zoho OAuth client at [api-console.zoho.com](https://api-console.zoho.com)
2. Generate the authorization URL:
   ```bash
   npm run zoho:auth-url
   ```
3. Complete the OAuth flow, then exchange the code for a refresh token:
   ```bash
   npm run zoho:refresh-token
   ```
4. Add the resulting `ZOHO_REFRESH_TOKEN` to your environment variables.

---

## Deployment

This project is optimized for deployment on **Vercel**.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

Make sure all environment variables are configured in your Vercel project settings before deploying.

---

## 📄 License

Private. All rights reserved.

