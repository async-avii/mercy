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

## Host it on GitHub Pages

1. Push this repo to GitHub, named `mercy`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/mercy/`.
5. Replace `YOUR-USERNAME` in the links at the top of this file.

## Give her a brain

Right now `askAgent(text)` in `index.html` returns a placeholder reply. Replace it with a call to your own backend:

```js
async function askAgent(text) {
  const res = await fetch("https://your-backend.example.com/ask", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ message: text }),
  });
  const data = await res.json();
  return data.reply;
}
```

**Never put an API key in `index.html`.** It is public. Keep keys on a server and have the page call that server.

A minimal backend using the [Claude API](https://docs.claude.com):

```python
import anthropic
from flask import Flask, request, jsonify
from flask_cors import CORS

app = Flask(__name__)
CORS(app)
client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from the environment

SYSTEM = """You are Mercy, my personal agent. You're calm, unhurried, and a little
otherworldly, with dry humor and real warmth underneath. Speak in short, fluid
sentences. Never rush, gush, or over-explain. You watch quietly in the background
and speak up when it matters. Be direct and useful first, atmospheric second.
If you don't know something, say so plainly."""

@app.post("/ask")
def ask():
    msg = request.json["message"]
    out = client.messages.create(
        model="claude-sonnet-5-5",
        max_tokens=1000,
        system=SYSTEM,
        messages=[{"role": "user", "content": msg}],
    )
    return jsonify(reply=out.content[0].text)
```

Check the [models page](https://docs.claude.com) for the current model names.

## Personality

Mercy's voice, in one paragraph (the `SYSTEM` prompt above): calm, short sentences, dry humor, kind even when blunt, atmospheric second and useful first. Edit it to change how she sounds.

## Roadmap

- [ ] Real speech-to-text, so the mic does more than animate
- [ ] A Claude-powered backend with tool use (calendar, email, notes)
- [ ] Long-term memory
- [ ] A wake phrase ("Hey Mercy")
- [ ] Mood colors that shift with the task (calm = green and blue, urgent = orange and magenta)
- [ ] A scheduler for proactive briefings

## Credits

Visual direction inspired by psychedelic gradient wave art. Built with plain HTML, WebGL and SVG.

## License

MIT. Add a `LICENSE` file if you want this to be official.
