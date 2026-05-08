# PRD — Mascon Ltd Portfolio Website

## Overview

A marketing and portfolio website for Mascon Ltd, a housing development company. The site showcases their properties, attracts landowner partners, and communicates brand identity. Content is managed by the client via a headless CMS with no developer intervention required for updates.

## Goals

- Establish Mascon's digital presence and brand credibility
- Showcase property portfolio with filterable listings
- Convert landowner leads via a dedicated pitch page
- Provide a simple contact channel for prospects
- Enable non-technical client to update all content independently

## Stack

- **Frontend:** Next.js 14+ (App Router)
- **CMS:** Sanity (or Contentful)
- **Hosting:** Vercel
- **Forms:** Resend or Nodemailer via Next.js API route
- **Styling:** Tailwind CSS

## Pages

| Page | Route | Purpose |
|---|---|---|
| Home | `/` | Brand intro, featured properties, social proof |
| Properties | `/properties` | Full property portfolio listing |
| Landowners | `/landowners` | Partner pitch for landowners |
| About Us | `/about` | Company story, team, mission |
| Contact | `/contact` | Contact form + office info |

## Content Types (CMS)

### 1. Property
Fields: title, slug, thumbnail, gallery, location, type (apartment/duplex/villa), status (available/sold/upcoming), short description, full description, features list

### 2. Team Member
Fields: name, role, photo, bio (optional)

### 3. Testimonial
Fields: quote, author name, author role/designation, photo (optional)

## Non-functional Requirements

- Mobile responsive (all breakpoints)
- SEO: meta title, description per page; OG tags
- Page load performance: target 90+ Lighthouse score on desktop
- Contact form: server-side submission, no exposed credentials
- CMS: client can add/edit/delete all three content types without dev help

## Out of Scope

- User authentication
- Payment or booking flows
- Blog or news section
- Admin dashboard beyond CMS studio
- Multi-language support

## Handoff

- Deployed to Vercel, connected to client's custom domain
- CMS studio access handed to client with a short usage guide
- No ongoing maintenance contract unless separately agreed
