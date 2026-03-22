# PDF Bookshelf (Next.js + Tailwind) + (Express + MongoDB)

A simple bookshelf-style web app to upload, browse, search, view, download, and delete PDF files.

## Features
- Upload PDF files (multer)
- Store PDFs on server disk in `server/uploads/`
- Save metadata in MongoDB (name, file URL, upload date)
- Bookshelf-style grid UI
- Search by filename (client-side)
- View PDFs in a dedicated viewer page
- Delete PDFs (removes DB record + deletes file from disk)

## Tech Stack
- Frontend: Next.js (App Router) + Tailwind CSS + Axios
- Backend: Node.js + Express + MongoDB (Mongoose)

## Folder Structure
- `client/` - Next.js app
- `server/` - Express API

## Prerequisites
- Node.js 18+
- MongoDB running locally OR MongoDB Atlas connection string

## Setup

### 1) Backend

```bash
cd server
cp .env.example .env
npm install
npm run dev
```

Backend runs on http://localhost:5000

### 2) Frontend

```bash
cd client
cp .env.example .env.local
npm install
npm run dev
```

Frontend runs on http://localhost:3000

## Environment Variables

### server/.env
- `PORT=5000`
- `MONGO_URI=mongodb://127.0.0.1:27017/pdf_bookshelf`
- `BASE_URL=http://localhost:5000`

### client/.env.local
- `NEXT_PUBLIC_API_BASE_URL=http://localhost:5000`

## API Endpoints
- `GET /api/pdfs` - list PDFs
- `GET /api/pdfs/:id` - get one PDF metadata
- `POST /api/pdfs/upload` - upload PDF (form-data field `file`)
- `DELETE /api/pdfs/:id` - delete PDF + file

## Notes
- Upload limit is set to 30MB (adjust in `server/src/routes/pdf.routes.js`).

---

If you want deployment (Vercel + Render/Railway + Atlas) or server-side search/pagination, open an issue and we can extend it.
