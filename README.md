<div align="center">

<a href="https://YOUR-USERNAME.github.io/mercy/">
  <img src="mercy.svg" alt="Mercy: a pair of watchful eyes in melting psychedelic waves" width="100%">
</a>

### A calm, watchful personal agent with a psychedelic face.

**[Open the live demo →](https://YOUR-USERNAME.github.io/mercy/)**
<br>
<sub>The eyes follow your cursor in the live demo. GitHub can't run that inside a README, so the banner above is an animated loop.</sub>

</div>

---

## What is Mercy?

Mercy is my personal agent, a Jarvis-style assistant with a face. She is calm, unhurried and a little otherworldly, with dry humor and real warmth underneath. She watches quietly in the background and speaks up when it matters.

This repo holds her front end: a flowing, melting WebGL background, a pair of expressive eyes, voice output, and a mic-level visualizer. The "brain" is a single function you plug your own backend into.

## Features

- **Melting contour background:** a WebGL shader draws warped neon bands (violet → magenta → orange → yellow → mint) with dark outlines.
- **Expressive eyes:** they blink at random, follow your cursor, widen when listening and narrow when thinking.
- **Four moods:** each one changes the eyes, the wave speed and the ripple strength.
- **Voice reply:** uses the browser's speech synthesis at a lower, slower setting.
- **Mic visualizer:** the waves ripple with your microphone volume.
- **One file:** `index.html` has no build step and no dependencies.

| State | Eyes | Waves |
| --- | --- | --- |
| Idle | Half-lidded, slow drift | Calm |
| Listening | Wide open | Ripple with your voice |
| Thinking | Narrowed, glancing side to side | Fast and strong |
| Speaking | Open | Pulse with the speech |

## Files

```
mercy/
├── index.html   # the live page (GitHub Pages serves this)
├── mercy.svg    # the animated banner used in this README
└── README.md
```

## Run it

Open `index.html` in a browser. To use the microphone, serve it over HTTPS or from `localhost`:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
</div>
