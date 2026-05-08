# Backend Spec — Mascon Ltd

> This is a frontend-heavy static site. The "backend" is: CMS schema, one API route for the contact form, and Vercel deployment config. No database, no auth, no server.

---

## CMS Schema (Sanity)

### `property`
```js
{
  name: 'property',
  type: 'document',
  fields: [
    { name: 'title',        type: 'string',   required: true },
    { name: 'slug',         type: 'slug',     source: 'title' },
    { name: 'featured',     type: 'boolean',  default: false },
    { name: 'type',         type: 'string',   options: ['apartment', 'duplex', 'villa'] },
    { name: 'status',       type: 'string',   options: ['available', 'sold', 'upcoming'] },
    { name: 'location',     type: 'string' },
    { name: 'shortDesc',    type: 'text',     rows: 3 },
    { name: 'description',  type: 'array',    of: [{ type: 'block' }] }, // rich text
    { name: 'features',     type: 'array',    of: [{ type: 'string' }] },
    { name: 'thumbnail',    type: 'image' },
    { name: 'gallery',      type: 'array',    of: [{ type: 'image' }] },
  ]
}
```

### `teamMember`
```js
{
  name: 'teamMember',
  type: 'document',
  fields: [
    { name: 'name',   type: 'string' },
    { name: 'role',   type: 'string' },
    { name: 'photo',  type: 'image' },
    { name: 'bio',    type: 'text', rows: 3 },
    { name: 'order',  type: 'number' }, // for manual ordering
  ]
}
```

### `testimonial`
```js
{
  name: 'testimonial',
  type: 'document',
  fields: [
    { name: 'quote',      type: 'text',    rows: 4 },
    { name: 'author',     type: 'string' },
    { name: 'role',       type: 'string' },
    { name: 'photo',      type: 'image',   optional: true },
    { name: 'featured',   type: 'boolean', default: false },
  ]
}
```

---

## API Routes

### `POST /api/contact`

**File:** `/app/api/contact/route.ts`

**Request body:**
```json
{
  "name": "string",
  "phone": "string",
  "email": "string",
  "inquiryType": "string",
  "message": "string"
}
```

**Logic:**
1. Validate body with Zod schema (same schema shared with frontend)
2. Send email via Resend (or Nodemailer with SMTP)
3. Return `200` on success, `400` on validation fail, `500` on send fail

**Implementation:**
```ts
import { Resend } from 'resend'
import { z } from 'zod'

const schema = z.object({
  name: z.string().min(1),
  phone: z.string().min(1),
  email: z.string().email(),
  inquiryType: z.string().min(1),
  message: z.string().min(10),
})

const resend = new Resend(process.env.RESEND_API_KEY)

export async function POST(req: Request) {
  const body = await req.json()
  const parsed = schema.safeParse(body)
  if (!parsed.success) return Response.json({ error: 'Invalid input' }, { status: 400 })

  await resend.emails.send({
    from: 'website@mascon.com',
    to: process.env.CONTACT_EMAIL!,
    subject: `New inquiry from ${parsed.data.name}`,
    text: `...` // format fields
  })

  return Response.json({ success: true })
}
```

---

## Environment Variables

```env
# CMS
NEXT_PUBLIC_SANITY_PROJECT_ID=
NEXT_PUBLIC_SANITY_DATASET=production
SANITY_API_TOKEN=           # read-only token for server queries

# Email
RESEND_API_KEY=
CONTACT_EMAIL=info@mascon.com
```

---

## CMS Queries (Sanity GROQ)

```groq
// All properties
*[_type == "property"] | order(_createdAt desc) {
  title, slug, type, status, location, shortDesc, thumbnail, featured
}

// Featured properties (homepage)
*[_type == "property" && featured == true][0...3] {
  title, slug, type, status, location, shortDesc, thumbnail
}

// Single property by slug
*[_type == "property" && slug.current == $slug][0] {
  title, location, type, status, description, features, thumbnail, gallery
}

// Team members ordered
*[_type == "teamMember"] | order(order asc) {
  name, role, photo, bio
}

// Featured testimonial
*[_type == "testimonial" && featured == true][0] {
  quote, author, role, photo
}
```

---

## Vercel Config

**`vercel.json`** (optional, mostly defaults work):
```json
{
  "framework": "nextjs"
}
```

**Recommended settings in Vercel dashboard:**
- Add all env vars under Project → Settings → Environment Variables
- Enable automatic deployments on `main` branch push
- Custom domain: point client's domain DNS to Vercel nameservers or add A/CNAME record

---

## Revalidation Strategy

| Page | Strategy | Revalidate |
|---|---|---|
| Home | ISR | 60s |
| Properties listing | ISR | 60s |
| Property detail | ISR | 60s |
| Landowners | Static | on deploy |
| About | ISR | 300s |
| Contact | Static | on deploy |

If using Sanity, optionally set up a **revalidation webhook**: Sanity → on publish → POST to `/api/revalidate` → call `revalidatePath()`. This gives instant updates instead of waiting for ISR window.
