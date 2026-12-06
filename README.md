# Synapse Marketing Agency

**CREATE. CONNECT. GROW.**

Official website for Synapse Marketing Agency, a founder-led digital marketing and web development studio in Quetta, Balochistan, Pakistan.

Live site: [https://www.synapsepk.com](https://www.synapsepk.com)

Synapse helps local businesses, startups and growing companies build a digital presence, reach customers and grow. The studio combines marketing, websites, creative work and practical strategy. It is a growing agency. This repository does not invent clients, awards, revenue, years of experience or case-study results.

## Brand

| | |
|---|---|
| Name | Synapse Marketing Agency |
| Tagline | CREATE. CONNECT. GROW. |
| Market | Quetta, Balochistan and businesses across Pakistan |
| Languages | English and Urdu. Urdu uses a right-to-left layout. |
| Look | Near-black background, off-white type, lime accent from the logo |
| Logo | `public/logo-mark.png` |
| Favicon | `public/favicon-32.png` |
| Hero film | `public/logo-video.mp4` (plays once on the home page, then stops) |

Colors used on the site: background `#09090B`, text `#F4F1EA`, accent `#8FE24A`.

Headlines use Plus Jakarta Sans. Body text uses Inter. Urdu uses Noto Nastaliq Urdu and Noto Sans Arabic.

## Contact

| | |
|---|---|
| Email | synapseagency.pk@gmail.com |
| Phone | +92 330 3129882 |
| WhatsApp | [wa.me/923303129882](https://wa.me/923303129882) |
| Instagram | [@synapsemarketingagency](https://www.instagram.com/synapsemarketingagency) |
| TikTok | [@synapsemarketingagency](https://www.tiktok.com/@synapsemarketingagency) |
| Linktree | [linktr.ee/synapsemarketingagency](https://linktr.ee/synapsemarketingagency) |

## Screenshots

These files live in the `docs` folder of this repository.

### Home

[https://www.synapsepk.com/](https://www.synapsepk.com/)

Logo film, headline, services, process, industries and team.

![Home 1](docs/home-1.jpg)
![Home 2](docs/home-2.jpg)
![Home 3](docs/home-3.jpg)
![Home 4](docs/home-4.jpg)

### Services

[https://www.synapsepk.com/services](https://www.synapsepk.com/services)

![Services 1](docs/services-1.jpg)
![Services 2](docs/services-2.jpg)

Each service also has its own page:

| Service | Page |
|---|---|
| Meta Ads | [/services/meta-ads](https://www.synapsepk.com/services/meta-ads) |
| Web development | [/services/web-development](https://www.synapsepk.com/services/web-development) |
| Social media | [/services/social-media](https://www.synapsepk.com/services/social-media) |
| SEO | [/services/seo](https://www.synapsepk.com/services/seo) |
| Brand identity | [/services/brand-identity](https://www.synapsepk.com/services/brand-identity) |
| Business growth consultancy | [/services/consultancy](https://www.synapsepk.com/services/consultancy) |
| Reels and video production | [/services/video](https://www.synapsepk.com/services/video) |

Ad spend, hosting and domain fees are separate unless a written proposal says otherwise.

### Pricing

[https://www.synapsepk.com/pricing](https://www.synapsepk.com/pricing)

Reel, Meta Ads, social and website packages, plus starting rates for SEO, brand and consultancy.

![Pricing 1](docs/pricing-1.jpg)
![Pricing 2](docs/pricing-2.jpg)
![Pricing 3](docs/pricing-3.jpg)

The client share link is [https://www.synapsepk.com/packages](https://www.synapsepk.com/packages). Same boards, no full site menu. Buttons go to WhatsApp.

![Packages 1](docs/packages-1.jpg)
![Packages 2](docs/packages-2.jpg)
![Packages 3](docs/packages-3.jpg)

Published rates live in `src/lib/content.ts`. The live pricing page is the source of truth.

### About

[https://www.synapsepk.com/about](https://www.synapsepk.com/about)

Story, vision, mission and why a business would work with Synapse. No invented awards or client logos.

![About 1](docs/about-1.jpg)
![About 2](docs/about-2.jpg)

### Team

[https://www.synapsepk.com/team](https://www.synapsepk.com/team)

| Name | Role |
|---|---|
| Meerak Baloch | Founder and CEO |
| Soaima Tahir | Co-founder and Senior Web Developer |
| Muzammil Mehmood | Performance Marketing |
| Tahir Majeed | Growth Marketing |
| Muqaddas Saba | Creative design and social media |
| Shahzor Ahmed | AI automation and chatbots |

Photos live in `public/team/`.

![Team 1](docs/team-1.jpg)
![Team 2](docs/team-2.jpg)

### Blog

[https://www.synapsepk.com/blog](https://www.synapsepk.com/blog)

Articles written from the agency’s own services. Each article has its own URL under `/blog/`.

![Blog 1](docs/blog-1.jpg)
![Blog 2](docs/blog-2.jpg)

### Process

[https://www.synapsepk.com/process](https://www.synapsepk.com/process)

Discover, plan, create and launch.

![Process](docs/process-1.jpg)

### Contact

[https://www.synapsepk.com/contact](https://www.synapsepk.com/contact)

Free consultation form. Name, email, phone, business name and service are required. Budget and extra notes are optional. A new inquiry is saved for the staff inbox and prepared for email and WhatsApp. The visitor is not asked to forward it.

![Contact](docs/contact-1.jpg)

### Other pages

| Page | URL |
|---|---|
| Privacy | [https://www.synapsepk.com/privacy](https://www.synapsepk.com/privacy) |
| Terms | [https://www.synapsepk.com/terms](https://www.synapsepk.com/terms) |
| Portfolio | [https://www.synapsepk.com/work](https://www.synapsepk.com/work) opens the home page. No fake client projects are shown. |
| Inbox | `/inbox` is staff only. It is not in the header. Credentials are not stored in this file. |

## What a visitor can do

- Switch English and Urdu from the header. Urdu flips the layout to RTL.
- Open any service, compare packages, and start on WhatsApp or the contact form.
- Use the on-site chat in English, Urdu script or Roman Urdu. The chat only answers from facts already on the website. If it does not know, it says so and gives the WhatsApp number.
- Watch the logo film once when the home page is opened or returned to. It does not loop forever.

## Frontend

| | |
|---|---|
| Language | TypeScript, React 19 |
| Routing | TanStack Router, one file per page in `src/routes` |
| Framework | TanStack Start |
| Styling | Tailwind CSS 4, tokens in `src/styles.css` |
| Forms | React Hook Form and Zod |
| Copy | `src/lib/i18n.tsx` (English and Urdu together) |
| Services, packages, team | `src/lib/content.ts` |
| Phone, email, social links | `src/lib/site.ts` |
| Chat answers | `src/lib/chatbot.ts` (website facts only, no paid chat API) |

Main interface files:

- `src/routes/__root.tsx` — page shell, fonts, favicon, analytics
- `src/components/layout/shell.tsx` — header, footer, WhatsApp, chat
- `src/components/layout/header.tsx` — navigation and language
- `src/components/layout/footer.tsx` — black footer
- `src/components/sections/pricing-boards.tsx` — package cards, also used by `/packages`
- `src/routes/contact.tsx` — consultation form
- `src/routes/inbox.tsx` — staff inbox
- `public/` — logo, video, team photos, page backgrounds, `robots.txt`, `sitemap.xml`, `llms.txt`

## Backend

TanStack Start runs a Node server on Vercel.

| File | Job |
|---|---|
| `src/lib/inquiries.ts` | Save, list and delete inquiries |
| `src/lib/inbox-auth.server.ts` | Check staff login and issue a signed token |
| `migrations/0002_inquiries.sql` | Inquiries table |

The `inquiries` table stores id, full name, email, phone, business name, service, budget, details and the time received.

A form submission is saved in that table, prepared as an email to synapseagency.pk@gmail.com, and can be opened on the agency WhatsApp. Budget and the long note are optional. Name, email, phone, business name and service are required. Visitor text is escaped before it is placed in email HTML.

The inbox can copy one row, copy the whole sheet, download Excel, delete one row, or clear the list. The staff token expires after 12 hours. On Vercel the database is the record that must be kept. The server disk is temporary.

## Hosting

| | |
|---|---|
| Code | This GitHub repository |
| App host | Vercel, Node 20 or newer |
| Domain DNS | Hostinger |
| Public site | [https://www.synapsepk.com](https://www.synapsepk.com) |
| Build | `npm run build` |

Hostinger does not run the website code. It only points the domain at Vercel. A push to the `main` branch deploys the live site.

Local check:

```bash
npm install
npm run dev
