GitHub Timeline — Editorial Repository History

A single-file editorial web application that turns any GitHub username into a chronological, motion-scrolled chronicle of their public repositories. It pairs a warm light/dark interface with an interactive yearly bar chart, fork and sort filters, and print-ready A4 PDF styling.

✨ Features

Editorial Profile Spotlight: Displays the developer's avatar, display name, handle, bio, company, location, website link, and join date alongside animated stat counters (Total Public Repos, Total Stars Earned, Active Years Span, and Primary Language).

Chronological Repository Timeline: Groups owned public repositories by creation year along a scroll-linked ink-thread spine with language-colored nodes, topic chips, fork badges, star/fork counts, and direct GitHub links.

Interactive Annual Bar Chart: Visualizes repositories created per year with staggered upward growth animations. Click any bar to focus the timeline on that specific year, or click All Years to reset.

Sorting & Filtering: Instantly toggle between Newest / Oldest order and Hide Forks with live visible repository counts and active filter pills.

Floating Chapter Header & Year Index: Reveals a frosted sticky header after scrolling past the profile card showing the active year chapter, quick sort/fork toggles, theme switcher, and print button, plus a right-side desktop chapter index (xl viewports).

Smooth Motion Choreography: Powered by Lenis Smooth Scroll and GSAP 3 + ScrollTrigger with full prefers-reduced-motion support.

Warm Light & Dark Mode: Persists theme preference via localStorage and prevents flash of unstyled content on initial load.

Print / PDF Ready: Dedicated @media print A4 portrait stylesheet that automatically switches to crisp light paper, hides navigation/UI chrome, and preserves cards and charts cleanly.

Deep-Linkable URLs: Automatically updates the ?user=<username> query parameter so you can share or bookmark any generated timeline.

Graceful Error & State Handling: Validates GitHub username formatting client-side and handles 404 (not found), 403/429 (API rate limits with reset time), network errors, zero-repository profiles, and empty filter states.

🛠️ Tech Stack

Frontend: HTML5, CSS3, Vanilla JavaScript (ES6+), Tailwind CSS (Play CDN)

Motion & Scroll: GSAP 3, ScrollTrigger, Lenis Smooth Scroll

Data & API: GitHub Public REST API (fetch with pagination up to 500 repos)

Typography: Google Fonts (Newsreader, Plus Jakarta Sans, IBM Plex Mono)

Utilities: CSS @media print (A4 PDF export), localStorage, prefers-reduced-motion

🚀 Getting Started

No build step, bundler, or package installation is required—the entire application lives in index.html.

Option 1: Open Directly

Clone or download this repository.

Double-click index.html to open it in any modern browser.

Option 2: Run with a Local Server

# Using Python
python -m http.server 8000

# Or using Node.js
npx serve .

Then visit http://localhost:8000 (or http://localhost:8000/?user=torvalds to load a profile immediately).

⚙️ Notes & Limitations

API Rate Limit: Uses the unauthenticated GitHub REST API, which allows up to 60 requests per hour per IP.

Repository Limit: Fetches up to 5 pages (500 owned public repositories) per profile, configured via MAX_REPO_PAGES in index.html.

Print Mode: Click Print / PDF in the profile card or floating header to export a clean, light-themed A4 PDF monograph regardless of whether dark mode is active.

📁 Project Structure

.
├── index.html   # Complete single-file application (markup, styles, and logic)
└── README.md    # Project documentation
