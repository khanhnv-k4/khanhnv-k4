<div align="center">
  <h1>Nguyen Van Khanh</h1>
  <p><strong>Backend Engineer · TypeScript &amp; Node.js · Vietnam</strong></p>
  <p>
    <a href="https://github.com/khanhnv-k4">@khanhnv-k4</a> ·
    <a href="https://linkedin.com/in/khanh-nguyen-van-b37847341">LinkedIn</a> ·
    <a href="mailto:khanhdev1902@gmail.com">Email</a> ·
    <a href="https://www.facebook.com/khanhdeddo">Facebook</a>
  </p>
</div>

I build APIs for property management and e-commerce, and I use React and Next.js to build the screens that connect to them. Most of my work is in **TypeScript, NestJS, and PostgreSQL**.

I like turning tricky failure cases into regression tests. For example, if Firebase updates a password but the database write fails, can a simultaneous login still create a session with the old password?

## Recent engineering work

- **Authentication** — Worked on OTP login, rate limiting, and session invalidation, including tests for concurrent sign-ins and password changes.
- **Access control** — Built owner search and detail APIs that limit records and aggregate counts to the branches each staff member can access.
- **Audit logs** — Implemented filtered log searches and streamed CSV exports of up to 50,000 records using the same access rules as the on-screen results.

## Featured projects

### Mini Apartment Management System

[Source code](https://github.com/khanhnv-k4/Building-Management-System) · [Live demo](https://danjin-bms.vercel.app)

A full-stack app for managing apartment buildings, from monthly billing to conversations with residents.

- Scheduled invoice generation with BullMQ and integrated SePay to verify QR payments automatically.
- Built room chats, building-wide conversations, and announcements with Socket.IO and Redis.
- Added role-based access for staff and dashboards for tracking income and expenses.

`Next.js` `NestJS` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Socket.IO`

### LuxHouse

[Source code](https://github.com/khanhnv-k4/LuxHouse) · [Live demo](https://luxhouse.vercel.app)

A furniture store where shoppers can find products with AI-assisted search, pay by QR code, and follow their orders in real time.

- Managed refresh tokens in Redis so the backend can revoke them immediately.
- Implemented QR payment verification for concurrent transactions.
- Delivered order updates and notifications over WebSockets.

`React` `NestJS` `PostgreSQL` `Redis` `WebSocket` `Docker`

## Toolbox

| Area | Technologies |
| --- | --- |
| Backend | TypeScript, Node.js, NestJS, Express, REST, Socket.IO, BullMQ |
| Data | PostgreSQL, MySQL, Prisma, Redis |
| API design & testing | TypeSpec, OpenAPI, Postman |
| Authentication | Firebase Authentication, JWT |
| Frontend | React, Next.js, TanStack Query, Tailwind CSS |
| Development | Git, Docker, pnpm, Turborepo |
