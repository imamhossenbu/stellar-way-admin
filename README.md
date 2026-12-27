<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="Stellar Way: Admin Panel screenshots">

# Stellar Way: Admin Panel

**Admin panel for the Stellar Way ordering and delivery platform: orders, riders, menus, bookings and statistics**

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO">
<img src="https://img.shields.io/badge/GSAP-0AE448?style=flat-square&logo=gsap&logoColor=black" alt="GSAP">

<a href="https://stellar-way-admin.vercel.app"><b>Live site</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/stellar-way"><b>stellar-way</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/stellar-way-server"><b>stellar-way-server</b></a>

</div>

---

## The site it runs

<img src="docs/images/screen-1.webp" width="100%" alt="The customer site this panel runs">

<sub>The customer site this panel runs</sub>

## Features

- Orders, riders and users
- Menus, categories, chefs and offers
- Table and event bookings
- Blog, gallery, FAQ and feedback
- Statistics

## Tech stack

Next.js, TypeScript, NextAuth, TanStack Query, Socket.IO client, Leaflet, Recharts

## Run locally

```bash
git clone https://github.com/imamhossenbu/stellar-way-admin.git
cd stellar-way-admin
npm install
```

Create a `.env.local` file with your own values:

```env
NEXTAUTH_SECRET=
NEXT_PUBLIC_API_URL=
NEXT_PUBLIC_SOCKET_URL=
```

Then start it:

```bash
npm run dev
```

## Related repositories

- [stellar-way](https://github.com/imamhossenbu/stellar-way): Restaurant ordering and delivery platform with live order tracking, rider messaging and event booking. Built with Next.js.
- [stellar-way-server](https://github.com/imamhossenbu/stellar-way-server): API for the Stellar Way ordering and delivery platform: orders, riders, payments and real-time updates. Express, TypeScript and MongoDB.
