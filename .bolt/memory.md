# Project memory

## Product intent & audience

- Static multi-page website with pages: home, games, chatroom, about, and a web "unblocker" (proxy) page.
- Aimed at casual users; the unblocker is a headline feature (browsing external sites through the site).

## Brand personality & voice

- Not yet strongly inferred; assistant-facing copy is plain and helpful.

## Visual design & UX direction

- Plain HTML/CSS/JS multi-page site; no framework or build step.
- Each feature is its own page (home, games, chatroom, proxy, about).

## Decisions, constraints & rationale

- Site is served by a lightweight static server (port 3000), replacing reliance on nginx/Docker for day-to-day running.
- The unblocker engine was originally designed for nginx behind Docker; it cannot run in the current environment. Its UI works, but proxying external sites requires the Docker deployment described in the README.
- README updated to match the new run instructions; pages verified to load correctly.
- No build step; no `.bolt/prompt` exists yet.

## Open questions & assumptions

- Does the user want a working server-side proxy alternative (e.g., Node-based) instead of Docker/nginx?
- Chatroom appears to be client-side only; is a real backend needed?
- Games pages: scope/content not yet confirmed.