# Impostor Protocol

The project version is in [package.json](package.json).

A 3D social deduction game prototype with private lobbies, configurable matches, and bots that can fill empty seats. The server manages movement, tasks, meetings, and votes.

## Run locally

Use a current Node.js LTS release and Bun.

```sh
bun install --frozen-lockfile
bun run dev
```

Open `http://localhost:3000`. Create a lobby and open a second browser session to join it.

## Project checks

```sh
bun run build
bun run test:map
bun run test:mp
```

[CHANGES.md](CHANGES.md) records the gameplay changes and the project’s historical limitations.

## Production

Run `bun run build` followed by `bun run start`. Set `PORT` to use a port other than 3000.
