# AU Bac Giang — Education Center Website

Public website for **AU Bac Giang**, an English education center. It presents courses, teachers, facilities, news and parent resources, and collects enquiries from parents. Content comes from the center's back office API ([admin.aubacgiang.edu.vn](https://github.com/Deocomate/admin.aubacgiang.edu.vn)).

## Pages

| Route | Content |
|---|---|
| `/` | Home page |
| `/training`, `/training/[slug]` | Courses and programmes |
| `/teachers`, `/teachers/[slug]` | Teacher profiles |
| `/facilities` | Campus and facilities |
| `/news`, `/news/[slug]` | News |
| `/knowledge/[slug]`, `/category/[slug]` | Knowledge articles by category |
| `/parents-corner`, `/parents-corner/[slug]` | Articles for parents |
| `/contact` | Contact and enquiry form |
| `/legal` | Legal information |

Enquiry and teacher data are sent to the API through Next.js server actions (`src/app/actions/`).

## Tech stack

Next.js (App Router), React, Tailwind CSS, shadcn/ui (Radix UI), React Hook Form + Zod, Embla Carousel.

## Running locally

```bash
npm install
cp .env.local-example .env.local   # set API_BASE_URL / NEXT_PUBLIC_API_BASE_URL
npm run dev                        # http://localhost:3000
```
