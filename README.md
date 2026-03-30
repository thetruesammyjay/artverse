# ArtVerse: Interactive Social E-Museum Platform

ArtVerse is a hybrid digital ecosystem that unifies a social network, a virtual art museum, and a print-on-demand marketplace into one platform. Built specifically for visual artists, it combines community interaction, immersive exhibition tools, and intellectual property protection in a single cohesive product.

---

## Table of Contents

1. [Platform Overview](#platform-overview)
2. [Key Features](#key-features)
3. [User Roles](#user-roles)
4. [Tech Stack](#tech-stack)
5. [Project Structure](#project-structure)
6. [Getting Started](#getting-started)
7. [Security and IP Protection](#security-and-ip-protection)
8. [Long-Term Vision](#long-term-vision)

---

## Platform Overview

ArtVerse reimagines how digital art is discovered, experienced, and valued. Artists can upload high-resolution works and present them as part of curated exhibitions, attach a storytelling component to every piece, and monetize through an integrated print-on-demand marketplace. Users can explore galleries, follow artists, attend live studio sessions, and purchase physical prints — all within the same ecosystem.

---

## Key Features

### Unique ArtID System
Every artwork uploaded to the platform is automatically assigned a unique identification number (ArtID). This acts as a permanent digital fingerprint linked to the artist's account, enabling any user to search for and verify the authentic origin of a piece and navigate directly to its official page.

### AI Detection and Transparency
An integrated AI detection system analyzes uploaded artworks for patterns, metadata, and visual structures associated with generative models. If AI-generated content is detected, the platform either applies an automatic label or requires the artist to declare AI usage before publishing. This protects traditional artists and ensures platform-wide transparency.

### Virtual Exhibition Galleries
Artists can organize their works into curated exhibitions that simulate a digital gallery experience. Users scroll or navigate through artworks displayed on virtual walls, with each exhibition opening on a thematic introduction written by the artist.

### Interactive Artwork Storytelling
Every uploaded artwork includes a dedicated story component where the artist documents the emotional inspiration and creation process behind the piece — in text, audio, or video format.

### Live Artist Studio
Artists can host real-time live sessions to demonstrate techniques, walk through their creative process, or simply engage with followers. This feature adds educational depth and strengthens the artist-audience relationship.

### Print-on-Demand Marketplace
Any artwork can be converted into physical merchandise through an integrated print-on-demand pipeline. Available products include canvas prints, framed prints, posters, mugs, hoodies, t-shirts, and phone cases.

### Discovery and Recommendation Engine
An intelligent recommendation system surfaces artworks and artists based on individual user behavior, likes, and browsing patterns — designed specifically to give emerging artists meaningful visibility.

### Admin Dashboard
A protected internal dashboard gives platform administrators full oversight of the ecosystem. Admins can manage user accounts, review and resolve AI detection disputes, approve or revoke artist verifications, moderate reported content, and monitor platform-wide analytics including active users, uploads, and sales activity.

---

## User Roles

| Role | Capabilities |
|---|---|
| Artist | Upload artworks, create exhibitions, sell prints, host live sessions, view analytics |
| Collector / Buyer | Purchase originals or prints, follow artists, save to personal collections |
| General User | Explore art, follow creators, comment, participate in community |
| Admin | Manage users and content, review AI detection disputes, oversee artist verification, moderate reports |

---

## Tech Stack

| Layer | Technology | Hosting |
|---|---|---|
| Frontend | Next.js (PWA) | Vercel |
| Backend | Python FastAPI | Hugging Face Spaces |
| Database | NeonDB (Serverless PostgreSQL) | Neon |
| Storage | Cloudinary / Uploadthing | Cloudinary / Uploadthing |

---

## Project Structure

```
artverse/
├── apps/
│   ├── frontend/                   # Next.js PWA — deployed to Vercel
│   │   ├── public/                 # Manifest, icons, PWA assets
│   │   ├── src/
│   │   │   ├── app/                # App Router (Museum, Profile, Store)
│   │   │   ├── components/         # UI components and protection overlays
│   │   │   ├── hooks/              # Custom React hooks (useArtID, useAuth)
│   │   │   └── lib/                # API fetching logic
│   │   ├── next.config.js
│   │   └── package.json
│   │
│   ├── admin/                      # Admin Dashboard (Next.js) — internal use
│   │   ├── src/
│   │   │   ├── app/                # App Router (Users, Reports, Verifications, Analytics)
│   │   │   ├── components/         # Admin UI components (tables, modals, stat cards)
│   │   │   └── lib/                # Admin API client and auth guards
│   │   ├── next.config.js
│   │   └── package.json
│   │
│   └── backend/                    # FastAPI — deployed to Hugging Face
│       ├── app/
│       │   ├── api/                # Endpoints (Auth, Gallery, ArtID, AI-Check, Admin)
│       │   ├── core/               # Security configs and DB connection
│       │   ├── models/             # SQLModel/SQLAlchemy schemas for NeonDB
│       │   ├── services/           # AI Detection logic and Watermarking
│       │   └── main.py             # FastAPI entry point
│       ├── pyproject.toml              # UV project config and dependencies
│       ├── uv.lock                     # UV lockfile
│       └── Dockerfile              # Required for Hugging Face Docker Space
│
├── docs/
│   ├── specification.pdf
│   └── architecture_diagram.png
│
├── .env.example
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.10 or higher (managed via UV)
- UV (`pip install uv` or see [docs.astral.sh/uv](https://docs.astral.sh/uv))
- Node.js 18 or higher
- A NeonDB connection string

### Clone the Repository

```bash
git clone https://github.com/thetruesammyjay/artverse.git
cd artverse
```

### Backend Setup (FastAPI)

```bash
cd apps/backend
uv sync
uv run python main.py
```

### Frontend Setup (Next.js)

```bash
cd apps/frontend
npm install
npm run dev
```

### Admin Dashboard Setup

```bash
cd apps/admin
npm install
npm run dev
```

The admin dashboard runs on a separate port and requires an admin-level JWT token to access. Set `ADMIN_SECRET` in your `.env` file to enable admin account creation.

### Environment Variables

Copy `.env.example` to `.env` and fill in the required values:

```
DATABASE_URL=your_neondb_connection_string
CLOUDINARY_URL=your_cloudinary_url
```

---

## Security and IP Protection

ArtVerse takes artist intellectual property seriously. The platform implements several layers of protection:

**ArtID Records** — Every artwork is permanently recorded in the database with a unique ID tied to the artist's account. Any attempt at impersonation or re-uploading can be traced back to the original verified creator.

**AI-Generated Art Detection** — Visual pattern analysis and metadata inspection flag AI-generated content before it reaches the public feed, keeping the platform honest and fair for human artists.

**Watermarking** — Artists can enable automatic watermark overlays on their high-resolution uploads to deter unauthorized use.

**Screen Capture Protection** — Within the constraints of a web environment, the platform implements soft-protections including CSS overlays and disabled right-click interactions to reduce casual art theft and unauthorized redistribution.

**Account Verification** — Artists go through a verification process to establish authenticity on the platform.

---

## Long-Term Vision

ArtVerse is designed to become the largest global digital museum and social ecosystem for artists. By converging community interaction, storytelling, immersive exhibitions, and commerce, the platform aims to redefine how art is discovered, experienced, and valued in the digital era.
