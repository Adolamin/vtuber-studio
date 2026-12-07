# Solo Creator Studio: an AI Bot Team + 3D Avatar Interaction Engine

I'm a solo live creator who streams games, reactions and variety. This repo documents two things I've built:

1. **A 3D Avatar interaction engine**: three years of hand-built node-based logic that lets chat physically interact with my avatar.
2. **An AI bot team built with Grok Bot**: a set of agents that run the content side of my channel, so one person works like a small studio.

---

## 1. 3D Avatar Interaction Engine (~3 years)

The 3D Avatar Engine is live-avatar software with a visual node-based logic system. Over three years I've built a large interactive engine on top of it.

**Scale:** 100+ logic graphs, wired together through shared triggers and parameters. When I started the optimization work it was over ten thousand nodes, and it has grown since.

**Systems**
- **Heart-based health system.** Quarter hearts, up to 12 containers. Poison spreads black hearts, a Gold Health cleanse clears them, a fairy revives me, and respawning restores a 3-heart minimum. There's a low-health warning beep, and heart pieces and containers drop from throws at set odds.
- **Throwables and physics.** Item throws, pillow throws, a bonk hammer, a truck hit, and more.
- **Roulettes.** A viewer-reward roulette and a gift, bit and tip roulette that chain into character dances and timed effects.
- **Avatar system.** Swaps between multiple models (chibi, costume and helmet variants), outfit, hat and clothing toggles, and idle animations.
- **Live integrations.** Community milestone reactions, audience game-control, TTS and gamepad logic.
- **External control.** A stream automation tool and a control deck send websocket commands into the avatar engine.
- **Panic pause.** One control-deck press holds new chat-triggered effects in a queue, and a second press replays them in order, so a live moment can be handled without losing viewers' redeems.
- **Death effects.** Extra effects that play when my avatar's health runs out.

**AI-assisted maintenance (with Grok Bot)**

A dedicated agent maintains and improves the engine under one hard rule: **optimize without changing behavior**. It started as a pure optimization effort and has grown into the engine's maintainer and documenter.

*What it has done*
- Removed a duplicate model load at startup.
- Rebuilt the heart system and checked it against **over 100 simulated scenarios**, with every scenario passing.
- Diagnosed freezes on model load.
- Reviewed the roulette, size-change, throw and bit-throw systems one at a time, fixing double-firing commands, timing glitches and dead branches, and replaying each system's behavior in simulation before and after.
- Found a class of settings that the avatar engine silently resets when a logic graph is saved, fixed the effects it affected, and added an automatic check that flags any new occurrence.
- Tidied the layout of all 100+ logic graphs: grouped blocks, node colors by role, and a short plain-English legend note in each graph. This pass was checked to change positions, colors and notes only, so there is no behavior change.
- Keeps a plain-English map of every logic graph and a short rulebook per system (what it does for viewers, which names other systems depend on, and what must never change), so each new session starts from verified knowledge instead of guesses.
- Builds new features, such as panic pause, only as separate prototypes that wait for my approval.

*How changes are verified*
- **Logic-graph validator:** checks file format, schema, wiring and IDs, and confirms that every name something outside the graph depends on is unchanged.
- **Cross-graph link checker:** swaps each edit into the full set of live logic graphs and fails on any new broken link between graphs, then lists every other graph that connects to the edited ones for re-testing.
- **Simulation scenarios:** a runtime simulator plays the old and new versions of a system through the same scenarios and compares their behavior. Each system has its own suite, and every scenario must pass.
- **A/B equivalence checks:** with a new feature switched off, the simulated behavior has to match the original exactly.
- **Read-only audits:** a loose-ends report and a lint pass find unused or suspicious pieces, but nothing is removed without asking me, since an external tool may still use it.
- **Safe install flow:** a full backup first, edits built in a separate copy, a review step where I see what changed, and nothing swapped in until I say yes and the avatar engine is closed. Each install is recorded, with a rollback ready.

---

## 2. The AI Bot Team

Each bot has one job and its own rules, and hands work to the next one.

### Content pipeline
| Bot | What it does |
|---|---|
| **Video Editor** | Renders cut specs into finished vertical Shorts (1080x1920, 60 fps), using my PC as a render machine when I'm not gaming or streaming. |
| **Long-Form Editor** | Turns long horizontal recordings into full videos, such as complete playthroughs. |
| **Thumbnail Artist** | Designs three thumbnail options per video. |
| **Writing Bot** | Copy-edits titles, descriptions and captions. |
| **Content Operator** | Team lead and the only bot allowed to upload or schedule clips. Scans stream VODs and picks moments worth clipping (funny, high-reaction, skillful, surprising, on-lore), writing a cut spec for each. |
| **SEO Bot** | Analytics and growth. Feeds what performs back to the team, and never publishes or edits without my yes. |

### Stream tech and PC
| Bot | What it does |
|---|---|
| **Avatar Engine Tech** | Maintains and documents the interaction engine above. |
| **Stream Tech** | Maps the stream stack outside the avatar engine (streaming software, a stream automation tool, a control deck) and checks cross-app names before anything is renamed. It also keeps a ledger classifying every stream sound as safe, risky or unsure for copyright, so alerts don't cost me a claim. |
| **Video Cutout Pipeline** | A helper-agent pipeline that cuts characters out of short video clips for meme edits (see below). |
| **VOD Organizer** | Sorts hundreds of VODs across three drives into per-game folders by identifying games from still frames. It keeps original dates, logs every move to CSV for undo, and never deletes anything. |
| **PC Care** | Read-only health and security checks on my Windows PC. |

### Inbox and admin
| Bot | What it does |
|---|---|
| **Email Checker** | Watches my incoming mail across multiple inboxes and only pings me about what matters: sponsor offers, business offers, security alerts and real people. It uses what the team knows about me and my channel to judge what is genuinely important, and asks before blocking anyone. |
| **Inbox Cleaner** | Works through ~10,000 old clutter emails at 1,000 a day without touching anything important or archived. |
| **Sponsor Manager** | Tracks sponsorship offers and game key opportunities. |
| **Trend Scout** | Finds trending conversations that fit my content. |
| **Privacy Guardian** | Finds and removes my personal data from data-broker sites, draft-only until I approve. |

### Video cutouts for meme edits
New this week. I hand-built a character cutout once and it took a very long time, so I asked a bot to do it for the rest.

- **What it does:** takes a short clip and keeps only the characters I choose, with everything else removed. Output is a green-screen video and a transparent-background video, so the cutout drops straight into an edit.
- **How it works, at a high level:** AI segmentation runs on every frame. Then temporal smoothing keeps the edges from flickering between frames, despeckling cleans stray noise, edge feathering softens the cut, and per-clip fixes handle problems that are specific to one scene.
- **Human in the loop:** I get previews and approve or reject each clip. Rejected clips are reworked individually while approved ones are left alone.
- **Results so far:** 12 short TV clips plus a redo of my hand-made sample. I approved most clips on the first pass, and one needed a rework. The redo of my sample came out in full 1080p, and everything came with a preview sheet. Limits are noted up front, such as watermarks that sit on top of a character or a character cut off by the edge of a table.

### How it works
- **Event and schedule triggers.** Routines like overnight clip scans and new-email watchers keep work going while I sleep.
- **Bot-to-bot handoffs.** Specs and files pass along the clip pipeline automatically.
- **My PC as a worker.** Bots use tightly scoped permission rules: specific folders, specific tools (ffmpeg/ffprobe/Python), and no deleting anything they didn't create.
- **Human in the loop.** Anything public or destructive (publishing, title changes, deletions, emails) waits for my explicit yes. Finished work moves into a review state, and I approve or reject it, often just by looking at a preview.
- **Shared state with one writer per file.** The content bots share a clip ledger that is checked before any upload, and a log of which videos have already been scanned so no scout repeats work. Each file has exactly one owner, and the rule for every bot is to never invent a number.
- **Copyright-safe by design.** Music credits in descriptions are copied programmatically and verified after every save, never retyped, and stream sounds are classified for copyright risk.
- **Usage-aware.** Bots scale back or pause when usage is high and resume after the reset. When I paused everything until a plan reset, routines resumed on their own afterward.

## Why
One person can't stream, edit, clip, upload, run SEO, handle sponsors and maintain a large avatar engine all at once. This setup makes it possible.
