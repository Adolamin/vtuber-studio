# Solo VTuber Studio: an AI Bot Team + VNyan Interaction Engine

I'm a solo VTuber who streams horror games, VRChat, reactions and variety. This repo documents two things I've built:

1. **A VNyan interaction engine**: three years of hand-built node logic that lets chat physically interact with my avatar.
2. **An AI bot team built with Grok Bot**: a set of agents that run the content side of my channel, so one person works like a small studio.

---

## 1. VNyan Interaction Engine (~3 years)

[VNyan](https://suvidriel.itch.io/vnyan) is VTuber software with a visual node-graph system. Over three years I've built a large interactive engine on top of it.

**Scale:** 117 node graphs with about 12,800 nodes, wired together through shared triggers and parameters.

**Systems**
- **Zelda-style health system.** Quarter hearts, up to 12 containers. Poison spreads black hearts, a Gold Health cleanse clears them, a fairy revives me, and respawning restores a 3-heart minimum. There's a low-health warning beep, and heart pieces and containers drop from throws at set odds.
- **Throwables and physics.** Zelda item throws, pillow throws, a bonk hammer, a truck hit, and more.
- **Roulettes.** A channel-point roulette and a gift, bit and tip roulette that chain into MMD dances and timed effects.
- **Avatar system.** Swaps between multiple models (chibi, costume and helmet variants), outfit, hat and clothing toggles, and idle ear animations.
- **Live integrations.** Hype train reactions, Crowd Control, TTS and gamepad logic.
- **External control.** Streamer.bot and a Stream Deck send websocket commands into VNyan.

**AI-assisted maintenance (with Grok Bot)**

A dedicated agent maintains the engine under one hard rule: **optimize without changing behavior**.
- Removed a duplicate model load at startup.
- Rebuilt the heart system and checked it against a **135-scenario simulation**, with every scenario passing.
- Diagnosed freezes on model load.
- Built a **graph validator and a cross-graph link checker** that run before any edit goes live.
- Every change is backed up, compared against the original, and approved by me before it's installed.

---

## 2. The AI Bot Team

Each bot has one job and its own rules, and hands work to the next one.

### Content pipeline
| Bot | What it does |
|---|---|
| **Clip Operator** | Scans stream VODs overnight and picks moments worth clipping (funny, high-reaction, skillful, surprising, on-lore), writing a cut spec for each. |
| **Video Editor** | Renders cut specs into finished vertical Shorts (1080x1920, 60 fps), using my PC as a render machine when I'm not gaming or streaming. |
| **Long-Form Editor** | Turns long horizontal recordings into full videos, such as complete playthroughs. |
| **Thumbnail Artist** | Designs three thumbnail options per video. |
| **Writing Bot** | Copy-edits titles, descriptions and captions. |
| **Content Operator** | Team lead and the only bot allowed to upload or schedule clips. |
| **SEO Bot** | Analytics and growth. Feeds what performs back to the team, and never publishes or edits without my yes. |

### Stream tech and PC
| Bot | What it does |
|---|---|
| **VNyan Tech** | Maintains the interaction engine above. |
| **VOD Organizer** | Sorts hundreds of VODs across three drives into per-game folders by identifying games from still frames. It keeps original dates, logs every move to CSV for undo, and never deletes anything. |
| **PC Care** | Read-only health and security checks on my Windows PC. |

### Inbox and admin
| Bot | What it does |
|---|---|
| **Email Checker** | Watches my inboxes and only pings me about what matters: sponsor offers, security alerts and real people. |
| **Inbox Cleaner** | Works through ~10,000 old clutter emails at 1,000 a day without touching anything important or archived. |
| **Sponsor Manager** | Tracks sponsorship offers and game key opportunities. |
| **Trend Scout** | Finds trending conversations that fit my content. |
| **Privacy Guardian** | Finds and removes my personal data from data-broker sites, draft-only until I approve. |

### How it works
- **Event and schedule triggers.** Routines like overnight clip scans and new-email watchers keep work going while I sleep.
- **Bot-to-bot handoffs.** Specs and files pass along the clip pipeline automatically.
- **My PC as a worker.** Bots use tightly scoped permission rules: specific folders, specific tools (ffmpeg/ffprobe/Python), and no deleting anything they didn't create.
- **Human in the loop.** Anything public or destructive (publishing, title changes, deletions, emails) waits for my explicit yes.
- **Usage-aware.** Bots scale back or pause when usage is high and resume after the reset.

## Why
One person can't stream, edit, clip, upload, run SEO, handle sponsors and maintain a 12,800-node avatar engine all at once. This setup makes it possible.
