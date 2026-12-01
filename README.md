# الصح من الغلط | Right from Wrong

An awareness initiative that teaches people how to use AI correctly and avoid misusing it, delivered as an interactive website with games, short courses, and an AI chatbot.

**Live site:** [elsa7-mn-el8lt.vercel.app](https://elsa7-mn-el8lt.vercel.app)

---

## What it covers

AI hallucination, deepfakes, phishing, digital footprint, attention and "brain rot", cybersecurity basics, and prompt engineering. The goal is practical judgment: knowing when to trust AI output, when to verify it, and when a use of AI crosses the line.

## Features

### Games (collected in the lobby)

| Game | Page | Idea |
|---|---|---|
| Quiz Game | `quiz-game.html` | Staged quiz with levels for different age groups (kids 6-12, teens 13-18, adults 18+) |
| غرفة التحقيق (Investigation Room) | `investigation-room.html` | Detective game: use clue tools to judge whether AI content or usage was legitimate or a misuse |
| البرومبت الصح (The Right Prompt) | `right-prompt.html` | Choose or rank the most accurate and ethical prompt for a given goal |
| خط الزمن (Timeline) | `timeline.html` | Choose-your-own-adventure scenarios where each decision changes the outcome |
| ميزان الثقة (Trust Scale) | `trust-scale.html` | A trust slider from "fully trust" to "needs verification" as cues are gradually revealed |
| من أنا؟ (Who Am I?) | `who-am-i.html` | Guess an AI or productivity app from progressively revealed clues |

### Platform

- **Accounts and points:** login system backed by Supabase. Users earn points for playing games and completing courses, and reaching a threshold earns a prize.
- **Courses and exams:** each course is followed by an exam to confirm it was actually watched.
- **AI chatbot:** answers questions about the initiative using a knowledge base stored in a JavaScript file.
- **Extra pages:** AI awareness hub, volunteer sign-up, partnerships, user profile and account.

## Tech stack

- **Front end:** HTML, CSS, vanilla JavaScript
- **Back end:** Node.js with Express 5 (`cors`, `dotenv`, `node-fetch`), with serverless handlers in `api/`
- **Database and auth:** Supabase
- **Hosting:** Vercel (also GitHub Pages)

## Project structure

```
├── api/                    # Serverless API routes
├── images/                 # Site images
├── index.html              # Landing page
├── lobby.html              # Games lobby
├── login.html / account.html / profile.html
├── courses.html / exam.html
├── ai-awareness.html / partnerships.html / volunteer.html
├── quiz-game.html, investigation-room.html, right-prompt.html,
│   timeline.html, trust-scale.html, who-am-i.html
├── auth.js                 # Auth and session logic
├── script.js               # Shared front-end logic
├── server.js               # Express server (chatbot proxy)
├── style.css               # Global styles
├── supabase_courses_update.sql
└── package.json
```

## Getting started

**Prerequisites:** Node.js 18+ and a Supabase project.

```bash
# 1. Clone
git clone https://github.com/YousefElemary/Elsa7_mn_el8lt.git
cd Elsa7_mn_el8lt

# 2. Install dependencies
npm install

# 3. Configure environment variables (see below)
cp .env.example .env

# 4. Run the server
node server.js
```

Then open the port printed in the terminal (or open `index.html` directly for the static pages).

### Environment variables

Create a `.env` file in the project root. Variable names below are examples, so match them to what `server.js` and `auth.js` actually read:

```env
GROK_API_KEY=your_api_key_here
SUPABASE_URL=your_supabase_project_url
SUPABASE_ANON_KEY=your_supabase_anon_key
```

> **Never commit `.env`.** Keep it out of version control and rotate any key that has been pushed publicly.

### Database setup

Run `supabase_courses_update.sql` in the Supabase SQL editor to create or update the courses tables.

## Deployment

Connected to Vercel for production. Push to `main` to trigger a deploy. Set the same environment variables in the Vercel project settings.

## Contributing

1. Fork the repo and create a branch: `git checkout -b feature/your-feature`
2. Commit your changes and push the branch
3. Open a pull request describing what changed and why

New game ideas are welcome. Each game lives on its own page and is linked from the lobby.

## Author

**Yousef El-Emary**: [@YousefElemary](https://github.com/YousefElemary)

## License

Released under the [MIT License](LICENSE).
