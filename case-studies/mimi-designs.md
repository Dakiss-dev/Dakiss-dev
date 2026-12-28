# Mimi Designs: a crochet brand site, and a sign-up form that changed the offer

**Client:** Mimi Designs, my sister's crochet business in Bobo-Dioulasso, Burkina Faso. Live at [mimidcouture.com](https://mimidcouture.com).

**Problem:** Mimi makes every piece by hand, takes orders on WhatsApp, and has more than 200,000 followers on TikTok. In summer 2026 she wanted to fill a crochet course. A follower count doesn't say who would come, when they are free, or what is stopping them.

**What I built:**

- **The site.** French and English, with 48 pieces cut out of their photos and hung from one red thread. Visitors filter by category or yarn color, then order on WhatsApp.
- **A two-step sign-up.** Name and WhatsApp number are saved first, and the survey comes second. Someone who quits halfway is still a person Mimi can write to.
- **A private dashboard.** Mimi sees each sign-up and the survey totals, and opens WhatsApp with her reply already written. Names and phone numbers can only be read by the server, never with a key from the browser.

<img src="img/mimi-designs-home.jpg" width="720" alt="Mimi Designs home page">

<img src="img/mimi-designs-pieces.jpg" width="720" alt="The pieces page, with the category and yarn color filters">

**Result:** 30 sign-ups in the first two weeks. In the survey, 19 of the 21 people who answered the payment question preferred to pay in parts, and 9 of them said they couldn't join otherwise. So Mimi added two installments, and I updated the page and her reply. The first group has finished the course. I don't credit the installments for that: some students had already paid her directly.

**What went wrong, and what I did:**

- **The photo upload didn't upload.** My first order page let customers add photos and showed previews, but the photos were never sent. The redesign replaced it with a form that writes the WhatsApp message for them.
- **An old draft would have told people they were signed up.** For the new waiting list, a phone still holding an unfinished August form would have reopened at step two, saying "you're on the list" to someone who wasn't. I caught it before the redesign went live. Drafts now belong to one list, and an expired one goes back to step one with the answers kept.

**Timeline:** First site in February 2026, course page live in July, full redesign live on December 25.

**My role:** Sole engineer, directing Claude Code: design, French and English copy, front end, sign-up data and dashboard.

**Stack:** Next.js, TypeScript, Tailwind CSS, Supabase (PostgreSQL, row-level security), Vercel.

**What it demonstrates:** Design made for one business instead of a template, a form that keeps the lead when people quit, and using real answers to change the offer.
