# Advance Tech

Website for **Advance Tech**, the automotive and industrial filter division of Advanced Option Trading Company in Riyadh, Saudi Arabia.

**Live site:** https://advanced-option.com

It is a single-page site in English and Arabic with a searchable filter catalogue. Enquiries are sent through WhatsApp, so there is no backend or database.

## Features

- **English and Arabic:** a button in the header switches all content and changes the layout to right-to-left. The site always opens in English.
- **Filter catalogue:** search by name, part number, OEM compatibility or description, and filter by category (oil, air, fuel, cabin, hydraulic and industrial).
- **Product details:** a pop-up with the description, technical specifications and availability.
- **WhatsApp enquiries:** product buttons and the quotation form open WhatsApp with the message already filled in. The form does not send email or store anything.
- **Contact section:** phone, address, trading hours and an embedded Google Map.
- **Responsive layout:** on phones the catalogue starts collapsed, with a "View all" button.
- **Analytics:** Cloudflare Web Analytics.

## Tech stack

| Area | Used |
|---|---|
| Framework | Next.js 16 (App Router, static export) |
| UI | React 19, TypeScript, Tailwind CSS 4 |
| Components | shadcn/ui button, Radix UI, Lucide icons |
| Fonts | Geist and Geist Mono through `next/font` |
| Hosting | Netlify |

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/shaikSalmankhursheed/advanced.git
cd advanced
npm install
npm run dev
```

Open http://localhost:3000. No environment variables are needed.

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the static site into `out/` |
| `npm run lint` | Runs ESLint |

`npm start` does not work with this project, because it is exported as static files. To preview a production build, run `npm run build` and then `npx serve out`.

## Project structure

```text
src/
  app/
    layout.tsx        Page title, description, fonts and analytics
    page.tsx          The whole page: header, sections, catalogue, form, footer
    globals.css       Tailwind theme, colours and fonts
    icon.png          Browser tab icon
  assets/filters.png  Background image
  components/
    Logo.tsx          Logo with brand name
    ui/button.tsx     Shared button
  config/site.ts      All text, contact details, categories and products
  lib/utils.ts        Class name helper
public/
  logo.png            Company logo
  products/           Product photos
```

## Editing content

Most content is in `src/config/site.ts`, which has two objects: `siteConfigEn` for English and `siteConfigAr` for Arabic. **Make every change in both**, or the two languages will not match.

| To change | Edit |
|---|---|
| Phone, email or WhatsApp number | `contact` |
| Address | `address` |
| Buttons, headings and paragraphs | `translations` |
| Catalogue categories | `categories` |
| Products | `products` |

A few longer texts and the map are written directly in `src/app/page.tsx`.

### Adding a product

1. Put the photo in `public/products/`.
2. Add an entry like this to `products` in both `siteConfigEn` and `siteConfigAr`, using the same `id`:

```ts
{
  id: "sf-107",
  name: "Oil Filter ABC123",
  category: "oil", // must match an id in categories
  partNumber: "ABC123",
  oemCompatibility: "Toyota, Nissan",
  description: "Short description of the filter.",
  image: "/products/abc123.jpg",
  specifications: {
    Material: "Synthetic Fiber",
    Efficiency: "99%",
    Dimensions: "Standard",
    Lifespan: "15,000 km",
  },
  inStock: true, // false shows "On Request"
}
```

## Deployment

Netlify builds and publishes the site automatically on every push to `main`. The build command is `npm run build` and the output folder is `out`.

Before pushing, run `npm run build` and check the page in both languages, on desktop and mobile.

To undo a release, open the project's **Deploys** page in Netlify, choose an earlier deploy and publish it. Revert the commit as well, or the next push will bring the change back.

## Credits

Built by [BuglessCode](https://buglesscode.in/).
