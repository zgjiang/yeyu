# yeyu
social app
夜遇 (YeYu) — Bar stranger social Web MVP

Discover people in the same bar, break the ice, and chat — built for nightlife scenes (Xi’an-first, multi-city ready).

Live demo: http://leofund.cn/yeyu/

How Codex & GPT-5.6 were used

This project was built end-to-end with OpenAI Codex (agentic coding in Cursor) powered by GPT-5.6:







Area



What Codex / GPT-5.6 did





Product scaffold



React + Vite + TypeScript + Tailwind app structure, routing, global state





Auth & UX



Phone + 6-digit password flow, bar check-in, discover filters, icebreaker requests, chat UI





Backend



Express API, JSON store, bar CRUD, welcome icebreakers, admin panel





Data & geo



Xi’an bar seed expansion, per-bar mock users, city memory + IP-based /api/geo





Deploy & ops



Nginx path deploy (/yeyu/, /yeyu-api/), PowerShell deploy scripts, WeChat-friendly promo QR/poster pointing at leofund.cn





Iteration



Bugfixes and UX polish (in-app bar switcher, admin auth, content safety hooks) from natural-language prompts

Codex was the primary implementation loop: requirements → code → local verify → server deploy. GPT-5.6 handled architecture choices, multi-file edits, and production hardening for this Build Week submission.

Features





Phone register / login (6-digit numeric password; demo-friendly)



Pick a city & bar → enter “tonight’s room”



Discover same-bar users (gender filter); mock users are bound per bar



Icebreakers: drink / chat / dance / game — accept or decline



Chat after accepted requests



Profile editing; welcome icebreaker on register / check-in



Admin: stats, users, bars, requests, chats (/yeyu-api/admin)



Stack





Frontend: React 19, TypeScript, Vite, Tailwind CSS 4, React Router 7



Backend: Node.js, Express (server/)



Deploy: Static + API on same host under leofund.cn



Quick start

# Frontend
npm install
npm run dev

# API (separate terminal)
cd server
npm install
npm run dev





App: http://localhost:5173  



API default: see server/index.js / src/api/client.ts for the base URL used in dev.

# Production build
npm run build



Project layout

src/           # React app (pages, components, store, api)
server/        # Express API, admin UI, seed data
deploy/        # Deploy scripts & promo assets



Notes for judges





If this repository is private, please request access for testing@devpost.com and build-week-event@openai.com.



Public demo uses the ICP domain leofund.cn (not a raw server IP).

