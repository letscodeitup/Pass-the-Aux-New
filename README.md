# Pass the Aux

A real-time party jukebox. Start a party, share the QR code or link, and everyone adds songs from their own phone. The crowd votes the queue into order, and the video plays in sync on every device.

**Live demo:** https://pass-the-aux.onrender.com
> The server runs on a free Render plan and sleeps when idle, so the first load can take up to a minute.

## Explore the code

Curious how it works? Check out the codebase on the project repo:
**https://github.com/iashutoshrana/Pass-the-Aux**

Feel free to browse the [commit history](https://github.com/iashutoshrana/Pass-the-Aux/commits/main) to see how the project came together.



## Features

- Create a party and join with a 6-character code, a QR code, or a `?room=CODE` link
- Search songs through the YouTube Data API and add them to a shared queue
- Vote songs up; the queue re-sorts live
- Synced playback: every device plays the same moment of the same video, with automatic drift correction
- Pause, resume and seek from any device in the room, applied for everyone
- Skip by host, or by majority vote of the room
- Host recovery: the host keeps control through a refresh, and the party is handed over if they leave
- "People here" live head-count
- Responsive layout for laptop and phone
- Consent screen plus Terms of Service and Privacy Policy pages

## Tech stack

| Layer | Technology |
|---|---|
| Client | React (Create React App), Socket.io client, Axios |
| Server | Node.js, Express, Socket.io |
| Database | MongoDB (Mongoose) for rooms and the song cache |
| APIs | YouTube Data API v3, YouTube IFrame Player API |
| Hosting | Render (Web Service for the server, Static Site for the client) |

## How it works

- **Rooms and state** live on the server. Every action (add, vote, pause, skip) goes through Socket.io, and the server broadcasts the new state to the room.
- **Sync:** the server stores the current song and when it started (or the paused position). Each client seeks to the expected position and corrects drift larger than 3 seconds every 5 seconds.
- **Search quota:** a search costs 100 YouTube quota units and adding a song costs 1 (limit 10,000 per day). Results are cached in memory, and the server limits requests per user.
- **Identity:** people are recognised by a permanent id stored in the browser, so a refresh does not lose votes or host status. Voter and adder ids are never sent to other clients.

## Project structure

```
Pass-the-Aux/
├── client/                  React app
│   └── src/
│       ├── components/      HomeScreen, RoomHeader, PlayerArea, QueueSidebar, ...
│       ├── hooks/           useParty, useConnectionStatus, useConsent
│       ├── styles/          CSS split by topic (mobile.css must stay last)
│       ├── SearchSongs.js
│       ├── SyncedPlayer.js
│       └── socket.js
└── server/
    ├── index.js             entry point
    ├── config.js            settings and limits
    ├── roomStore.js         room storage (MongoDB)
    ├── roomLogic.js         queue, skip votes, host handling
    ├── limits.js            rate limits
    ├── routes/search.js     GET /search
    ├── services/youtube.js  YouTube search and lookup
    └── sockets/             room, queue and playback handlers
```

## Run it locally

You need Node.js 20+, a MongoDB database (a free MongoDB Atlas cluster works) and a YouTube Data API v3 key.

```bash
git clone https://github.com/iashutoshrana/Pass-the-Aux.git
cd Pass-the-Aux

# server
cd server
cp .env.example .env      # then fill in your values
npm install
npm start                 # http://localhost:5000

# client (new terminal)
cd client
npm install
npm start                 # http://localhost:3000
```

### Environment variables

**server/.env**

| Name | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB connection string |
| `YOUTUBE_API_KEY` | YouTube Data API v3 key |
| `CLIENT_URL` | Allowed website address(es) for CORS, comma-separated, no trailing slash |
| `PORT` | Set automatically on Render; defaults to 5000 locally |

**client/.env.development**
```
REACT_APP_SERVER_URL=http://localhost:5000
```

**client/.env.production**
```
REACT_APP_SERVER_URL=https://your-server.onrender.com
```

Never commit real `.env` files. Only `.env.example` files belong in the repo.

## Deployment (Render)

1. **Web Service** for the server: Root Directory `server`, Build Command `npm install`, Start Command `npm start`, Health Check Path `/health`. Add the environment variables above.
2. **Static Site** for the client: Root Directory `client`, Build Command `npm install && npm run build`, Publish Directory `build`, and `REACT_APP_SERVER_URL` set to the server's address.
3. Add a rewrite rule on the static site: `/*` to `/index.html` (action Rewrite).
4. Set `CLIENT_URL` on the server to the static site's address.

## Limits

Defaults, all overridable by environment variable: 50 people per room, 10 songs per person, 50 songs in the queue, 5 new rooms per hour per visitor, 1.5 second cooldown between adds.

## Known limitations

- The free YouTube quota allows roughly 100 searches per day, which is enough for small groups.
- Any person in a room can pause or seek for everyone. It can be restricted to the host in `server/sockets/playbackHandlers.js`.
- The free Render server sleeps after about 15 minutes without traffic.

## License

MIT, see [LICENSE](LICENSE).
