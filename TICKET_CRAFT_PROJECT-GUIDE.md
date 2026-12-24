# TicketCraft — Complete Project & Interview Guide

This document explains how **TicketCraft** works end-to-end, why key architectural decisions were made, and how to explain them clearly in technical interviews.

---

## 1. What TicketCraft Does (30-Second Pitch)

TicketCraft is a full-stack event ticketing platform with three roles (**Attendee**, **Organizer**, **Admin**).

- **Attendees** browse approved events, see live seat availability, reserve tickets, pay via **Stripe Checkout** (test mode), and receive printable **QR entry passes**.
- **Organizers** create events (submitted as `pending` for moderation), edit/complete/delete their events, and track revenue and orders.
- **Admins** approve or reject events (with a required rejection reason), manage user roles and block status, and audit all platform payments.

The two core engineering guarantees are:
1. **No overselling**: Concurrent buyers cannot buy more seats than exist because seat reservation uses a single atomic MongoDB conditional update.
2. **Server-trusted pricing and payments**: Ticket prices are read from the database on the server, and orders only become `paid` after the server verifies the Checkout Session directly with Stripe.

---

## 2. System Architecture & Tech Stack

The project is split into two repositories:

| Layer | Repository | Stack | Hosting |
|---|---|---|---|
| **Frontend** | `ticket-craft-client` | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, HeroUI, TanStack Query, Axios, Zod, `react-hook-form`, `recharts`, `qrcode.react` | Vercel |
| **Backend** | `ticketCraft-server` | Node.js, Express 5, TypeScript, MongoDB + Mongoose, JWT (`jsonwebtoken`), `bcryptjs`, `google-auth-library`, Stripe Node SDK, Zod, `helmet`, `express-rate-limit` | Render |
| **Tests** | `ticketCraft-server/tests` | Vitest, Supertest, `mongodb-memory-server` | Local / CI |

---

## 3. Data Models (`ticketCraft-server/src/models/`)

1. **User (`user.model.ts`)**:
   - `name`, `email` (unique), `passwordHash` (nullable for Google-only accounts), `googleId`, `photoUrl`
   - `role`: `'attendee' | 'organizer' | 'admin'`
   - `status`: `'active' | 'blocked'`
2. **Event (`event.model.ts`)**:
   - `organizerId` (ref `User`)
   - `title`, `description`, `category`, `venue`, `city`, `imageUrl`, `startsAt`
   - `priceMinor` (stored in integer minor units, e.g. cents/paisa, to avoid floating-point rounding bugs), `currency`
   - `totalSeats`, `availableSeats`, `maxPerOrder`
   - `status`: `'pending' | 'approved' | 'rejected' | 'completed'`, `rejectionReason`
3. **Order (`order.model.ts`)**:
   - `userId` (ref `User`), `eventId` (ref `Event`)
   - `quantity`, `unitPriceMinor`, `totalMinor`, `currency`
   - `status`: `'pending' | 'paid' | 'cancelled' | 'expired'`
   - `paymentStatus`: `'unpaid' | 'paid' | 'refunded'`
   - `stripeSessionId`, `checkoutUrl`, `expiresAt`, `paidAt`
   - `ticketCodes`: array of unique strings (generated only when `paid`)

---

## 4. Core End-to-End Flows

### A. Authentication & Role-Based Access Control (RBAC)

- **Email/Password**: Passwords are hashed with `bcryptjs` on registration (`POST /api/auth/register`). Users can choose `attendee` or `organizer` at sign-up (`admin` cannot be self-assigned).
- **Google OAuth 2.0**:
  - Client uses a full-page OAuth 2.0 redirect (`GoogleSignInButton.tsx`) instead of a popup window so browser popup blockers do not block login.
  - After Google redirects back with `#access_token=...` in the URL hash, `AuthProvider` (`src/lib/auth-context.tsx`) extracts the token, clears the hash from the URL, and sends it to `POST /api/auth/google`.
  - Server verifies either an `idToken` or `accessToken` using `google-auth-library` (`src/lib/google-oauth.ts`), finds or creates the user, and returns a signed JWT.
- **Token Verification (`verifyToken` in `src/middleware/verify-token.ts`)**:
  - Extracts `Authorization: Bearer <token>`, verifies the JWT signature, and **queries MongoDB for the user** on every protected request.
  - Why query the DB instead of trusting the JWT claims alone? If an admin blocks a user or changes their role, the change takes effect immediately on the very next API call instead of waiting for the JWT to expire.
- **Frontend Guards**:
  - `PrivateRoute.tsx` redirects unauthenticated users to `/login?next=<safePath>` (`safe-next.ts` prevents open-redirect attacks by allowing only relative paths starting with `/`).
  - `RoleGuard.tsx` checks `user.role` against the route's allowed roles (`attendee`, `organizer`, `admin`).

### B. Atomic Seat Reservation & Race Condition Prevention

This is the most important backend flow to explain in an interview.

**The Problem**:
If two buyers both click "Reserve" for the last 2 seats at the exact same millisecond, a naive `read -> check -> save` approach causes a race condition:
1. Request A reads `availableSeats = 2` (passes check `2 >= 2`).
2. Request B reads `availableSeats = 2` (passes check `2 >= 2`).
3. Both subtract `2` and save -> `availableSeats` becomes `-2` (oversold!).

**How TicketCraft Solves It (`createOrder` in `src/modules/orders/orders.service.ts`)**:
Instead of reading first and writing later, TicketCraft executes a **single atomic conditional update** in MongoDB:

```ts
const reservedEvent = await EventModel.findOneAndUpdate(
  {
    _id: input.eventId,
    status: 'approved',
    startsAt: { $gt: new Date() },
    availableSeats: { $gte: input.quantity },
  },
  { $inc: { availableSeats: -input.quantity } },
  { returnDocument: 'after' },
);
```

- MongoDB acquires a document-level write lock for `findOneAndUpdate`. Only one request can match `availableSeats: { $gte: quantity }` and decrement it.
- The losing request receives `null` from `findOneAndUpdate`, and the server returns `409 Conflict` (`NOT_ENOUGH_SEATS`) with the current remaining seat count.
- **Verification**: Tested both in `tests/orders.test.ts` (parallel `Promise.all` requests competing for limited seats) and via `scripts/race-demo.ts` against a live server.

### C. Real-Time Seat Updates (SSE + Polling Fallback)

- Whenever seats are reserved (`createOrder`), released (`cancelOrder` or `expireStaleOrders`), the server calls `emitSeatUpdate()` (`src/lib/seat-events.ts`), which emits on an in-memory `EventEmitter` channel `seats:<eventId>`.
- `GET /api/events/:id/stream` keeps an HTTP **Server-Sent Events (SSE)** connection open and streams `{ availableSeats, totalSeats }` JSON frames whenever that event changes.
- On the client, `BuyPanel.tsx` opens an `EventSource` to `/api/events/${id}/stream` and updates the TanStack Query cache (`queryClient.setQueryData`) immediately without reloading the page. It also keeps a `15_000 ms` `refetchInterval` in `useQuery` as a fallback.

### D. Stripe Checkout & Stale Order Expiry

1. **Creating an Order (`POST /api/orders`)**:
   - Seats are reserved immediately, and an order is created with `status: 'pending'` and `expiresAt = now + RESERVATION_MINUTES` (so abandoned checkouts do not lock seats forever).
   - If `totalMinor === 0` (free event), the order is marked `paid` immediately and ticket codes are generated without calling Stripe.
   - Otherwise, the server creates a Stripe Checkout Session (`src/lib/stripe.ts`) using the server-calculated `unitPriceMinor * quantity` and returns `{ order, checkoutUrl }`.
   - If Stripe fails to create a session, the server immediately rolls back the reserved seats (`$inc: { availableSeats: +quantity }`) and removes/cancels the pending order.
2. **Confirming Payment (`POST /api/payments/confirm`)**:
   - After Stripe redirects the user to `/payment/success?session_id=...`, the client calls `POST /api/payments/confirm` with `{ sessionId }`.
   - The server calls `stripe.checkout.sessions.retrieve(sessionId)` (`confirmStripePayment` in `src/modules/payments/payments.service.ts`) and verifies `paymentStatus === 'paid'`.
   - It uses a conditional update `{ _id: order.id, userId, status: 'pending' }` to mark the order `paid`, clear `expiresAt`, and generate unique ticket codes (`generateTicketCodes`). If called twice (e.g. page refresh), it is **idempotent** and returns the existing paid order without regenerating codes.
3. **Background Expiry Job (`src/jobs/expire-orders.ts`)**:
   - `startExpiryJob(60_000)` runs every 60 seconds, finds `pending` orders where `expiresAt <= now`, atomically flips `status` from `'pending'` to `'expired'` via `findOneAndUpdate`, increments `availableSeats` back on the event, and emits an SSE seat update.
   - Using `findOneAndUpdate({ _id, status: 'pending' }, { status: 'expired' })` guarantees seats are restored at most once even if two job runs overlap.

### E. QR Entry Passes (`TicketPassList.tsx`)

- Paid orders store an array of unique `ticketCodes` (one per ticket quantity).
- `TicketPassList.tsx` renders each ticket as a printable entry pass card with a QR code (`QRCodeSVG` from `qrcode.react`) encoding the ticket code, plus a `Print Passes` button (`window.print()`).

---

## 5. Key Design Decisions & Trade-Offs (Interview Favorites)

1. **Why `localStorage` for the JWT instead of `httpOnly` cookies?**
   - The client (Vercel) and API server (Render) are hosted on different domains. Cross-site `httpOnly` cookies face strict `SameSite` and third-party cookie restrictions in modern browsers.
   - Storing the JWT in `localStorage` (isolated in `src/lib/auth-storage.ts`) and sending `Authorization: Bearer <token>` avoids cross-domain cookie issues.
   - **Trade-off**: `localStorage` is readable by JavaScript if XSS occurs. Mitigations: no `dangerouslySetInnerHTML` anywhere in the client, strict Zod validation, and the server re-verifies `status` (`blocked`) and `role` from MongoDB on every request. If both apps shared one root domain, `httpOnly; Secure; SameSite=Lax` cookies would be preferred.

2. **Why `POST /api/payments/confirm` instead of Stripe Webhooks?**
   - Local development and free-tier single-instance deployments do not always have a public webhook secret or Stripe CLI tunnel running.
   - Having `/payment/success` call `POST /api/payments/confirm` lets the server verify the session directly with Stripe's API using `STRIPE_SECRET_KEY`.
   - **Trade-off**: If a user closes the browser tab on Stripe before redirecting back to `/payment/success`, the order stays `pending` until confirmed or expired. In a production scaling phase, adding a Stripe `checkout.session.completed` webhook alongside `/confirm` (both idempotent) covers that edge case.

3. **Why SSE (`EventSource`) instead of WebSockets?**
   - Seat count updates are strictly **one-way** (server -> client). Attendees do not send high-frequency messages back over a socket.
   - SSE works over standard HTTP/HTTPS without extra socket servers or protocol upgrades, and browsers automatically reconnect `EventSource` if a connection drops.
   - **Limitation**: The current `EventEmitter` (`src/lib/seat-events.ts`) is in-memory for a single Node process. Scaling to multiple server instances would require replacing it with Redis Pub/Sub or MongoDB Change Streams.

4. **Why store prices in minor units (`priceMinor`)?**
   - JavaScript floating-point math (`0.1 + 0.2 === 0.30000000000000004`) causes rounding errors in currency calculations, and Stripe's API expects integer minor units (e.g. `1000` for `$10.00`).

5. **Admin Safety Guards (`ticketCraft-server/src/modules/admin/`)**:
   - An admin cannot demote or block their own account, and cannot demote the last remaining `admin` in the database—preventing accidental platform lockout.
   - Deleting an event with existing `paid` orders is blocked with `409 Conflict`.

---

## 6. Common Interview Questions & Short Answers

**Q: How do you prevent two users from buying the last ticket at the same time?**
> "I use a single MongoDB `findOneAndUpdate` query with `{ availableSeats: { $gte: quantity } }` and `{ $inc: { availableSeats: -quantity } }`. Because MongoDB executes single-document updates atomically, only one request can match and decrement the count; the second gets `null` and returns `409 NOT_ENOUGH_SEATS`."

**Q: What happens if a user reserves a ticket, goes to Stripe, and never pays?**
> "The order is created as `pending` with an `expiresAt` timestamp (`RESERVATION_MINUTES`). Either the user cancels it manually (`PATCH /api/orders/:id/cancel`), or the background job (`expireStaleOrders`) runs every minute, atomically flips `pending` to `expired`, restores `availableSeats` with `$inc`, and pushes the updated seat count over SSE."

**Q: How do you handle real-time seat updates on the event page?**
> "The server emits seat changes via an `EventEmitter` to an SSE endpoint (`GET /api/events/:id/stream`). The client's `BuyPanel` subscribes with `EventSource` and patches the TanStack Query cache in place, with a 15-second query refetch as fallback."

**Q: Why did you choose Google OAuth redirect flow instead of the popup?**
> "The GIS popup flow (`ux_mode: 'popup'`) was blocked by browser popup blockers on production. Switching to a full-page OAuth 2.0 redirect avoids popup blockers completely. On callback, `AuthProvider` reads `access_token` from the URL hash, clears the hash with `window.history.replaceState`, and exchanges it with `POST /api/auth/google` where the server verifies it via `google-auth-library`."

**Q: How do you make sure a blocked user can't keep using an old JWT?**
> "`verifyToken` middleware verifies the JWT signature and then fetches the user from MongoDB on every protected request. If `user.status === 'blocked'`, it immediately returns `403 USER_BLOCKED`."

**Q: How is the project tested?**
> "The server has integration tests in `tests/` (`auth.test.ts`, `events.test.ts`, `orders.test.ts`, `health.test.ts`) using Vitest, Supertest, and `mongodb-memory-server`, including a parallel `Promise.all` race test that proves `availableSeats` never goes negative."

## This my project details
