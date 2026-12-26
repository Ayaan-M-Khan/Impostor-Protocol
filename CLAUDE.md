# Impostor Protocol

A 3D social deduction game for the browser: React and Three.js on the client, Express and Socket.IO on the server, TypeScript throughout.

## Commands

Run from the root unless noted. These worked when this file was written, except where it says "not run" or "fails".

| What | Command | Notes |
|---|---|---|
| Install | `bun install --no-save` | See the lock file rule below |
| Run | `bun run dev` | `http://localhost:3000`, or set `PORT` |
| Type check | `bun run lint` |  |
| Build | `bun run build` |  |
| Run the build | `bun run start` | Build first |
| Map check | `bun run test:map` |  |
| Multiplayer test | `bun run test:mp` | 37 checks, about two minutes. Starts its own server |
| Bot games | `bun run sim:bots` | Plays 20 games and prints who won; about a minute |

## Where things are

| Path | What it is |
|---|---|
| `server/game/` | The rules: `GameRoom.ts` runs a match; roles, tasks, meetings and sabotage have their own files |
| `server/lobbyManager.ts` | Lobbies |
| `shared/` | Constants, events, map, navigation and physics used by both sides |
| `src/render/` | The Three.js scene |
| `src/ui/` | Menus, HUD and task games |

## Rules

- The server decides movement, tasks, meetings and votes. Never trust a value from the client; check it on the server.
- Changing something in `shared/` changes both sides. Run the map check after touching the map, and the multiplayer test after touching the server.
- `bun install --frozen-lockfile`, which the README gives, fails: `bun.lock` is older than `package.json` (`esbuild`). Use `--no-save` until the lock file is updated in a change of its own.
- `.env.example` lists `GEMINI_API_KEY`, but no code reads it. The game runs without any keys.
- The version is in `package.json`, and the README links to that release. Change both together, and only for a release.
