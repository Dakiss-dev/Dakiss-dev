# Club CHAHIFAD: from dead booking buttons to a working reservation desk

**Client:** Club CHAHIFAD, a hotel, restaurant, pools and mini-zoo in Ouarmini, outside Ouagadougou, Burkina Faso. Live at [clubchahifad.com](https://www.clubchahifad.com).

**Problem:** The Club had a website that could not take a booking. When I checked it in July 2026, all 4 "Réserver" buttons led nowhere, there was no form and no WhatsApp link, and an email to the contact address bounced. The home page also carried a 52 MB video, a lot to load on a phone with mobile data.

**What I built:**

- **The site.** Ten main pages in French, designed for phones first. The home page now opens with about 650 KB on a phone.
- **A booking path that keeps a record.** Each request sent through the site's forms is saved with a reference number first. The guest can then continue on WhatsApp, where the Club already talks to its customers. The Club gets an email for each request, and the guest gets one when it is confirmed.
- **A staff board.** Reception sees today's arrivals, tables, pool visits and events, adds bookings taken by phone, and confirms, moves or cancels them. It works on a phone or a laptop, with sign-in by email instead of a password.
- **The handover.** I moved the domain, made reception a one-page guide and an 80-second video, and walked them through the board on a call.

<img src="img/club-chahifad-home.jpg" width="280" alt="Club CHAHIFAD home page on a phone">

<img src="img/club-chahifad-staff-board.jpg" width="720" alt="The staff board, shown with made-up bookings">

*The staff board in its preview mode. The bookings shown are made up.*

**What went wrong, and what I did:**

- **My search work damaged the approved design.** A step that fixes French spacing removed the visible gap in prices, so "12 000 F" read as "12000 F". My own comparison missed it because my reference copy had the same fault. A separate review pass caught it. I fixed it, then compared the pages with the last approved version at three screen sizes.
- **iPhone users could get stuck at sign-in.** Staff leave Safari to read the code in their email. Safari can drop the tab while they are away, and the code screen was gone when they came back. The page now remembers the sign-in in progress.
- **Reopening a booking emailed the guest again.** Undoing a mistake on the board re-sent the confirmation. Now it doesn't.

**Result:** Live since November 19, 2026. Guests' requests come in through the site and are confirmed from the board.

**Timeline:** Demo in July 2026, production build from late August, delivered in mid-October, launched in November.

**My role:** Sole engineer, directing Claude Code: design, French copy, front end, database, emails, domain move, launch and handover, from 8,000 km away.

**Stack:** Astro, TypeScript, Cloudflare Workers, Supabase (PostgreSQL, row-level security, Auth), Resend.

**What it demonstrates:** Owning a client project from first pitch to real use, keeping pages light, and saying plainly what broke.
