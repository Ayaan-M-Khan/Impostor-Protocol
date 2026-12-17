# Impostor Protocol

A 3D social deduction game prototype with private lobbies, configurable matches, and bots that can fill empty seats. The server manages movement, tasks, meetings, and votes.

[Source release v0.1.0](https://github.com/Ayaan-M-Khan/Impostor-Protocol/releases/tag/v0.1.0) · [Package metadata](package.json)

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

```sh
bun run build
bun run start
```

Set `PORT` to use a port other than 3000.
