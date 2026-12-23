# Photographer Portfolio

A Hebrew, right-to-left portfolio website for a photographer, built with Next.js. The goal is to present the galleries in an elegant, animated design, and to let visitors get in touch through a contact form.

## Features

- Image galleries by category
- Before and after comparison slider
- Scroll and page animations
- Contact form that sends an email through Resend
- About, blog and contact pages

## Tech stack

Next.js 16, React 19, TypeScript, Tailwind CSS 4, Framer Motion, Resend

## Prerequisites

- Node.js 20.9 or later
- A [Resend](https://resend.com) API key, for the contact form only

## Installation

```bash
git clone https://github.com/Tamar401/photo-proj.git
cd photo-proj
npm install
```

Create a `.env.local` file:

```
RESEND_API_KEY=your_resend_api_key
EMAIL_TO=you@example.com
```

| Variable | Description |
|---|---|
| `RESEND_API_KEY` | Resend key used to send the form messages |
| `EMAIL_TO` | Address that receives the form messages |

## Usage

```bash
npm run dev      # development server at http://localhost:3000
npm run build    # production build
npm start        # run the production build
```

## Project structure

| Folder | Content |
|---|---|
| `app/` | Pages, and the contact API route |
| `components/` | Reusable interface components |
| `public/` | Images and fonts |
