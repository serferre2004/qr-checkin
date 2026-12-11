# QR Check-in

Attendance tracking for **PEPQA 2025**, a three-day conference (June 4–6, 2025). Attendees scan a QR code at the door of each session and their attendance is recorded. Staff can also register someone by hand.

Built with Next.js (App Router), TypeScript and Supabase (Postgres + Auth), and deployed on Vercel.

## How it works

1. Each session has a QR code that opens `/scan?id=<session-id>`.
2. If the attendee isn't signed in, they are sent to `/login` and enter their email. Supabase sends them a 6-digit one-time code, so they don't need a password.
3. Once signed in, the app records their check-in for the day (`registrations`) and for that session (`attendance`). If they scan the same session twice, only one record is kept.
4. The scan page shows the session's details: title, speaker, time and room, or the sponsor's logo and link for sponsor sessions.

## Pages

| Route | Purpose |
|---|---|
| `/scan?id=…` | Landing page of a session's QR code; records attendance |
| `/login` | Email + one-time code sign-in |
| `/auth/callback` | Completes sign-in from an email link |
| `/program` | Conference schedule by day, with overlapping sessions grouped side by side |
| `/manual-registration` | Staff view: search an attendee and check them into a session by hand |

## Data model (Supabase)

| Table | Contents |
|---|---|
| `attendants` | Pre-registered attendees: name, email, phone, affiliation |
| `sessions` | Schedule: title, speaker, type (keynote, tutorial, workshop, papers, sponsor…), start time, duration, room |
| `registrations` | One row per attendee per day they showed up |
| `attendance` | One row per attendee per session they checked into |

## Running locally

Requires Node.js 18+ and a Supabase project with the tables above.

```bash
npm install
```

Create `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon key>
```

```bash
npm run dev    # http://localhost:3000
```

## Known limitations

This was built quickly for a single event, and some parts would need work before reusing it:

- Attendance is written from the browser. Its integrity relies on Supabase row-level security, and anyone with a session's link can check in without being in the room. A rotating QR code or a server-side check would fix this.
- The event name, dates and sponsor logos are hard-coded.
- The middleware reads the session with the browser Supabase client. A server-side client (`@supabase/ssr`) would be the right tool.
- There are no automated tests.
