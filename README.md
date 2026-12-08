# MadPong

Fork of [MadMath02/Pong](https://github.com/MadMath02/Pong) with a **browser version** that plays peer-to-peer.

**Play:** https://elpideus.github.io/Pong/

## How to play

- **Host online game** – creates a room and shows a 5-character code. Give it to the other player.
- **Join** – enter that code to connect directly to the host.
- **Local game** – two players on one keyboard.

### Controls

| Mode | Left paddle (yellow) | Right paddle (blue) |
|---|---|---|
| Local | `W` / `S` | `↑` / `↓` |
| Online | host: `W`/`S` or `↑`/`↓` | guest: `W`/`S` or `↑`/`↓` |
| Touch | tap top / bottom half of the screen | same |

### Mobile

On phones/tablets the game goes fullscreen and locks to landscape when you tap Local/Host/Join. If the browser refuses the lock (e.g. iOS), the game rotates itself 90° when the device is held upright; in that view tap the right half to move up and the left half to move down.

## How it works

- Single static page: `index.html` (no build step), served by GitHub Pages from `main`.
- Physics is a port of the original Java `LocalGame` / `LocalBall` / `Bouncer` on a 1600×1200 field, 100 ticks/s.
- Online: WebRTC data channel via [PeerJS](https://peerjs.com). The room code is the PeerJS id (`madpong-v1-<CODE>`); the public PeerJS broker is used only for the handshake. The host is authoritative: it simulates the game and streams state (~50 Hz); the guest sends only its up/down input.
- Networking: Google STUN plus a [Metered](https://www.metered.ca) TURN relay as fallback for NATs that block direct connections (mobile data, CGNAT, strict routers).

## Maintenance notes

- The TURN username/credential are embedded in `index.html` (`ICE` constant), since the site is static and the credentials are therefore public. If the free quota is abused, rotate them in the Metered dashboard and update `ICE`.
- Local credentials live in `.env` (git-ignored) and are not read by the page.

## Original Java version

The original Swing game (local, client and server modes) is still in `src/` and `bin/`:

```
cd bin && java madmath.pong.visual.Pong
```
