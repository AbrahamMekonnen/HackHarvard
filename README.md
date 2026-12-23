# FootPrint Mayhem

**Winner of "Best Use of Defang" at HackHarvard 2024**

FootPrint Mayhem turns cutting your carbon footprint into a game. You log what you did today, learn through quizzes, and compete with others for points. We designed and built it in 36 hours.

## Features

- **Dashboard** to follow your daily footprint
- **Streaks** for staying at it day after day
- **Points and badges** for sustainable choices
- **Leaderboard** of the top players
- **Quizzes** in several levels, to learn about sustainability

## Built with

| | |
|---|---|
| Front end | React, Vite, Tailwind CSS |
| Back end | Node.js, Express |
| Sign-in and data | Firebase Authentication, Cloud Firestore |
| Deployment | Docker, [Defang](https://defang.io) |

## Run it locally

You need Node.js 18 or newer.

**Front end**

```bash
git clone https://github.com/AbrahamMekonnen/HackHarvard.git
cd HackHarvard/FrontEnd
npm install
npm run dev        # http://localhost:5173
```

**Back end**

The back end needs access to a Firebase project. In the Firebase console, open Project settings > Service accounts, create a private key, and save it as `BackEnd/firebasePK.json`. Never commit that file.

```bash
cd BackEnd
npm install
node server.js     # http://localhost:3000
```

To use your own Firebase project, also change the settings in `FrontEnd/src/firebase.js` and the `projectId` in `BackEnd/server.js`.

## Team

- Jonnathan Saavedra
- Mohammed Zian Hassan
- Fezan Ahmed
- Abraham Mekonnen

This is a fork of the [team repository](https://github.com/Jshot117/HackHarvard).

Thank you to the HackHarvard organizers and mentors, and to the Defang team.
