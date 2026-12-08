# MadPong

Fork of [MadMath02/Pong](https://github.com/MadMath02/Pong) with a **browser version** that plays peer-to-peer.

**Play:** https://elpideus.github.io/Pong/

- **Host online game** → you get a 5-character room code; give it to the other player.
- **Join** → enter that code. Connection is direct WebRTC (via [PeerJS](https://peerjs.com); the public PeerJS broker is only used for the handshake).
- **Local game** → two players on one keyboard.
- Controls: host/local P1 `W`/`S`, guest/local P2 `↑`/`↓` (online, both key sets work). Touch: top/bottom half of the screen.

The host runs the simulation (ported from the original Java `LocalGame`/`LocalBall`/`Bouncer`) and streams state to the guest. Some strict NATs/corporate networks may block P2P since no TURN relay is used.

The original Java Swing game is still in `src/` and `bin/` (`java madmath.pong.visual.Pong` from `bin/`).
