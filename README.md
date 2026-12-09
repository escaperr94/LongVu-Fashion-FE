# Long Vu Fashion (Frontend)

Modern full-stack fashion e-commerce web application built with **Next.js 14** and **Tailwind CSS**, featuring a **personalized SVD Recommendation System** and **AI Virtual Try-On (IDM-VTON)**.

> **Backend & Recommendation System Repository**: [dangnq2501/Fashion](https://github.com/dangnq2501/Fashion) (Spring Boot API, FastAPI SVD Recommendation Service, MySQL, and Docker Compose orchestration)
>
> **Student Showcase**: Selected by VNU-UET's Artificial Intelligence program and shown in a brief **VTV1** segment introducing the AI major ([1:15 - 1:18](https://www.facebook.com/UET.VNUH/videos/494170900403440/?start=75)).

---

## Demo Video (720p HD)

Click the preview below or use the direct link to watch the full 720p HD walkthrough covering the storefront, catalog filtering, search, **Recommendation System**, and **AI Virtual Try-On**:

[![Watch Long Vu Fashion 720p HD Demo](docs/preview-storefront.jpg)](https://github.com/escaperr94/LongVu-Fashion-FE/releases/download/v1.0.0/longvu-fashion-demo-720p.mp4)

- **Watch / Download Full 720p HD Video (MP4)**: [longvu-fashion-demo-720p.mp4](https://github.com/escaperr94/LongVu-Fashion-FE/releases/download/v1.0.0/longvu-fashion-demo-720p.mp4)
- **GitHub Release Page**: [v1.0.0 Demo Release](https://github.com/escaperr94/LongVu-Fashion-FE/releases/tag/v1.0.0)

### Feature Highlights

| Product Catalog & Filters | Personalized Recommendation System |
| :---: | :---: |
| ![Catalog & Filters](docs/preview-catalog.jpg) | ![Recommendation System](docs/preview-recommendation.jpg) |

| AI Virtual Try-On (IDM-VTON) | Shown on VTV1 (1:15 - 1:18) |
| :---: | :---: |
| ![Virtual Try-On](docs/preview-vton.jpg) | [![VTV1 Broadcast Clip](docs/vtv1-feature.jpg)](https://www.facebook.com/UET.VNUH/videos/494170900403440/?start=75) |

---

## Core Features

- **Personalized Recommendation System**: Integrates with the backend FastAPI recommendation microservice (`Surprise` SVD collaborative filtering trained on 5,000 users and 10,665 fashion items) to serve tailored **"You Might Also Like"** suggestions on product pages (`/api/user/recommend/:userId`) informed by user purchase and rating history.
- **AI Virtual Try-On**: Powered by Replicate's `cuuupid/idm-vton` diffusion model (`/api/virtual-try-on`), allowing shoppers to upload a personal photo and preview garments across `upper_body`, `lower_body`, and `dresses` categories.
- **Full E-Commerce Experience**:
  - Men, Women, and Trending collections with category and price-range filtering.
  - Real-time product search (`/api/product/getByName/:query`).
  - JWT-authenticated user accounts (`/sign_in`, `/register`, `/profile`).
  - Persistent shopping cart, order placement, order history, and post-purchase star ratings (`/cart`, `/orders`, `/rating`).
  - Admin product management routes (`/admin/add`, `/admin/update`).

---

## System Architecture

```text
+----------------------------------+
|   LongVu-Fashion-FE (Next.js)    |
|          Port 3000               |
+--------+-----------------+-------+
         |                 |
         | /api/* proxy    | /api/virtual-try-on
         v                 v
+-----------------+  +----------------------+
|  Spring Boot BE |  | Replicate IDM-VTON   |
|    Port 8080    |  | (AI Virtual Try-On)  |
+---+---------+---+  +----------------------+
    |         |
    v         v
+-------+  +--------------------------------+
| MySQL |  | FastAPI Recommendation Service |
|  3306 |  | (Surprise SVD · Port 8000)     |
+-------+  +--------------------------------+
```

The backend services, database schema, recommendation model, and `docker-compose.yml` live in the companion repository: [dangnq2501/Fashion](https://github.com/dangnq2501/Fashion).

---

## Tech Stack

- **Frontend**: Next.js 14 (Pages Router), React 18, Tailwind CSS 3, Lucide Icons
- **Virtual Try-On**: Replicate SDK (`cuuupid/idm-vton`), Formidable multipart upload
- **Backend & ML Services** ([dangnq2501/Fashion](https://github.com/dangnq2501/Fashion)): Java Spring Boot, Python FastAPI, `scikit-surprise` (SVD), MySQL, Docker Compose

---

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- Running backend stack from [dangnq2501/Fashion](https://github.com/dangnq2501/Fashion) (default `http://localhost:8080` or Docker host `http://host.docker.internal:8080`)
- A Replicate API token for Virtual Try-On

### Local Setup

```bash
git clone https://github.com/escaperr94/LongVu-Fashion-FE.git
cd LongVu-Fashion-FE
npm install
```

Configure `.env.local`:

```env
REPLICATE_API_TOKEN=your_replicate_api_token
BACKEND_URL=http://localhost:8080
```

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Full Stack via Docker Compose

To run the Frontend, Spring Boot Backend, FastAPI Recommendation System, and MySQL together, clone [dangnq2501/Fashion](https://github.com/dangnq2501/Fashion) and run:

```bash
docker compose up --build
```

---

## Project Structure

```text
LongVu-Fashion-FE/
├── docs/                          # 720p demo preview screenshots
├── public/                        # Static fashion media and brand assets
├── src/
│   ├── components/
│   │   ├── layout/                # Navbar, Footer, ProductGrid, TrendingProducts, loaders
│   │   └── ui/                    # ProductCard, CartCard, OrderCard, RatingCard, SearchBar, FilterSection
│   ├── pages/
│   │   ├── api/                   # Next.js API routes (virtual-try-on)
│   │   ├── admin/                 # Admin add / update product pages
│   │   ├── product/[productID].js # Product detail + SVD "You Might Also Like" recommendations
│   │   ├── products.js            # Filtered catalog
│   │   ├── virtual_try_on.js      # AI Virtual Try-On studio
│   │   ├── cart.js                # Shopping cart & checkout
│   │   ├── orders.js              # Order history
│   │   ├── rating.js              # Post-purchase ratings (feeds recommendation model)
│   │   └── index.js               # Storefront landing page
│   └── styles/                    # Global CSS & responsive image styles
├── Dockerfile
└── next.config.mjs                # Backend API proxy & Replicate image patterns
```
