# Stellar Way: Admin Panel

Admin panel for the Stellar Way ordering and delivery platform: orders, riders, menus, bookings and statistics. Built with Next.js.

**Live:** https://stellar-way-admin.vercel.app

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
