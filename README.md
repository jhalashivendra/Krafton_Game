# Coin Collector

Race other players to collect gold coins in a shared browser arena. Collect a coin to score a point. Open a second browser window to add another player.

## Play locally

Install [Node.js](https://nodejs.org/) with npm. From the project directory, run the following commands.

```sh
npm ci
npm start
```

1. Leave the terminal running and open `client.html` in a browser. The client connects to `ws://localhost:8080`.
2. Open the same file in a second window to add another player.
3. Move with **WASD** or the **arrow keys** in the active window. Your square is blue and other players are red. Watch the scores below the arena.

Press **Ctrl+C** in the terminal to stop the server.

## How multiplayer works

The [Node.js server](server.js) handles movement, collisions and scoring. Each browser draws the game on an HTML canvas.

The server deliberately delays messages by 200 ms in each direction to simulate network latency. It updates the game 20 times per second and sends each player a snapshot of the arena over WebSockets. The [client](client.html) interpolates between snapshots to smooth other players’ movement.
