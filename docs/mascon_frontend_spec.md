# Frontend Spec — Mascon Ltd

## Project Structure

```
/app
  /layout.tsx           # Root layout, Navbar, Footer
  /page.tsx             # Home
  /properties
    /page.tsx           # Properties listing
    /[slug]/page.tsx    # Property detail
  /landowners
    /page.tsx
  /about
    /page.tsx
  /contact
    /page.tsx
  /api
    /contact/route.ts   # Form submission handler

/components
  /ui                   # Reusable primitives (Button, Badge, Card, etc.)
  /sections             # Page-level section components
  /layout               # Navbar, Footer

/lib
  /sanity.ts            # Sanity client + query helpers
  /types.ts             # Shared TypeScript types

/sanity                 # Sanity schema definitions (if using Sanity Studio embedded)
```

## Design Tokens

```css
/* Colors */
--color-primary: #2D4A2D;       /* Deep forest green */
--color-primary-light: #3D6B3D;
--color-accent: #C9A84C;        /* Gold/amber */
--color-bg: #FAF7F0;            /* Warm cream */
--color-bg-dark: #2D4A2D;       /* Green sections */
--color-text: #1A1A1A;
--color-text-muted: #6B6B6B;
--color-white: #FFFFFF;

/* Typography */
--font-heading: 'Playfair Display', serif;
--font-body: 'Inter', sans-serif;

/* Spacing scale: 4px base, Tailwind defaults */
```

## Components

### Navbar
- Logo left, nav links center/right
- Transparent on hero, solid on scroll (sticky)
- Mobile: hamburger menu with slide-in drawer
- CTA button: "Get In Touch" → `/contact`

### Footer
- Logo + tagline
- Quick links column
- Contact info column
- Social icons
- Copyright line

---

## Pages

### Home (`/`)

Sections in order:

1. **Hero** — Full-bleed background image, headline, subheading, two CTAs (View Properties, Contact Us). Image from CMS or static asset.

2. **Stats Bar** — 4 stats (e.g. Projects, Years, Clients, Awards). Hardcoded or from a CMS singleton if client wants to update.

3. **Featured Properties** — Heading + grid of 3 PropertyCard components pulled from CMS (featured flag). "View All" link to `/properties`.

4. **Trust Section** — "Building Trust Through Quality" — 4 feature icons with short text. Static content.

5. **Testimonial** — Single featured quote, author, role. Pulled from Testimonials CMS type.

6. **Lifestyle Gallery** — 2x2 image grid with overlay labels. Images from CMS or static.

7. **Landowner CTA Banner** — Full-bleed green section, headline, two buttons. Static.

---

### Properties (`/properties`)

- Filter bar: All / Apartment / Duplex / Villa (client-side filter on type field)
- Grid of `PropertyCard` components — all properties from CMS
- Each card: thumbnail, title, location, type badge, status badge, "View Details" link

**Property Detail (`/properties/[slug]`)**
- Hero image (or gallery slider)
- Title, location, status
- Full description
- Features list
- Gallery grid
- Contact CTA at bottom

---

### Landowners (`/landowners`)

Sections:

1. **Hero** — Full-bleed image, headline, tagline
2. **Why Partner With Us** — 3 feature blocks with icons
3. **Process Steps** — "How We Build Together" — 4 horizontal steps
4. **FAQ Accordion** — Static Q&A, collapsible
5. **Ready CTA** — Centered banner with button → `/contact`

---

### About (`/about`)

Sections:

1. **Hero** — Company name, tagline, background image
2. **Mission/Vision/Values** — 3 columns, green background
3. **About Body** — Two-column: text left, image right
4. **Team Grid** — Cards from Team Member CMS type (photo, name, role)
5. **Journey Timeline** — Vertical timeline. Milestone year + text. Static or CMS.
6. **Video Section** — "Watch Our Story" — embed YouTube/Vimeo URL from CMS or static
7. **Stats Bar** — Same as homepage or variant

---

### Contact (`/contact`)

- Two-column layout: form left, office details right
- **Form fields:** Name, Phone, Email, Type of Inquiry (dropdown), Message
- Client-side validation (react-hook-form + zod)
- Submit → POST `/api/contact` → show success/error state
- Office details: address, phone, email — static or CMS singleton

---

## Shared Components

### `PropertyCard`
```tsx
interface PropertyCardProps {
  title: string
  location: string
  type: 'apartment' | 'duplex' | 'villa'
  status: 'available' | 'sold' | 'upcoming'
  thumbnail: string
  slug: string
}
```

### `SectionHeader`
- Eyebrow text (small caps, muted), heading, optional subheading
- Used across all pages for consistency

### `Button`
- Variants: `primary` (gold filled), `outline` (white border on dark bg), `ghost`
- Sizes: `sm`, `md`, `lg`

---

## Data Fetching

- All CMS queries run server-side via `async` Server Components
- No client-side CMS fetching — data fetched at request time or statically where possible
- ISR (Incremental Static Regeneration): `revalidate = 60` on property pages — so CMS updates reflect within 1 minute without a redeploy
- Contact form is the only client-side interaction

## SEO

- Each page has a `generateMetadata()` export
- Property detail pages generate OG image via `opengraph-image.tsx` or static fallback
- `sitemap.ts` and `robots.ts` in `/app`

## Dependencies

```
next
react
tailwindcss
@sanity/client (or contentful)
react-hook-form
zod
resend (or nodemailer)
clsx
lucide-react
```
