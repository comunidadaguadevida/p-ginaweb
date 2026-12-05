# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
Static HTML/CSS, no framework (decided with Matias, 2026-12-03). Served by Cloudflare
Workers static assets from `public/`, configured in `wrangler.jsonc`. Branch `borrador`
deploys a preview; `main` is live at comunidadaguadevida.com. Email capture and delivery
run on Brevo (hosted form endpoint, double opt-in); no API keys live in this repo.

## Users
Men and women in Latin America and Spain who feel the need for a change, personal and
global, and are willing to take responsibility for it ("from victim to responsible").
They arrive mostly on a phone, from Instagram/Facebook reels, YouTube and ads. Many come
from a Christian background, from open to rigid; some see yoga as opposed to Jesus.

## Product Purpose
The public door of Comunidad Agua de Vida. It turns a visit into an email subscriber in
exchange for a free gift, and points to the community's social channels. The first gift
is the PDF "El Propósito Crístico", a one-year study program on Jesus' teaching. Later,
by email, people are invited to the Skool membership (USD 10/month: a weekly 1-hour
connection on Jesus' teaching plus a monthly health live). Goal: 100,000 subscribers.

## Positioning
A community, not a church, that follows the teaching of Yeshua (Jesus) as its spiritual
rector without imposing it, and joins three pillars: health, spiritual life and finances.
It offers a path of practice from darkness to light, lived in community; members'
contributions help build a real wellness and retreat center.

## Operating Context
- Visitors come from reels, YouTube and ads; most on mobile.
- Emails are segmented from day one by gift, chosen interests and clicks, never by
  labels about faith (religion is sensitive data under GDPR and Latin American laws).
- Social channels: Instagram, Facebook and YouTube of the community.

## Capabilities and Constraints
- Undecided: Facebook and YouTube URLs, contact email for the privacy page, logo files.
- No payment on the site; membership lives on Skool.
- Content changes go to `borrador` first; `main` only on Matias's "subilo".

## Brand Commitments
- Name: Comunidad Agua de Vida. Slogan: "Cambia tu frecuencia, cambia tu vida".
- Voice: the community speaks ("nosotros"), Spanish with "vos" leaning neutral, for
  Latin America and Spain; no strong Argentine idioms.
- Yeshua (Jesus) is named clearly as spiritual rector: "Seguimos una enseñanza, no la
  imponemos". No faith conditions to join.
- Never ask for money for the center. No medical or income promises. Bible quotes only
  from Reina-Valera 1909, never invented. Claude never speaks for Jesus.
- Logo and photos: the same ones used on the community's Instagram and Facebook (files
  not yet in the repo).
- Ads and landing copy pass the Meta policy review before publishing.

## Evidence on Hand
- The gift PDF: `public/descargas/` (copy of El Propósito Crístico programa anual v5,
  18 pages, from cerebro-comunidad `docs/programa/`).
- No testimonials, member counts or results exist yet. Do not fabricate any.

## Product Principles
1. Invite, never impose: the teaching is offered, people stay or leave freely.
2. From the outside in: first study, health and practice; deeper rules come with time.
3. One clear next step per page.
4. Real material only: real gifts, real people, real quotes with their source.

## Accessibility & Inclusion
Mobile-first, readable for older visitors (large body text, high contrast), Spanish only.
